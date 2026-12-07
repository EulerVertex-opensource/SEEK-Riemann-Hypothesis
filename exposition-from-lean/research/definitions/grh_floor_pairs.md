---
type: definition
title: "Index set for the hyperbolic pairs after the first in the floor-$`b`$ chart"
status: draft
depends_on: [grh_shape_2, grh_shape_n, grh_bessel_index, grh_hyperbolic_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "FloorPairs"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "265-265"
  statement_hash: "912306f79612"
  proof_hash: "992b8f9a5ae8"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), whose [number of frame vectors](grh_shape_n.md) is $`n=\varrho+1`$. For $`b\in\{0,\dots,\varrho\}`$ and $`m\in\mathbb N`$, we write

```math
\mathcal Q_{b,m}
= \{0,\dots,m-1\}\sqcup
\{i\in\{0,\dots,\varrho-1\}:b\le i\}.
```

Here $`b`$ and $`i`$ are compared as natural numbers. The middle block $`\kappa\sqcup\{\ast\}`$ of the [Bessel basis index set](grh_bessel_index.md) indexes $`V_{\varrho}=X_0\oplus\langle z\rangle`$. When a [hyperbolic basis](grh_hyperbolic_basis.md) of type $`(\iota,m)`$ on this space is chosen, with one first hyperbolic pair indexed by $`\{0,1\}`$ and $`m`$ further hyperbolic pairs indexed by $`\{0,\dots,m-1\}`$, the left summand $`\{0,\dots,m-1\}`$ of $`\mathcal Q_{b,m}`$ indexes those $`m`$ further pairs. In the right summand, each zero-based index $`i\in\{0,\dots,\varrho-1\}`$ with $`b\le i`$ selects the two ambient coordinate vectors at the outer rows indexed by $`i`$ in the first and last copies of $`\{0,\dots,\varrho-1\}`$ of the Bessel basis index set. In the local one-based convention for the frame $`(e_1,\dots,e_\varrho,z)`$, these two vectors are denoted $`e_{i+1}`$ and $`e_{i+1}^*`$, forming the pair $`(e_a,e_a^*)`$ with $`a=i+1`$, so the included one-based labels satisfy $`b< a\le\varrho`$. The tagged disjoint union keeps the two kinds of indices distinct. The left summand is empty when $`m=0`$, and the right summand is empty when $`b=\varrho`$ (including when $`\varrho=0`$).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L265-L265)

```lean
/-- The index set of the hyperbolic pairs of the chart of V_b other than the first: the m
further pairs of V_ϱ and the pairs (e_a, e*_a), a > b. -/
abbrev FloorPairs m := Fin m ⊕ {i : Fin 𝔰.ϱ // b.1 ≤ i}
```
