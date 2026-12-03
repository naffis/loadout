---
name: deslopping
description: >
  Remove AI-generated slop from a code diff without changing behavior. Use after generating code, before review. Prose → shared deslop skill.
---

# Deslopping

Branch **code** diff only. Prose / ChatGPT voice → the shared `deslop` skill (`~/projects/general/deslop`, `deslop check`). YAGNI / unused abstractions → `simplifying-code`.

Behavior stays identical unless you are fixing a real bug (then `regression-test`).

## Pairs with

- rules: `size-limits`, `no-any`, `copy-voice`
- skills: `reviewing-and-shipping`, `simplifying-code`
- workflows: `safe-refactor`, `ship-a-feature`, `plan-then-build`
