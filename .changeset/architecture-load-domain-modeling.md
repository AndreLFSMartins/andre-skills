---
"mattpocock-skills": patch
---

`improve-codebase-architecture` now loads `domain-modeling` together with `grilling` when the user picks a candidate, so the agent knows the three ADR conditions before it offers an ADR. The exploration sub-agent now starts with a fresh context window. Synced from upstream `mattpocock/skills` (`.changeset/architecture-load-domain-modeling.md`).
