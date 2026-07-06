# V5 — Automatic Model Routing ("Auto" mode)

This document reviews the routing methods/papers/projects that were sent for research, explains
how each one works, whether/how it could be implemented in **our** agent (the LangGraph
orchestrator/coder pipeline described in `agent_architecture_versions.drawio`, versions V1–V4),
and ends with a concrete recommendation + implementation plan for "V5 — Auto".

Sources reviewed:

1. RouteLLM — <https://www.lmsys.org/blog/2024-07-01-routellm/> (Ong et al., 2024)
2. Arch-Router — <https://arxiv.org/abs/2506.16655> (Tran et al., 2025, Katanemo)
3. Self-REF / "Learning to Route LLMs with Confidence Tokens" — `chuang25b.pdf` (Chuang et al.,
   ICML 2025, Apple + Rice University)
4. CP-Router — <https://arxiv.org/abs/2505.19970> (Su et al., 2025)
5. NVIDIA AI Blueprints — LLM Router v2 (experimental branch) —
   <https://github.com/NVIDIA-AI-Blueprints/llm-router/tree/experimental>

---

## TL;DR

None of these are "the" algorithm Cursor/Kiro use internally (that part is genuinely
undisclosed). But together they cover the **three realistic families** of routing you can build
without insider knowledge:

| Family | Idea | Needs training data? | Needs fine-tuning access? | Works on open-ended agent tasks (not just MCQA)? |
|---|---|---|---|---|
| **A. Intent / preference routing** (Arch-Router, NVIDIA Intent Router) | Classify the query into a category ("domain/action" or "intent"), then look up which model handles that category in a config | No (can start from a pretrained classifier + your own config) | No | Yes |
| **B. Learned preference routing** (RouteLLM) | Train a small classifier/regressor on (query → which model wins) preference data | Yes, a lot | No (router is separate, small model) | Yes, but needs labeled comparison data |
| **C. Confidence/uncertainty-based cascading** (Self-REF, CP-Router) | Let the cheap model answer first; measure how *confident* it is; if unsure, escalate to a stronger model | Self-REF: yes (fine-tuning) / CP-Router: no | Self-REF: yes / CP-Router: no | Both were validated on MCQA-style tasks; adapting the *confidence signal* to open-ended coding/agent output is the hard part |

**Recommendation for this project:** start with **Family A** (intent-based routing, zero training
data, fully explainable, ships this week), and only later add a **Family C**-style escalation
layer once you have real session logs. Family B (RouteLLM's trained classifiers) becomes worth it
once you've accumulated enough labeled outcomes from your own V1–V4 experiments to train on. See
the phased plan at the end.

---

## 1. RouteLLM

**Link:** <https://www.lmsys.org/blog/2024-07-01-routellm/> · Paper: arXiv:2406.18665 · Code:
`github.com/lm-sys/RouteLLM`

### How it works

- Routing setup is **binary**: one *strong/expensive* model and one *weak/cheap* model. The
  router's only job is to decide, per query, which of the two should answer.
- Training data is **preference data**: for a given prompt, humans (via LMSYS Chatbot Arena) or an
  LLM judge label which of two model responses is better (win / loss / tie).
- Four router architectures were trained and compared:
  - Similarity-weighted (SW) ranking — a "weighted Elo" based on embedding similarity to labeled examples.
  - Matrix factorization — learns a latent scoring function for "how well can model X answer prompt Y".
  - BERT classifier — predicts which model wins, directly from text.
  - Causal LLM classifier — same idea, using an LLM backbone.
- Best performer (matrix factorization, after augmenting the training set with an LLM judge):
  **95% of GPT-4's quality using only ~14% of the calls to GPT-4** (i.e., 86% of queries handled
  by the cheap model), a **75% cost reduction** vs. randomly routing.
- Router generalizes to *new* model pairs (e.g., Claude 3 Opus / Llama 3 8B) **without
  retraining**, because it learned general "is this prompt hard" patterns from the Arena data,
  not model-specific quirks.

### Implementation in our project

- We would need a **labeled dataset**: (prompt, model A output, model B output, which one is
  better). We do not have this yet — building it requires either human labeling or an LLM-judge
  pass over historical sessions.
- The router itself is a small, separate model (a classifier/regressor), which fits nicely as a
  "router node" *before* the orchestrator in LangGraph — but only after it's trained.
- Natively binary (strong vs. weak). Extending to 3+ models (which we need, since our pool is
  DeepSeek-Chat, Qwen3-Coder, and potentially others) is not what the released code does
  out-of-the-box; it would need to be adapted to a multi-class / multi-model setting.

### Verdict

Best long-term ceiling (it's literally optimizing cost/quality directly from preference data), but
**not implementable today** without collecting/labeling data first. Good **Phase 3** target.

---

## 2. Arch-Router

**Link:** <https://arxiv.org/abs/2506.16655> · Model: `huggingface.co/katanemo/Arch-Router-1.5B`
(Katanemo Labs, the team behind the Arch AI gateway)

### How it works

- Motivation: prior routers optimize for benchmark scores, which don't capture *subjective* human
  preference (e.g., "for a travel-planning query I prefer model X's tone", independent of which
  model scores higher on MMLU).
- Instead of predicting "which model wins," Arch-Router predicts a **domain + action** label for
  the query — e.g. domain = `travel`, action = `image_editing`, domain = `code`, action = `debug`.
- **Domain/action → model** is a simple, human-editable config/lookup table, *not* something the
  model has to learn. This means:
  - Adding a new model to the pool = add one line to the config. **No retraining of the router.**
  - The routing decision is fully transparent/auditable ("why did it pick model X?" → "because
    domain=code, action=debug maps to X").
- Arch-Router is a compact **1.5B** model — cheap and fast enough to run as a pre-classification
  step on every request.
- Reported to beat top proprietary routers on matching human/developer-defined preferences.

### Implementation in our project

This maps almost one-to-one onto our agent:

1. Define our own domain/action taxonomy based on the kinds of tasks our agent actually receives,
   e.g.:
   - domains: `coding`, `data_analysis`, `file_ops`, `web_lookup`, `casual_chat`, `multi_step_planning`
   - actions: `write_code`, `debug`, `explain`, `summarize`, `refactor`, `run_and_fix`
2. Run every incoming user prompt through Arch-Router-1.5B (self-hosted, since it's small and
   open-weight) to get `(domain, action)`.
3. Look up `(domain, action) → model` in a YAML/dict config we own and can edit freely, e.g.:
   - `coding/write_code` → `qwen/qwen3-coder-30b-a3b-instruct`
   - `data_analysis/*` or `multi_step_planning/*` → `deepseek/deepseek-chat-v3-0324`
   - `casual_chat/*` → a small/cheap model
4. Feed the chosen model into the existing orchestrator/coder graph (V1–V4) as before — this step
   only replaces "which model do we call," not the rest of the architecture.

### Verdict

**Zero training data needed**, cheap, fast, explainable, and trivially extensible. This is the
best **Phase 1** candidate.

---

## 3. Self-REF ("Learning to Route LLMs with Confidence Tokens")

**File:** `chuang25b.pdf` · Chuang, Sarma, Gopalan, Boccio, Bolouki, Hu, Zhou — ICML 2025 (Apple +
Rice University). Note: this is the full paper behind the earlier arXiv preprint
`arXiv:2410.13284`.

### How it works

- Goal: make a *small local* model able to say, reliably, "I'm confident in this answer" or "I'm
  not," and use that to decide whether to escalate to a bigger model.
- Three steps:
  1. **Confidence token annotation** — run the small base model on the training set. Wherever its
     answer was *correct*, label the example with a special `<CN>` (confident) token; wherever
     *incorrect*, label it `<UN>` (unconfident).
  2. **Self-REF fine-tuning (LoRA)** — fine-tune the small model to emit `<CN>`/`<UN>` right after
     its answer. Gradients on the *wrong answer text itself* are masked out (so the model doesn't
     learn to reproduce wrong answers), only the confidence-token prediction is reinforced.
  3. **Confidence score extraction** — at inference, `score = P(<CN>) / (P(<CN>) + P(<UN>))`, a
     continuous value in [0, 1].
- **Routing decision:** if `score < threshold t`, route the query to a larger/stronger model
  instead of trusting the small model's answer.
- Results (MMLU/OpenbookQA/GSM8K/MedQA, Llama3-8B / Mistral-7B → Llama3-70B): routing only
  **39–65%** of queries to the 70B model matches the 70B model's full accuracy — i.e. 35–61% of
  calls stay on the cheap model, with **up to 2.03× latency improvement**.
- Also supports **rejection learning** — abstaining entirely (useful for safety-critical
  settings), not just routing.

### Implementation in our project

- Requires **LoRA fine-tuning access** to the small model. This works for open-weight models we
  host ourselves (e.g., Qwen3 Coder if run locally) but **not** for models we only access through
  an API (OpenRouter-hosted DeepSeek, etc.) — we can't attach a LoRA adapter to a model we don't
  serve ourselves.
- Requires a **labeled dataset with ground-truth correctness** for many examples, which is easy
  for MCQA benchmarks (there's a single right answer) but **hard for our use case**: our agent's
  "answers" are open-ended (code, tool calls, multi-step plans) — there's rarely a single "correct
  answer" to grade automatically. Building this dataset would require either unit tests / execution
  feedback as a correctness proxy (feasible for coding tasks that produce runnable code!) or human
  grading.
- The core *idea* — a confidence signal that decides whether to escalate — is very reusable even
  without fine-tuning (see CP-Router below and the "Phase 2" plan).

### Verdict

Strong technique, but **blocked by two hard requirements** for us right now: fine-tuning access +
a graded/labeled dataset. Worth revisiting once we self-host an open-weight coder model and can
use test execution results (pass/fail) as the correctness signal for `<CN>`/`<UN>` labels.

---

## 4. CP-Router

**Link:** <https://arxiv.org/abs/2505.19970> (Su et al., 2025)

### How it works

- Different problem framing: routing between a normal **LLM** (fast, concise) and a **LRM**
  (Large Reasoning Model, e.g. DeepSeek-R1/o1-style) that tends to "overthink" — burning huge
  numbers of tokens on chain-of-thought even for trivial queries.
- **Training-free, model-agnostic.** Uses **Conformal Prediction (CP)**, a statistical framework
  with formal coverage guarantees, applied to the LLM's own output probabilities:
  1. For a multiple-choice question, take the softmax over the answer-choice logits (A/B/C/D).
  2. Build a **prediction set** — the set of choices whose score is below a calibrated threshold
     `q` (calibrated from a held-out calibration set at a target error rate `α`).
  3. If the prediction set has **size 1** → the LLM is confident → use its answer directly, done
     cheaply.
  4. If the prediction set is **larger** (multiple plausible answers) → the LLM is uncertain →
     route to the LRM for deeper reasoning.
- **FBE (Full & Binary Entropy)** — instead of hand-picking `α`, automatically choose the `α` that
  best separates "easy" (small prediction sets) from "hard" (large prediction sets) queries.
- Results: reduces token usage substantially (their "Token Reduction Ratio" metric) while matching
  or *exceeding* the accuracy of always using the expensive reasoning model. Fully generalizes
  across model families/sizes without any training.

### Implementation in our project

- The **core mechanism requires a small, discrete answer set with accessible logits/probabilities**
  (it's built for multiple-choice QA). They do extend it to open QA (GSM8K) with a workaround
  (generate top-4 candidate answers + an "Others" bucket, turn it into a 5-way MCQ), but this
  doesn't map cleanly onto our agent's actual decisions (which tool to call, what code to write,
  multi-step plans) — those aren't naturally small closed answer sets, and OpenRouter doesn't
  reliably expose token-level logprobs for every hosted model.
- The reusable *idea*, though, is exactly the escalation pattern we want for V5: "let the cheap
  model try first; if it looks uncertain, retry/escalate to a stronger model" — just needs a
  different, cruder uncertainty proxy that works for free-form output, e.g.:
  - Self-consistency: sample the cheap model twice (or with 2 different seeds) and check if the
    two tool-call plans / answers agree; disagreement ≈ uncertainty.
  - Ask the model to self-rate its confidence in plain text/JSON at the end of its turn (a much
    cheaper, un-fine-tuned approximation of Self-REF's confidence token).
  - Use execution feedback as ground truth where available (code that fails tests / raises errors
    → automatically "low confidence," escalate and retry with a stronger model).

### Verdict

Elegant, training-free, but the **specific CP/FBE machinery only works for closed-answer-set
tasks**. For us, borrow the *pattern* (uncertainty-gated escalation), not the exact statistics.
Good input for **Phase 2**.

---

## 5. NVIDIA AI Blueprints — LLM Router v2 (experimental)

**Link:** <https://github.com/NVIDIA-AI-Blueprints/llm-router/tree/experimental>

This is the odd one out: not a paper, an actual **open-source, deployable reference
implementation** — the most directly reusable piece of engineering of the five.

### How it works

- A FastAPI service (built on NVIDIA's NeMo Agent Toolkit) exposes an **OpenAI-compatible**
  endpoint: `POST /sfc_router/chat/completions`. You send it a chat-completions-style request, it
  returns **just the recommended model name** (it does not proxy the call — your app makes the
  actual call to whichever model is returned). This is a very clean separation of concerns.
- Two interchangeable routing strategies (selected via a YAML `objective_fn` config):
  1. **Intent-Based Router** (`hf_intent_objective_fn`) — a small LLM (Qwen 1.7B) classifies the
     prompt into one of a handful of intents defined in a plain Python list, e.g.:
     ```python
     route_config = [
         {"name": "hard_question", "description": "A question that requires deep reasoning..."},
         {"name": "chit_chat", "description": "Any social chit chat, small talk..."},
         {"name": "image_understanding", "description": "Requires understanding an image."},
     ]
     MAP_INTENT_TO_PIPELINE = {
         "chit_chat": "small-cheap-model",
         "hard_question": "gpt-5-chat",
         "image_understanding": "vision-model",
     }
     ```
     **No training required** — this is just a classification prompt + a lookup dict. Practically
     identical in spirit to Arch-Router, just implemented as "prompt a small LLM with a rubric"
     instead of "run a purpose-trained 1.5B classifier."
  2. **Auto-Router (Neural Network)** — embeds the query (CLIP by default, but text-only
     embeddings work the same way for us) and a small trained neural net predicts a quality score
     per candidate model; a YAML config defines per-model quality thresholds and costs:
     ```yaml
     model_thresholds:
       'gpt-5-chat': 0.70
       'small-model': 0.40
     model_costs:
       'gpt-5-chat': 1.0
       'small-model': 0.3
     ```
     the router picks the cheapest model whose predicted quality clears its threshold. This
     **does** need training data (query embeddings + observed per-model quality), but inference
     runs on CPU once trained.
- Multimodal support (text + images) is built in but irrelevant for us right now.

### Implementation in our project

This is the most "just copy the pattern" option:

- Stand up a `router_node` in our LangGraph that (a) classifies the incoming prompt with a cheap
  model + descriptive rubric (their Intent-Based approach), and (b) looks up the resulting intent
  in **our own** `MAP_INTENT_TO_PIPELINE` dict pointing at our actual models (DeepSeek, Qwen3
  Coder, etc.).
- Zero training required to start (identical benefit to Arch-Router). The difference vs.
  Arch-Router is only *how* the classification happens (prompted LLM call vs. a dedicated small
  classifier model) — functionally equivalent for us, and even simpler to stand up since we
  already have LLM clients wired up in `agent/llm.py`.
- Later, once we log real usage (which model actually produced the best/cheapest/fastest result
  per task), we can graduate to their **Auto-Router** style: train a tiny classifier on
  (embedding → best model) pairs, exactly mirroring RouteLLM's approach but scoped to our own
  model pool and our own tasks.

### Verdict

**Best reference architecture to copy** for the plumbing (OpenAI-compatible router endpoint,
intent config format, model_thresholds/model_costs YAML). Combine with Arch-Router's
domain+action framing conceptually, and you get a very solid V5 design.

---

## Comparison Matrix

| Method | Training data needed | Fine-tuning access needed | Multi-model pool (3+) | Works on open-ended agent output | Ready-to-run code | Effort to ship |
|---|---|---|---|---|---|---|
| RouteLLM | Yes (preference pairs) | No | Designed for 2, extendable | Yes (with labeled data) | Yes (GitHub) | High (data collection) |
| Arch-Router | No (pretrained + your config) | No | Yes, trivially (edit config) | Yes | Yes (HF model) | **Low** |
| Self-REF | Yes (correctness labels) | **Yes (LoRA)** | 2 (small ↔ large) per pair | Hard (needs correctness signal) | Partial (research code) | High |
| CP-Router | No | No | 2 (LLM ↔ LRM) per pair | Hard (needs closed answer set / logits) | Partial (research code) | Medium (needs adaptation) |
| NVIDIA LLM Router v2 | No (intent mode) / Yes (NN mode) | No | Yes, trivially (edit config) | Yes | **Yes (full service)** | **Low** |

---

## Recommendation

Build V5 in three phases, from easiest/no-data to most sophisticated/data-hungry. This also
directly answers your question about "one prompt calling multiple models" — see the note at the
end of Phase 1.

### Phase 1 — Intent-based router (ship first, no training data needed)

Combine the best parts of **Arch-Router** (domain/action framing, transparent config) and the
**NVIDIA Intent Router** (dead-simple prompted-classifier + lookup-dict implementation, OpenAI-
compatible endpoint shape):

1. Add a cheap/fast **classification step** before the orchestrator: either (a) call
   Arch-Router-1.5B self-hosted, or (b) simply prompt your cheapest available model with a short
   rubric ("classify this request into one of: `coding`, `data_analysis`, `casual_chat`,
   `multi_step_planning`, `web_lookup` — respond with just the label"). Option (b) requires zero
   new infra and can ship immediately.
2. Maintain a small, human-editable config (`agent/router_config.py` or `.yaml`) mapping
   `label → model`, e.g. `coding → qwen3-coder-30b`, `casual_chat → cheap/fast model`,
   `multi_step_planning / data_analysis → deepseek-chat-v3`.
3. Feed the selected model into the existing orchestrator/coder graph — this only changes *which
   model is used*, not the surrounding V1–V4 architecture.
4. Log every routing decision (prompt, predicted label, chosen model, actual tokens/time used).
   **This log becomes your training data for Phase 3.**

**On "one prompt → multiple models":** our architecture already does this in V1/V2
(orchestrator model decides, coder model executes) — that's routing at the *role* level. V5 makes
role-to-model assignment dynamic: for a single user turn, the router could pick model A for the
orchestrator role and model B for the coder role independently, or even re-route mid-session if a
sub-task's classified intent changes turn to turn (e.g., turn 1 = `casual_chat` → cheap model,
turn 3 = `coding` → coder model). This is a natural, low-risk extension of the intent-router idea,
not a separate mechanism.

### Phase 2 — Confidence-gated escalation (once Phase 1 is logging real data)

Borrow the *pattern* from CP-Router / Self-REF without their exact machinery (which needs
closed-answer-sets or fine-tuning we don't have):

- After the cheap/default model answers, ask it (or a cheap judge call) to self-rate confidence,
  or check agreement across 2 sampled attempts, or — best signal for coding tasks — actually run
  the generated code/tests and use pass/fail as a hard signal.
- If confidence is low / tests fail, escalate: retry the same step with a stronger model
  (DeepSeek instead of Qwen3 Coder, or a frontier model via OpenRouter).
- This adds a **cost/quality safety net** on top of the Phase 1 static routing table, catching
  cases where the intent classifier picked a model that turned out to be insufficient.

### Phase 3 — Learned router (once you have enough logged outcomes)

Once Phase 1+2 logs give you real `(prompt, model used, success/quality, cost, latency)` data:

- Train a small classifier à la **RouteLLM** (even a simple logistic regression / gradient-boosted
  tree over embeddings is enough to start — you don't need their full BERT/causal-LLM setup) to
  replace the hand-written intent → model config with a learned, continuously-improving one.
- This is exactly the NVIDIA "Auto-Router (Neural Network)" mode — same shape, just trained on
  your own accumulated logs instead of a public benchmark.

This phased approach means you ship something usable **immediately** (Phase 1, zero training
data, ~a day of work), get real production data flowing from day one, and only invest in
data-hungry approaches (RouteLLM-style learned routing, Self-REF fine-tuning) once you actually
have the data to make them work well — which also gives you a legitimate, defensible answer to
"why not just train a router+benchmark from the start," a question the Cursor/Kiro teams have
publicly dodged (per your earlier research): a hand-rolled classifier is a lot more effective when
you have no training data than a poorly-trained learned one.
