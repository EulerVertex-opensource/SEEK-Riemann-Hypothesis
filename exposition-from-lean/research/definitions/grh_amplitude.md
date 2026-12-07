---
type: definition
title: "Archimedean Bessel amplitude for a pair of classes"
status: draft
depends_on: [grh_class_cutoff, grh_rat_to_inf, grh_bessel_kernel, grh_filling_classes, grh_haar_u, grh_class_unip, grh_is_box_partition, grh_bessel_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitude"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "361-362"
  statement_hash: "e56d029b914b"
  proof_hash: "ebf69bc64597"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Fix a shape $`\mathfrak s`$ with $`\varrho`$ hyperbolic planes, a filling datum $`S`$ over $`E`$ of shape $`\mathfrak s`$, with level $`N`$, and a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Take $`c,c'\in \mathcal C_S`$, the [double cosets](grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard unitary form on $`X_0`$, where $`\Gamma_f`$ is the finite adelic image of the rational unitary group and $`K_c`$ is the column level of $`S`$. Take $`\gamma\in G(E)`$, the unitary group over $`E`$ for the form with $`\varrho`$ hyperbolic planes, the identity on $`X_0`$, and coefficient $`-N`$ on $`z`$.

Write $`V_E^\infty`$ for the infinite places of $`E`$ and $`G_\infty=\prod_{v\in V_E^\infty}G_1`$, where $`G_1`$ is the complex unitary group for the same form with coefficient $`-1`$ on $`z`$, with Gram matrix $`J_1`$. Equip $`G_\infty`$ with the product of the compact-dual Haar measures $`\mu_{J_1}`$ (the [Cayley-chart measures](grh_haar_u.md)), denoted by $`\mu_\infty`$. Write $`\gamma_\infty`$ for the [rescaled archimedean image](grh_rat_to_inf.md) of $`\gamma`$, the tuple obtained by diagonal adelic embedding, evaluation at the infinite places, and the prescribed diagonal changes of basis.

For each class $`d`$, the [cutoff](grh_class_cutoff.md) is the pointwise product $`\beta_d=\chi_d\,\omega_d`$ with values in $`[0,\infty]`$. The [counting-measure cutoff](../assets/grh_exists_cutoff_class_unip.md) $`\chi_d`$ is chosen for the frame-fixing subgroup $`\mathsf U_d^0`$ of the [class unipotent group](grh_class_unip.md) $`\mathsf U_d`$. It is measurable and satisfies $`\sum_{u\in\mathsf U_d^0}\chi_d(u_\infty y)=1`$ for every $`y\in G_\infty`$. The factor $`\omega_d`$ is a chosen [box partition](grh_is_box_partition.md) for $`d`$ if one exists, and an arbitrary function otherwise, by item 21 of the [total-function conventions](grh_formalization_conventions.md).

When a box partition exists, both factors are measurable, so $`\beta_d`$ is measurable. Since $`\omega_d(u_\infty y)=\omega_d(y)`$ for $`u\in\mathsf U_d^0`$, the subgroup sum of $`\beta_d(u_\infty y)`$ equals $`\omega_d(y)`$. Over the full group one has $`\sum_{\gamma\in\mathsf U_d}\beta_d(\gamma_\infty y)=1`$. Indeed, for $`a(\gamma)=\chi_d(\gamma_\infty y)`$, the sum of $`a(u\gamma)`$ over $`u\in\mathsf U_d^0`$ is the counting-cutoff sum at $`\gamma_\infty y`$, hence is $`1`$ for every $`\gamma\in\mathsf U_d`$. The box-partition axiom applied to $`a`$ gives the claimed sum. In particular, when $`S`$ is admissible and $`E`$ contains a primitive $`5040`$th root of unity, the [selected weight is a box partition](../assets/grh_is_box_partition_epsilon.md) and the [full-group normalization](../assets/grh_tsum_class_cutoff_eq_one.md) holds for every class.

Let $`I_v`$ be the index set of the local Bessel system $`S_v`$ and $`I=\prod_{v\in V_E^\infty}I_v=I_S`$, the set of [Bessel coordinate tuples](grh_bessel_coord.md). If $`W_{v,\sigma}`$ is the local Bessel function on side $`\sigma`$, put $`W_i(y)=\prod_{v\in V_E^\infty}(W_{v,\sigma}(y_v))_{i_v}`$ for $`i\in I`$. We write $`A_{S,\sigma}(c,c',\gamma)`$ for the amplitude, the following vector in the complex Euclidean space indexed by $`I\times I`$.

```math
A_{S,\sigma}(c,c',\gamma)
=\int_{G_\infty}
\tau\!\left(\beta_c(y)\,\beta_{c'}(\gamma_\infty^{-1}y)\right)
\cdot\left(W_i(y)\,\overline{W_j(\gamma_\infty^{-1}y)}\right)_{(i,j)\in I\times I}
\,d\mu_\infty(y).
```

The matrix of products in the integrand is the [archimedean Bessel kernel](grh_bessel_kernel.md) $`\mathcal K_{S,\sigma}(\gamma,y)`$. The argument $`\gamma_\infty^{-1}y`$ uses componentwise group multiplication. The cutoff factors are multiplied in the extended nonnegative reals before applying the map $`\tau:[0,\infty]\to\mathbb R`$, which keeps finite values and sends $`+\infty`$ to $`0`$. The integral is the vector-valued Bochner integral, with the convention that it equals the zero vector when the integrand is not integrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L361-L362)

```lean
/-- The amplitude of γ over the classes c, c': the integral over G_∞ of β_c(y) β_c'(γ⁻¹y) W(y) ⊗
W(γ⁻¹y)^*. -/
def amplitude := ∫ y,
  (S.classCutoff c y * S.classCutoff c' ((S.ratToInf γ)⁻¹ * y)).toReal • S.besselKernel γ y
```
