# AI Dev Pipeline — a four-bot software pipeline with two human gates

A practical, model-agnostic workflow for a small team (or a solo founder) that
uses AI agents to ship real software without giving up control. It has been
used daily since November 2026 to maintain production systems for a
9-person software company in western China (smart-livestock platforms).

The idea: split the work across four specialised bots, use a *different*
model family for testing than for coding (no athlete-as-referee), and put a
human decision gate before development starts and before anything deploys.

## The four bots

| Bot | Role | Typical model choice |
|---|---|---|
| Requirements ("ask clearly") | Turns a one-sentence need into a verifiable requirements doc | Strong reasoning model |
| Coding ("the coder") | Implements on a task branch, hands over via PR | Strong coding model / coding CLI |
| Testing ("the nitpicker") | Tests the PR against acceptance criteria; test-only, never fixes | A *different* vendor's model |
| Deployment ("the gatekeeper") | Deploy checks, execution, log watch, rollback | Cheap, stable model — deployment is process, not IQ |

## Flow

```
chat about the need
  → requirements doc
  → GATE 1: human approves the requirements
  → coder works on task/<id>-<slug> branch, opens PR
  → tester verifies against acceptance criteria
      └─ fail → back to coder with a bug list (max 3 rounds, then escalate to human)
  → GATE 2: human approves deployment
  → gatekeeper deploys, watches logs, rolls back first if anything breaks
```

## Guardrails that matter in practice

- **Two human gates.** Nothing enters development without approved
  requirements; nothing deploys without explicit human sign-off.
- **Rejection limit.** A task bounced 3 times stops looping and escalates
  to the human instead of burning tokens forever.
- **Daily budget cap.** Track token spend per day; warn at 90%, stop
  accepting new tasks at 100% (in-flight critical work may finish).
- **Uncertainty is labelled, never invented.** Anything unsure in the
  requirements doc is marked "to confirm".
- **Deploy only what's in the repo.** No deploying local code that isn't
  pushed; after deploying, watch logs for a few minutes before calling
  it done; on failure, roll back first, debug second.

## What's in this repo

- `pipeline.md` — the state machine, gate rules, branch/PR conventions
- `bots/` — the four bot role prompts (requirements / coding / testing / deployment)
- `model-routing.md` — how models are assigned per role and why

## License

MIT. Use it, fork it, adapt the prompts to your own stack.
