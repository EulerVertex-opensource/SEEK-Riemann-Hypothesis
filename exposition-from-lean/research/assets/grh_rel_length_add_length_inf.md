---
type: lemma
title: "Relative length plus intersection length equals submodule length"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "relLength_add_length_inf"
  module: "Lib.General.Algebra.FittingDuality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/FittingDuality.lean"
  lines: "69-71"
---

## Statement

Let $`A`$ be a ring, $`M`$ an $`A`$-module, and $`S, T \subseteq M`$ submodules. Write $`\mathrm{relLength}(S, T) = \mathrm{length}_A(S / (S \cap T))`$. Then
```math
\mathrm{relLength}(S, T) + \mathrm{length}_A(S \cap T) = \mathrm{length}_A(S).
```

## Proof

Consider the short exact sequence of $`A`$-modules
```math
0 \longrightarrow S \cap T \longrightarrow S \longrightarrow S / (S \cap T) \longrightarrow 0,
```
where the first map is the inclusion (injective) and the second is the quotient map (surjective) with kernel $`S \cap T`$. Additivity of module length on short exact sequences gives $`\mathrm{length}_A(S \cap T) + \mathrm{relLength}(S, T) = \mathrm{length}_A(S)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/FittingDuality.lean#L69-L71)

```lean
lemma relLength_add_length_inf : relLength S T + length A ↥(S ⊓ T) = length A S := by
  erw [add_comm, ← length_eq_add_of_exact _ _ (inclusion_injective inf_le_left) (mkQ_surjective _)]
  simp! [exact_iff, range_inclusion, submoduleOf]
```
