# Agent Loop Template

## 1. Config

```text
WORKER_MODEL        = "claude-opus-4-8"     # does the work
REVIEWER_MODEL      = "claude-opus-4-8"     # senior reviewer, grades independently
                                            #   (reviewer capability must be >= worker;
                                            #    cheaper option: worker = "claude-sonnet-4-6")
GOAL_SPEC           = "./SPEC.md"
RUBRIC              = "./RUBRIC.md"
VERIFY_COMMAND      = "npm test && npm run build"   # deterministic; "" if none
MEASURABLE_GATE     = "coverage >= 80"              # measurable;    "" if none
PASS_THRESHOLD      = 8                              # min rubric score (0-10)

MAX_ITERATIONS      = 15
COST_BUDGET_USD     = 20.00
TIME_BUDGET_MIN     = 60
MAX_DEBATE_ROUNDS   = 2          # bounded argument after a JUDGMENT-based fail
REQUIRE_HUMAN_FOR   = ["destructive ops", "external messages", "spending money",
                       "schema/migration changes"]
```

## 2. Main Loop

```text
FUNCTION run_loop():
    state = { iterations: 0, cost: 0, history: [] }
    feedback = NONE                       # carried from the previous VERIFY

    WHILE true:

        # --- circuit breakers (checked before any work) ---
        IF state.iterations >= MAX_ITERATIONS
           OR state.cost >= COST_BUDGET_USD
           OR elapsed_minutes() >= TIME_BUDGET_MIN:
            RETURN handoff("resource limit hit")
        IF hard_blocker_detected():                       # missing creds, undefined behavior
            RETURN handoff("blocked, needs human")
        IF no_progress(state.history):                    # same error / empty diff x2
            RETURN handoff("stuck, no progress")

        # --- DISCOVER: what still needs doing ---
        todo = ask(WORKER_MODEL, "DISCOVER", GOAL_SPEC, repo_state(), feedback)
        IF todo.is_empty AND feedback == NONE:
            RETURN done("nothing left to do")
        IF todo.is_ambiguous:
            RETURN handoff("spec unclear")

        # --- PLAN: how to do the single highest-value item ---
        plan = ask(WORKER_MODEL, "PLAN", todo.top_item)
        IF plan.action IN REQUIRE_HUMAN_FOR:
            RETURN handoff("action needs human approval: " + plan.action)

        # --- EXECUTE: do the work (small diff, commit to work branch) ---
        output = ask(WORKER_MODEL, "EXECUTE", plan)       # returns diff + summary

        # --- VERIFY: the gate (may open a DEBATE) ---
        result = verify(output)
        state.iterations += 1
        state.cost = current_cost()
        state.history.append({ plan, output, result })

        # --- ITERATE ---
        IF result.status == "PASS":
            IF goal_met(GOAL_SPEC):
                RETURN done(output)                       # success exit
            feedback = NONE                               # passed; move to next item
        ELSE IF result.status == "HANDOFF":
            RETURN handoff(result.reason)                 # unresolved debate, etc.
        ELSE:  # FAIL
            feedback = result.feedback                    # becomes top priority next cycle
```

## 3. Verify

Deterministic gates first, then reviewer judgment.

```text
FUNCTION verify(output):

    # 1) HARD TEST — not debatable. A broken build is a fact, not an opinion.
    IF VERIFY_COMMAND != "":
        run = execute(VERIFY_COMMAND)
        IF run.exit_code != 0:
            RETURN Fail(feedback = run.stderr)

    # 2) MEASURABLE CONDITION — also not debatable.
    IF MEASURABLE_GATE != "" AND NOT evaluate(MEASURABLE_GATE):
        RETURN Fail(feedback = "measurable gate not met: " + MEASURABLE_GATE)

    # 3) REVIEWER JUDGMENT — debatable. Reviewer sees OUTPUT ONLY (not worker reasoning).
    review = ask(REVIEWER_MODEL, "REVIEW", output, GOAL_SPEC, RUBRIC)
    # review = { verdict: "PASS"|"FAIL", score: 0-10, blocking_issues: [...], feedback: "..." }

    IF review.verdict == "PASS" AND review.score >= PASS_THRESHOLD:
        RETURN Pass()

    # Judgment failed → the worker gets to agree or push back.
    RETURN debate(output, review)
```

## 4. Debate

Bounded argument over a JUDGMENT-based fail only.

```text
FUNCTION debate(output, review):
    round = 0
    WHILE round < MAX_DEBATE_ROUNDS:
        round += 1

        # Worker reads the reviewer's specific blocking issues and takes a stance.
        response = ask(WORKER_MODEL, "DEBATE", output, review.blocking_issues)
        # response = { stance: "AGREE"|"DISAGREE", rebuttal: "...point-by-point..." }

        IF response.stance == "AGREE":
            # Worker concedes — accept the critique and go fix it next cycle.
            RETURN Fail(feedback = review.feedback)

        # stance == "DISAGREE": worker defends the output; reviewer re-judges the rebuttal.
        ruling = ask(REVIEWER_MODEL, "ADJUDICATE", output, response.rebuttal, RUBRIC)
        # ruling = { verdict: "CONCEDE"|"HOLD", score, blocking_issues, feedback }

        IF ruling.verdict == "CONCEDE":
            # Worker was right — reviewer withdraws the objection. Output stands.
            RETURN Pass()

        # "HOLD": reviewer reaffirms. Refine the critique and argue once more (if rounds remain).
        review = ruling

    # Neither side moved within the round budget → genuine ambiguity → human decides.
    RETURN Handoff("worker and reviewer deadlocked after " + MAX_DEBATE_ROUNDS + " rounds; "
                   + "last issues: " + review.blocking_issues)
```

## 5. Result Shapes

```text
Pass()                       -> { status: "PASS" }
Fail(feedback)               -> { status: "FAIL",    feedback }
Handoff(reason)              -> { status: "HANDOFF", reason }
done(x) / handoff(x)         -> terminate the loop with a final state
```
