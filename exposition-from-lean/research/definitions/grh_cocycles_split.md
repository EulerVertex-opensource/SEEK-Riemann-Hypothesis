---
type: definition
title: "Splitting of twisted-norm-one elements"
status: draft
depends_on: [grh_twisted_norm]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CocyclesSplit"
  module: "Lib.GaloisRep.BaseChange.OrbitClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/OrbitClassSum.lean"
  lines: "46-47"
  statement_hash: "1eca10b8e798"
  proof_hash: "1eb070d46b0a"
---

## Statement

Let $`R`$ be a commutative ring with involution $`\ast`$, and let $`n`$ be a finite index set. Write $`I`$ for the identity matrix and $`U(I)=\{g\in\mathrm{GL}_n(R):g^*Ig=I\}`$, where $`g^*`$ is the conjugate transpose. For $`g\in U(I)`$, write $`[g]`$ for its underlying matrix.

Given $`q\in\mathbb N`$, $`u\in R`$, a subgroup $`K\le U(I)`$, and a map $`\tau:U(I)\to U(I)`$, we say that the $`\tau`$-twisted norm-one elements of $`K`$ split at $`u`$ (for $`q`$) if for every $`s\in K`$ whose [twisted norm](grh_twisted_norm.md) is trivial,

```math
\mathrm{N}_{\tau,q}(s)=\prod_{i=0}^{q-1}\tau^i(s)=1_{U(I)},
```

there exists $`t\in K`$ such that

```math
(1-u)[t]=(1-u)I
\qquad\text{and}\qquad
u[t^{-1}s\tau(t)]=uI.
```

Here $`\tau^i`$ denotes the $`i`$-fold iterate, with $`\tau^0`$ the identity map. The product is taken in $`U(I)`$ in increasing order of $`i`$ and equals $`1_{U(I)}`$ when $`q=0`$. Multiplication by $`1-u`$ or $`u`$ in the matrix equalities is entrywise scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/OrbitClassSum.lean#L46-L47)

```lean
/-- Every s in K of twisted norm 1 admits t in K with (1−u)t = (1−u)·1 and u·t⁻¹sτ(t) = u·1. -/
def CocyclesSplit τ := ∀ s ∈ K, twistedNorm τ q s = 1 →
  ∃ t ∈ K, (1 - u) • t.1.1 = (1 - u) • 1 ∧ u • (t⁻¹ * s * τ t).1.1 = u • 1
```
