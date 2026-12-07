---
type: lemma
title: "The chosen absolute Galois element acts as complex conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_complex_conj, grh_cm_conj]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isComplexConj_cmConj"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "33-33"
---

## Statement

The [chosen element](../definitions/grh_cm_conj.md) $`\mathrm{cmConj} \in \mathrm{Gal}(\Omega/\mathbb{Q})`$ is a [complex conjugation](../definitions/grh_is_complex_conj.md).

## Proof

By definition, $`\mathrm{cmConj}`$ [↗](../definitions/grh_cm_conj.md) is chosen to be a [complex conjugation](../definitions/grh_is_complex_conj.md) in $`\mathrm{Gal}(\Omega/\mathbb{Q})`$ at the real infinite place of $`\mathbb{Q}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L33-L33)

```lean
lemma isComplexConj_cmConj : IsComplexConj cmConj := .choose_spec _
```
