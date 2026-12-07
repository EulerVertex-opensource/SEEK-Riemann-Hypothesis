---
type: definition
title: "Scaled compressed Gram operator"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Data.compressedGramOp"
  module: "New.Rows.LiftVolumeHeight"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LiftVolumeHeight.lean"
  lines: "26-27"
  statement_hash: "0e206a7f5954"
  proof_hash: "8ec3b4529e11"
---

## Statement

For finite-dimensional complex inner product spaces $`T`$ and $`V`$, a scalar $`k\in\mathbb C`$, a complex linear subspace $`L\subseteq V`$, and a complex linear map $`g:T\to V`$, the scaled compressed Gram operator is the complex linear endomorphism of $`L`$ defined by
```math
L\to L,\qquad z\mapsto k\,P_L\bigl(g(g^*(z))\bigr),
```
where $`z\in L`$ is viewed as an element of $`V`$, $`g^*:V\to T`$ is the adjoint of $`g`$, and $`P_L:V\to L`$ is the orthogonal projection with codomain $`L`$; the scalar $`k`$ is arbitrary, including zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LiftVolumeHeight.lean#L26-L27)

```lean
noncomputable def compressedGramOp (L : Submodule ℂ V) (gl : T →ₗ[ℂ] V) :
    End ℂ L := k • (L.orthogonalProjectionOnto.toLinearMap ∘ₗ gl) ∘ₗ gl.adjoint.domRestrict L
```
