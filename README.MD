# Loop Engineering

An autonomous agent loop for this repo. Instead of prompting an agent turn by
turn, you write down the **goal** and the **standard**, then a system drives the
agent through cycles until the work verifiably meets them.

The cycle: **DISCOVER → PLAN → EXECUTE → VERIFY → ITERATE.**
Two agents run it — a **worker** does the work, a **senior reviewer** grades it
independently. VERIFY is the gate; without a real check, the agent just agrees
with itself on repeat.

## Files

| File | Role | Who writes it |
|------|------|---------------|
| `README.md` | This file — context + build instructions. | — |
| `TEMPLATE.md` | The orchestrator logic — the loop, the verify gate, the debate round. Config (models, budgets, gates) lives at the top. | Reference |
| `SPEC.md` | **The target.** What "done" means, as a checklist of verifiable criteria. | You, per task |
| `RUBRIC.md` | **The standard.** How the reviewer scores quality the tests can't capture. | You (once) |

`SPEC.md` and `RUBRIC.md` are inputs the loop *reads* — they are ground truth,
not generated output.

## How the gate works

1. **Hard test** — run `VERIFY_COMMAND`. Red build = fail, no argument.
2. **Measurable condition** — e.g. coverage, latency. Pass/fail.
3. **Reviewer judgment** — the reviewer scores `output` against `RUBRIC.md`.
   This step is **debatable**: the worker may accept the critique or rebut it,
   bounded by `MAX_DEBATE_ROUNDS`. A deadlock hands off to a human.

Deterministic checks are facts; only the reviewer's judgment can be debated.

## The two models

- **Worker** (`WORKER_MODEL`) — DISCOVER, PLAN, EXECUTE.
- **Reviewer** (`REVIEWER_MODEL`, ≥ worker capability) — VERIFY. Sees the goal,
  the rubric, and the worker's **output only** — never its reasoning. That
  independence is what stops the agent grading its own homework.

---

## Building it into a runnable script

`TEMPLATE.md` is the blueprint. To turn it into a real script, implement
the primitives below. Order them: get `ask()` working first, then the gate, then
the debate, then the safety rails.

### 0. Setup
- Install an LLM SDK (e.g. `pip install anthropic` / `npm i @anthropic-ai/sdk`).
- Set your API key as an env var (`ANTHROPIC_API_KEY`); never hard-code it.
- Define `WORKER_MODEL`, `REVIEWER_MODEL`, and the other variables in the script's
  config — keep them in one place so they don't drift.

### 1. `ask(MODEL, PHASE, ...)` — the core primitive
Every phase is one model call. Implement `ask` as: build a **phase-specific
system prompt**, send the inputs as the user message, call the API, parse the
reply. Two kinds of calls:

- **Worker calls** (`DISCOVER`, `PLAN`, `EXECUTE`, `DEBATE`) get **tools** so the
  agent can read files, write files, and inspect the repo. Run it as a tool loop
  (the model requests a tool → you execute it → feed the result back → repeat
  until it returns its phase output).
- **Reviewer calls** (`REVIEW`, `ADJUDICATE`) get **no write tools** and must
  return **strict JSON only**. Pass the worker's output, `GOAL_SPEC`, and
  `RUBRIC` as text; never pass the worker's reasoning.

### 2. Enforce the structured-output contracts
The gate and debate branch on parsed fields, so the model must return exactly:

```
REVIEW      -> { "verdict": "PASS"|"FAIL", "score": 0-10, "blocking_issues": [...], "feedback": "..." }
DEBATE      -> { "stance": "AGREE"|"DISAGREE", "rebuttal": "..." }
ADJUDICATE  -> { "verdict": "CONCEDE"|"HOLD", "score": 0-10, "blocking_issues": [...], "feedback": "..." }
```

Tell the model in the system prompt to output JSON and nothing else, then parse
it (strip code fences first). If parsing fails, treat it as a FAIL and retry — do
not let unparseable output silently pass the gate.

### 3. Implement the deterministic helpers
These are plain code, no model involved:
- `execute(VERIFY_COMMAND)` — run the shell command; capture `exit_code` + `stderr`.
- `evaluate(MEASURABLE_GATE)` — read the metric (coverage report, etc.) and compare.
- `repo_state()` — `git status` / `git diff`, or a file listing, for DISCOVER.
- `goal_met(GOAL_SPEC)` — re-check the SPEC checklist (parse the boxes, or ask the
  reviewer for a final yes/no).
- `no_progress(history)` — compare the last 2 cycles: identical error or empty diff.
- `current_cost()` / `elapsed_minutes()` — track tokens×price and wall clock.

### 4. Persist state and add the safety rails
- Write `state` (iterations, cost, history) to `.loop/state.json` each cycle so a
  stopped run can resume and be audited.
- Have the worker commit only to a dedicated work branch — never `main`.
- Before any action, check it against `REQUIRE_HUMAN_FOR`; if it matches, **stop
  and hand off** rather than executing.
- Keep the circuit breakers (`MAX_ITERATIONS`, `COST_BUDGET_USD`,
  `TIME_BUDGET_MIN`) checked at the top of every cycle.

### Build checklist
- [ ] `ask()` works for one worker phase end-to-end (tool loop returns output)
- [ ] Reviewer returns valid JSON that parses reliably
- [ ] `verify()` runs the deterministic gates before the reviewer
- [ ] `debate()` only opens after a *judgment* fail, never a deterministic one
- [ ] State persisted; resumable
- [ ] `REQUIRE_HUMAN_FOR` blocks irreversible/costly actions
- [ ] All three circuit breakers wired

---

## Quickstart

1. Fill the config block in `TEMPLATE.md` — no `{{PLACEHOLDER}}` left.
2. Write `SPEC.md` for the task: concrete, checkable acceptance criteria.
3. Adjust `RUBRIC.md` if your quality bar differs from the default.
4. Set at least one deterministic gate (`VERIFY_COMMAND` or `MEASURABLE_GATE`).
5. Implement the script from `TEMPLATE.md` (see *Building it into a runnable script*).
6. Run it on the work branch and watch the first few cycles before leaving it unattended.

## Stops on the first of

- ✅ Goal met **and** gate passes → **done**
- ⛔ Iteration / cost / time budget hit → **hand-off**
- ⛔ Hard blocker, no progress, or worker↔reviewer deadlock → **hand-off**
- ⛔ Next action is irreversible or costly (`REQUIRE_HUMAN_FOR`) → **hand-off**

Success is decided by the gate, never by the worker declaring itself done.
