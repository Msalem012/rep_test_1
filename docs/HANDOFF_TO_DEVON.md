# Handoff document — Hyperagent (for Devon / continuation)

**Written:** 2026-07-05  
**Repo:** `https://github.com/Sber-mkn/hyperagent`  
**Active branch (pushed):** `llm_without_frameworks_v3` (commit `fcd5852` — "V3")  
**Transcript:** `C:\Users\pc\.cursor\projects\c-Users-pc-hyperagent\agent-transcripts\406e6b74-6a4a-49b5-9850-10e9dd8531a2\406e6b74-6a4a-49b5-9850-10e9dd8531a2.jsonl`

This file summarizes the full conversation arc, architecture versions V1–V5, what was implemented, teammate code lineage, bugs fixed, suitability assessment, and what to do next.

---

## 1. Conversation summary (what happened)

### Original request
Implement **Version 3** (layered memory L0–L3, **not** skills / V4) in the local codebase **without LangGraph/LangChain**, using teammate LLM interface from branch `llm_without_frameworks_llama`, with **OpenRouter** support. Do **not** push to git (user would push manually).

### What was built
1. Started with nested `agent/v3/` — later **flattened** into `agent/` as the main implementation.
2. Removed old LangGraph stack: `graph.py`, `llm.py`, monolithic `tools.py`.
3. Ported teammate `llminterface` (LLMChat, OllamaClient, tool registry) + added **OpenRouterClient**.
4. Implemented V3 memory: `agent/memory/` (store, context_manager, summarizer).
5. Implemented ReAct loop: `agent/agent_loop.py` (`ReactAgent`) — **no graph**.
6. Entry point: `py -m agent.run_demo`.
7. User pushed to branch `llm_without_frameworks_v3` (already on remote).

### Key corrections during the session
| Issue | Fix |
|-------|-----|
| Logs showed separate Agent + Coder | Removed `generate_code` second-model path; V3 = **one model** via `write_file` |
| 10–15 min runs, 16k token garbage | Bad L1 header `## Current task (L1)` caused repetition loops; removed header |
| DeepSeek v3 too expensive/slow | Switched default to `qwen/qwen3-8b` |
| `max_tokens` too high | Capped at 512 (`V3_MAX_OUTPUT_TOKENS`) |
| Corrupted `agent/data/` bloated prompts | `MemoryStore.reset()` at each `run_demo`; turn content capped at 16k chars |
| `write_file(file_path=...)` arg mismatch | Tool arg aliases in `registry.py` |
| Empty `agent_graph/` confusing | Intentional — V3 uses loop, not graph (see §4) |

### Verified working demo (after fixes)
```
py -m agent.run_demo "Create hello.py that prints hello and run it"
```
- Model: `qwen/qwen3-8b`
- ~10s wall time, ~2048 total tokens, 2 tool calls (`write_file`, `run_python`)
- `L3 compressions: 0` (expected for short task)

---

## 2. Architecture versions (V1 – V5)

### V1 — Orchestrator + Coder (LangGraph)
- **Graph:** `start → orchestrator ↔ tools → end` (later: namer, reflector)
- **Two models:** orchestrator decides tools; coder writes code via `generate_code`
- **Code (removed from V3 branch):** `agent/graph.py`, `agent/llm.py`, `agent/tools.py` on `llm_with_framework`
- **Storage:** none layered; full message history grows every step

### V2 — Single model (LangGraph)
- Same graph shape but **one model** for planning + coding
- Still full history in prompt every step
- Not separately implemented in current branch; conceptually V1 with one model

### V3 — Single model + layered memory (CURRENT IMPLEMENTATION)
**Goal:** Same agent capability as V2, but prompt stays bounded on long tasks.

| Layer | What | Storage |
|-------|------|---------|
| **L0** | Agent identity / rules (static) | `agent/data/memory/identity.md` |
| **L1** | Current user task | In-memory (`MemoryStore.current_task`) |
| **L2** | Recent turns verbatim (tail) | `agent/data/memory/dialogue_blocks.json` → `tail` |
| **L3** | Compressed summaries of evicted turns | same file → `summaries` |
| **Log** | Full audit trail (append-only) | `agent/data/logs/chat.jsonl` |

**L2 budget:** token-based, not message-count. Default `V3_L2_TOKEN_BUDGET=3000` in `agent/config.py`. When L2 overflows, oldest turns → summarizer LLM → append to L3.

**No graph.** Orchestration = `for` loop in `agent/agent_loop.py`.

**Single model.** Default `AGENT_MODEL=qwen/qwen3-8b` in `agent/.env`. Model calls tools directly (`write_file`, `run_python`, etc.) — no separate coder.

**Token baseline (hello task):** ~1477 input + ~571 output ≈ 2048 total across 2 steps. ~400 tokens/step is fixed tool-schema overhead.

### V4 — Skills (NOT implemented; deferred)
- **On top of V3 memory**
- After task completes, **skill extractor** (e.g. Llama 3.3 70B) writes reusable skill files
- Next **similar** task loads skill → faster/cheaper (first run same as V3)
- Includes **reflection** mechanism; trigger design less important than reflection quality
- Mentor: defer until diverse tasks exist; ship only with metrics

**Planned storage (from presentation):** `memory/skills/` markdown files

### V5 — Auto model routing (research only)
- **Not implemented.** Doc: `docs/v5_auto_routing_research.md`
- Inspired by Cursor Auto (proprietary; not copyable)
- **Phase 1 recommendation:** intent-based routing (Arch-Router / NVIDIA pattern) — no training
- **Phase 2:** confidence escalation (cheap model first, escalate if unsure)
- **Phase 3:** learned router (RouteLLM) when session logs exist
- Models in pool: cheap (Qwen3-8B), mid (DeepSeek), coder-specialist (Qwen Coder), etc.

---

## 3. Is the current V3 solution suitable?

### Suitable for
- ✅ No-framework requirement (no LangChain/LangGraph)
- ✅ Single-model V3 as designed in presentation
- ✅ Layered memory L0–L3 with token-budget L2 and L3 summarization
- ✅ OpenRouter + Ollama via lightweight client
- ✅ Plain-file persistence (Ouroboros-style)
- ✅ Cheap demo runs (~2k tokens for hello)
- ✅ Ready to push / already on `llm_without_frameworks_v3`

### Gaps / not yet proven
- ⚠️ **No automated metrics** on Task B (3-step sales.csv scenario from presentation) — mentor requires metrics before claiming improvement
- ⚠️ **L3 compression untested** on long multi-step tasks (`L3 compressions` was 0 in hello demo)
- ⚠️ **No reflection node** (teammate had one; V3 deliberately skipped — aligns with “V3 not V4” but differs from teammate branch)
- ⚠️ **No custom AgentGraph** — simpler loop vs teammate’s graph abstraction
- ⚠️ **Documentation** (ARCHITECTURE.md, METRICS.md, DECISIONS.md) not written yet — mentor asked for this
- ⚠️ `agent_graph/` and most of `agent_chain/` are empty stubs (only `executable.py` used)

### Suitability verdict
**Good foundation for V3.** Suitable to review and iterate. Not yet suitable to claim “V3 beats V1/V2” without running Task B benchmarks and measuring tokens/time/success rate.

---

## 4. Where is the “graph”? Why empty folders?

### V3 (current) — NO graph
Realization is a **plain ReAct loop**:

```
agent/agent_loop.py          ← ReactAgent.run() — the “engine”
agent/memory/context_manager.py  ← builds prompt from L0–L3
agent/memory/store.py        ← persistence + L2→L3 compression
agent/run_demo.py            ← entry point
```

### Old V1 (LangGraph) — deleted on V3 branch
Was in `agent/graph.py` (`StateGraph`, orchestrator, ToolNode, reflector).

### Teammate branch — custom lightweight graph (NOT copied into V3)
On `origin/llm_without_frameworks_llama`:

| File | Role |
|------|------|
| `agent/llminterface/agent_graph/agent_graph.py` | Custom `AgentGraph` (nodes, edges, conditional routing) |
| `agent/llminterface/agent_graph/agent_state.py` | State dict |
| `agent/react_agent.py` | Wires: model → tools → reflection → namer |
| `agent/llminterface/agent_chain/execs.py` | Chain utilities |
| `agent/llminterface/agent_chain/executable.py` | `Executable` ABC |
| `agent/ui.py` | Rich console streaming UI |

**V3 branch kept only:**
- `agent/llminterface/agent_chain/executable.py` (because `LLMClient` subclasses it)
- `agent/llminterface/agent_graph/__init__.py` (empty placeholder)

**Why:** V3 spec = memory + simple loop, not reflection graph. Teammate’s `AgentGraph` can be ported later if you want visual node structure without LangGraph.

---

## 5. Teammate original code vs what we have now

### Taken from teammate (mostly intact)
| Component | Teammate path | Our path | Changes |
|-----------|---------------|----------|---------|
| LLMChat, LLMMessage | `llminterface/client/llm_chat.py` | same | + OpenAI/OpenRouter response parser, tool `name` field |
| LLMClient ABC | `llminterface/client/llm_client.py` | same | imports `Executable` |
| OllamaClient | `providers/ollama_client.py` | same | package path `agent.*` |
| Tool registry | `tools/registry.py` | same | + arg aliases (`file_path`→`path`) |
| Executable ABC | `agent_chain/executable.py` | same | minimal |

### Added (not in teammate branch)
| Component | Path |
|-----------|------|
| OpenRouterClient | `llminterface/client/providers/openrouter_client.py` |
| V3 memory | `memory/store.py`, `context_manager.py`, `summarizer.py` |
| ReAct loop | `agent_loop.py` |
| Config / clients | `config.py`, `clients.py` |
| Coding tools (no second LLM) | `tools/coding.py` |

### NOT taken from teammate (would need editing if merging)
| Component | Teammate path | Notes |
|-----------|---------------|-------|
| AgentGraph | `agent_graph/agent_graph.py` | ~200 lines; parallel node execution |
| AgentState | `agent_graph/agent_state.py` | |
| react_agent.py | `react_agent.py` | model→tools→**reflection**→namer graph |
| ui.py | `ui.py` | Rich streaming UI |
| builtin tools | `tools/builtin.py` | different tool set |
| main.py | `main.py` | interactive stdin entry |
| execs.py | `agent_chain/execs.py` | chain helpers |

### Removed from old framework branch
- `agent/graph.py` (LangGraph)
- `agent/llm.py` (LangChain ChatOllama bindings)
- `agent/tools.py` (monolithic tools + coder LLM)

---

## 6. Current file map (`agent/` on `llm_without_frameworks_v3`)

```
agent/
├── __init__.py
├── config.py              # .env, models, L2 budget, timeouts
├── clients.py             # build_client() — OpenRouter or Ollama
├── agent_loop.py          # ReactAgent — main loop (THIS IS THE “ENGINE”)
├── run_demo.py            # CLI entry + metrics
├── requirements.txt       # requests, python-dotenv, pydantic (+ task deps)
├── .env                   # GITIGNORED — secrets
├── .gitignore             # .env, data/, __pycache__
├── llminterface/
│   ├── agent_chain/
│   │   ├── executable.py  # only file used
│   │   └── __init__.py    # empty
│   ├── agent_graph/
│   │   └── __init__.py    # empty (placeholder)
│   └── client/
│       ├── llm_chat.py
│       ├── llm_client.py
│       └── providers/
│           ├── ollama_client.py
│           └── openrouter_client.py
├── memory/
│   ├── store.py           # L0–L3 persistence, compression
│   ├── context_manager.py # prompt builder
│   └── summarizer.py      # L2→L3 LLM summarization
└── tools/
    ├── registry.py
    ├── coding.py          # read/write/list/change/run_bash/run_python
    └── __init__.py
```

Runtime data (gitignored): `agent/data/`

---

## 7. Configuration (`agent/.env`)

```env
LLM_PROVIDER=openrouter
OPENROUTER_API_KEY=<secret — do not commit>
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1

AGENT_MODEL=qwen/qwen3-8b
ORCHESTRATOR_MODEL=qwen/qwen3-8b   # fallback if AGENT_MODEL unset
```

Optional env vars (`agent/config.py`):
- `SUMMARIZER_MODEL` — defaults to AGENT_MODEL
- `V3_L2_TOKEN_BUDGET` — default 3000
- `V3_MAX_OUTPUT_TOKENS` — default 512
- `V3_MAX_ITERATIONS` — default 20
- `V3_REQUEST_TIMEOUT` — default 120s
- `V3_DATA_DIR` — default `agent/data`

**Note:** `CODER_MODEL`, `REFLECTOR_MODEL`, `NAMER_MODEL` in old `.env` are **ignored** by V3.

---

## 8. How to run

```powershell
cd C:\Users\pc\hyperagent
pip install -r agent/requirements.txt
py -m agent.run_demo
py -m agent.run_demo "Create hello.py that prints hello and run it"
```

Must run from **repo root** (package `agent`).

---

## 9. Git state

| Branch | Status |
|--------|--------|
| `llm_without_frameworks_v3` | **Pushed** (`origin/llm_without_frameworks_v3`, commit `fcd5852`) |
| `llm_with_framework` | Old LangGraph agent |
| `llm_without_frameworks_llama` | Teammate no-framework + reflection graph |

**Untracked locally (not in V3 commit):**
- `docs/v5_auto_routing_research.md`
- `presentation/` (slides generator + pptx)
- `agent_architecture_versions.drawio`
- `a.png`

---

## 10. Bugs encountered and fixes (chronological)

1. **ModuleNotFoundError `agent`** — run from repo root, not `agent/` subfolder.
2. **Agent + Coder in logs** — legacy V1 wiring; removed `generate_code` + `CODER_MODEL`.
3. **Pydantic error `content=None`** with tool_calls — assistant messages with tools must use `LLMMessage` with `content=""`, not `None`.
4. **13+ minute runs** — DeepSeek + repetition loop + 16k max tokens + bad L1 header.
5. **Corrupted `dialogue_blocks.json`** — megabyte repeated assistant text; reset memory each demo.
6. **OpenRouter 502 from Phala** on `qwen-2.5-7b` + tools — switched to `qwen/qwen3-8b`.
7. **`tool_choice=required`** unsupported on Qwen3 thinking mode — use `auto` + loop guard (no tools until first tool call).
8. **Rate limits (429)** — multiple parallel demo processes; run one at a time.

---

## 11. Mentor meeting outcomes (from conversation)

- Ship features **only with metrics** proving improvement.
- **V3 layered context** direction approved; run more experiments.
- **V4 skills** deferred until diverse tasks exist.
- **V5 routing:** try NVIDIA LLM Router / RouteLLM patterns; Ouroboros-style fixed models per workflow also valid.
- Integrate V3 no-framework agent **by next week** (done on branch).
- Start **documentation**: ARCHITECTURE, METRICS, DECISIONS, README.

---

## 12. Recommended next steps (for Devon)

### Immediate
1. Review `agent/agent_loop.py` + `agent/memory/` — confirm matches V3 spec.
2. Run hello demo; confirm ~2k tokens, ~10s.
3. Read `agent/.env`; keep secrets out of git.

### Short-term (prove V3)
1. Implement **Task B benchmark** (3-step sales.csv from presentation):
   - Measure tokens, wall time, tool calls, success rate
   - Compare V3 vs baseline (or vs full-history ablation)
2. Run a **long task** (10+ steps) to verify `L3 compressions > 0` and bounded input growth.
3. Add per-step token logging to metrics output.

### Medium-term
1. Write `docs/ARCHITECTURE.md`, `docs/METRICS.md`, `docs/DECISIONS.md`.
2. Optionally port teammate `AgentGraph` + reflection as **optional** module (V3.5), not default.
3. V4 skills — only after V3 metrics exist.
4. V5 Phase 1 intent router — see `docs/v5_auto_routing_research.md`.

### If merging teammate code
Priority files to port/edit from `llm_without_frameworks_llama`:
1. `agent/llminterface/agent_graph/agent_graph.py` — if you want graph without LangGraph
2. `agent/react_agent.py` — adapt reflection node (V4-ish, not core V3)
3. `agent/ui.py` — optional nicer CLI

Do **not** blindly merge `react_agent.py` into V3 — it adds reflection + namer nodes that V3 spec excluded.

---

## 13. Token efficiency — how to know it’s working

| Signal | Healthy for hello | Healthy for long task |
|--------|-------------------|----------------------|
| Total tokens | ~2k | grows sub-linearly |
| Input tokens/step | ~600–800 | stable after L3 kicks in |
| `L3 compressions` | 0 | > 0 |
| `dialogue_blocks.json` summaries | empty | populated |
| Wall time | ~10s | minutes, not 15min/step |

Fixed overhead: **~400 tokens/call** for 6 tool schemas (unavoidable with function calling).

---

## 14. Quick reference — version comparison

| | V1 | V2 | V3 (now) | V4 (planned) | V5 (research) |
|---|----|----|----------|--------------|---------------|
| Framework | LangGraph | LangGraph | **None** | None | None |
| Models | 2 | 1 | 1 | 1 + extractor | Router picks |
| Memory | Full history | Full history | L0–L3 | L0–L3 + skills | Same + routing |
| Graph | LangGraph | LangGraph | for-loop | for-loop | + router node |
| Reflection | Optional | Optional | No | Yes (skills) | N/A |
| Status | Removed on v3 branch | Concept only | **Implemented** | Deferred | Doc only |

---

## 15. Contact / continuity

When resuming in Devon (or any new session), point the agent to:
- This file: `docs/HANDOFF_TO_DEVON.md`
- Branch: `llm_without_frameworks_v3`
- Transcript JSONL (full conversation): path in header above
- Research: `docs/v5_auto_routing_research.md`
- Slides: `presentation/build_presentation.py`

**Do not commit:** `agent/.env`, `agent/data/`, API keys, `GITHUB_TOKEN`.

---

*End of handoff.*
