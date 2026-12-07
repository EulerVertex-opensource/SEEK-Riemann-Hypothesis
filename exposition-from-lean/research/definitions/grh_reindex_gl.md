---
type: definition
title: "Reindexing isomorphism of general linear groups"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "reindexGL"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "122-123"
  statement_hash: "f0b2f2e0c9c0"
  proof_hash: "a9dc1b7108a3"
---

## Statement

Let $`m`$ and $`n`$ be finite index sets, let $`R`$ be a commutative ring with identity, and let $`e\colon m\to n`$ be a bijection. We write $`e_*\colon\mathrm{GL}_m(R)\xrightarrow{\sim}\mathrm{GL}_n(R)`$ for the relabelling isomorphism defined below, where $`\mathrm{GL}_m(R)`$ is the group of units of the ring of $`m\times m`$ matrices over $`R`$.

For a unit with underlying matrix $`A`$ and inverse matrix $`A^{-1}`$, the forward map sends the pair $`(A,A^{-1})`$ to $`(B,C)`$, where for every $`i,j\in n`$,

```math
B_{ij}=A_{e^{-1}(i),e^{-1}(j)},\qquad C_{ij}=(A^{-1})_{e^{-1}(i),e^{-1}(j)}.
```

The inverse map sends a unit $`(B,B^{-1})`$ to $`(D,E)`$, where for every $`a,b\in m`$,

```math
D_{ab}=B_{e(a),e(b)},\qquad E_{ab}=(B^{-1})_{e(a),e(b)}.
```

The unit equations are transported by the ring isomorphism from $`m\times m`$ to $`n\times n`$ matrices over $`R`$ that relabels rows and columns along $`e`$. The two maps compose to the identity in both orders, and the forward map preserves multiplication. Thus $`e_*`$ is the isomorphism induced on unit groups by this ring isomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L122-L123)

```lean
/-- For a bijection e of index sets, the isomorphism GL_m(R) ≅ GL_n(R) relabelling rows and
columns along e. -/
@[simps! apply_val] def reindexGL (e : m ≃ n) :
    GL m R ≃* GL n R := Units.mapEquiv (reindexRingEquiv R e).toMulEquiv
```
