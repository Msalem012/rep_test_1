# Integration steps — what to do first, who writes what, and why

**Read first:** [`INTEGRATION_LOGIC_AND_WHY.md`](INTEGRATION_LOGIC_AND_WHY.md) (architecture + reasoning)  
**Quick reference:** [`INTEGRATION_SUPERVISOR.md`](INTEGRATION_SUPERVISOR.md) (merge commands)

**Branches:**
- V3 agent (you): `llm_without_frameworks_v3`
- Supervisor infra (teammates): `local_supervisor`
- Target integration branch: `integration/v3_supervisor` (create this)

---

## Overview — 3 phases, 12 steps

| Phase | Goal | Steps | Who mostly codes |
|-------|------|-------|------------------|
| **A — Merge & run** | V3 brain inside Docker, tasks via client | 1–5 | **You** (agent) |
| **B — Safety** | Constitution, path guards, error context | 6–8 | **You** (agent) |
| **C — Self-mod** | Snapshots, commit, rollback loop | 9–12 | **You** (agent) + verify supervisor |

Teammates’ supervisor code on `local_supervisor` is **mostly done**. Your job is to **wire V3 into it** and add agent-side guards. Do not rewrite supervisor unless you find bugs.

---

## PHASE A — Merge and first end-to-end run

### Step 1 — Create the integration branch

**Who:** You (git, no code yet)

**What to do:**
```powershell
cd C:\Users\pc\hyperagent
git fetch origin

git checkout -b integration/v3_supervisor origin/local_supervisor

git checkout origin/llm_without_frameworks_v3 -- agent/

git checkout origin/local_supervisor -- agent_immutable/ supervisor/ client/ database/ constitution/ contracts/ rabbitmq/ docker-compose.yml requirements/
```

**Why:**
- Base must be `local_supervisor` because it has Docker, RabbitMQ, immutable entry, supervisor rollback — your V3 branch does not have these.
- V3 `agent/` folder replaces the stub `print("Success")` with the real agent.
- Re-checkout infra folders so V3 branch does not accidentally delete `agent_immutable/` etc.

**Verify:**
```powershell
git status
# Expect: agent/ modified + many new files; agent_immutable/ unchanged from local_supervisor
```

**Do not commit yet** until Step 5 passes.

---

### Step 2 — Merge Python dependencies

**Who:** You

**What to write:**

Open `requirements/agent.txt` (supervisor) and `agent/requirements.txt` (V3). Create merged `requirements/agent.txt`:

```text
# From V3 agent
requests>=2.31.0
python-dotenv>=1.0.0
pydantic>=2.0.0

# Task deps (generated code / demos)
pandas
numpy
matplotlib
openpyxl

# From supervisor agent container (add if missing)
# sqlalchemy, psycopg2-binary — only if agent needs DB (usually NO)
```

**Why:**
- `agent_immutable/Dockerfile` runs `pip install -r requirements/agent.txt` — not `agent/requirements.txt`.
- Agent container must have V3 deps (requests, pydantic) or imports fail at runtime.

**Optional:** Keep `agent/requirements.txt` for local `py -m agent.run_demo` dev; Docker uses `requirements/agent.txt`.

---

### Step 3 — Write `agent/main.py` (the main integration point)

**Who:** You — **this is the most important file**

#### Parameter glossary (what each argument means)

| Name | What it is | Where it comes from |
|------|------------|---------------------|
| `task` | The **user’s request** (plain text) | Client → RabbitMQ → `agent_immutable` → `agent_logic(task=...)` |
| `error_text` | **Traceback** from the last failed run | Supervisor after rollback: `errors.error_text` in Postgres → next RabbitMQ `start` message |
| `snapshot_text` | **Description of the failed self-mod** (commit message) | Supervisor: `snapshots.commit_text` for the ERROR snapshot |
| `client` (in `ReactAgent`) | **LLM HTTP client** — talks to OpenRouter/Ollama | `build_client()` — **not** RabbitMQ, **not** Postgres |
| `agent_model` | Model name for the main ReAct loop | `.env` → `AGENT_MODEL` (e.g. `qwen/qwen3-8b`) |
| `summarizer_model` | Cheaper model for L2→L3 memory compression | `.env` → `SUMMARIZER_MODEL` |
| `verbose` | Print step logs to stdout (Docker logs) | `True` so you see `--- step N ---` and tool names |

**Why `client=client` looks redundant:**

```python
llm_client = build_client()       # local variable
agent = ReactAgent(
    client=llm_client,            # ReactAgent field — must be an LLMClient
    ...
)
```

Left side = dataclass field on `ReactAgent`. Right side = `OpenRouterClient` / `OllamaClient` that implements `send(chat)` for every model call.

**Why `task`, `error_text`, `snapshot_text` are separate:**

| Run type | `task` | `error_text` | `snapshot_text` |
|----------|--------|--------------|-----------------|
| Normal | User request | `None` | `None` |
| After rollback | Same (or retry) task | Python traceback | e.g. `"Added agent/utils/log.py"` |

`error_text` = *how* it broke. `snapshot_text` = *what change* failed. Without both, the model repeats the same bad patch.

#### JSON result (client + supervisor)

Return a **JSON string**, not only `result.answer` text. Two audiences:

| Consumer | Reads | Purpose |
|----------|-------|---------|
| **Client** | `client.*` | Answer, files created, status for the user |
| **Supervisor / ops** | `supervisor.*` | Which `agent/*.py` files changed, commits this session |
| **Immutable shell** | exception vs success | Success → `ack`; exception → `error` + rollback |

Example:

```json
{
  "client": {
    "status": "success",
    "summary": "Created hello.py; output: hello",
    "answer": "Done. hello.py prints hello when run.",
    "artifacts": ["/hyperagent/workdir/hello.py"]
  },
  "supervisor": {
    "self_mod_performed": true,
    "commits": [
      {
        "description": "Added agent/utils/logging_helper.py",
        "files": ["agent/utils/logging_helper.py"],
        "smoke_test": "ok"
      }
    ],
    "notes": "Registered 1 PENDING snapshot via commit_self_changes"
  },
  "metrics": {
    "iterations": 4,
    "tool_calls": 6,
    "input_tokens": 3200,
    "output_tokens": 890,
    "elapsed_s": 12.4
  }
}
```

- **`client`**: task outcome (what the human asked for).
- **`supervisor`**: self-mod audit (“added module X”, commit descriptions). Live `commit`/`ack` still go on RabbitMQ **during** the run; JSON is the **final session report**.
- **`metrics`**: tokens/time for benchmarks.

Tools (`write_file`, `commit_self_changes`) append to a shared `SessionEvents` object during the run so the JSON is accurate.

**What to write:** Create or replace `agent/main.py`:

```python
# agent/main.py — returns JSON string for client + supervisor

def agent_logic(task, error_text=None, snapshot_text=None) -> str:
    llm_client = build_client()          # OpenRouter/Ollama — NOT RabbitMQ
    events = SessionEvents()             # tools fill this during the run

    agent = ReactAgent(
        client=llm_client,               # who talks to the LLM API
        agent_model=default_model(),     # main model (qwen/qwen3-8b)
        summarizer_model=SUMMARIZER_MODEL,  # cheaper model for L2→L3 compression
        verbose=True,                    # print steps to Docker logs
        session_events=events,
    )
    result = agent.run(_build_prompt(task, error_text, snapshot_text))

    return SessionReport(
        client_answer=result.answer,
        client_artifacts=events.artifacts,
        commits=events.commits,
        metrics={...},
    ).to_json()
```

Full implementation: see glossary + JSON example above; add `agent/session_events.py`.

**Why:**
- `agent_immutable` imports `agent_logic` by name — keep signature.
- JSON splits **user outcome** (`client`) from **self-mod audit** (`supervisor`).
- RabbitMQ `commit`/`ack`/`error` still run in real time; JSON is the end-of-session summary.

**Do NOT:**
- Put RabbitMQ in `main.py` — use `supervisor_bridge.py`
- Call `sys.exit()` — raise on failure

---

### Step 4 — Fix `agent_immutable` call signature (small edit)

**Who:** You (one-line change; coordinate with teammates)

**What to check in `agent_immutable/main.py`:**

Current code roughly:
```python
command, task, error, snapshot = rabbitmq.get_command()
if command == "start":
    agent_logic()
```

**Change to:**
```python
command, task, error, snapshot = rabbitmq.get_command()
if command == "start":
    agent_logic(task or "", error_text=error, snapshot_text=snapshot)
```

**Why:**
- Today `task` is received from RabbitMQ but **never passed** to `agent_logic()` — integration cannot work without this.
- This is a bugfix in immutable shell, not a design change.

**If teammates forbid editing `agent_immutable/`:** Ask them to apply this one-line fix. Without it, Phase A is blocked.

---

### Step 5 — First Docker smoke test (no self-mod)

**Who:** You + teammates (Docker env)

**What to do:**

1. Create `agent/.env` on your machine (not committed):
   ```env
   LLM_PROVIDER=openrouter
   OPENROUTER_API_KEY=sk-or-...
   AGENT_MODEL=qwen/qwen3-8b
   ```

2. Mount env in `docker-compose.yml` under `agent` service (if not already):
   ```yaml
   agent:
     env_file:
       - ./agent/.env
   ```

3. Write `constitution/identity.md` (if empty):
   ```markdown
   # Agent identity
   You are a self-improving coding agent running inside Docker on Linux.
   Use tools to complete tasks. Reply in English.
   ```

4. Run:
   ```powershell
   docker compose up --build
   ```

5. In client container, send a simple task (e.g. create hello.py).

**Success criteria:**
- Agent logs show `--- step 1 ---`, tool calls
- `agent_immutable` sends `ack`
- Supervisor logs show ack handled
- No crash loop

**Why this step before anything else:**
- Proves merge is correct before adding self-mod complexity.
- Catches missing deps, wrong PYTHONPATH, RabbitMQ wiring early.

**Commit after success:**
```powershell
git add agent/ requirements/agent.txt constitution/identity.md
# add docker-compose env_file change if you made it
git commit -m "Wire V3 agent_logic into supervisor Docker stack"
```

---

## PHASE B — Constitution and safety guards

### Step 6 — Move L0 identity to `constitution/` (immutable rules)

**Who:** You

**What to write:**

**File: `agent/config.py`** — add:
```python
CONSTITUTION_DIR = Path(os.getenv("CONSTITUTION_DIR", "/hyperagent/constitution"))
```

**File: `agent/memory/context_manager.py`** — change L0 source:

```python
# BEFORE (mutable — wrong for production):
# l0 = self.store.read_identity()

# AFTER:
from agent.config import CONSTITUTION_DIR

def _read_constitution(self) -> str:
    path = CONSTITUTION_DIR / "identity.md"
    if path.exists():
        return path.read_text(encoding="utf-8").strip()
    return ""

# In build_working_chat():
l0 = self._read_constitution()
```

**File: `constitution/identity.md`** — copy content from `agent/data/memory/identity.md` and expand with self-mod rules:
```markdown
# Identity (L0) — DO NOT MODIFY VIA TOOLS

You are a coding agent. You may edit code only under /hyperagent/agent/.
You must never attempt to modify /hyperagent/constitution/, /hyperagent/agent_immutable/, or /hyperagent/supervisor/.
Use write_file with full file content only — never sed.
```

**Why:**
- Spec: constitution cannot be rewritten by agent.
- Docker mounts `constitution/` as **read-only** — even if tools try `write_file`, OS denies it.
- L0 in `agent/data/` was writable — agent could erase safety rules.

**Keep `MemoryStore.read_identity()`** for local `run_demo` fallback only, or remove — production uses constitution.

---

### Step 7 — Path guards on tools (who can write where)

**Who:** You

**What to write:**

**File: `agent/tools/paths.py`** (new):
```python
from pathlib import Path

AGENT_ROOT = Path(os.getenv("AGENT_ROOT", "/hyperagent/agent")).resolve()
WORK_ROOT = Path(os.getenv("AGENT_WORKDIR", "/hyperagent/workdir")).resolve()

FORBIDDEN_PREFIXES = [
    Path("/hyperagent/constitution"),
    Path("/hyperagent/agent_immutable"),
    Path("/hyperagent/supervisor"),
]


def resolve_write_path(path: str) -> Path:
    p = Path(path).resolve()
    for forbidden in FORBIDDEN_PREFIXES:
        if p == forbidden or forbidden in p.parents:
            raise PermissionError(f"Writes forbidden: {path}")
    if AGENT_ROOT in p.parents or p == AGENT_ROOT:
        return p
    if WORK_ROOT in p.parents or p == WORK_ROOT:
        return p
    raise PermissionError(f"Writes only allowed under agent/ or workdir/: {path}")
```

**File: `agent/tools/coding.py`** — in `write_file`:
```python
from agent.tools.paths import resolve_write_path

@tool
def write_file(path: str, content: str) -> str:
    p = resolve_write_path(path)
    ...
```

**docker-compose.yml** — add workdir volume for user artifacts:
```yaml
agent:
  volumes:
    - ./workdir:/hyperagent/workdir:rw
```

**Why:**
- Self-mod targets `agent/*.py` only.
- User tasks (hello.py, csv files) go to `workdir/` — keeps git snapshots clean (only agent source commits matter).
- Forbidden paths match spec: constitution + immutable restart module protected.

---

### Step 8 — Disable risky tools for self-source

**Who:** You

**What to write:**

In `agent/tools/coding.py`, wrap `change_file`:

```python
@tool
def change_file(path: str, old: str, new: str, encoding: str = "utf-8") -> str:
    p = resolve_write_path(path)
    if str(p).replace("\\", "/").startswith("/hyperagent/agent/"):
        return "ERROR: change_file forbidden on agent source — use write_file with full content"
    ...
```

**Why:**
- Spec forbids `sed`-style partial edits on agent code.
- `change_file` is partial replace — same risk class as sed for self-mod.
- Full `write_file` = atomic, git-diffable, rollback-friendly.

---

## PHASE C — Self-modification protocol

### Step 9 — Supervisor bridge (agent → RabbitMQ for commits)

**Who:** You (agent side); teammates verify supervisor handlers exist

**What to write:**

**File: `agent/supervisor_bridge.py`** (new):
```python
"""Send lifecycle messages to supervisor via RabbitMQ (same exchange as agent_immutable)."""

import json
import os

import pika

EXCHANGE = os.getenv("RABBITMQ_EXCHANGE", "agent_exchange")
ROUTING_KEY = os.getenv("RABBITMQ_ROUTING_KEY", "supervisor")  # to supervisor queue


def _publish(message: dict) -> None:
    # Reuse same credentials as agent_immutable/rabbitmq_agent.py
    user = os.getenv("RABBITMQ_USER", "agent")
    password = os.getenv("RABBITMQ_PASSWORD", "12345")
    host = os.getenv("RABBITMQ_HOST", "rabbitmq")
    ...
    channel.basic_publish(exchange=EXCHANGE, routing_key=ROUTING_KEY, body=json.dumps(message))


def notify_commit(commit_text: str) -> None:
    _publish({"type": "commit", "commit_text": commit_text})


def notify_git_status() -> None:
    _publish({"type": "git", "command": {"name": "status"}})
```

**File: `agent/tools/self_mod.py`** (new tools):
```python
@tool
def commit_self_changes(description: str) -> str:
    """After editing agent source and passing smoke test, register snapshot with supervisor."""
    from agent.supervisor_bridge import notify_commit
    notify_commit(description)
    return f"Commit registered: {description}"


@tool
def smoke_test_agent_import() -> str:
    """Verify agent package imports after self-mod."""
    import subprocess, sys
    r = subprocess.run([sys.executable, "-c", "import agent.main; import agent.agent_loop"], capture_output=True, text=True)
    if r.returncode != 0:
        return f"FAILED:\n{r.stderr}"
    return "OK: agent imports successfully"
```

Register in `agent/tools/__init__.py`.

**Why:**
- Supervisor already has `commit_handler`, `ack_handler`, `error_handler` in `message_handler.py` — you only need to **send the right JSON**.
- Agent must not run `git` directly — supervisor owns `agent_git/` volume and Postgres records.
- Smoke test tool gives LLM a clear step before commit.

**Supervisor side (teammates — verify, do not rewrite unless broken):**
- `commit_handler` → `add_snapshot(sha, "PENDING", ...)`
- `ack_handler` → PENDING → STABLE
- `error_handler` → git checkout STABLE + restart

---

### Step 10 — Teach the agent the self-mod workflow (prompt / L0)

**Who:** You

**What to write:**

Add to `constitution/identity.md` or `ContextManager.SYSTEM_GUIDELINES`:

```markdown
## Self-modification protocol

When asked to improve your own source code under /hyperagent/agent/:

1. read_file the target module
2. write_file with the COMPLETE new file content (never sed, never partial patches)
3. smoke_test_agent_import
4. If smoke test OK → commit_self_changes("short description")
5. Complete the user task
6. If anything fails → do NOT commit; fix or revert manually

Never write to constitution/, agent_immutable/, or supervisor/.
```

**Why:**
- LLM needs explicit procedure — tools alone are not enough.
- Order matters: test before commit, or supervisor marks bad code as PENDING.

---

### Step 11 — End-to-end self-mod test

**Who:** You + teammates

**Test script:**

1. Start stack: `docker compose up`
2. Send task via client:
   > "Add a log line at the start of agent_logic in agent/main.py saying 'Agent session started', then run smoke_test_agent_import, then commit_self_changes."

3. **Expected happy path:**
   - `write_file` → `agent/main.py` updated
   - `smoke_test_agent_import` → OK
   - `commit_self_changes` → supervisor creates PENDING snapshot
   - Session ends → `ack` → STABLE

4. **Failure test:** Introduce `syntax error` in main.py via task, skip smoke test, let it crash:
   - `send_error` → supervisor rollback to previous STABLE
   - Container restarts
   - Next task includes `error_text` in prompt

**Why:**
- Validates full spec loop: snapshot, stable, error file, rollback, error context.
- Do this before claiming "self-improving agent works."

---

### Step 12 — Split modules + metrics (polish)

**Who:** You

**What to write:**

1. Split `agent/tools/coding.py` into:
   - `agent/tools/files.py` — read, write, list
   - `agent/tools/shell.py` — run_bash, run_python
   - `agent/tools/self_mod.py` — commit, smoke test

2. Add to `agent/main.py` or metrics log:
   - Write `logs/agent_metrics.jsonl` each run: tokens, steps, compressions

3. Optional: `agent/dal/sqlite_store.py` for session params (spec allows SQLite)

**Why:**
- Spec: "files must be split into small modules" — easier for agent to edit one file safely.
- Mentor: ship with metrics — needed for presentation Task B comparison.

---

## Who writes what — summary table

| Component | Path | Owner | You edit? |
|-----------|------|-------|-----------|
| V3 ReAct loop | `agent/agent_loop.py` | You | ✅ already done |
| LLM clients | `agent/llminterface/` | You | ✅ already done |
| Memory L1–L3 | `agent/memory/` | You | ✅; Step 6 for L0 |
| Tools | `agent/tools/` | You | ✅ Steps 7–9 |
| Entry point | `agent/main.py` | You | ✅ **Step 3** |
| Constitution | `constitution/` | Team | ✅ Step 6 content |
| Immutable shell | `agent_immutable/` | Teammates | ⚠️ Step 4 only |
| Supervisor rollback | `supervisor/` | Teammates | ❌ verify only |
| Postgres schema | `database/` | Teammates | ❌ |
| Client CLI | `client/` | Teammates | ❌ |
| Docker compose | `docker-compose.yml` | Shared | ⚠️ env_file, workdir |

---

## Order diagram (do not skip)

```
Step 1  Merge branches
  ↓
Step 2  Merge requirements
  ↓
Step 3  Write agent/main.py          ← without this, nothing runs
  ↓
Step 4  Fix agent_immutable call     ← without this, task never arrives
  ↓
Step 5  Docker smoke test            ← GATE: must pass before Phase B
  ↓
Step 6  Constitution as L0
  ↓
Step 7  Path guards
  ↓
Step 8  Disable change_file on agent/
  ↓
Step 9  Supervisor bridge + self-mod tools
  ↓
Step 10 Prompt protocol
  ↓
Step 11 Self-mod e2e test            ← GATE: must pass before demo
  ↓
Step 12 Split modules + metrics
```

---

## What to do **today** (first 2 hours)

1. **Step 1** — create `integration/v3_supervisor` branch (15 min)
2. **Step 2** — merge requirements (15 min)
3. **Step 3** — write `agent/main.py` (30 min)
4. **Step 4** — fix `agent_immutable` to pass `task` (5 min — or ask teammate)
5. **Step 5** — try `docker compose up` (45 min debug)

Do **not** start self-mod (Phase C) until Step 5 passes with a simple hello task.

---

## Common blockers

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `agent_logic() takes 0 arguments` | Step 4 not done | Pass task from immutable shell |
| `ModuleNotFoundError: agent` | PYTHONPATH | Dockerfile has `ENV PYTHONPATH=/hyperagent` |
| OpenRouter 429 | Rate limit | One container, cheap model `qwen/qwen3-8b` |
| Agent loops, no ack | Exception in agent_logic | Check agent logs; immutable sends error |
| Writes to constitution work | ro mount missing | Check docker-compose volumes |

---

*Last updated: 2026-07-06*
