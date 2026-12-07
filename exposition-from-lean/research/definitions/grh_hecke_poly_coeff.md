---
type: definition
title: "Hecke polynomial coefficient attached to a subspace"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckePolyCoeff"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "32-33"
  statement_hash: "17c51ab13d5a"
  proof_hash: "ea969c3bdb53"
---

## Statement

Let $`n`$ be any index set, let $`k`$ be a field, let $`X\in\mathbb C`$, and let $`U`$ be a $`k`$-linear subspace of the space $`k^n`$ of all functions from $`n`$ to $`k`$, with pointwise vector space operations. Set $`d=\dim_k U`$, the dimension of $`U`$ as a natural number, with value $`0`$ if $`U`$ is infinite-dimensional. Set $`q=\#k`$, the number of elements of $`k`$ if $`k`$ is finite and $`0`$ otherwise. We write $`c_X(U)`$ for the complex number

```math
c_X(U)=(-X)^d\,q^{\binom{d}{2}},
```

where $`q`$ is viewed as a complex number, $`\binom{d}{2}=0`$ for $`d<2`$, and a zeroth power is $`1`$ even when its base is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L32-L33)

```lean
/-- The number (−X)^d q^{d(d−1)/2} attached to a subspace U of k^n of dimension d, with q the
number of elements of the field k (0 if k is infinite). -/
noncomputable abbrev heckePolyCoeff {n k} [Field k] (X : ℂ) (U : Submodule k (n → k)) :=
  (-X) ^ finrank k U * Nat.card k ^ (finrank k U).choose 2
```
