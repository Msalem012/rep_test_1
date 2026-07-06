# Integration logic — what, how, and why

**Purpose of this document:** explain in detail how the **V3 agent** (`llm_without_frameworks_v3`) joins the **supervisor stack** (`local_supervisor`), what each piece does, why the architecture is split this way, and exactly what work remains.

**Related docs:**
- [`INTEGRATION_SUPERVISOR.md`](INTEGRATION_SUPERVISOR.md) — shorter checklist and merge commands
- [`HANDOFF_TO_DEVON.md`](HANDOFF_TO_DEVON.md) — V3 agent history and version roadmap

**Branches:**
- V3 agent: https://github.com/Sber-mkn/hyperagent/tree/llm_without_frameworks_v3
- Full infra: https://github.com/Sber-mkn/hyperagent/tree/local_supervisor

---

## 1. What we are building (one sentence)

A **self-modifying Python agent** that uses an LLM to edit its own source code safely: every change is snapshotted, tested, and either promoted to “stable” or rolled back by an **immutable supervisor** that the agent cannot touch.

---

## 2. The original requirements (translated) and why each exists

Your team specification says:

| Requirement | What it means | Why it matters |
|-------------|---------------|----------------|
| Agent extends its own code via prompts | LLM decides what to change; tools execute writes | Core research goal — agent improves itself |
| Python source | All logic in `agent/` | Team stack, easy to run in Docker |
| Edit via OS commands or **full file rewrite** | No fragile in-place patches | Predictable diffs, easier rollback |
| **Small modules** | Many small `.py` files, not one giant file | Agent edits one file at a time; less risk per change |
| **Constitution / personality** — cannot be rewritten | Hard rules outside mutable code | Prevents agent from removing safety limits |
| **4 layers** (LLM, DAL, OS, constitution MD) | Clean separation of concerns | Testable, replaceable parts |
| **Snapshot before every source change** | Full copy of previous version | Rollback if new code does not start |
| **Immutable restart module** | Separate process/files agent never edits | Someone must survive agent suicide |
| **Rollback in restart module** | Restore last good version on failure | System self-heals |
| **Error file on failed restart** | Agent sees why previous version died | Learning from failed self-mod attempts |
| **No sed** | Ban stream editors for code | sed patches are hard to audit and rollback |
| **SQLite or embedded DB** (optional) | Store texts, params, file metadata | Lighter than Postgres for agent-internal state |

The supervisor branch already implements **half** of this (Docker, RabbitMQ, git snapshots, rollback, constitution mount). Your V3 branch implements the **other half** (LLM loop, memory, tools). Integration = connect them with a strict protocol.

---

## 3. Why the system is split into three runtimes

This is the most important design decision. Do **not** merge everything into one Python process.

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         DOCKER COMPOSE STACK                              │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────┐    RabbitMQ     ┌─────────────┐    Postgres    ┌─────────┐ │
│  │ client  │ ◄──────────────►│ supervisor  │◄──────────────►│   db    │ │
│  └─────────┘                 └──────┬──────┘                 └─────────┘ │
│       │                             │                                     │
│       │ task                        │ restart / git checkout              │
│       ▼                             ▼                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  agent container                                                   │   │
│  │  ┌─────────────────────┐      ┌─────────────────────────────────┐ │   │
│  │  │ agent_immutable/    │      │ agent/ (mutable volume)         │ │   │
│  │  │ READ-ONLY mount     │─────►│ YOUR V3 CODE — can be rewritten │ │   │
│  │  │ entry + RabbitMQ    │ call │ by the LLM via tools            │ │   │
│  │  └─────────────────────┘      └─────────────────────────────────┘ │   │
│  │  constitution/ ──ro──► L0 rules                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Why `agent_immutable/` exists

**Problem:** If the agent edits its own `main.py` and introduces a syntax error, **nothing starts** — no rollback, no error report, total brick.

**Solution:** A tiny bootstrap in `agent_immutable/` that:
- Is mounted **read-only** in Docker (`./agent_immutable:/hyperagent/agent_immutable:ro`)
- Listens on RabbitMQ for `start` commands
- Calls `agent.agent_logic(task)` inside try/except
- On success → sends `ack` to supervisor
- On failure → sends `error` with full traceback

**Why the agent must not edit this:** It is the last resort process. If the agent could patch `agent_immutable/main.py`, it could disable rollback reporting or skip error handling.

**Docker entrypoint today** (`agent_immutable/Dockerfile`):
```dockerfile
CMD ["python", "agent_immutable/main.py"]
```
The container always starts the immutable shell, never `agent/main.py` directly.

### 3.2 Why `supervisor/` is a separate service

**Problem:** The mutable agent cannot be trusted to roll back its own git state — it might be the broken code running.

**Solution:** A separate `supervisor` container that:
- Holds git metadata (`agent_git/` volume) separate from work tree (`agent/`)
- Records snapshots in Postgres (`PENDING` → `STABLE` → `ERROR`)
- On `error` message: `git checkout` last `STABLE` SHA, restart agent container
- Has access to Docker socket to restart `hyperagent_agent`

**Why Postgres for snapshots:** Supervisor needs durable state that survives agent crashes. This is **supervisor infrastructure**, not agent session memory — different concern from V3’s L2/L3 dialogue files.

### 3.3 Why `agent/` is a writable volume

**Problem:** Self-modification requires persisting new `.py` files on disk.

**Solution:** `./agent:/hyperagent/agent:rw` — the LLM writes here via `write_file`. Git in supervisor tracks changes for snapshot/rollback.

**Why V3 lives here:** `agent_loop.py`, `memory/`, `llminterface/`, `tools/` — all mutable and improvable.

### 3.4 Why `constitution/` is outside `agent/` and read-only

**Problem:** If identity rules live inside `agent/data/memory/identity.md`, the agent can `write_file` over them and remove “do not delete safety checks.”

**Solution:** `constitution/` mounted read-only. `ContextManager` reads L0 from `/hyperagent/constitution/identity.md`, not from writable agent data.

**This is Layer 4 in the spec** — physically separate from Layers 1–3 inside `agent/`.

---

## 4. How messages flow (the real logic)

### 4.1 Normal task — happy path

```
1. User types task in client (client/main.py → RabbitMQ)
2. Supervisor receives task, forwards "start" + task to agent queue
3. agent_immutable/main.py:
     - rabbitmq.get_command() → ("start", task, None, None)
     - agent_logic(task)  ← YOUR V3 ReactAgent.run(task)
     - rabbitmq.send_ack()
4. Supervisor ack_handler():
     - If PENDING snapshot exists → mark STABLE
5. Client shows success
```

**Why ack matters:** Separates “task finished” from “self-mod commit accepted.” For a normal coding task (write `hello.py`), there may be no git snapshot — ack still means the agent process exited cleanly.

### 4.2 Self-modification — happy path

```
1. Agent (via LLM) decides to improve agent/tools/coding.py
2. Agent tool: write_file("agent/tools/coding.py", full_new_content)
   WHY full file: spec forbids sed; full rewrite = clean git diff
3. Agent tool: run_python smoke test (e.g. import agent.main)
4. Agent sends RabbitMQ {type: "commit", commit_text: "Add X feature"}
5. Supervisor commit_handler():
     - git commit in agent work tree
     - add_snapshot(sha, "PENDING", commit_text) in Postgres
6. Agent continues / exits successfully
7. agent_immutable sends ack
8. Supervisor ack_handler(): PENDING → STABLE
   WHY: STABLE is the rollback target if a FUTURE edit breaks
```

**Why PENDING before STABLE:** A commit is not trusted until the agent process finishes without exception. If the agent crashes after commit but before ack, snapshot stays PENDING and supervisor can treat it as failed.

### 4.3 Self-modification — failure and rollback

```
1. Agent edits code, commits (PENDING snapshot created)
2. agent_logic() raises OR smoke test fails OR import fails
3. agent_immutable except block:
     - rabbitmq.send_error(traceback)
4. Supervisor error_handler():
     - add_error(snapshot_id, error_text) in Postgres
     - update_snapshot_status(snapshot_id, "ERROR")
     - git checkout -f <last STABLE sha> in /hyperagent/agent
     - start_agent() — restart Docker container
5. Next start command includes:
     - error_text = traceback
     - snapshot_text = commit message of failed version
6. agent_logic(task, error_text=..., snapshot_text=...)
   → V3 prepends this to prompt so LLM knows what went wrong
```

**Why error must reach the next run:** Requirement #4 — agent learns from failed self-mod. Without injecting `error_text` into L1/task context, the rolled-back agent would repeat the same mistake.

**Why rollback is in supervisor, not agent:** The broken code might not be able to execute rollback logic. External supervisor is the trusted party.

---

## 5. Mapping the four layers to code (after integration)

| Layer | Spec name | Directory | Mutable? | Responsibility |
|-------|-----------|-----------|----------|----------------|
| **1** | LLM interaction | `agent/llminterface/` | Yes | HTTP to OpenRouter/Ollama, `LLMChat`, parsers |
| **2** | Data access | `agent/memory/` + optional `agent/dal/` | Yes (session) | L1 task, L2 tail, L3 summaries; optional SQLite for params |
| **3** | OS interaction | `agent/tools/` | Yes | `write_file`, `read_file`, `run_bash`, `run_python` on Linux |
| **4** | Constitution | `constitution/*.md` | **No** (ro mount) | Identity, ethics — injected as L0 every prompt |

### 5.1 Why V3 memory (L0–L3) still matters after integration

Supervisor memory (Postgres snapshots) answers: **“Which version of the code is safe?”**

V3 memory (L2/L3) answers: **“What happened in this conversation?”**

They solve different problems:

| | Supervisor / Git | V3 memory |
|---|------------------|-----------|
| Granularity | Whole commits (SHA) | Per message / tool result |
| Survives rollback? | Yes (git history) | Session files reset or separate |
| Reduces LLM tokens? | No | **Yes** — L3 compresses old turns |
| Used for rollback? | **Yes** | No |

**After integration:** Keep both. Do not replace V3 memory with Postgres — that would bloat prompts on long tasks.

### 5.2 Why L0 must move from `agent/data/` to `constitution/`

Today on V3 branch, `MemoryStore` creates `agent/data/memory/identity.md` if missing. The agent can overwrite this via `write_file` — **violates requirement #4**.

**Change:**
```python
# config.py
CONSTITUTION_DIR = Path(os.getenv("CONSTITUTION_DIR", "/hyperagent/constitution"))

# context_manager.py — L0 source
l0 = (CONSTITUTION_DIR / "identity.md").read_text()
# NOT store.read_identity() from writable data/
```

**Why:** Physical separation (ro mount) is stronger than prompt instructions (“please don’t edit identity”).

---

## 6. What V3 already provides vs what supervisor provides

### 6.1 V3 branch (`llm_without_frameworks_v3`) — the brain

| Module | Role |
|--------|------|
| `agent_loop.py` | ReAct loop: build context → LLM → tools → repeat |
| `memory/store.py` | L2 token budget, L3 summarization, JSONL log |
| `memory/context_manager.py` | Assembles prompt from L0–L3 |
| `llminterface/` | LLM clients (no LangChain) |
| `tools/` | File and shell tools |
| `run_demo.py` | Local CLI demo (`py -m agent.run_demo`) |

**Missing for production:** `agent/main.py` with `agent_logic()`, RabbitMQ hooks, constitution path, self-mod guardrails, snapshot protocol.

### 6.2 `local_supervisor` branch — the body + immune system

| Module | Role |
|--------|------|
| `agent_immutable/main.py` | Entry, try/except, ack/error |
| `supervisor/message_handler.py` | commit / ack / error handlers |
| `supervisor/rollback.py` | Docker restart |
| `database/crud.py` | Snapshot + error persistence |
| `client/` | Send tasks |
| `docker-compose.yml` | Wires volumes and ro/rw mounts |
| `constitution/` | Placeholder MD |

**Missing:** Real `agent_logic()` — currently `print("Success")`.

---

## 7. Integration strategy — why this order

### Phase 0 — Understand (you are here)

Read this doc. Do not merge blindly.

### Phase 1 — “Brain in body” (no self-mod yet)

**Goal:** Client task → V3 agent → answer → ack. No git commits from agent.

**Steps:**
1. Branch `integration/v3_supervisor` from `origin/local_supervisor`
2. Copy `agent/` from `origin/llm_without_frameworks_v3`
3. Implement `agent/main.py`:

```python
def agent_logic(task: str, error_text: str | None = None, snapshot_text: str | None = None) -> None:
    from agent.agent_loop import ReactAgent
    from agent.clients import build_client, default_model
    from agent.config import SUMMARIZER_MODEL

    prompt = task
    if error_text:
        prompt = (
            f"[Rollback context — previous self-mod failed]\n"
            f"Error:\n{error_text}\n\n"
            f"Failed change:\n{snapshot_text or 'unknown'}\n\n"
            f"[Task]\n{task}"
        )

    agent = ReactAgent(
        client=build_client(),
        agent_model=default_model(),
        summarizer_model=SUMMARIZER_MODEL,
    )
    agent.run(prompt)
```

4. Point L0 to `constitution/identity.md`
5. Merge `requirements/agent.txt` + `agent/requirements.txt`
6. `docker compose up` — send task via client

**Why Phase 1 first:** Proves RabbitMQ + Docker + V3 loop work before adding self-mod complexity.

**Success criteria:**
- Client sends “Create hello.py…”
- Agent container logs show V3 steps
- `ack` received by supervisor
- No manual `py -m agent.run_demo` needed

### Phase 2 — Self-mod protocol

**Goal:** Agent can edit files under `agent/` with snapshot + rollback.

**Steps:**
1. Add path guard in `write_file`:

```python
ALLOWED_ROOTS = [Path("/hyperagent/agent")]  # never constitution, immutable, supervisor

def _assert_writable(path: str) -> Path:
    p = Path(path).resolve()
    if not any(p.is_relative_to(root) for root in ALLOWED_ROOTS):
        raise PermissionError(f"Writes forbidden outside agent/: {path}")
    return p
```

2. Disable or restrict `change_file` for paths under `agent/` (partial edits forbidden on self-source per spec).

3. Add supervisor bridge module `agent/supervisor_bridge.py`:

```python
def notify_commit(message: str): ...   # RabbitMQ {type: "commit", ...}
def notify_error(text: str): ...       # called from immutable shell, not agent
```

4. After self-edit + smoke test → `notify_commit("description")`
5. Let `agent_immutable` send final `ack` or `error` as today

**Why smoke test before commit:** Catches syntax errors before marking snapshot PENDING.

**Why agent does not run git directly:** Supervisor owns git dir (`agent_git/`); agent only sees work tree. Centralizes rollback logic.

### Phase 3 — Hardening and metrics

1. Split large files into small modules (spec requirement)
2. Optional SQLite in `agent/dal/` for session parameters (separate from Postgres snapshots)
3. Write `logs/agent_error.log` on failure (append-only, readable on next boot)
4. Task B benchmark: tokens, time, L3 compressions (see presentation)
5. Document in `docs/ARCHITECTURE.md`, `docs/METRICS.md`

**Why metrics last:** Mentor rule — ship improvements only with measured proof.

---

## 8. Git merge — exact commands and conflict rationale

```powershell
git fetch origin

# Base = full Docker stack
git checkout -b integration/v3_supervisor origin/local_supervisor

# Bring V3 brain
git checkout origin/llm_without_frameworks_v3 -- agent/

# Restore infra (V3 branch may not have these)
git checkout origin/local_supervisor -- `
  agent_immutable/ supervisor/ client/ database/ constitution/ `
  contracts/ rabbitmq/ docker-compose.yml requirements/

# Resolve: keep BOTH requirement files, merge dependencies manually
```

| Conflict | Keep | Why |
|----------|------|-----|
| `agent/main.py` | Supervisor file name + V3 body | Immutable shell imports `agent.main.agent_logic` |
| `docker-compose.yml` | local_supervisor | Defines ro/rw mounts correctly |
| `agent/Dockerfile` | Delete if present | Image built from `agent_immutable/Dockerfile` |
| `agent/graph.py`, `llm.py` | Delete | Old LangGraph — not in V3 |

---

## 9. Tool policy — detailed rules

### Allowed for self-mod

| Tool | Condition |
|------|-----------|
| `read_file` | Any path under `/hyperagent/agent` |
| `write_file` | Only under `/hyperagent/agent`; **full content** always |
| `list_files` | Discovery |
| `run_python` / `run_bash` | Smoke tests, run user tasks; cwd under `/hyperagent` |

### Forbidden

| Action | Why |
|--------|-----|
| `sed`, `awk`, regex patch on own source | Spec; hard to rollback atomically |
| `change_file` on `agent/*.py` | Partial edits risk corrupt state between snapshot and test |
| Write to `constitution/` | L0 must be immutable |
| Write to `agent_immutable/` | Breaks trusted restart |
| Write to `supervisor/` | Agent could disable rollback |
| Direct `git` from agent | Bypasses supervisor snapshot DB |

### User tasks vs self-mod tasks

The same tools serve both:
- **User task:** “Create hello.py” → write in `/hyperagent/` cwd (may need separate `workdir/` volume)
- **Self-mod:** “Add logging to agent_loop” → write only under `/hyperagent/agent/`

Use env `AGENT_WORKDIR=/hyperagent/workdir` for user artifacts and keep `agent/` for source.

---

## 10. Database: Postgres vs SQLite — why both can coexist

| Store | Owner | Contents | Why this engine |
|-------|-------|----------|-----------------|
| **Postgres** | supervisor | `snapshots`, `errors` | Shared across services, durable, already in compose |
| **SQLite** (optional) | agent | Session params, cached file hashes | Embedded, no extra container, matches spec wording |
| **JSON/MD files** | agent V3 memory | L2 tail, L3 summaries, chat.jsonl | Simple, Ouroboros-style, good for LLM context |

**Do not** move supervisor snapshots to SQLite — supervisor and Postgres are already wired.

**Do** keep V3 `dialogue_blocks.json` for dialogue compression — different purpose.

---

## 11. What NOT to do (common mistakes)

| Mistake | Why it breaks the design |
|---------|--------------------------|
| Put supervisor code inside `agent/` | Agent could edit rollback away |
| Run `agent/main.py` as Docker CMD | Bypasses immutable try/except shell |
| Let agent edit constitution via tools | Removes safety identity |
| Use LangGraph in integrated agent | Team chose no-framework path; adds deps |
| Single model + separate coder (V1) | V3 spec = one model |
| Skip ack/error protocol | Supervisor never knows if version is safe |
| Merge `supervisor` instead of `local_supervisor` | Missing client + agent_immutable |
| Test only with `run_demo.py` | Bypasses RabbitMQ, rollback, Docker |

---

## 12. End state checklist

When integration is complete, you should be able to:

- [ ] `docker compose up` starts db, rabbitmq, supervisor, agent, client
- [ ] Client sends a task; agent runs V3 ReAct loop; client sees result
- [ ] `constitution/identity.md` appears in every prompt as L0
- [ ] Agent edits a file in `agent/`; supervisor creates PENDING snapshot
- [ ] Successful run promotes snapshot to STABLE
- [ ] Introduced syntax error triggers error → git rollback → restart with `error_text`
- [ ] Rolled-back agent receives error context and does not repeat same patch
- [ ] `agent_immutable/` unchanged after all tests
- [ ] Metrics logged: tokens, steps, tool calls, L3 compressions

---

## 13. Summary diagram — one page

```
                    REQUIREMENTS
                         │
         ┌───────────────┼───────────────┐
         ▼               ▼               ▼
   Constitution    Self-mod code    Session memory
   (ro MD)         (agent/*.py)     (L2/L3 files)
         │               │               │
         └───────┬───────┴───────┬───────┘
                 ▼               ▼
          agent_immutable   agent/ (V3)
          (entry, MQ)       llminterface → LLM
                 │          memory → context
                 │          tools → OS
                 └────► agent_logic()
                            │
                     RabbitMQ ack/error
                            │
                            ▼
                      supervisor
                      git + Postgres
                      rollback + restart
```

**Integration =** connect `agent_logic()` to V3, L0 to `constitution/`, tools to path rules, and ack/error to existing supervisor handlers.

**Why:** The agent gets a brain (V3) and a immune system (supervisor) that it cannot disable by editing its own code.

---

*Last updated: 2026-07-06*
