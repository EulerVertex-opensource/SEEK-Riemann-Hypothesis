---
type: lemma
title: "Haar normalization and quotient integration for the complex level"
status: draft
source:
  kind: note
depends_on: [grh_exists_chart_asc_conv_cell_law, grh_desc_conv_floor_measure_succ, grh_asc_conv_heisenberg_measure_succ, grh_stack_measure_zero_eq, grh_asc_conv_heisenberg_measure_eq_bessel_haar, grh_stack_measure_ne_zero, grh_desc_conv_succ, grh_norm_embed_h_mul, grh_le_lintegral_of_gram_section, grh_lintegral_bruhat_coords, grh_measure_preserving_conj_bessel, grh_mem_bessel_u0_iff_apply, grh_bessel_s_le_normalizer_bessel_u0, grh_mem_bessel_s, grh_lift_unitri_mem_bessel_u, grh_to_bessel_h_mem, grh_mem_unitri_group_of_mem_bessel_u, grh_unipotent_of_mem_bessel_u0, grh_frame_gram_inv_mul_mul, grh_frame_gram_weyl_elem_mul, grh_real_frame_gram_cell_chart, grh_cell_chart_mem_2, grh_frame_disc_frame_gram_bessel_u_mul, grh_frame_disc_weyl_elem_mul, grh_mem_open_cell_iff, grh_exists_eq_mul_gram_section_mul, grh_real_frame_gram_mul_invariant, grh_is_open_open_cell, grh_continuous_gram_disc_real, grh_is_mul_right_invariant_group_measure, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_is_haar_measure_haar_u, grh_measure_preserving_haar_u, grh_is_probability_measure_haar_u, grh_is_unimodular_haar_bessel_haar0, grh_is_unimodular_haar_of_free_entries, grh_bessel_s_le_normalizer_bessel_u, grh_injective_free_entries_bessel_u, grh_measure_preserving_free_entries_bessel_haar, grh_differentiable_at_section_matrix]
uses_definitions: [lib_unitary_group_volume, grh_haar_ratio, grh_bessel_quot_measure, grh_desc_conv, grh_asc_conv, grh_cell_law, grh_place_2, grh_has_gaussian_integral, grh_cell_chart_2, grh_cell_density, grh_weyl_law, grh_embed_h, grh_floor_measure, grh_real_frame_gram, grh_lift_unitri, grh_gram_disc_real, grh_real_place_sizes, grh_bessel_haar, grh_heisenberg_measure, grh_upper_measure, grh_group_measure, grh_floor_weyl, grh_bessel_haar0, grh_shape_open_cell, grh_gram_section, grh_open_cell_const, grh_sphere_density, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealPlaceSizes.haarRatio_spec"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "50-111"
  statement_hash: "1a243e65cabe"
  proof_hash: "f420c57cf35d"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$ hyperbolic planes and a finite index set $`\kappa`$ with a distinguished element $`k_0\in\kappa`$. Set $`n=\varrho+1`$, $`k=|\kappa|`$, and $`r=2\varrho+k+1`$. Let $`\rho,b\in\mathbb R`$ and $`s\in\mathbb N`$, and assume the following [numerical size conditions at a real place](../definitions/grh_real_place_sizes.md), with $`r`$ viewed as real in the inequality involving $`\rho`$.

```math
\rho=b^{6n+2},\qquad 8r\le\rho,\qquad k=s+3n+2,\qquad 10^9n^3< s,\qquad n^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

Let $`G_1`$ be the complex unitary group of the form given by the $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and the form of value $`-1`$ on the remaining basis vector $`z`$. Write $`\mathbb P`$ for the specified compact-dual Haar measure on $`G_1`$. Let $`\mathsf U`$ be the subgroup of block upper unitriangular elements for the levels $`i`$ on $`e_{i+1}`$, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on $`e^*_{i+1}`$, for $`0\le i<\varrho`$. Let $`\nu=du_{\mathfrak s}`$ be the [pushforward measure on the Bessel unipotent subgroup](../definitions/grh_bessel_haar.md) $`\mathsf U`$, and write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md). This is the measure $`\beta\,\mathbb P`$ on $`G_1`$ for the chosen measurable cutoff $`\beta`$ satisfying $`\int_{\mathsf U}\beta(ug)\,d\nu(u)=1`$ for every $`g\in G_1`$.

Let $`L_{\mathbb C}`$ be the complex level determined by these conditions. Write $`\theta_i`$ for its [floor measures](../definitions/grh_floor_measure.md) and $`\eta_i`$ for the [Heisenberg measures](../definitions/grh_heisenberg_measure.md) of the complex place. Define the measures $`Q`$ (the [upper measure](../definitions/grh_upper_measure.md) at floor $`0`$) and $`\mathsf M`$ (the [group measure](../definitions/grh_group_measure.md) of $`L_{\mathbb C}`$) on $`G_1`$ and the real volume factor $`V_j`$ (the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md)) by

```math
\begin{aligned}
Q&=\theta_{\ge 0}=\theta_n*\cdots*\theta_0,\\
\mathsf M&=(\eta_n*\theta_n)*\cdots*(\eta_0*\theta_0),\\
V_j&=\mathrm{vol}U(j)=\prod_{0\le i< j}\frac{2\pi^{i+1}}{i!}.
\end{aligned}
```

The empty product in $`V_0`$ is $`1`$. For the specific scalar $`\lambda=\lambda_{\mathrm{Haar}}\in[0,\infty]`$, the [Haar ratio](../definitions/grh_haar_ratio.md) of the complex level, one has $`0<\lambda<\infty`$ and $`\mathsf M=\lambda\,\mathbb P`$. For every measurable $`f\colon G_1\to[0,\infty]`$ satisfying $`f(ug)=f(g)`$ for every $`u\in\mathsf U`$ and every $`g\in G_1`$, one has

```math
\int_{G_1} f(g)\,dQ(g)=\lambda\int_{G_1} f(g)\,d\dot g_{\mathfrak s}.
```

Finally, $`\max(V_k/V_r,0)\,\lambda\le1`$ in $`[0,\infty]`$, where the ratio $`V_k/V_r`$ is taken in $`\mathbb R`$.

## Proof

The full stack $`\mathsf M`$ is [right invariant](grh_is_mul_right_invariant_group_measure.md), applied to the complex level whose split Gram matrix is Hermitian and squares to the identity. Each stack factor $`\eta_i*\theta_i`$ uses an [s-finite floor measure (part 1)](grh_level_gauge_measure_sfinite_and_right_invariant.md) and an s-finite Heisenberg measure. The [Heisenberg and descending convolution instances (parts 3 and 6)](grh_big_cell_measurable_and_conv_sfinite.md) and s-finiteness of the product and its pushforward therefore give s-finiteness of $`\mathsf M`$ and $`Q`$. The Hermitian involution hypothesis also gives the [Cayley-chart Haar property](grh_is_haar_measure_haar_u.md) for $`\mathbb P`$. For right invariance, [two-sided Haar measure preservation](grh_measure_preserving_haar_u.md) applies with the left factor equal to the identity and the right factor in $`G_1`$, which preserves the Gram matrix. Thus the proportionality of right-invariant measures to a Haar measure applies, and the defining choice of $`\lambda`$ gives $`\mathsf M=\lambda\,\mathbb P`$. [The nonvanishing of the stack measure](grh_stack_measure_ne_zero.md) gives $`\mathsf M\ne0`$, so $`\lambda\ne0`$.

Write $`C_i=\omega^{\mathrm{cell}}_i`$ for the [cell law](../definitions/grh_cell_law.md) at floor $`i`$, let $`K=U(X_0)`$ with the specified Cayley-chart measure $`m_K`$, a [probability measure because the form](grh_is_probability_measure_haar_u.md) on $`X_0`$ is the identity, and write $`\iota=\iota_{\mathfrak s,1}\colon K\to G_1`$ for the [embedding](../definitions/grh_embed_h.md). Put $`\mu_H=\iota_*m_K`$ and write $`\bar\nu`$ for the image of $`\nu`$ on $`G_1`$. By the complex-level definitions, $`\theta_\varrho=C_\varrho*\mu_H`$ and $`\theta_n=\mu_H`$. For $`0\le i<\varrho`$, $`C_i=\omega_i`$, the [law of the inverse floor Weyl element](../definitions/grh_weyl_law.md). Indeed, the chart on these floors is the [floor Weyl element](../definitions/grh_floor_weyl.md) $`s_i(c)`$, both laws use its inverse, and the complex modulus is $`|c|^2`$. Its density exponent in $`|c|`$ is $`2(k+1+2(\varrho-i-1))=2(k-1)+4(\varrho-i)`$, using $`k\ge1`$. Consequently $`\theta_i=C_i*\eta_i`$ for $`i<\varrho`$.

For $`0\le l\le n`$, set $`A_l=C_0\ast\cdots\ast C_{l-1}`$ and $`E_l=\eta_0\ast\cdots\ast\eta_{l-1}`$, the [ascending convolutions](../definitions/grh_asc_conv.md). Both are $`\delta_1`$ at $`l=0`$. The cell laws up to floor $`\varrho`$ are s-finite, as measurable pushforwards under the inverse cell charts of planar measures with densities bounded on compact disks, and the [ascending convolution instance (part 7)](grh_big_cell_measurable_and_conv_sfinite.md) applies to both families. Put $`D=\theta_\varrho*\cdots*\theta_0`$. For $`0\le l\le\varrho`$, one has

```math
D=A_l*(\theta_\varrho*\cdots*\theta_l)*E_l.
```

The assertion at $`l=0`$ follows from the identity property of $`\delta_1`$. For the induction step, $`l+1\le\varrho`$ gives $`l<\varrho`$. Apply the [successor formula for descending convolution of floor measures](grh_desc_conv_floor_measure_succ.md) at the complex place with level $`L_{\mathbb C}`$ and $`i=\varrho-l`$. The split Gram matrix $`J_1`$ is Hermitian and satisfies $`J_1^2=I`$, hence is invertible. The descending convolution starting at $`l+1`$ has $`\varrho-l`$ factors and has highest floor $`\varrho`$. With $`C_l=\omega_l`$, the successor formula gives

```math
\theta_\varrho*\cdots*\theta_l
=\bigl(C_l*(\theta_\varrho*\cdots*\theta_{l+1})\bigr)*\eta_l.
```

Substitute this identity in the induction hypothesis and use associativity to group $`A_l*C_l`$ on the left and $`\eta_l*E_l`$ on the right. The ascending convolution recursion gives $`A_l*C_l=A_{l+1}`$, and [the left convolution of the last Heisenberg measure](grh_asc_conv_heisenberg_measure_succ.md) for the same complex place and Hermitian invertible $`J_1`$ gives $`\eta_l*E_l=E_{l+1}`$. This proves the formula by induction. At $`l=\varrho`$, substitute $`\theta_\varrho=C_\varrho*\mu_H`$ and $`E_\varrho=\bar\nu`$ because [the ascending convolution of the Heisenberg measures equals the Bessel Haar measure](grh_asc_conv_heisenberg_measure_eq_bessel_haar.md). Therefore $`D=A_n*\mu_H*\bar\nu`$. Applying the [descending convolution successor identity](grh_desc_conv_succ.md) to the s-finite floor measures gives $`Q=\mu_H*D`$. Since $`\eta_\varrho=\eta_n=\delta_1`$, [the factorization of the stack measure starting at floor zero](grh_stack_measure_zero_eq.md) at length $`n+1`$ gives

```math
\mathsf M=\bar\nu*Q=\bar\nu*\mu_H*A_n*\mu_H*\bar\nu.
```

Set $`a=\max(V_k/V_r,0)`$, which is finite and strictly positive since the volumes $`V_j`$ are positive. Let $`B=\{g\in G_1:\|g\|_{\mathrm{op}}\le2\}`$ and $`F_B=\mathbf1_B`$, viewed as an extended nonnegative function. The ball $`B`$ is compact because it is the intersection of a compact matrix norm ball with the closed locus $`g^*J_1g=J_1`$, where $`J_1`$ is the invertible Gram matrix of $`G_1`$. Thus $`\mathbb P(B)<\infty`$. It contains an open neighborhood of the identity because the norm is continuous and the identity has norm $`1`$, so $`\mathbb P(B)>0`$ by positivity of Haar measure on nonempty open sets. To prove $`a\lambda\le1`$ it suffices to prove $`a\mathsf M(B)\le\mathbb P(B)`$, since $`\mathsf M(B)=\lambda\mathbb P(B)`$ and $`\mathbb P(B)`$ can be canceled in the extended nonnegative reals.

Inversion preserves $`F_B`$ because $`g^{-1}=J_1g^*J_1`$ and the operator norm is unchanged by taking the adjoint or multiplying by the unitary matrix $`J_1`$ on either side. Left multiplication by $`\iota(h)`$ for $`h\in K`$ preserves $`F_B`$ because [left multiplication by an embedded middle-block unitary preserves the norm](grh_norm_embed_h_mul.md). Right multiplication by $`\iota(h)`$ also preserves it, by applying inversion, left multiplication by $`\iota(h)^{-1}`$, and inversion again. Let $`\mathsf U^0`$ be the subgroup of $`\mathsf U`$ fixing the frame $`(e_1,\ldots,e_\varrho,z)`$ pointwise, and let $`\nu_0=du^0_{\mathfrak s}`$ be its [Haar measure](../definitions/grh_bessel_haar0.md). For $`\xi\in G_1`$ set

```math
\Phi(\xi)=\int_{\mathsf U^0}\int_{\mathsf U^0}F_B(u\xi v^{-1})\,d\nu_0(u)\,d\nu_0(v).
```

This is measurable by joint measurability and Tonelli's theorem. For the frame-fixing subgroup, [the stated pushforward](grh_is_unimodular_haar_bessel_haar0.md) $`\nu_0`$ is a $`\sigma`$-finite Haar measure invariant under right translations and inversion (parts 1–3). For any $`q,b_0\in\mathsf U^0`$, the right translations $`u\mapsto uq`$ and $`v\mapsto vb_0^{-1}`$ show that $`\Phi(q\xi b_0)=\Phi(\xi)`$. For $`h\in K`$, $`\Phi`$ is unchanged by left or right multiplication of its argument by $`\iota(h)`$. For the left multiplication, write $`u\iota(h)=\iota(h)(\iota(h)^{-1}u\iota(h))`$ and use invariance of $`F_B`$ and the conjugation change of variable in $`u`$. For the right multiplication, write $`\iota(h)v^{-1}=(\iota(h)v\iota(h)^{-1})^{-1}\iota(h)`$ and change variables in $`v`$. The needed conjugations preserve $`\nu_0`$ because [Bessel conjugation preserves Haar measure](grh_measure_preserving_conj_bessel.md), applied with [the entrywise criterion for membership](grh_mem_bessel_u0_iff_apply.md) in $`\mathsf U^0`$ and [the normalization](grh_bessel_s_le_normalizer_bessel_u0.md) of $`\mathsf U^0`$ by the Bessel subgroup. The conjugating elements $`\iota(h)`$ and the [lifts](../definitions/grh_lift_unitri.md) $`\mathrm{lift}(x)`$ belong to the Bessel subgroup $`\mathsf S`$ in those lemmas by [the description](grh_mem_bessel_s.md) of $`\mathsf S`$, [the inclusion of the middle unitary group](grh_to_bessel_h_mem.md), and [the membership of the unitriangular lift](grh_lift_unitri_mem_bessel_u.md). Inversion of the argument of $`F_B`$ and interchange of $`u`$ and $`v`$ also give $`\Phi(\xi^{-1})=\Phi(\xi)`$.

Let $`X=\mathfrak n_n`$ be the complex space of strictly upper triangular entries, with its Lebesgue measure. For $`x\in X`$ write $`T(x)=I+x`$ for the unitriangular matrix and $`\ell(x)=\mathrm{lift}(x)`$. By the definition of $`du_{\mathfrak s}`$, $`\bar\nu`$ is the pushforward of $`dx\,d\nu_0(u)`$ by $`(x,u)\mapsto u\ell(x)`$. Apply the [free-entry criterion for unimodular Haar measure and a cutoff](grh_is_unimodular_haar_of_free_entries.md) with subgroup $`\mathsf U`$ and prescribed identity entries at positions $`(i,j)`$ where the level of $`j`$ is at most that of $`i`$. Requiring a nonprescribed column level strictly below that of the paired dual vector gives exactly the free positions in the middle block and the later pairs. The [Bessel subgroup normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf U`$, and the required coordinate map on $`\mathsf U`$ is [injective](grh_injective_free_entries_bessel_u.md) and [carries](grh_measure_preserving_free_entries_bessel_haar.md) $`\nu`$ to Lebesgue measure. Thus $`\nu`$ is $`\sigma`$-finite and inversion invariant, and its action on $`G_1`$ admits a cutoff. [The measurable chart for the ascending convolution of cell laws](grh_exists_chart_asc_conv_cell_law.md) gives a measurable $`g\colon\mathbb C^n\to G_1`$ such that $`A_n`$ is the pushforward under $`c\mapsto g(c)^{-1}`$ of the measure with density $`d(c)=\prod_{i=0}^{\varrho}D^{\mathrm{cell}}_i(c_i)`$, a product of [cell densities](../definitions/grh_cell_density.md), with respect to Lebesgue measure. For a tuple with all entries nonzero, $`g(c)`$ is the product of the length-$`\varrho`$ Weyl element with entries $`c_0,\ldots,c_{\varrho-1}`$ and the top chart at $`c_\varrho`$.

Fix $`t,w\in K`$, and for $`c\in\mathbb C^n`$ and $`x,y\in X`$ put

```math
\Xi=\iota(w)^{-1}g(c)\iota(t)^{-1},\qquad \xi=\ell(x)^{-1}\Xi\ell(y).
```

Expand the convolution for $`\mathsf M`$ and use inversion invariance of $`\nu`$ in its first factor. The two outer unipotent factors then give the integrand $`F_B((u\ell(y))^{-1}\iota(t)g(c)^{-1}\iota(w)v\ell(x))`$. Its argument is

```math
(\ell(y)^{-1}u^{-1}\ell(y))\,\xi^{-1}\,(\ell(x)^{-1}v\ell(x)).
```

The two outer factors can be written $`u'`$ and $`(v')^{-1}`$ where the changes to $`u'`$ and $`v'`$ preserve $`\nu_0`$. This uses inversion invariance of $`\nu_0`$ and the conjugation invariance just established for the lifts. After the unipotent integrations the result is $`\Phi(\xi^{-1})=\Phi(\xi)`$. The convolution formula and Tonelli thus give

```math
\mathsf M(B)=\int_K\int_K\int_{\mathbb C^n}d(c)\int_{X\times X}\Phi(\xi)\,d(x,y)\,dc\,dm_K(w)\,dm_K(t).
```

Let $`\mathbb D_{\mathfrak s}`$ be the [open cell](../definitions/grh_shape_open_cell.md), let $`\gamma_Z`$ be the [Gram section](../definitions/grh_gram_section.md), and write $`\mathfrak d_1(Z)`$ for the [real Gram discriminant](../definitions/grh_gram_disc_real.md). Thus $`\mathfrak d_1(Z)=|\det Z|^2-|D_\varrho(Z)|^2`$, where $`D_\varrho`$ is the leading principal minor of order $`\varrho`$, and $`Z\in\mathbb D_{\mathfrak s}`$ exactly when $`\mathfrak d_1(Z)>0`$ by [the characterization of open-cell membership](grh_mem_open_cell_iff.md). If all $`c_i`$ are nonzero and $`|c_\varrho|>1`$, the frame Gram matrix of $`g(c)`$ is $`\mathrm{diag}(c)`$ by [the frame Gram matrix after multiplication by the full Weyl element](grh_frame_gram_weyl_elem_mul.md), [the membership of the cell chart in the floor subgroup](grh_cell_chart_mem_2.md), and [the last frame Gram entry of the top-floor cell chart](grh_real_frame_gram_cell_chart.md). The compact factors in $`\Xi`$ preserve this Gram matrix by [the left and right invariance of the frame Gram matrix](grh_real_frame_gram_mul_invariant.md). Applying [the transformation of the frame Gram matrix under unipotent multiplication](grh_frame_gram_inv_mul_mul.md) and the frame matrix of the unitriangular lift, the frame Gram matrix of $`\xi`$ is therefore

```math
Z=T(x)^*\mathrm{diag}(c)T(y).
```

The full determinant is $`\prod_{i=0}^{\varrho}c_i`$. Since the left triangular factor is lower unitriangular and the right triangular factor is upper unitriangular, the leading block of order $`\varrho`$ is the product of the corresponding leading blocks, with determinant $`\prod_{i<\varrho}c_i`$. Hence

```math
\mathfrak d_1(Z)=\left(\prod_{i<\varrho}|c_i|^2\right)(|c_\varrho|^2-1)>0.
```

By [the factorization through the Gram section on the open cell](grh_exists_eq_mul_gram_section_mul.md), $`\xi`$ is of the form $`q\iota(p)\gamma_Z(b_0\iota(h))^{-1}`$ for $`q,b_0\in\mathsf U^0`$ and $`p,h\in K`$. The invariances of $`\Phi`$ give $`\Phi(\xi)=\Phi(\gamma_Z)`$.

Define $`W(Z)`$ to be $`\max(c_{G,\mathfrak s}\,\mathfrak d_1(Z)^{k-1},0)`$ for $`Z\in\mathbb D_{\mathfrak s}`$, and $`0`$ elsewhere, where $`c_{G,\mathfrak s}`$ is the [open-cell constant](../definitions/grh_open_cell_const.md). The weight is measurable by [the openness of the open cell](grh_is_open_open_cell.md) and [the continuity of the real Gram discriminant](grh_continuous_gram_disc_real.md). Let $`J(c)=\prod_{i=0}^{\varrho}|c_i|^{4(\varrho-i)}`$ be the Jacobian weight in [integration in Bruhat coordinates](grh_lintegral_bruhat_coords.md). For nonzero coordinates and $`|c_\varrho|>1`$, the definitions of the cell density $`D^{\mathrm{cell}}_i`$, the [sphere density](../definitions/grh_sphere_density.md) $`\mathsf s_k`$, and the open-cell constant give $`a\,d(c)=J(c)W(Z)`$. In detail, $`\mathfrak d_1(Z)^{k-1}`$ contributes the powers $`|c_i|^{2(k-1)}`$ for $`i<\varrho`$ and the top power $`(|c_\varrho|^2-1)^{k-1}`$. The weight $`J(c)`$ supplies the remaining powers on the lower floors, and $`c_{G,\mathfrak s}=(V_k/V_r)\,2\pi^k/(k-1)!`$ supplies the constant. When $`|c_\varrho|\le1`$, the top density vanishes because $`k=s+3n+2>1`$. Tuples with a zero coordinate form a finite union of Lebesgue-null coordinate hyperplanes. Consequently, for each $`t,w`$, comparison of the nonnegative integrands gives

```math
\begin{aligned}
&\int_{\mathbb C^n}a\,d(c)\int_{X\times X}\Phi(\xi)\,d(x,y)\,dc\\
&\quad\le\int_{\mathbb C^n}J(c)\int_{X\times X}W(Z)\Phi(\gamma_Z)\,d(x,y)\,dc\\
&\quad=\int_{\mathbb D_{\mathfrak s}}W(Z)\Phi(\gamma_Z)\,dZ.
\end{aligned}
```

Here $`Z=T(x)^*\mathrm{diag}(c)T(y)`$ in the coordinate integral. The equality is integration in Bruhat coordinates applied to the measurable function $`Z\mapsto W(Z)\Phi(\gamma_Z)`$. The Gram section is measurable because its matrix is continuous on the open cell by [differentiability of the section matrix there](grh_differentiable_at_section_matrix.md) and is the constant identity on the Borel complement. Averaging the inequality over the two copies of the probability measure $`m_K`$ bounds $`a\mathsf M(B)`$ by the last integral.

In [the Haar integral lower bound from the Gram-section open cell](grh_le_lintegral_of_gram_section.md) with test function $`F_B`$, the inner integral for a fixed $`p\in K`$ is the $`m_K`$-average over $`h\in K`$ of $`\Phi(\iota(p)\gamma_Z\iota(h)^{-1})`$. By compact-factor invariance and $`m_K(K)=1`$, it equals $`\Phi(\gamma_Z)`$. The bound just proved therefore verifies the premise of that lemma for every $`p\in K`$, with lower bound $`a\mathsf M(B)`$. It follows that $`a\mathsf M(B)\le\int_{G_1}F_B\,d\mathbb P=\mathbb P(B)`$. Canceling $`\mathbb P(B)`$ proves $`a\lambda\le1`$. Since $`a>0`$, this also gives $`\lambda<\infty`$.

Finally, let $`f`$ be measurable and left $`\mathsf U`$-invariant as in the statement. The jointly measurable map $`(g,u)\mapsto ug`$ sends $`Q\otimes\nu`$ to $`\mathsf M`$, by swapping the two factors and applying $`\mathsf M=\bar\nu*Q`$. Since a cutoff exists, the chosen $`\beta`$ has orbit integral one by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). To compare the distributions, test $`f`$ against the indicator of any Borel set in $`[0,\infty]`$. Pulling the integral under $`\beta\mathsf M`$ back to $`Q\otimes\nu`$ gives the integrand $`\beta(ug)\mathbf1_{\{f(g)\in S\}}`$ for that set $`S`$, by left invariance of $`f`$. Both measures in the product are s-finite, so integrating first in $`u`$ gives $`\mathbf1_{\{f(g)\in S\}}`$ by the cutoff identity. This proves equality of the distributions. Identically distributed functions have equal extended nonnegative integrals, so their integrals agree. Since $`\beta \mathsf M=\lambda(\beta\,\mathbb P)=\lambda\,d\dot g_{\mathfrak s}`$, the integral under $`Q`$ is $`\lambda\int_{G_1}f\,d\dot g_{\mathfrak s}`$, as asserted.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexGauge.lean#L50-L111)

```lean
/-- For the level at ℂ, λ = `RealPlaceSizes.haarRatio` has 0 < λ < ∞, 𝖬 = λ·dy, ∫ f d(θ_n ∗ ⋯ ∗ θ₀)
= λ∫_{𝖴\G₁} f for measurable left 𝖴-invariant f ≥ 0, and λ·vol U(k)/vol U(r) ≤ 1, k = |κ|. -/
lemma RealPlaceSizes.haarRatio_spec : (hF.haarRatio ≠ 0 ∧ hF.haarRatio ≠ ∞) ∧
  hF.complexLevel.groupMeasure = hF.haarRatio • ℙ ∧ (∀ f, Measurable f → besselU.FixesLeft f → ∫⁻ g,
  f g ∂hF.complexLevel.upperMeasure 0 = hF.haarRatio * ∫⁻ g, f g ∂besselQuotMeasure) ∧ .ofReal
  (volU 𝔰.k / volU 𝔰.r) * hF.haarRatio ≤ 1 := by
  obtain ⟨s, e : _ = hF.haarRatio • _, _, g, _, eg, ig⟩ := isCompact_U_norm_le (J := 𝔰.J₁) 2,
    (exists_eq_smul_haar volume hF.complexLevel.isMulRightInvariant_groupMeasure).choose_spec,
    hF.k_eq, @exists_chart_ascConv_cellLaw 𝔰 𝔰.n
  have w l : l ≤ 𝔰.ϱ → descConv hF.complexLevel.floorMeasure 0 𝔰.n =
    ascConv cellLaw l ∗ₘ descConv hF.complexLevel.floorMeasure l (𝔰.ϱ - l + 1) ∗ₘ
    ascConv complexPlace.heisenbergMeasure l := l.rec (by simp [ascConv]) fun l ih h ↦ by
    rw [ih, descConv_floorMeasure_succ, ascConv, ascConv_heisenbergMeasure_succ]
    delta cellLaw cellChart cellDensity; simp [Place.weylLaw, mconv_assoc,
      ← pow_mul]; all_goals grind
  have n := by simpa [stackMeasure_zero_eq, ascConv, ascConv_heisenbergMeasure_eq_besselHaar] using
    e
  suffices _ from ⟨⟨(by simp [·, stackMeasure_ne_zero] at e), (by simp [·] at this)⟩, e,
    fun F f j ↦ by simpa using (identDistrib_orbitMeasure_of_unfold (.id _) (.comp ⟨measurable_mul,
    n⟩ (.comp (.prod ⟨by fun_prop, rfl⟩
    (.id _)) measurePreserving_swap)) f measurable_id (j _ ·.2)).lintegral_eq.symm, this⟩
  -- one test function is enough: the indicator f of a ball
  rw [← ENNReal.mul_le_mul_iff_left (measure_sublevel_ne_zero volume) s.measure_ne_top, one_mul,
    ← lintegral_indicator_one s.measurableSet, ← smul_eq_mul, mul_smul,
    ← lintegral_smul_measure, ← n, ← map_inv_eq_self besselHaar, descConv_succ, w _ le_rfl]
  set f := @indicator _ ℝ≥0∞ _ _ 1
  have : Measurable f := by measurability
  have j h k g : f (embedH h * (embedH k * g)⁻¹) = f g := by
    simp [f, indicator, ↓U.norm_inv, ↓norm_embedH_mul, -_root_.mul_inv_rev]
  refine le_lintegral_of_gramSection ‹_› fun k ↦ (lintegral_indicator_le ..).trans' ?_
  erw [← lintegral_bruhat_coords, lintegral_mconv_symm]
  simp [descConv, floorMeasure, ← mconv_assoc, ascConv_heisenbergMeasure_eq_besselHaar, besselHaar,
    ← ascConv.eq_2, ← lintegral_const_mul']
  simp (disch := with_unfolding_all fun_prop) only [ig, lintegral_mconv, lintegral_map]
  refine lintegral_le_const (.of_forall fun t ↦ lintegral_mono_ae
    ((ae_all_iff.2 (ae_eval_ne _ · 0)).mono fun c z ↦ ?_))
  by_cases! h : ‖c (last _)‖ ≤ 1; simp [cellDensity, prod_univ_castSucc, *]
  have D x h b := @(((measurePreserving_conj_bessel mem_besselU0_iff_apply
    besselS_le_normalizer_besselU0 (mem_besselS.2 ⟨_, liftUnitri_mem_besselU x, _, toBesselH_mem h,
    rfl⟩)).mul_left 𝔰.besselHaar₀ ⟨_,
    (besselS_le_normalizer_besselU0 (mem_unitriGroup_of_mem_besselU (liftUnitri_mem_besselU x)) _).1
    (unipotentOf_mem_besselU0 b)⟩).comp (measurePreserving_inv _)).lintegral_comp
  have e := by simpa using eg (.mk0 _ <| z ·)
  have Z γ (v : realFrameGram γ = realFrameGram (g c)) x y :
    realFrameGram ((liftUnitri x)⁻¹ * γ * liftUnitri y) = (unitriMatrix x)ᴴ * Matrix.diagonal
    c * unitriMatrix y := by simp [↓frameGram_inv_mul_mul, ↓frameGram_weylElem_mul,
    realFrameGram_cellChart, cellChart_mem, liftUnitri_mem_besselU, ← init_def, *]
  have B x y := congr($((frameDisc_frameGram_besselU_mul (liftUnitri_mem_besselU x)
    (liftUnitri_mem_besselU y) 1).trans (e ▸ frameDisc_weylElem_mul cellChart_mem 1)).re)
  simp only [Z, realFrameGram_cellChart h, RCLike.star_def, mul_conj'] at B; norm_cast at B
  have o x y := mem_openCell_iff.2 ((B x y).trans_gt (by simpa [-Units.coe_prod]))
  simp [lintegral_const_mul', ← mul_assoc, row, gramDiscReal, B, o]
  gcongr 1; clear * - h
  simp (disch := bound) [cellDensity, prod_univ_castSucc, ENNReal.ofReal_mul', openCellConst,
    pow_add, ← norm_prod, enorm, Finset.prod_pow]; ring; rfl
  erw [@lintegral_lintegral_swap (_ × _)]; gcongr with w
  repeat erw [lintegral_prod]
  gcongr with x; rw [lintegral_lintegral_swap, lintegral_prod]; gcongr 1 with y
  obtain ⟨q, p, b, r, e⟩ := exists_eq_mul_gramSection_mul (o x y) (Z (embedH w⁻¹ * g c * embedH t⁻¹)
    (by simp [realFrameGram_mul_invariant, Subgroup.mem_sup_right]) ..)
  rw [← D y (r * w⁻¹) b]; gcongr 1
  rw [← D x (p * k⁻¹) q]
  simp [← j (r * w⁻¹) (p * k⁻¹) (_ * a.1⁻¹), eq_inv_mul_of_mul_eq e]; group; rfl
  all_goals fun_prop (disch := exact isOpen_openCell.measurableSet)
```
