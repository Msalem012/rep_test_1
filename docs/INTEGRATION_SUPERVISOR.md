# Integrating V3 agent with supervisor infrastructure

**Branches:**
- Your V3 agent: [`llm_without_frameworks_v3`](https://github.com/Sber-mkn/hyperagent/tree/llm_without_frameworks_v3)
- Supervisor infra (full stack): [`local_supervisor`](https://github.com/Sber-mkn/hyperagent/tree/local_supervisor)
- Supervisor infra (older): [`supervisor`](https://github.com/Sber-mkn/hyperagent/tree/supervisor)

Use **`local_supervisor`** as the integration base — it has client, immutable agent wrapper, RabbitMQ, Postgres snapshots, and git rollback.

---

## 1. What each part does today

```
┌─────────────┐     RabbitMQ      ┌──────────────┐     git + DB     ┌─────────────┐
│   client    │ ───────────────►  │  supervisor  │ ◄──────────────► │  Postgres   │
│  (tasks)    │                   │  (rollback)  │                  │  snapshots  │
└─────────────┘                   └──────┬───────┘                  └─────────────┘
                                         │ restart container
                                         ▼
                              ┌──────────────────────┐
                              │   agent_immutable/   │  ◄── READ-ONLY, never self-edited
                              │   main.py + RabbitMQ │
                              └──────────┬───────────┘
                                         │ calls agent_logic()
                                         ▼
                              ┌──────────────────────┐
                              │      agent/          │  ◄── READ-WRITE volume (self-mod target)
                              │   (stub: print OK)   │
                              └──────────────────────┘

constitution/  ──ro mount──► agent container
logs/          ──rw mount──► errors visible after rollback
```

| Component | Path | Role |
|-----------|------|------|
| **Immutable restart shell** | `agent_immutable/` | Always-running entry; RabbitMQ; calls mutable `agent/`; **must not be edited by agent** |
| **Mutable agent** | `agent/` | Your V3 code lives here after merge |
| **Supervisor** | `supervisor/` | Git snapshots, rollback on error, container restart |
| **Constitution** | `constitution/` | MD files, **read-only** mount |
| **Database** | `database/` + Postgres | `snapshots` (PENDING/STABLE/ERROR) + `errors` table |
| **Client** | `client/` | Sends tasks via RabbitMQ |

**Current gap:** `agent/main.py` on `local_supervisor` is a stub (`print("Success")`). Your V3 brain is on another branch.

---

## 2. Mapping Russian requirements → code

| Requirement | Where it should live | Status on `local_supervisor` | Your V3 branch |
|-------------|---------------------|------------------------------|----------------|
| **1. LLM interaction layer** | `agent/llminterface/` | ❌ missing | ✅ done |
| **2. Data access layer** | `agent/memory/` + optional SQLite | ❌ Postgres only (supervisor) | ✅ file-based memory |
| **3. OS interaction (Linux)** | `agent/tools/` | ❌ missing | ✅ `write_file`, `run_bash`, `run_python` |
| **4. Constitution (immutable MD)** | `constitution/` ro mount | ✅ folder exists | ⚠️ L0 is in `agent/data/` (mutable) — **must change** |
| Snapshot before every source edit | supervisor git + DB | ✅ partial (`commit_handler`, snapshots table) | ❌ not wired |
| Immutable restart module | `agent_immutable/` | ✅ Docker ro mount | ❌ not present |
| Rollback on failed restart | `supervisor/rollback.py`, `message_handler.error_handler` | ✅ partial | ❌ not wired |
| Error file for agent on rollback | `logs/` + RabbitMQ `error_text` | ✅ RabbitMQ passes error | ❌ not read by V3 |
| No `sed` | tools policy | N/A | ✅ no sed tool |
| SQLite for files/text/params | embedded DB | ❌ uses Postgres for snapshots only | ⚠️ uses JSON/MD files |

---

## 3. Target 4-layer layout (after integration)

```
agent/
├── llminterface/          # Layer 1 — LLM (OpenRouter, Ollama, LLMChat)
├── memory/                # Layer 2 — session memory (L1–L3); optional SQLite for blobs
├── os/                    # Layer 3 — OS tools (rename from tools/ or keep tools/)
│   ├── files.py           # write_file, read_file (full-file rewrite only)
│   └── shell.py           # run_bash, run_python (Linux)
├── dal/                   # Layer 2b — optional SQLite for parameters / file cache
│   └── sqlite_store.py
├── agent_loop.py          # ReAct engine
├── main.py                # agent_logic(task) — called by agent_immutable
└── config.py

constitution/              # Layer 4 — OUTSIDE agent/, read-only
├── identity.md            # replaces mutable agent/data/memory/identity.md for L0
└── rules.md

agent_immutable/           # NEVER in agent/ — separate, ro mount
supervisor/                # NEVER in agent/ — rollback + git
```

**Rule:** L0 in prompts must come from `constitution/identity.md` (read-only), not from `agent/data/memory/identity.md`.

---

## 4. Self-modification protocol (required flow)

The agent must **not** silently edit its own source. Every self-change follows:

```
1. Agent decides to change agent/*.py
2. BEFORE write: supervisor creates git snapshot (or agent sends git status + staged snapshot)
3. Agent writes FULL file (write_file) — no sed, no partial patch tools for self-code
4. Agent runs self-test (e.g. py -m agent.main --self-test or import check)
5. Agent sends RabbitMQ commit {type: "commit", commit_text: "..."}
   → supervisor: add_snapshot(sha, PENDING)
6. On success: agent sends ack {type: "ack"}
   → supervisor: PENDING → STABLE
7. On failure: agent sends error {type: "error", error: traceback}
   → supervisor: records error, git checkout STABLE sha, restart container
   → agent_immutable restarts with error_text + snapshot_text in RabbitMQ message
8. Agent reads error from startup message / logs/agent_error.log and avoids repeat mistake
```

Wire this in `agent/main.py`:

```python
def agent_logic(task: str, error_text: str | None = None, snapshot_text: str | None = None):
    if error_text:
        task = f"[Previous attempt failed]\n{error_text}\n\n[Task]\n{task}"
    agent = ReactAgent(...)
    result = agent.run(task)
    return result
```

And in `agent_immutable/main.py` (already exists — extend, do not move):

```python
command, task, error, snapshot = rabbitmq.get_command()
if command == "start":
    try:
        agent_logic(task, error_text=error, snapshot_text=snapshot)
        rabbitmq.send_ack()
    except Exception:
        rabbitmq.send_error(traceback.format_exc())
```

---

## 5. Git merge strategy

### Recommended: integration branch from `local_supervisor`

```powershell
git fetch origin
git checkout -b integration/v3_supervisor origin/local_supervisor

# Bring V3 agent code (resolve conflicts: keep supervisor's agent/main.py stub shape, replace body)
git checkout origin/llm_without_frameworks_v3 -- agent/

# Restore immutable wrapper (must not be overwritten by V3 branch)
git checkout origin/local_supervisor -- agent_immutable/ supervisor/ client/ database/ constitution/ contracts/ rabbitmq/ docker-compose.yml

# Merge requirements
#   - agent/requirements.txt (V3) + requirements/agent.txt (supervisor)
```

### Conflict hotspots

| File | Resolution |
|------|------------|
| `agent/main.py` | Keep supervisor signature `agent_logic()`; body = `ReactAgent.run()` |
| `docker-compose.yml` | Keep `local_supervisor` version (agent_immutable Dockerfile) |
| `agent/Dockerfile` | Delete — agent runs inside `agent_immutable` image |
| `database/` | Keep Postgres for supervisor snapshots; add SQLite inside `agent/dal/` if needed |

---

## 6. Concrete integration steps (ordered)

### Phase A — Merge without self-mod (1–2 days)
1. Create `integration/v3_supervisor` branch as above.
2. Replace `agent/main.py` stub with V3 `ReactAgent` wired to RabbitMQ task string.
3. Point L0 identity to `constitution/identity.md` (read from `/hyperagent/constitution/` in Docker).
4. Restrict `write_file` / `run_bash` paths to `/hyperagent/agent/` when `SELF_MODIFY=1`.
5. `docker compose up` — client sends task, agent runs V3 loop, returns ack.

### Phase B — Self-mod + snapshots (3–5 days)
6. Add tools: `request_snapshot`, `commit_changes`, `report_success` → RabbitMQ messages to supervisor.
7. Before any write under `agent/*.py`: call git add + snapshot via supervisor `commit_handler`.
8. After self-edit: run `python -c "import agent.main"` or pytest smoke test.
9. On pass: `send_ack()`. On fail: `send_error()` → supervisor rollback.

### Phase C — Polish (ongoing)
10. Split large modules (requirement: small files) — `tools/coding.py` → `os/files.py`, `os/shell.py`.
11. Optional SQLite in `agent/dal/` for session params (separate from Postgres snapshots).
12. Task B benchmarks + metrics (see `HANDOFF_TO_DEVON.md`).

---

## 7. Tool policy for self-modifying agent

| Allowed | Forbidden |
|---------|-----------|
| `write_file` — full file content | `sed`, `awk`, partial regex replace on own code |
| `read_file`, `list_files` | Writing to `agent_immutable/`, `supervisor/`, `constitution/` |
| `run_python`, `run_bash` (Linux in container) | `change_file` for self-source (risky partial edit) |
| Git commit via RabbitMQ → supervisor | Direct `git` from agent (bypasses supervisor) |

---

## 8. Constitution vs L0 memory

| | `constitution/` | `agent/memory/` (L0–L3) |
|---|-----------------|-------------------------|
| **Mutable by agent?** | **No** (ro mount) | L1–L3 yes; L0 should **not** be here after integration |
| **Purpose** | Identity, ethics, hard rules | Task, dialogue tail, summaries |
| **In prompt** | L0 — always injected first | L1–L3 — session state |

Copy current `agent/data/memory/identity.md` → `constitution/identity.md`, then change `ContextManager` to read L0 from `CONSTITUTION_DIR` env var.

---

## 9. Branch comparison

| Feature | `supervisor` | `local_supervisor` | `llm_without_frameworks_v3` |
|---------|--------------|--------------------|-----------------------------|
| Docker compose | basic | **full** (client, immutable agent) | none |
| Git rollback | `git_ops.py` | **git_service/** + message_handler | none |
| RabbitMQ | partial | **full** | none |
| V3 agent | stub | stub | **full** |
| Client CLI | no | **yes** | no |

**Use `local_supervisor` + merge V3 agent.**

---

## 10. Minimal `agent/main.py` after integration (sketch)

```python
from agent.agent_loop import ReactAgent
from agent.clients import build_client, default_model
from agent.config import CONSTITUTION_DIR, SUMMARIZER_MODEL

def agent_logic(
    task: str,
    error_text: str | None = None,
    snapshot_text: str | None = None,
) -> str:
    if error_text:
        task = (
            f"The previous version failed after a self-modification.\n"
            f"Error:\n{error_text}\n\n"
            f"Rollback context:\n{snapshot_text or '(none)'}\n\n"
            f"Current task:\n{task}"
        )
    client = build_client()
    agent = ReactAgent(
        client=client,
        agent_model=default_model(),
        summarizer_model=SUMMARIZER_MODEL,
        constitution_dir=CONSTITUTION_DIR,  # /hyperagent/constitution
    )
    result = agent.run(task)
    return result.answer
```

---

## 11. What you have vs full project vision

| Piece | Owner branch | Your status |
|-------|--------------|-------------|
| Self-improving agent brain (V3) | `llm_without_frameworks_v3` | ✅ Ready to merge |
| Immutable restart + RabbitMQ | `local_supervisor` | ✅ Exists — wire `agent_logic` |
| Supervisor rollback + snapshots | `local_supervisor` | ✅ Exists — wire commit/ack/error |
| Constitution (immutable) | `local_supervisor` | ✅ Folder — wire as L0 |
| Client for tasks | `local_supervisor` | ✅ Exists |
| Self-mod protocol in tools | **Neither** | ❌ You must add |
| Metrics / Task B proof | **Neither** | ❌ Next after integration |

---

*See also: `docs/HANDOFF_TO_DEVON.md`, `docs/v5_auto_routing_research.md`*
