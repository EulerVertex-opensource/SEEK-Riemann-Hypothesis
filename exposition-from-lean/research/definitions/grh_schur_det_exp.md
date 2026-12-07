---
type: definition
title: "Schur determinant exponent at a place"
status: draft
depends_on: [grh_rank_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "schurDetExp"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "127-127"
  statement_hash: "f8f8c28dacf4"
  proof_hash: "b0d75951a91a"
---

## Statement

Let $`\Phi`$ be a set of places. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite sets. Given $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$, define $`\kappa_\tau(r)=\kappa(\tau)(r)`$. We write $`\tau\mapsto e^{\mathrm{sch}}_\tau`$ for the function $`\Phi\to\mathbb N`$, depending on $`n`$, $`n'`$ and $`\kappa`$, defined by

```math
e^{\mathrm{sch}}_\tau=
\begin{cases}
\kappa_\tau(|n_\tau|), & |n_\tau|<|n'_\tau|,\\
0, & |n_\tau|\ge |n'_\tau|.
\end{cases}
```

Here $`|n_\tau|`$ and $`|n'_\tau|`$ are the [cardinalities](grh_rank_at.md) of the two finite sets at $`\tau`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L127-L127)

```lean
/-- The natural number κ_τ(|n_τ|) if |n_τ| < |n'_τ|, and 0 otherwise, as a function of the place
τ. -/
def schurDetExp := ite (rankAt n τ < rankAt n' τ) (κ τ (rankAt n τ)) 0
```
