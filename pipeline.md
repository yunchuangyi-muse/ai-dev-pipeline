# Pipeline state machine

## States
discussing → awaiting approval (Gate 1) → in development → in testing →
bounced (with round count) → awaiting release (Gate 2) → deploying →
done / rolled back

## The two human gates
- Gate 1, requirements: the human approves before the requirements doc
  enters development.
- Gate 2, deployment: the human approves before the gatekeeper deploys.

## Bounce rules
- Tester fails a PR → back to the coder with a bug list.
- Same task bounced 3 times → stop the loop, escalate to the human.

## Branches and PRs
- One branch per task: `task/<id>-<short-description>`.
- The coder hands over via PR; the tester verifies; after Gate 2 the
  gatekeeper merges and deploys.
- Per-repo settings (default branch, deploy target) live in each repo's
  own config file.

## What "clear enough" means
The requirements bot outputs a document with acceptance criteria and an
explicit out-of-scope list, and the human confirms it. Only then is the
need considered clear.

## Spend guardrail
- Set a daily token budget. Warn at 90%; at 100% stop accepting new
  tasks (in-flight critical work may finish).
- If bots share one API token you cannot split cost per bot — count the
  daily total and enforce the cap at the bot layer, not the gateway.
