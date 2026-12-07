---
type: definition
title: "Block-diagonal embedding of the identity-form unitary group"
status: draft
depends_on: [grh_shape_2, grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "toBesselH"
  module: "Lib.Adelic.Poincare.MiddleGroupEmbedding"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Poincare/MiddleGroupEmbedding.lean"
  lines: "17-20"
  statement_hash: "455d642dd21c"
  proof_hash: "4495db541b66"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`N\in A`$ be arbitrary. Write $`F=\{0,\ldots,\varrho-1\}`$. The full basis is indexed by the disjoint sum $`F\sqcup((\kappa\sqcup\{z\})\sqcup F)`$, where $`\{z\}`$ is the singleton indexing the extra middle coordinate. In the resulting four-block order, the [middle Gram matrix](grh_middle_gram.md) is $`T_N=\mathrm{diag}(I_\kappa,-N)`$ and the full Gram matrix is
```math
J_N=\begin{pmatrix}
0&0&0&I_F\\
0&I_\kappa&0&0\\
0&0&-N&0\\
I_F&0&0&0
\end{pmatrix}.
```
For a square matrix $`Q`$, write $`U(Q)`$ for the group of invertible matrices $`h`$ on its index set satisfying $`h^*Qh=Q`$, where $`h^*`$ denotes conjugate transpose with respect to the involution on $`A`$. We write $`\iota_{\mathfrak s,N}`$ for the homomorphism
```math
\iota_{\mathfrak{s},N}\colon U(I_\kappa)\longrightarrow U(J_N),\qquad g\longmapsto D(g)=\mathrm{diag}(I_F,g,1,I_F).
```
All off-diagonal blocks of $`D(g)`$ are zero. Its inverse as a matrix unit is $`D(g^{-1})`$. The codomain membership condition holds because in $`D(g)^*J_ND(g)`$ only the $`\kappa\times\kappa`$ block is acted on nontrivially, and that block is $`g^*I_\kappa g=I_\kappa`$. The homomorphism preserves the identity and multiplication by block multiplication. The $`\kappa\times\kappa`$ block recovers $`g`$, so the map is injective. The formula is independent of $`k_0`$ and uses empty outer blocks when $`\varrho=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Poincare/MiddleGroupEmbedding.lean#L17-L20)

```lean
/-- The embedding of the unitary group of the identity form on A^κ into the unitary group of the
whole space with middle form `Shape.middleGram` N,
acting on X₀ and fixing the other basis vectors. -/
@[local simp, simps! -isSimp apply_coe_val] noncomputable def toBesselH {A} [CommRing A] [StarRing
  A] (𝔰 : Shape) (N : A) := ((Units.map
  ⟨⟨(Matrix.fromBlocks 1 0 0 <| ·.fromBlocks 0 0 1 |>.fromBlocks 0 0 1), by simp⟩, by simp⟩).comp
  (U 1).subtype).codRestrict (𝔰.middleGram N).G (by simp [↓mem_U, middleGram])
```
