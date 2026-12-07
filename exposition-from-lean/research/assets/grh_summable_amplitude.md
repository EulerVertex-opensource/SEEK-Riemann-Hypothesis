---
type: lemma
title: "Absolute summability of Bessel amplitudes over a reduction fiber"
status: draft
source:
  kind: note
depends_on: [grh_enorm_amplitude_le, grh_amplitude_abs_lt_top_and_cut_le]
uses_definitions: [grh_terms_over, grh_amplitude, grh_filling_is_admissible, grh_rat_to_fin, grh_rat_to_inf, grh_class_cutoff, grh_amplitude_abs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.summable_amplitude"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "110-111"
  statement_hash: "f1b18c0e931b"
  proof_hash: "9205e9782dfe"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\rho,\kappa,k_0)`$ be a shape, where $`\rho`$ is a natural number, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of shape $`\mathfrak{s}`$ over $`E`$, and fix a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity and that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md).

Write $`G_S(E)`$ for the unitary group over $`E`$ of the form with $`\rho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(1_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`\mathcal C_S`$ be the double-coset set for the standard form on $`\kappa`$, with the rational group acting on the left through its finite adelic image and the column level acting on the right. Write $`\mathsf G_S`$ for the product, over $`i\in\{0,1\}`$ and $`w\in \mathcal P_i`$, of the groups $`\mathrm{GL}_{2\rho+|\kappa|+1}(k_w)`$, where $`\mathcal P_i`$ is the set of chosen places of $`S`$ and $`k_w`$ is the residue field at $`w`$.

For every subset $`T\subseteq G_S(E)`$, every $`c\in\mathcal C_S`$, every $`s\in \mathsf G_S`$, and every $`c'\in\mathcal C_S`$, the family $`(A_{S,\sigma}(c,c',\gamma))_{\gamma\in X}`$ is summable in the complex Euclidean space indexed by $`\mathcal I\times\mathcal I`$, where $`\mathcal I=\prod_{v\mid\infty} I_v`$ and $`I_v`$ is the coordinate set of the Bessel system at $`v`$. Here $`X=T\cap \mathcal T(c,s,c')`$, with $`\mathcal T(c,s,c')`$ the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$. Thus $`X`$ consists of those $`\gamma\in T`$ for which $`h_c^{-1}\gamma_f h_{c'}`$ belongs to the finite adelic lattice stabilizer $`K^{\mathrm{lat}}`$ and has reduction $`s`$, where $`\gamma_f`$ is the [finite adelic image](../definitions/grh_rat_to_fin.md) of $`\gamma`$.

For the [amplitude](../definitions/grh_amplitude.md) $`A_{S,\sigma}(c,c',\gamma)`$, let $`G_\infty=\prod_{v\mid\infty}G_1`$, where $`G_1`$ is the complex unitary group of the form with $`\rho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(1_\kappa,-1)`$. Write $`\gamma_\infty`$ for the [rescaled archimedean image](../definitions/grh_rat_to_inf.md) of $`\gamma`$ and $`\beta_d`$ for the [archimedean cutoff](../definitions/grh_class_cutoff.md) of a class $`d`$. For $`y\in G_\infty`$ and $`i,j\in\mathcal I`$, set $`W_i(y)=\prod_{v\mid\infty}W_{v,\sigma}(y_v)_{i_v}`$ and $`B_\gamma(y)_{i,j}=W_i(y)\overline{W_j(\gamma_\infty^{-1}y)}`$. With $`\mu`$ the product of the specified compact-dual Haar measures, the amplitude is

```math
A_{S,\sigma}(c,c',\gamma)=\int_{G_\infty}\bigl(\beta_c(y)\beta_{c'}(\gamma_\infty^{-1}y)\bigr)_{\mathbb R}\,B_\gamma(y)\,d\mu(y).
```

The subscript $`\mathbb R`$ denotes the conversion from extended nonnegative reals to reals, which sends $`+\infty`$ to $`0`$ and preserves finite values. The Bochner integral is defined to be zero for a nonintegrable integrand.

## Proof

Fix $`T,c,s,c'`$ in the stated order and use the index set $`X`$ above. For each $`\gamma\in X`$, write $`a_\gamma=A^{\mathrm{abs}}_{S,\sigma}(c,c',\gamma)`$ for the [absolute Bessel amplitude](../definitions/grh_amplitude_abs.md). This is the extended nonnegative integral

```math
a_\gamma=\int_{G_\infty}\beta_c(y)\beta_{c'}(\gamma_\infty^{-1}y)\,\|B_\gamma(y)\|\,d\mu(y),
```

where the norm is viewed as an extended nonnegative real. At the fixed $`c'`$, the first part of [the uniform Bessel bounds and absolute convergence of amplitudes](grh_amplitude_abs_lt_top_and_cut_le.md) gives $`\sum_{\gamma\in X}a_\gamma<\infty`$, with the sum taken in $`[0,\infty]`$. The [pointwise bound of the amplitude by its absolute integral](grh_enorm_amplitude_le.md) gives $`\|A_{S,\sigma}(c,c',\gamma)\|\le a_\gamma`$ in the same ordered set. The sum of a nonnegative family in $`[0,\infty]`$ is the supremum of its finite subsums. Applying the pointwise inequality to each finite subsum and taking suprema gives

```math
\sum_{\gamma\in X}\|A_{S,\sigma}(c,c',\gamma)\|
\le \sum_{\gamma\in X}a_\gamma<\infty.
```

This is the absolute-summability criterion. To see the convergence directly, let $`L`$ be the finite real supremum of the finite norm subsums. For any $`\varepsilon>0`$, choose a finite $`F_0\subseteq X`$ whose norm subsum exceeds $`L-\varepsilon/2`$. For any finite $`F\supseteq F_0`$, the norm subsum over $`F\setminus F_0`$ is at most $`L`$ minus the norm subsum over $`F_0`$, hence is less than $`\varepsilon/2`$. The triangle inequality bounds the distance between the vector subsums over any two finite supersets of $`F_0`$ by the sum of their distances from the vector subsum over $`F_0`$. Each of those distances is less than $`\varepsilon/2`$. The net of finite vector subsums is therefore Cauchy, and completeness of the complex Euclidean space gives its convergence. This is summability over $`X`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L110-L111)

```lean
/-- Under the standing hypotheses, for any set T of rational elements, the amplitudes of the
terms of T over (c, s, c') form a summable family. -/
lemma summable_amplitude : Summable fun γ : ↥(T ∩ S.termsOver c s c') ↦ S.amplitude c c' γ :=
  .of_enorm (ne_of_lt (by grw [enorm_amplitude_le, ((amplitudeAbs_lt_top_and_cut_le ..).1 _).2]))
```
