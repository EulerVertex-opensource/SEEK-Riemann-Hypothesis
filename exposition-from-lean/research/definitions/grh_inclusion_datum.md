---
type: definition
title: "Indicator of the canonical inclusion matrix"
status: draft
depends_on: []
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inclusionDatum"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "76-77"
  statement_hash: "20b264f7a951"
  proof_hash: "16108a1a6f04"
---

## Statement

Let $`R`$ be a commutative ring and let $`a`$ and $`b`$ be arbitrary index sets. Write $`\iota\colon a\to a\sqcup b`$ for the left injection into their disjoint union. The canonical inclusion matrix $`J=P_\iota`$, the matrix associated with the map $`\iota`$, has rows indexed by $`a\sqcup b`$, columns indexed by $`a`$, and entries

```math
J_{ij}=\begin{cases}
1_R & \text{if } i=\iota(j),\\
0_R & \text{otherwise}.
\end{cases}
```

Thus $`J`$ has the identity block on the rows from $`a`$ and the zero block on the rows from $`b`$. We write $`\mathbf 1_{\binom{1}{0}}`$ for the inclusion datum, the complex-valued function on all $`(a\sqcup b)\times a`$ matrices over $`R`$ defined by

```math
\mathbf 1_{\binom{1}{0}}(M)=\begin{cases}
1_{\mathbb C} & \text{if } M=J,\\
0_{\mathbb C} & \text{otherwise},
\end{cases}
```

where matrix equality means equality at every entry.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L76-L77)

```lean
/-- The point datum: the indicator function of the block matrix (1; 0) among (a⊕b)×a matrices over
R. -/
abbrev inclusionDatum (R : Type) [CommRing R] {a b : Type} : Matrix (a ⊕ b) a R → ℂ :=
  Pi.single (inclMatrix R .inl) 1
```
