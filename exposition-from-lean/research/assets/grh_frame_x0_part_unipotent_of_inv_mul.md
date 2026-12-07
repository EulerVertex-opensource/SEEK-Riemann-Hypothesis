---
type: lemma
title: "The $X_0$-coordinates of the frame under inverse unipotent translation"
status: draft
source:
  kind: note
depends_on: [grh_bessel_frame_cast_succ]
uses_definitions: [grh_frame_x0_part, grh_unipotent_of, grh_real_frame_gram, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameX₀Part_unipotentOf_inv_mul"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "237-239"
  statement_hash: "b0f17d4666fd"
  proof_hash: "a15dac1d0885"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Use the complex coordinate space with ordered blocks $`(e_i)_{i\in[\varrho]}`$, $`(x_j)_{j\in\kappa}`$, $`z`$, and $`(e_i^*)_{i\in[\varrho]}`$, where $`[n]=\{0,\ldots,n-1\}`$. Let $`J_1`$ be the Hermitian Gram matrix that pairs the $`e_i`$ and $`e_i^*`$ blocks by identity matrices in both directions, is the identity on $`X_0=\mathrm{span}\{x_j:j\in\kappa\}`$, has entry $`-1`$ at $`z`$, and has all other blocks zero. Put $`G_1=\{g\in\mathrm{GL}(\mathbb C):g^\dagger J_1g=J_1\}`$ on this coordinate space, with $`\dagger`$ denoting conjugate transpose.

Let $`X,W,D`$ have columns $`e_i,x_j,e_i^*`$, respectively, and let $`F`$ have columns $`f_\ell`$ in the frame $`(e_0,\ldots,e_{\varrho-1},z)`$ indexed by $`[\varrho+1]`$. For $`g\in G_1`$, let $`(gF)_{X_0}=W^\dagger gF`$ be the $`X_0`$ [coordinates of the transformed frame](../definitions/grh_frame_x0_part.md) and $`Z_{\mathfrak s}(g)=F^\dagger J_1gF`$ the [Gram matrix of the frame and its translate](../definitions/grh_real_frame_gram.md). For a matrix $`Z`$ with rows indexed by $`[\varrho+1]`$, write $`Z_X`$ for the restriction to the first $`\varrho`$ rows, retaining every column.

For every $`\gamma\in G_1`$ and every pair $`q=(a,b)`$ with $`a\in\mathbb C^{[\varrho]\times\kappa}`$ and $`b\in\mathbb R^{[\varrho]\times[\varrho]}`$, let $`u(q)\in G_1`$ be the [unipotent isometry](../definitions/grh_unipotent_of.md) with matrix

```math
u(q)=I+XaW^\dagger-Wa^\dagger D^\dagger+X\bigl(S(b)-\tfrac12 aa^\dagger\bigr)D^\dagger,
```

where $`S(b)_{ij}=((1+\mathrm i)b_{ij}-(1-\mathrm i)b_{ji})/d_{ij}`$, with $`d_{ii}=2`$ and $`d_{ij}=\sqrt{2}`$ for $`i\ne j`$. Then the following equality holds in $`\mathbb C^{\kappa\times[\varrho+1]}`$.

```math
\bigl(u(q)^{-1}\gamma F\bigr)_{X_0}=(\gamma F)_{X_0}+a^\dagger\bigl(Z_{\mathfrak s}(\gamma)\bigr)_X.
```

## Proof

Write $`u=u(q)`$. The columns of $`W`$ are distinct standard coordinate vectors, so $`W^\dagger W=I_\kappa`$. The columns of $`D`$ have disjoint coordinate support from those of $`W`$, so $`D^\dagger W=0`$. Right multiplication of the matrix formula for $`u`$ by $`W`$ thus gives $`uW=W+Xa`$.

The Gram matrix fixes each column of $`W`$ and sends each column $`e_i`$ of $`X`$ to the corresponding column $`e_i^*`$ of $`D`$. It is Hermitian and squares to the identity, since it exchanges the two isotropic coordinate blocks, fixes $`X_0`$, and negates $`z`$. Hence $`W^\dagger J_1=W^\dagger`$ and $`X^\dagger J_1=D^\dagger`$. The unitary identity $`u^\dagger J_1u=J_1`$ gives $`u^{-1}=J_1u^\dagger J_1`$ by multiplying on the left by $`J_1`$ and on the right by $`u^{-1}`$. This is the inverse formula for a unitary group with an involutive form matrix in these coordinates. Therefore

```math
\begin{aligned}
W^\dagger u^{-1}
&=W^\dagger J_1u^\dagger J_1\\
&=(uW)^\dagger J_1\\
&=(W+Xa)^\dagger J_1\\
&=W^\dagger+a^\dagger D^\dagger.
\end{aligned}
```

Multiplying by $`\gamma F`$ on the right yields $`(u^{-1}\gamma F)_{X_0}=(\gamma F)_{X_0}+a^\dagger D^\dagger\gamma F`$. Since [the Bessel frame restricted to the first](grh_bessel_frame_cast_succ.md) $`\varrho`$ positions is the left injection, the first $`\varrho`$ frame vectors are exactly the columns of $`X`$ in their given order. Restricting $`Z_{\mathfrak s}(\gamma)=F^\dagger J_1\gamma F`$ to its first $`\varrho`$ rows therefore gives $`X^\dagger J_1\gamma F=D^\dagger\gamma F`$. Substitution proves the identity. When $`\varrho=0`$, the restricted matrix has no rows, and the correction term is zero by empty matrix multiplication.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L237-L239)

```lean
lemma frameX₀Part_unipotentOf_inv_mul q : frameX₀Part ((unipotentOf q)⁻¹ * γ) =
  frameX₀Part γ + q.1ᴴ * Filling.xRows (realFrameGram γ) := by simp [← ext_iff, inclMatrix,
  splitGram, middleGram, val_unipotentOf_coe, ↓by simpa using U.coe_inv mul_self (unipotentOf q)]
```
