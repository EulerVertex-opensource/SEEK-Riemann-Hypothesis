---
type: lemma
title: "Factorization of the extended norm of the Bessel kernel"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_kernel, grh_rat_to_inf, grh_bessel_fn, grh_shape_2, grh_filling_2, grh_filling_g_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.enorm_besselKernel"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "19-22"
  statement_hash: "dc5a13a078ba"
  proof_hash: "1edab4ea923c"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of that shape over $`E`$. Fix a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ and an element $`\gamma\in G_S(E)`$ of the [unitary group](../definitions/grh_filling_g_2.md) over $`E`$ attached to $`S`$. Write $`V`$ for the set of infinite places of $`E`$, $`G_1`$ for the complex unitary group of the shape, and $`W_{v,\sigma}\colon G_1\to\mathbb C^{I_v}`$ for the side-$`\sigma`$ Bessel function of $`S`$ at $`v`$, with its finite coordinate set $`I_v`$ and Euclidean norm. For every $`y\in\prod_{v\in V}G_1`$, set $`z=\gamma_\infty^{-1}y`$, where $`\gamma_\infty`$ is the [tuple of rescaled images](../definitions/grh_rat_to_inf.md) of $`\gamma`$ at the infinite places, with the group operations taken componentwise. Then the [Bessel kernel](../definitions/grh_bessel_kernel.md) satisfies the equality in $`[0,\infty]`$
```math
\bigl\|\mathcal K_{S,\sigma}(\gamma,y)\bigr\|_e
=\left(\prod_{v\in V}\|W_{v,\sigma}(y_v)\|_e\right)
 \left(\prod_{v\in V}\|W_{v,\sigma}(z_v)\|_e\right),
```
where $`\|\cdot\|_e`$ denotes the extended nonnegative norm.

## Proof

Put $`I=\prod_{v\in V}I_v`$. For $`i,j\in I`$, define $`A_i=\prod_{v\in V}W_{v,\sigma}(y_v)_{i_v}`$ and $`B_j=\prod_{v\in V}W_{v,\sigma}(z_v)_{j_v}`$. Thus $`A_i=W_{S,\sigma}(y)_i`$ and $`B_j=W_{S,\sigma}(z)_j`$ are coordinates of the [product of local Bessel coordinates](../definitions/grh_bessel_fn.md), and by the definition of the Bessel kernel, $`K=\mathcal K_{S,\sigma}(\gamma,y)`$ is the Euclidean vector indexed by $`I\times I`$ with coordinate $`K_{i,j}=A_i\overline{B_j}`$. The Euclidean norm formula, multiplicativity of complex modulus, and invariance of modulus under conjugation give
```math
\|K\|^2
=\sum_{(i,j)\in I\times I}|A_i|^2|B_j|^2
=\left(\sum_{i\in I}|A_i|^2\right)\left(\sum_{j\in I}|B_j|^2\right).
```
The last equality expresses the sum over a product as an iterated sum and factors the two independent terms by finite distributivity.

Multiplicativity of modulus gives $`|A_i|^2=\prod_{v\in V}|W_{v,\sigma}(y_v)_{i_v}|^2`$. Expanding a product of finite sums selects one coordinate at each place, so each term of the expansion corresponds to exactly one tuple in $`I`$. The resulting identity is
```math
\sum_{i\in I}|A_i|^2
=\prod_{v\in V}\left(\sum_{a\in I_v}|W_{v,\sigma}(y_v)_a|^2\right)
=\prod_{v\in V}\|W_{v,\sigma}(y_v)\|^2.
```
Applying the same expansion to $`B_j`$ gives $`\sum_{j\in I}|B_j|^2=\prod_{v\in V}\|W_{v,\sigma}(z_v)\|^2`$. Thus $`\|K\|^2`$ is the square of the product of the two products of local Euclidean norms. Both quantities being squared are nonnegative, so equality of their squares implies equality of the quantities, including when some norm is zero. All norms here are finite. The inclusion of nonnegative reals into the extended nonnegative reals preserves finite products and sends each ordinary nonnegative norm to its extended norm. Applying it gives the asserted identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L19-L22)

```lean
lemma enorm_besselKernel y : ‖S.besselKernel γ y‖ₑ =
  (∏ v, ‖(S.besselSys v).W σ (y v)‖ₑ) * ∏ v, ‖(S.besselSys v).W σ (((S.ratToInf γ)⁻¹ * y) v)‖ₑ := by
  simp [enorm]; norm_cast; simp [← sq_eq_sq₀, PiLp.nnnorm_eq_of_L2, besselKernel, besselFn,
    mul_pow, ← Finset.prod_pow, Fintype.sum_prod_type, Fintype.prod_sum, Fintype.sum_mul_sum]
```
