# summit-party-config

Versioned config for the Summit Party agent team (Hermes box): skills, agent settings, and eval definitions.

- `skills/` skills shared by the agents (Ranger and the bench are skills)
- `agents/` per-agent config (Bolt, Belay, Sherpa, Topo trial)
- `evals/` eval definitions and promotion rules (the runner itself lives in locked `/srv/summit-evals`)

Changes land by pull request only. `main` is protected. Promotion rule: held-out set, 3 trials, strict +10 points or pooled +5 with strict not down, no new violations.
