---
type: lemma
title: "Schur bound for the squared cut Bessel amplitude"
status: draft
source:
  kind: note
depends_on: [grh_in_cut_of_bessel_kernel_ne_zero, grh_is_box_partition_epsilon, grh_enorm_bessel_kernel, grh_frame_volume_pos, grh_continuous_bessel_size, grh_exists_cutoff_class_unip, grh_is_haar_measure_haar_u]
uses_definitions: [grh_filling_is_admissible, grh_amplitude_abs, grh_schur_integral, grh_rat_to_inf, grh_box_cutoff, grh_class_cutoff, grh_boxed_points, grh_schur_weight, grh_filling_2, grh_filling_classes, grh_bessel_kernel, grh_frame_volume, grh_is_box_partition, grh_frame_box, grh_box_size, grh_in_cut, grh_class_unip0, grh_bessel_system, grh_haar_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeAbs_sq_le"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "131-140"
  statement_hash: "ebf936edd4c2"
  proof_hash: "4cc4a4268806"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`\mathfrak s`$ be a shape. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$. For every $`c,c'\in\mathcal C_S`$ and every $`\gamma\in G_S(E)`$, if $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md), then

```math
A^{\mathrm{abs}}_{S,\mathrm{cut}}(c,c',\gamma)^2\le I^{\mathrm{Sch}}_{c,c'}(\gamma)\,I^{\mathrm{Sch}}_{c',c}(\gamma^{-1}).
```

Here $`\mathcal C_S`$ is the [double coset space](../definitions/grh_filling_classes.md) of the finite adelic unitary group of the standard form on $`X_0`$, with the rational unitary group acting on the left and the column level on the right. The group $`G_S(E)`$ is the unitary group over $`E`$ for the form with $`\varrho`$ hyperbolic pairs, identity on $`X_0`$, and Gram entry $`-N`$ on $`z`$, where $`N`$ is the prime of $`S`$.

The integrals below use the product Haar measure $`\mu`$ on $`G_\infty=\prod_{v\mid\infty}G_1`$, where $`G_1`$ is the complex unitary group of the corresponding form with Gram entry $`-1`$ on $`z`$. Write $`\gamma_\infty`$ for the [tuple of rescaled archimedean images](../definitions/grh_rat_to_inf.md) of $`\gamma`$, $`W_v`$ for the cut Bessel function at $`v`$, and $`K_\gamma(y)=\mathcal K_{S,\mathrm{cut}}(\gamma,y)`$ for the cut [Bessel kernel](../definitions/grh_bessel_kernel.md). Let $`\beta_d`$ be the [class cutoff](../definitions/grh_class_cutoff.md) for $`d`$ and $`\beta_d^0=\mathbf 1_{G_\infty^{\mathrm{box}}}\beta_d`$ its restriction by the indicator of the set $`G_\infty^{\mathrm{box}}`$ of [boxed points](../definitions/grh_boxed_points.md), the [boxed cutoff](../definitions/grh_box_cutoff.md). Write $`\Delta_{\mathrm{fr}}`$ for the [frame volume](../definitions/grh_frame_volume.md) and $`m=|\kappa|+\varrho+1`$. The [absolute amplitude](../definitions/grh_amplitude_abs.md) $`A^{\mathrm{abs}}_{S,\mathrm{cut}}`$ and the [Schur integral](../definitions/grh_schur_integral.md) $`I^{\mathrm{Sch}}`$ are

```math
\begin{aligned}
A^{\mathrm{abs}}_{S,\mathrm{cut}}(c,c',\gamma)&=\int_{G_\infty}\beta_c(y)\beta_{c'}(\gamma_\infty^{-1}y)\,\|K_\gamma(y)\|\,d\mu(y),\\
I^{\mathrm{Sch}}_{c,c'}(\gamma)&=\int_{G_\infty}\beta_c^0(y)\left(\prod_{v\mid\infty}\|W_v(y_v)\|^2\right)\beta_{c'}^0(\gamma_\infty^{-1}y)\prod_{v\mid\infty}\left(\frac{\Delta_{\mathrm{fr}}(y_v)}{\Delta_{\mathrm{fr}}((\gamma_\infty^{-1}y)_v)}\right)^m d\mu(y).
\end{aligned}
```

These are nonnegative integrals in $`[0,\infty]`$, with $`0\cdot\infty=0`$. The volume ratios are formed in $`\mathbb R`$ and then embedded in $`[0,\infty]`$.

## Proof

Fix $`S,c,c',\gamma`$ under the stated hypotheses. For $`y\in G_\infty`$ put $`x=\gamma_\infty^{-1}y`$ and define

```math
\begin{aligned}
P(y)&=\prod_{v\mid\infty}\|W_v(y_v)\|,\\
R(y)&=\prod_{v\mid\infty}\left(\frac{\Delta_{\mathrm{fr}}(y_v)}{\Delta_{\mathrm{fr}}(x_v)}\right)^m,\\
B(y)&=\beta_c^0(y)\beta_{c'}^0(x).
\end{aligned}
```

By the [strict positivity of the frame volume](grh_frame_volume_pos.md), every frame volume in these ratios is a strictly positive real number. Consequently $`R(y)`$ is positive and finite, and the product with all ratios reversed is $`R(y)^{-1}`$. This reciprocal identity also holds after embedding the factors in $`[0,\infty]`$.

Let $`F`$ be the integrand of $`I^{\mathrm{Sch}}_{c,c'}(\gamma)`$ and let $`H`$ be the integrand of $`I^{\mathrm{Sch}}_{c',c}(\gamma^{-1})`$ evaluated at $`x=\gamma_\infty^{-1}y`$. The homomorphism $`\delta\mapsto\delta_\infty`$ sends $`\gamma^{-1}`$ to $`\gamma_\infty^{-1}`$, so the second argument in the weight of the reverse integral is $`\gamma_\infty x=y`$. Thus

```math
F(y)=B(y)P(y)^2R(y),\qquad H(y)=B(y)P(x)^2R(y)^{-1}.
```

[Parts 1 and 3 of the continuity theorem for frame vectors and Bessel size](grh_continuous_bessel_size.md) show that the inverse-frame norms and the Bessel size are continuous on $`G_1`$ for this shape. The frame box is the intersection of the weak sublevel sets of those norms, and the [cut](../definitions/grh_in_cut.md) is a weak sublevel set of the Bessel size, so both are closed. The boxed set $`G_\infty^{\mathrm{box}}`$ is the finite intersection of the inverse images of these two closed sets under the continuous coordinate projections, so it is closed and Borel.

For each class $`d`$, the [frame-fixing subgroup](../definitions/grh_class_unip0.md) lies in the class unipotent group, so the [counting-measure cutoff theorem](grh_exists_cutoff_class_unip.md) supplies the measurable subgroup cutoff chosen in $`\beta_d`$. Admissibility and the primitive-root hypothesis give the [chosen box partition](grh_is_box_partition_epsilon.md), whose measurability is part of the box-partition property. Their product $`\beta_d`$ is measurable, hence its restriction $`\beta_d^0`$ by the Borel indicator is measurable.

The frame volume is continuous on $`G_1`$ because its formula composes matrix inversion, multiplication by fixed matrices, determinant and modulus. The denominators in the ratios are strictly positive, and $`y\mapsto x=\gamma_\infty^{-1}y`$ is continuous. Thus the finite products of powers of the ratios, viewed in $`[0,\infty]`$, are measurable. Each [Schur weight](../definitions/grh_schur_weight.md) multiplies such a product by a boxed cutoff composed with the corresponding continuous left translation. The local [Bessel systems](../definitions/grh_bessel_system.md) give continuous cut maps $`W_v`$, so the finite products of squared norms are measurable. It follows that the Schur integrands and the translated integrand $`H`$ are measurable.

Each factor of $`\mu`$ is the [Cayley-chart measure](../definitions/grh_haar_u.md) for the Gram matrix of $`G_1`$. This matrix exchanges the two vectors of each hyperbolic pair and acts by signs on the middle block, so it is a Hermitian involution. The [left Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md) therefore applies to every factor. Left invariance of their product under $`y\mapsto\gamma_\infty^{-1}y`$ gives

```math
\int_{G_\infty} F\,d\mu=I^{\mathrm{Sch}}_{c,c'}(\gamma),\qquad
\int_{G_\infty} H\,d\mu=I^{\mathrm{Sch}}_{c',c}(\gamma^{-1}).
```

Let $`a(y)=\beta_c(y)\beta_{c'}(x)\|K_\gamma(y)\|`$ be the amplitude integrand. We show that $`a(y)^2\le F(y)H(y)`$ pointwise. If $`a(y)=0`$, this follows from nonnegativity. Suppose $`a(y)\ne0`$. Then the two cutoff values and the kernel are nonzero. Since [a nonzero cut Bessel kernel forces both arguments into the cutoff](grh_in_cut_of_bessel_kernel_ne_zero.md), both $`y_v`$ and $`x_v`$ lie in the cut for $`b`$ at every infinite place $`v`$, where $`b`$ is the real scale of $`S`$. Each class cutoff is the product of a chosen subgroup cutoff and the chosen box-partition function for its class. Hence the box-partition functions for $`c`$ at $`y`$ and for $`c'`$ at $`x`$ are nonzero. Since [Hilbert's epsilon selects a box-partition weight](grh_is_box_partition_epsilon.md), the chosen function is a [box partition](../definitions/grh_is_box_partition.md) for its class, and by the defining property of a box partition, a nonzero box-partition value together with the cut condition at $`v`$ puts the component at $`v`$ in the [frame box](../definitions/grh_frame_box.md) $`\mathrm{Box}(b^{2n^2})`$ of the [box size](../definitions/grh_box_size.md), where $`n=\varrho+1`$. Applying this at every $`v`$ shows that $`y`$ and $`x`$ both belong to $`G_\infty^{\mathrm{box}}`$. The two boxed cutoffs therefore equal the corresponding class cutoffs at these arguments.

By the [factorization of the extended norm of the Bessel kernel](grh_enorm_bessel_kernel.md), the norm of the cut kernel at $`y`$ is $`P(y)P(x)`$. Thus $`a(y)=B(y)P(y)P(x)`$ in the nonzero case, and

```math
F(y)H(y)=B(y)^2P(y)^2P(x)^2=a(y)^2.
```

The cancellation uses $`R(y)R(y)^{-1}=1`$ and only rearranges factors in $`[0,\infty]`$. It requires no division by a cutoff or by a Bessel norm. This proves the pointwise inequality for every $`y`$.

Finally, the Cauchy–Schwarz inequality for lower integrals gives $`(\int a\,d\mu)^2\le(\int F\,d\mu)(\int H\,d\mu)`$ from the almost-everywhere measurability of $`F,H`$ and the pointwise bound. Substituting the three integrals yields the asserted inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/SchurTest.lean#L131-L140)

```lean
lemma amplitudeAbs_sq_le [S.IsAdmissible] : S.amplitudeAbs c c' γ ^ 2 ≤
  S.schurIntegral c c' γ * S.schurIntegral c' c γ⁻¹ := by
  rw [mul_comm, schurIntegral, ← lintegral_mul_left_eq_self _ (S.ratToInf γ⁻¹)]
  apply sq_lintegral_le <;> try fun_prop
  by_contra! ⟨_, n⟩; cases by simpa using n.ne_zero
  simp_all [boxCutoff, classCutoff, boxedPoints, ↓inCut_of_besselKernel_ne_zero ‹_›,
    (isBoxPartition_epsilon c).2, ↓(isBoxPartition_epsilon c').2, enorm_besselKernel, schurWeight,
    sq]; ac_nf at n
  simp [← mul_assoc, ← prod_mul_distrib, ← ofReal_mul, ← mul_pow, field,
    frameVolume_pos, le_of_lt, ne_of_gt] at n
```
