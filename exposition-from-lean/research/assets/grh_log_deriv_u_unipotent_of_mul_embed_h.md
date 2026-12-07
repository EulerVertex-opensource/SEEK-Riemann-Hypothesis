---
type: lemma
title: "Logarithmic derivative of a unipotent factor times an embedded Cayley factor"
status: draft
source:
  kind: note
depends_on: [grh_j1_eq, grh_compact_dual_haar_measure]
uses_definitions: [grh_shape_2, grh_unipotent_params, grh_unipotent_of, grh_embed_h, grh_cayley_chart, grh_differentiable_at_u, grh_bessel_tangent, grh_skew_coords, grh_shape_j1, grh_skew_of_real, grh_cayley_denom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "logDerivU_unipotentOf_mul_embedH"
  module: "New.RealPlace.CellNeighbourhood"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/CellNeighbourhood.lean"
  lines: "43-53"
  statement_hash: "28c92cb95a5d"
  proof_hash: "0f216a547697"
---

## Statement

Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Write $`R=\{0,\ldots,\rho-1\}`$ and $`\mathrm{Mat}_{I,K}(\mathbb F)`$ for matrices over $`\mathbb F`$ with row set $`I`$ and column set $`K`$. Put $`P=\mathrm{Mat}_{R,\kappa}(\mathbb C)\times\mathrm{Mat}_{R,R}(\mathbb R)`$. Use the ordered blocks $`R,\kappa,\{\ast\},R`$ for the ambient matrices. Let $`J_{T_1}`$ be the [Gram matrix](../definitions/grh_shape_j1.md) pairing the two $`R`$ blocks by identity matrices, with the identity on the $`\kappa`$ block and $`-1`$ on the singleton block, and let $`G_1=U(J_{T_1})`$. Here $`U(J)`$ is the group of invertible matrices $`g`$ satisfying $`g^*Jg=J`$, and $`*`$ denotes conjugate transpose.

Let $`V`$ be a real normed vector space, let $`z:V\to\mathrm{Mat}_{\kappa,\kappa}(\mathbb R)\times P`$, let $`z'`$ be a continuous real-linear map with the same domain and codomain, and let $`p\in V`$. Suppose that $`z`$ has Fréchet derivative $`z'`$ at $`p`$. Write $`z(x)=(y(x),(a(x),r(x)))`$. Let $`C=C_{I_\kappa}`$ be the [Cayley chart](../definitions/grh_cayley_chart.md) of $`U(I_\kappa)`$, whose underlying matrix at $`y`$ is $`(I+\tfrac12 \mathrm{sk}(y))(I-\tfrac12 \mathrm{sk}(y))^{-1}`$, with $`\mathrm{sk}`$ the [skew-Hermitian matrix of a real matrix](../definitions/grh_skew_of_real.md). Write $`h(x)`$ for the underlying matrix of $`C(y(x))`$, and set

```math
F(x)=u(a(x),r(x))\,\iota_{\mathfrak s,1}(C(y(x)))\in G_1.
```

Here $`u(a,r)`$ is the [unipotent isometry](../definitions/grh_unipotent_of.md) with parameters $`(a,r)`$ and $`\iota_{\mathfrak s,1}`$ is the [embedding of the unitary group](../definitions/grh_embed_h.md) of $`X_0`$. The embedding acts by its argument on the $`\kappa`$ block and by the identity on the other blocks. The unipotent factor has identity diagonal blocks and off-diagonal blocks $`a`$ from $`\kappa`$ to the first $`R`$ block, $`-a^*`$ from the last $`R`$ block to $`\kappa`$, and $`\mathrm{sk}(r)-\tfrac12aa^*`$ from the last $`R`$ block to the first. For a map $`\Phi`$ into $`U(J)`$, write $`\overline\Phi`$ for its underlying matrix map and use the logarithmic derivative $`\mathrm{dlog}_J\Phi_p(v)=\overline\Phi(p)^*J\,D\overline\Phi_p[v]`$, with the convention that the Fréchet derivative is zero at a point of nondifferentiability.

Then the underlying matrix map of $`F`$ is real Fréchet differentiable at $`p`$. For every $`v\in V`$, writing $`z'(v)=(\eta,(b,c))`$, one has

```math
(\mathrm{dlog}_{J_{T_1}}F)_p(v)
=\mathfrak b_{\mathfrak s}\left((\mathrm{dlog}_{I_\kappa}C)_{y(p)}(\eta),\,b h(p),\,c+\mathrm{sc}\left(\frac{a(p)b^*-b a(p)^*}{2}\right)\right).
```

The fraction is the real skew-adjoint part of $`a(p)b^*`$. For a complex matrix $`M`$, the [real coordinate matrix](../definitions/grh_skew_coords.md) $`\mathrm{sc}(M)_{ij}`$ is $`\Re M_{ij}+\Im M_{ij}`$ divided by $`1`$ on the diagonal and by $`\sqrt 2`$ elsewhere. The map $`\mathrm{sk}`$ sends a real matrix $`q`$ to the skew-Hermitian matrix with diagonal entries $`\mathrm i q_{ii}`$ and off-diagonal entries $`((1+\mathrm i)q_{ij}-(1-\mathrm i)q_{ji})/\sqrt 2`$. In the chosen blocks, the [Bessel tangent map](../definitions/grh_bessel_tangent.md) $`\mathfrak b_{\mathfrak s}(E,B,T)`$ has $`E`$ in the $`(\kappa,\kappa)`$ block and has blocks $`-B^*`$, $`B`$, and $`\mathrm{sk}(T)`$ in the $`(\kappa,\text{last }R)`$, $`(\text{last }R,\kappa)`$, and $`(\text{last }R,\text{last }R)`$ positions, respectively. All other blocks are zero.

## Proof

Write $`N(x)`$ and $`H(x)`$ for the underlying matrices of the two factors of $`F(x)`$. By the definitions of $`u`$ and $`\iota_{\mathfrak s,1}`$ and the coordinate column descriptions, their matrices are

```math
N(x)=\begin{pmatrix}
I&a(x)&0&Q(x)\\
0&I&0&-a(x)^*\\
0&0&1&0\\
0&0&0&I
\end{pmatrix},\qquad
H(x)=\mathrm{diag}(I,h(x),1,I),\qquad
Q(x)=\mathrm{sk}(r(x)) - \tfrac12a(x)a(x)^*.
```

The coordinate projections of $`z`$ are differentiable at $`p`$, with derivatives in direction $`v`$ given by $`\eta,b,c`$. The operations $`\mathrm{sk}`$ and conjugate transpose are continuous real-linear, and finite matrix multiplication is continuous bilinear. Thus $`N`$ is differentiable at $`p`$. For the identity form, the [Cayley denominator](../definitions/grh_cayley_denom.md) is $`D_C(y)=I-\tfrac12\mathrm{sk}(y)`$. Its determinant is nonzero for every real matrix $`y`$ by [part 3 of the Cayley-chart facts](grh_compact_dual_haar_measure.md). Indeed, skew-Hermiticity gives $`D_C(y)+D_C(y)^*=2I`$, so any $`w`$ in the kernel satisfies $`2\lVert w\rVert^2=w^*(D_C(y)+D_C(y)^*)w=0`$. In particular $`D_C(y(p))`$ is invertible. Since $`D_C`$ is continuous real-affine and matrix inversion is differentiable on the open set of invertible matrices, $`\overline C(y)=2D_C(y)^{-1}-I`$ is real Fréchet differentiable at $`y(p)`$. The chain rule gives $`Dh_p[v]=D\overline C_{y(p)}[\eta]`$. Consequently $`H`$ is differentiable at $`p`$, and the product rule gives differentiability of $`\overline F=NH`$ at $`p`$.

Fix $`v`$. In the following computations, undifferentiated matrices are evaluated at $`p`$, and a dot denotes the derivative at $`p`$ applied to $`v`$. The product rule gives

```math
\dot Q=\mathrm{sk}(c)-\tfrac12(ba^*+ab^*),\qquad
\dot N=\begin{pmatrix}
0&b&0&\dot Q\\
0&0&0&-b^*\\
0&0&0&0\\
0&0&0&0
\end{pmatrix}.
```

By [the column decomposition of the split Gram matrix](grh_j1_eq.md), multiplying $`\dot N`$ on the left by $`J_{T_1}`$ moves its first block row to the last and leaves its second block row unchanged. The first and third block rows of $`J_{T_1}\dot N`$ are therefore zero. Multiplying by $`N^*`$ on the left preserves the second block row and adds $`-a`$ times that row to the last block row, leaving the first and third rows zero. Thus

```math
N^*J_{T_1}\dot N=\begin{pmatrix}
0&0&0&0\\
0&0&0&-b^*\\
0&0&0&0\\
0&b&0&\dot Q+ab^*
\end{pmatrix},\qquad
\dot Q+ab^*=\mathrm{sk}(c)+\tfrac12(ab^*-ba^*).
```

Since $`N\in U(J_{T_1})`$, the defining identity $`N^*J_{T_1}N=J_{T_1}`$ and the product rule give

```math
\overline F(p)^*J_{T_1}D\overline F_p[v]
=H^*(N^*J_{T_1}\dot N)H+H^*J_{T_1}\dot H.
```

In the first term, the two off-diagonal blocks become $`-h^*b^*=-(bh)^*`$ and $`bh`$. The last diagonal block stays $`\dot Q+ab^*`$. The second term has only the $`(\kappa,\kappa)`$ block, equal to $`h^*\dot h=(\mathrm{dlog}_{I_\kappa}C)_{y(p)}(\eta)`$ by the chain rule and the identity Gram matrix on that block.

Finally, $`K=\tfrac12(ab^*-ba^*)`$ satisfies $`K^*=-K`$. Put $`q=\mathrm{sc}(K)`$. For $`i\ne j`$, write $`K_{ij}=x+\mathrm i y`$. Then $`K_{ji}=-\overline{K_{ij}}=-x+\mathrm i y`$, so $`q_{ij}=(x+y)/\sqrt 2`$ and $`q_{ji}=(-x+y)/\sqrt 2`$. Substituting into the off-diagonal formula gives

```math
\mathrm{sk}(q)_{ij}
=\frac{(1+\mathrm i)(x+y)-(1-\mathrm i)(-x+y)}{2}
=x+\mathrm i y=K_{ij}.
```

On the diagonal, $`K_{ii}=-\overline{K_{ii}}`$ gives $`\Re K_{ii}=0`$, so $`\mathrm{sk}(q)_{ii}=\mathrm i q_{ii}=\mathrm i\Im K_{ii}=K_{ii}`$. Thus $`\mathrm{sk}(q)=K`$, and real linearity gives $`\mathrm{sk}(c)+K=\mathrm{sk}(c+q)`$ in the last diagonal block. Reading all four blocks in the formula for $`\mathfrak b_{\mathfrak s}`$ gives the asserted equality for the arbitrary direction $`v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/CellNeighbourhood.lean#L43-L53)

```lean
lemma logDerivU_unipotentOf_mul_embedH {𝔰 : Shape} {V} [NormedAddCommGroup V] [NormedSpace ℝ V]
  {z' : V →L[ℝ] _ × 𝔰.UnipotentParams} {z p} (hz : HasFDerivAt z z'
  p) : let F p := unipotentOf (z p).2 * embedH (cayleyChart 1 (z p).1); DifferentiableAtU F p ∧ ∀ v,
    let (η, b, c) := z' v; logDerivU F p v = besselTangent (logDerivU (cayleyChart 1) (z p).1 η,
      b * (cayleyChart 1 (z p).1).1.1, c + skewCoords (skewAdjointPart ℝ ((z p).2.1 * bᴴ))) := by
  have h := (besselTangent ∘L .inr ..).hasFDerivAt.comp p hz.snd |>.const_mul 𝔰.J₁
  refine (fun h ↦ ⟨⟨_, h⟩, (congr(_ * $h.fderiv ·).trans ?_)⟩) ((((h.add ((h.mul'
    h).const_smul (2⁻¹ : ℂ))).const_add 1).mul' (((besselTangent ∘L .inl ..).hasFDerivAt.comp p
    (((abs_det_logDerivU_cayleyChart (det_cayleyDenom_one_ne_zero _)).1.hasFDerivAt.comp p
    hz.fst).sub_const 1)).const_add 1)).congr_of_eventuallyEq
    (.of_forall fun _ ↦ ?_)) <;> simp [besselTangent, -map_sub, star, J₁_eq, logDerivU] <;> module
```
