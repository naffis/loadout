---
name: cleaning-ai-copy
description: >
  Copy cleaning moved to the shared deslop skill (~/projects/general/deslop). Use for "deslop copy", "AI voice", or /deslop-copy. Code slop → deslopping.
---

# Cleaning AI copy

Copy cleaning is done by the shared `deslop` skill at `~/projects/general/deslop`
(`skill/SKILL.md`). Follow that skill:

1. `deslop check <files>`
2. Rewrite each hit as that skill says.
3. `deslop check` again on the same files.

A project's `.deslop-voice.md` applies on top. Code slop → `deslopping`.

## Pairs with

- rules: `copy-voice`
- skills: `deslopping`
- commands: `deslop-copy` (`/deslop-copy`), registry id `deslop-copy-cmd`
