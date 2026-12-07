---
type: definition
title: "Chosen Integral Adelic Lift of Inverse Twist Matrices"
status: draft
depends_on: [grh_level_places, grh_twist_gl, grh_lift_residue, grh_place_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.twistLift"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "24-25"
  statement_hash: "aacbf6547a82"
  proof_hash: "76a47d04d386"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`n`$ be a finite matrix index set. Let $`S`$ be a [level-places datum](grh_level_places.md): finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$ and two families of finite places indexed by them. Write $`w_i`$ for the [combined family](grh_place_at.md) on $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$. This family is injective and satisfies $`\overline{w_i}\ne w_j`$ for every pair of indices $`i,j`$, including $`i=j`$. For a finite place $`w`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$.

For each $`A=(A_j)_{j\in I_{\mathrm{tw}}}`$ in the [product](grh_twist_gl.md) $`\mathcal G^{\mathrm{tw}}_{S,n}=\prod_{j\in I_{\mathrm{tw}}}\mathrm{GL}_n(k_{w_j})`$, with $`j`$ viewed in the second part of the disjoint union, define the residue family $`s`$ by

```math
s_{i}=1\quad(i\in I_{\mathrm{ch}}),\qquad s_{j}=A_j^{-1}\quad(j\in I_{\mathrm{tw}}).
```

We write $`\widetilde s_A=\widetilde s_{\mathbf w}`$ for the twist lift of $`A`$, where $`\widetilde s_{\mathbf w}`$ is the [chosen lift of the residue family](grh_lift_residue.md) $`s`$ along $`\mathbf w=(w_i)`$. This is the witness whose existence is given by the lifting of residue matrices to integral unitary adeles with prescribed support, selected by a fixed choice. It lies in $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, where $`G_f`$ is the group of invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=1`$ and $`\widehat{\mathcal O}_E`$ is the subring of finite adeles integral at every finite place. The selected element has reduction $`s_i`$ at each $`w_i`$ and has identity component at every finite place outside the range of the combined family and its conjugate. These support and reduction conditions specify the set from which the choice is made.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L24-L25)

```lean
/-- For A in the product of GL_n(k_w) over Q, a chosen element of K₀ reducing to A⁻¹ at the
places in Q and to 1 at those in M. -/
noncomputable def LevelPlaces.twistLift (S : LevelPlaces E) (A : TwistGL S n) :=
  liftResidue (Sum.rec 1 A⁻¹)
```
