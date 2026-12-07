---
type: lemma
title: "Unipotent equivariance of the Bessel kernel"
status: draft
source:
  kind: note
depends_on: [grh_bessel_fn_rat_to_inf_mul]
uses_definitions: [grh_bessel_kernel, grh_rat_to_inf, grh_unipotent_char, grh_rat_to_fin, grh_shape_2, grh_filling_2, grh_fi_level, grh_self_dual_char, grh_g_idele, grh_simple_root_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselKernel_besselU_mul"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "46-49"
  statement_hash: "2020bab03315"
  proof_hash: "50c91e7af195"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Fix a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$ for all Bessel functions below.

Write $`G_S(E)`$ for the unitary group over $`E`$ with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`\mathsf U(E)\le G_S(E)`$ be the Bessel unipotent subgroup, consisting of the matrices that are block upper triangular with identity diagonal blocks for the [levels](../definitions/grh_fi_level.md) of the indices. Write $`G_\infty=\prod_{v\mid\infty}G_1`$, where $`G_1`$ is the complex unitary group with the same hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(1_\kappa,-1)`$. Let $`\gamma\mapsto\gamma_\infty`$, $`G_S(E)\to G_\infty`$, be the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) and $`\gamma\mapsto\gamma_f`$, $`G_S(E)\to G^{\mathrm{lat}}_f`$, the [finite adelic image in lattice coordinates](../definitions/grh_rat_to_fin.md); both are homomorphisms.

Let $`I_S=\prod_{v\mid\infty} I_v`$, with $`I_v`$ the coordinate set of the local Bessel system $`S_v`$, and write $`W_{S,\sigma}(y)_i`$ for the product over $`v`$ of the $`i_v`$-coordinate of the local Bessel function of side $`\sigma`$ at $`y_v`$. The [Bessel kernel](../definitions/grh_bessel_kernel.md) $`\mathcal K_{S,\sigma}(\gamma,y)\in\mathbb C^{I_S\times I_S}`$ is given by

```math
\mathcal K_{S,\sigma}(\gamma,y)_{i,j}=W_{S,\sigma}(y)_i\,\overline{W_{S,\sigma}(\gamma_\infty^{-1}y)_j}.
```

On $`G^{\mathrm{lat}}_f`$, let $`\chi_S`$ be the [unipotent character](../definitions/grh_unipotent_char.md). Thus $`\chi_S(h)`$ is the [self-dual additive character](../definitions/grh_self_dual_char.md) $`\psi_S`$ evaluated at $`g^{-1}\sigma_T(h)`$, where $`g`$ is the [level element viewed as a finite idele](../definitions/grh_g_idele.md) and $`\sigma_T(h)`$ is the [sum of the entries immediately above the diagonal](../definitions/grh_simple_root_sum.md) in the frame block indexed by $`(e_1,\ldots,e_{\varrho},z)`$.

For every $`u,u'\in\mathsf U(E)`$, every $`\gamma\in G_S(E)`$, and every $`y\in G_\infty`$,

```math
\mathcal K_{S,\sigma}(u\gamma u'^{-1},u_\infty y)
=\bigl(\chi_S(u_f)^{-1}\chi_S(u'_f)\bigr)\cdot \mathcal K_{S,\sigma}(\gamma,y).
```

## Proof

Put $`c_a=\chi_S(a_f)`$ for $`a\in G_S(E)`$. By the definition of $`\chi_S`$, each $`c_a`$ is a value of $`\psi_S`$. Since the self-dual additive character has unit complex norm, $`|c_a|=1`$. Thus $`c_a\overline{c_a}=1`$, so $`\overline{c_a}=c_a^{-1}`$ and $`\overline{c_a^{-1}}=c_a`$.

By the [transformation of the Bessel function under rational unipotent left translation](grh_bessel_fn_rat_to_inf_mul.md), for every $`a\in\mathsf U(E)`$, $`x\in G_\infty`$, and $`i\in I_S`$, one has $`W_{S,\sigma}(a_\infty x)_i=c_a^{-1}W_{S,\sigma}(x)_i`$. Since $`\gamma\mapsto\gamma_\infty`$ is a group homomorphism, reversing the order of the factors under inversion and cancelling $`u_\infty^{-1}u_\infty`$ gives

```math
(u\gamma u'^{-1})_\infty^{-1}u_\infty y
=u'_\infty\gamma_\infty^{-1}u_\infty^{-1}u_\infty y
=u'_\infty\gamma_\infty^{-1}y.
```

Now fix $`i,j\in I_S`$. Apply the Bessel function identity first with $`a=u`$ and $`x=y`$, and then with $`a=u'`$ and $`x=\gamma_\infty^{-1}y`$. The defining coordinate of the transformed kernel is

```math
\begin{aligned}
\mathcal K_{S,\sigma}(u\gamma u'^{-1},u_\infty y)_{i,j}
&=W_{S,\sigma}(u_\infty y)_i\,\overline{W_{S,\sigma}(u'_\infty\gamma_\infty^{-1}y)_j}\\
&=c_u^{-1}W_{S,\sigma}(y)_i\,\overline{c_{u'}^{-1}W_{S,\sigma}(\gamma_\infty^{-1}y)_j}\\
&=c_u^{-1}c_{u'}\,W_{S,\sigma}(y)_i\,\overline{W_{S,\sigma}(\gamma_\infty^{-1}y)_j}\\
&=c_u^{-1}c_{u'}\,\mathcal K_{S,\sigma}(\gamma,y)_{i,j}.
\end{aligned}
```

The third equality uses multiplicativity of complex conjugation and $`\overline{c_{u'}^{-1}}=c_{u'}`$. Scalar multiplication acts coordinatewise, and the Euclidean space vectors are equal because their coordinates agree for every $`(i,j)\in I_S\times I_S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L46-L49)

```lean
lemma besselKernel_besselU_mul {u u'} (a : u ∈ besselU) (a' : u' ∈ besselU) γ y :
  S.besselKernel (u * γ * u'⁻¹) (S.ratToInf u * y) =
  ((S.unipotentChar (S.ratToFin u))⁻¹ * S.unipotentChar (S.ratToFin u')) • S.besselKernel γ y := by
  ext; simp [besselKernel, *, besselFn_ratToInf_mul, unipotentChar, ← inv_eq_conj, field]
```
