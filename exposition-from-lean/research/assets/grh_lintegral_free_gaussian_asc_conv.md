---
type: lemma
title: "Normalization of the free Gaussian under ascending Heisenberg convolution"
status: draft
source:
  kind: note
depends_on: [grh_ae_asc_conv_mem_unipotent_below, grh_heisenberg_elem_mul_vec, grh_unipotent_below_mul_vec_apply, lib_lebesgue_linear_change_of_variables, lib_gaussian_integral_complex_symmetric, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_heisenberg_measure, grh_floor_of, grh_heisenberg_elem, grh_asc_conv, grh_free_gaussian, grh_has_gaussian_integral, grh_place_2, grh_wave]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lintegral_freeGaussian_ascConv"
  module: "Lib.DiscreteSeries.Bruhat.ComplexFloorMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean"
  lines: "21-32"
  statement_hash: "e258b71f605a"
  proof_hash: "2fbc5a442bff"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Use the basis indexed by $`[\varrho]\sqcup(\kappa\sqcup\{z\})\sqcup[\varrho]`$, with the two copies of $`b\in[\varrho]`$ denoted by $`e_b`$ and $`e_b^*`$. Here $`[\varrho]=\{0,\ldots,\varrho-1\}`$. Let $`G_1=U(J_1)`$ be the complex unitary group for the Hermitian form $`h(u,w)=u^*J_1w`$ that pairs $`e_b`$ with $`e_b^*`$ by the hyperbolic blocks and has middle block $`\mathrm{diag}(I_\kappa,-1)`$. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}(i)`$ of a basis index is $`b`$ at $`e_b`$ and $`e_b^*`$, $`\varrho`$ at $`z`$, and $`\varrho+1`$ at an index in $`\kappa`$.

For $`a<\varrho`$, set $`I_a=\{i:\mathrm{fl}(i)>a\}`$. For $`v\in\mathbb C^{I_a}`$ and $`t\in\mathbb R`$, extend $`v`$ by zero to the full basis. The complex [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_a`$ is the pushforward of product Lebesgue measure on $`\mathbb C^{I_a}\times\mathbb R`$ by the map $`(v,t)\mapsto \nu_a(v,\mathrm i t)\in G_1`$, where $`\nu_a`$ is the [Heisenberg element](../definitions/grh_heisenberg_elem.md), whose action is

```math
\nu_a(v,\mathrm i t)w=w+w_{e_a^*}v+\left[\left(\mathrm i t-\tfrac12 h(v,v)\right)w_{e_a^*}-h(v,w)\right]e_a.
```

For $`a\ge\varrho`$, set $`\eta_a=\delta_1`$, the unit mass at the group identity. Let $`\mu_j=\eta_0\ast_m\cdots\ast_m\eta_{j-1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md): $`\mu_0=\delta_1`$ and $`\mu_{j+1}=\mu_j\ast_m\eta_j`$, with convolution given by the pushforward under $`(x,y)\mapsto xy`$. For $`g\in G_1`$ define the extended nonnegative function, the [free Gaussian](../definitions/grh_free_gaussian.md),

```math
\mathcal G_l(g)=\exp\!\left(-\pi\sum_{\substack{b\in[\varrho]\\b< l}}\left[\sum_{i:\mathrm{fl}(i)>b}|(ge_b^*)_i|^2+\bigl(\mathrm{Im}(ge_b^*)_{e_b}\bigr)^2\right]\right).
```

For every $`l\in\mathbb N`$ with $`l\le\varrho`$, the nonnegative integral satisfies

```math
\int_{G_1}\mathcal G_l(g)\,d\mu_l(g)=1.
```

## Proof

Equip $`\mathbb C`$ with conjugation and planar Lebesgue measure. For the [place structure](../definitions/grh_place_2.md), take the trace-one element $`\tau=1/2`$, the skew unit $`\delta=\mathrm i/2`$, and the image of real Lebesgue measure under $`t\mapsto\mathrm i t`$ as skew measure. This is Haar measure on the skew line because the map is a continuous additive isomorphism with inverse $`\mathrm{Im}`$. The splitting map $`(s,t)\mapsto\tau\delta^{-1}s+t`$ sends $`(\mathrm i u,\mathrm i v)`$ to $`u+\mathrm i v`$, so it carries the product of the two skew measures to planar Lebesgue measure.

The modulus is $`m(z)=|z|^2`$. For a complex matrix $`M`$ with nonzero determinant, its underlying real map is invertible with determinant $`|\det_{\mathbb C}M|^2`$, so [linear change of variables, part 2](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md) gives the required pushforward factor $`m(\det M)^{-1}`$. Units have full measure since the origin has measure zero. The function $`g(z)=1/|z|`$ off the origin, with $`g(0)=0`$, is locally integrable since its singularity has order $`1<2`$ in the real plane, and $`|g(z)|^2=m(z)^{-1}`$ on units.

Take the continuous unitary [wave character](../definitions/grh_wave.md) $`\psi(z)=e^{z-\bar z}`$ and the kernel $`G(v)=e^{-|v|^2}`$. This kernel is continuous, nonnegative, and equals one at zero. The [Gaussian integral](../library/folland_harmonic_phase_space/assets/lib_gaussian_integral_complex_symmetric.md) on $`\mathbb R^2`$ applies with positive definite matrix $`I_2/\pi`$ and frequency $`(-\mathrm{Im}z,\mathrm{Re}z)/\pi`$. It gives $`\int_{\mathbb C}G(v)\psi(\bar v z)\,dv=\pi e^{-|z|^2}`$. At $`z=0`$ this gives $`\int G=\pi`$, so $`G`$ is integrable and the integral of the absolute value of its transform is $`\pi^2`$, the place constant.

With this choice of $`\tau`$, [the action of a Heisenberg element on a vector](grh_heisenberg_elem_mul_vec.md) gives the displayed formula for $`\nu_a(v,\mathrm i t)`$. The skew measure just constructed therefore identifies the place's floor measure with $`\eta_a`$. The hyperbolic and middle blocks give $`J_1^*=J_1`$ and $`J_1^2=I`$, so this place and form meet the hypotheses of the almost-everywhere support result used below.

Proceed by induction on $`l`$, with the bound $`l\le\varrho`$ as a hypothesis at each stage. For $`l=0`$ the sum is empty, so $`\mathcal G_0=1`$ and its integral against $`\mu_0=\delta_1`$ is $`1`$.

Suppose $`a+1\le\varrho`$. Then $`a<\varrho`$ and $`a\le\varrho`$, so both the coordinate formula for $`\eta_a`$ and the induction hypothesis at $`a`$ apply. By [almost-everywhere membership in the unipotent subgroup](grh_ae_asc_conv_mem_unipotent_below.md), $`x\in\mathcal N_{< a}`$, the block-unipotent subgroup below floor $`a`$, for $`\mu_a`$-almost every $`x`$. Fix such an $`x`$, let $`(v,t)\in\mathbb C^{I_a}\times\mathbb R`$, and write $`\nu=\nu_a(v,\mathrm it)`$. For every $`b< a`$, the $`e_a^*`$ coordinate of $`e_b^*`$ is zero. Also $`h(v,e_b^*)=\overline{v_{e_b}}=0`$, since the hyperbolic block pairs $`e_b^*`$ with $`e_b`$ and $`\mathrm{fl}(e_b)=b< a`$. The action formula gives $`\nu e_b^*=e_b^*`$. Hence the terms in the exponent for floors $`b< a`$ are identical for $`x\nu`$ and $`x`$.

At floor $`a`$ the same pairing gives $`h(v,e_a^*)=0`$, so

```math
w:=\nu e_a^*=e_a^*+v+\left(\mathrm i t-\tfrac12h(v,v)\right)e_a.
```

The coordinates $`w_{e_b^*}`$ vanish for all $`b< a`$. By [coordinate preservation under the subgroup unipotent below a floor](grh_unipotent_below_mul_vec_apply.md), $`(xw)_i=w_i`$ at every index with $`\mathrm{fl}(i)\ge a`$. This includes every $`i\in I_a`$ and the index $`e_a`$. For $`i\in I_a`$, $`w_i=v_i`$, because both $`e_a`$ and $`e_a^*`$ have floor $`a`$. At $`e_a`$, $`\mathrm{Im}w_{e_a}=t`$, since $`v_{e_a}=0`$ and $`h(v,v)`$ is real by Hermitian symmetry of the form. Separating the floor-$`a`$ term in the sum therefore gives

```math
\mathcal G_{a+1}(x\,\nu_a(v,\mathrm it))=\mathcal G_a(x)\exp\!\left(-\pi\left[\sum_{i\in I_a}|v_i|^2+t^2\right]\right).
```

The functions $`\mathcal G_j`$ are continuous, hence Borel measurable, since they are built from matrix coordinates, finite sums, and continuous real operations. For this place and Hermitian invertible form, [parts 3 and 5 of the Bruhat measure and continuity results](grh_big_cell_measurable_and_conv_sfinite.md) give $`s`$-finiteness of each $`\eta_j`$ and continuity of the Heisenberg map. Part 7 then gives $`s`$-finiteness of their ascending convolution $`\mu_a`$. Composing the Heisenberg map with $`(v,t)\mapsto(v,\mathrm i t)`$ gives the continuous coordinate map used here. Thus the reversed order of integration in multiplicative convolution expresses the integral against $`\mu_{a+1}`$ as the iterated integral with $`x`$ integrated against $`\mu_a`$ on the inside and $`y`$ against $`\eta_a`$ on the outside, with integrand $`\mathcal G_{a+1}(xy)`$. The pushforward formula replaces $`y`$ by $`\nu_a(v,\mathrm it)`$. For every $`(v,t)`$ the displayed factorization holds for $`\mu_a`$-almost every $`x`$, so we may substitute it in the inner integral. Pulling out the Gaussian factor, which is constant in $`x`$, and using the induction hypothesis gives

```math
\int_{G_1} \mathcal G_{a+1}(g)\,d\mu_{a+1}(g)=\int_{\mathbb C^{I_a}\times\mathbb R}\exp\!\left(-\pi\left[\sum_{i\in I_a}|v_i|^2+t^2\right]\right)\,d(v,t).
```

The volume on $`\mathbb C`$ is [Gaussian-normalized](../definitions/grh_has_gaussian_integral.md) for $`u\mapsto |u|^2`$ with exponent $`1`$, and the volume on $`\mathbb R`$ for $`t\mapsto t^2`$ with exponent $`1/2`$. The finite product rule for Gaussian normalization, together with the product rule for the sum of the two quadratic functions, gives the exponent $`|I_a|+1/2`$ for the displayed product measure. By the Gaussian normalization at $`\pi`$, the integral is $`1`$. This completes the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexFloorMeasure.lean#L21-L32)

```lean
lemma lintegral_freeGaussian_ascConv {l} (hl : l ≤ 𝔰.ϱ) : ∫⁻ ν : 𝔰.G₁,
  freeGaussian l ν ∂ascConv Place.heisenbergMeasure l = 1 := by
  induction' l with a ih; simp [ascConv, freeGaussian]
  erw [lintegral_mconv_symm, Place.heisenbergMeasure, dite_eq_left, ← volume.map_id, map_prod_map,
    lintegral_map, lintegral_map, lintegral_congr fun x ↦
    lintegral_congr_of_ae_imp ae_ascConv_mem_unipotentBelow fun ν h ↦ ?_, lintegral_lintegral_mul,
    lintegral_gaussian_eq_one, ih (by lia), one_mul]; any_goals fun_prop
  push_cast [freeGaussian, ← mulVec_mulVec, heisenbergElem_mulVec]
  rw [← add_sum_erase (a := ⟨a, hl⟩), mul_add, exp_add, enorm_mul, ← sum_subtype_eq_sum_filter]
  congr! <;> try rw [unipotentBelow_mulVec_apply h]
  all_goals simp_all [Complex.conj_eq_iff_im.1 (star_form IsHermUnit.conjTranspose_eq ..), ne_of_gt,
    inclMatrix_val_mulVec, -mulVec_mulVec, Fin.ext_iff, Nat.lt_of_succ_le] <;> grind [floorOf]
```
