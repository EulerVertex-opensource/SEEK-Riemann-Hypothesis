---
type: definition
title: "Bessel basis index set of a shape"
status: draft
depends_on: [grh_split_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.BesselIndex"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "51-51"
  statement_hash: "8051f4f8e78c"
  proof_hash: "fe676787e044"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with data $`\varrho\in\mathbb N`$, the number of hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`\mathrm{Fin}\varrho=\{j\in\mathbb N:j<\varrho\}`$ and $`\{\ast\}`$ for a one-element set. We write $`I_{\mathrm{Bessel}}`$ for the Bessel basis index set

```math
I_{\mathrm{Bessel}}
=\mathrm{Fin}\varrho\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup\mathrm{Fin}\varrho\bigr),
```

where $`\sqcup`$ denotes tagged disjoint union. The first and last copies of $`\mathrm{Fin}\varrho`$ index the vectors $`e_j`$ and $`e_j^*`$, respectively. The middle block $`\kappa\sqcup\{\ast\}`$ indexes $`V_\varrho=X_0\oplus\langle z\rangle`$ using all of $`\kappa`$, including $`k_0`$, with the extra index $`\ast`$ for $`z`$. Both outer blocks are empty when $`\varrho=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L51-L51)

```lean
/-- The index set of the basis of the whole space: ϱ indices for the e_j, the basis indices of
V_ϱ, and ϱ indices for the e*_j. -/
abbrev Shape.BesselIndex := SplitIndex 𝔰.ϱ 𝔰.MiddleIndex
```
