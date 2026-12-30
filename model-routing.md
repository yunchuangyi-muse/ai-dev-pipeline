# Model routing

Assign models by role, not by habit:

- **Requirements** — a strong reasoning model. The cost of a misunderstood
  requirement dwarfs token prices.
- **Coding** — a strong coding model or a coding CLI agent, working in the
  real repo, on a task branch.
- **Testing** — deliberately a *different vendor* than the coder. A model
  reviewing its own family's output misses its own blind spots.
- **Deployment** — a cheap, stable model. Deployment is checklist
  execution, not intelligence.
- **Reserve** — a large-context model for whole-repo review and for
  arbitrating requirements-vs-code disagreements.

Practical notes:
- Route everything through one API gateway if you can; keep token values
  in a secret store, never in files or chat.
- Verify each model with a minimal call before wiring it in; gateway
  model names may map to different backend models than you expect.
- A shared token simplifies operations but prevents per-bot accounting —
  enforce the daily budget on the total.
