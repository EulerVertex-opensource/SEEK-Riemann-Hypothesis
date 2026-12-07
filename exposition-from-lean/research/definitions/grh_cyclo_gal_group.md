---
type: definition
title: "Kernel of the Cyclotomic Character Modulo N"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cyc_char_mod]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "cycloGalGroup"
  module: "Lib.ClassField.Places.CyclotomicCharacter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/CyclotomicCharacter.lean"
  lines: "147-147"
---

## Statement

Let $`N > 0`$ be a natural number. The kernel $`\ker(\mathrm{cycCharMod}_{\overline{\mathbb{Q}}}(N))`$ of the [cyclotomic character modulo](../definitions/grh_cyc_char_mod.md) $`N`$ is the subgroup of $`\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})`$ consisting of all automorphisms fixing every $`N`$-th root of unity in $`\overline{\mathbb{Q}}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/CyclotomicCharacter.lean#L147-L147)

```lean
noncomputable abbrev cycloGalGroup : Subgroup Gal(_root_.Ω/ℚ) := (cycCharMod _root_.Ω N).ker
```
