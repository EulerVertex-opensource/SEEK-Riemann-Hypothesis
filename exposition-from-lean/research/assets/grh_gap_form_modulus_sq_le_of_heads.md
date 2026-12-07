---
type: lemma
title: "Local theorem for unequal heads: the form modulus is bounded by the self-norm product"
status: draft
source:
  kind: note
depends_on: [grh_form_integrand_one_eq, grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_self_norm_le_self_norm_zero, grh_self_norm_eq_add_succ, grh_floor_weight_ne_zero_and_ne_top, grh_lintegral_stack_measure_mul_left, grh_stack_measure_zero_eq, grh_lintegral_mul_inv_weight_le, grh_weighted_square_invariant_support, grh_weighted_square_sum_invariant_support, grh_upper_pairing_invariant, grh_asc_conv_heisenberg_measure_succ, grh_parseval_heisenberg_measure_of_box, grh_floor_unipotent_superdiag_eq_zero, grh_exists_has_mat_size_of_is_near, grh_head_entries_mem_of_size, grh_lintegral_upper_pairing_sq_le, grh_weyl_elem_mul_left_comm, grh_weyl_elem_succ, grh_floor_weyl_mem_floor_group, grh_mem_unitri_group_of_mem_floor_group, grh_unipotent_below_le_unitri_group, grh_of_floor_group_mul, grh_floor_weight_mul_left, grh_is_near_mul_iff, grh_sub_mem_of_size, grh_has_mat_size_one, grh_measurable_set_is_near, grh_measurable_weighted_square_sum, grh_big_cell_measurable_and_conv_sfinite, grh_level_gauge_measure_sfinite_and_right_invariant]
uses_definitions: [grh_place_2, grh_shape_n, grh_shape_form, grh_split_gram, grh_level_2, grh_bessel_u, grh_is_bessel, grh_group_measure, grh_gauge, grh_is_head, grh_form_modulus, grh_self_norm_product, grh_size_2, grh_form_integrand, grh_form_integrand_one, grh_self_norm, grh_weighted_square, grh_weighted_square_sum, grh_floor_weight, grh_inv_weight, grh_floor_modulus, grh_global_const, grh_upper_pairing, grh_translate_pairing, grh_weyl_elem, grh_weyl_ratio, grh_floor_weyl, grh_stack_measure, grh_desc_conv, grh_asc_conv, grh_floor_measure, grh_heisenberg_measure, grh_is_pairing_kernel, grh_is_near, grh_floor_unipotent, grh_simple_root_sum, grh_bessel_frame, grh_has_mat_size, grh_vecs_of_size, grh_e_star, grh_fi_level, grh_floor_of, grh_floor_values, grh_bessel_index]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.formModulus_sq_le_of_heads"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "421-458"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$, additive character $`\psi`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g`$, box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, and let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Assume that the [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ of $`F`$ is a Haar measure. Let $`I`$ be a finite index set and let $`W\colon G\to\mathbb C^I`$ be a cut Bessel function for $`F`$: $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$, and whenever $`W(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$. Let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$, with size sets $`B_i`$ ($`i\in\mathbb N`$). Let $`j\le\varrho`$, let $`p,q\colon\mathbb N\to A^\times`$ with $`p`$ a [head of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, and let $`x\in C_{\mathrm{pos}}`$. Let $`i\in\mathbb N`$ with $`j=i+1`$, and let $`\xi\in A^\times`$ satisfy $`\xi=g^{-1}\bigl(p(i)^{-1}-q(i)^{-1}\bigr)`$. Then

```math
\mathsf F_j(x;1)^2\le\Bigl(\frac{c}{\mathrm{mod}_A(\xi)}\Bigr)^{|\iota|}\,\mathsf D_j(p,q,W,W;x)
```

in $`[0,\infty]`$, where $`\mathsf F_j(x;1)`$ is the [form modulus](../definitions/grh_form_modulus.md) for $`p,q,W`$ with constant weight $`1`$ and $`\mathsf D_j`$ is the [gauge-normalized self-norm product](../definitions/grh_self_norm_product.md) for $`\Gamma`$.

## Proof

**Step 0 (notation and standing facts).** The unit of $`F`$ is called $`g`$ in the statement. To keep the letter $`g`$ free for group elements, we write $`g_F`$ for it, so $`\xi=g_F^{-1}(p(i)^{-1}-q(i)^{-1})`$. Put $`p_a=p(a)`$, $`q_a=q(a)`$ and $`n=\varrho+1`$. Note $`j=i+1\le\varrho`$, so $`i<\varrho`$. Let $`w=w_{T,i+1}(p)`$ and $`w'=w_{T,i}(p)`$ be the [Weyl elements](../definitions/grh_weyl_elem.md), and $`d=w_{T,i+1}(q)^{-1}w`$ the [Weyl ratio](../definitions/grh_weyl_ratio.md). Put $`k(y,z)=\langle W(y),W(z)\rangle`$ and $`k'(y,z)=\langle W(y),W(dz)\rangle`$, the [translate pairings](../definitions/grh_translate_pairing.md) $`\langle W,W\rangle_1`$ and $`\langle W,W\rangle_d`$. Write $`K_\ell=\mathrm{av}_{\ge\ell}k`$ and $`K'_\ell=\mathrm{av}_{\ge\ell}k'`$ for their [averages over the upper floors](../definitions/grh_upper_pairing.md). We use the following notation.

- $`\theta_\ell`$, $`\eta_\ell`$: the [floor measures](../definitions/grh_floor_measure.md) and [Heisenberg measures](../definitions/grh_heisenberg_measure.md).
- $`\nu_{0,\ell}=\theta_{\ell-1}*\cdots*\theta_0`$: the [descending convolution](../definitions/grh_desc_conv.md).
- $`\eta_{<\ell}=\eta_0*\cdots*\eta_{\ell-1}`$: the [ascending convolution](../definitions/grh_asc_conv.md).
- $`\mathsf m_\ell`$: the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{0,\ell}`$.
- $`\wp_\ell(y,yx)`$: the [floor weight](../definitions/grh_floor_weight.md); $`\check\wp_{\ell,x}`$: the [inverse weight](../definitions/grh_inv_weight.md).
- $`\mathsf A_\ell(\kappa;\cdot)=\mathsf A_\ell(\kappa,x;\cdot)`$ and $`\mathsf b_\ell(\kappa;\cdot)`$: the [weighted square](../definitions/grh_weighted_square.md) and the [weighted square sum](../definitions/grh_weighted_square_sum.md) of a kernel $`\kappa`$.
- $`\mathsf Z_\ell(\kappa)=\mathsf Z_\ell(\kappa;x)=\int^-\mathsf b_\ell(\kappa;g)\,d\nu_{0,\ell}(g)`$: the [self-norm](../definitions/grh_self_norm.md).
- $`\mathrm{mod}^{(a)}`$: the [floor modulus](../definitions/grh_floor_modulus.md), and $`M_\ell(r)=\prod_{a<\ell}\mathrm{mod}^{(a)}(r(a)^{-1})`$ for a sequence of units $`r`$.
- $`C_\Gamma=\Lambda^{10^6n^3}`$: the [global constant](../definitions/grh_global_const.md) of the gauge, so $`\mathsf D_{i+1}(p,q,W,W;x)=M_{i+1}(p)^2C_\Gamma^3\mathsf Z_0(k)\mathsf Z_{i+1}(k')`$ by the definition of the [self-norm product](../definitions/grh_self_norm_product.md).
- $`H_\ell`$, $`Q_\ell`$, $`\mathcal N_{<\ell}`$ and $`\mathcal N_\ell=H_\ell\cap\mathcal N_{<\ell+1}`$: respectively the subgroup fixing the basis below floor $`\ell`$, the subgroup unitriangular on the first $`\ell`$ frame vectors, the block unitriangular subgroup for levels truncated at floor $`\ell`$, and the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md). For $`\mathcal N_{<\ell}`$, retain the original [level](../definitions/grh_fi_level.md) of each basis index of [floor](../definitions/grh_floor_of.md) less than $`\ell`$ and assign level $`\varrho`$ to every other index before imposing block unitriangularity.

All arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$. Every $`\theta_\ell`$ is s-finite by [s-finiteness of floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md), applied to the level $`F`$. The place structure and the Hermitian invertible form $`J_T`$ give s-finiteness of every $`\eta_\ell`$ by [the Heisenberg and convolution facts, part 3](grh_big_cell_measurable_and_conv_sfinite.md). Parts 6–7 of the same result give s-finiteness of the descending and ascending convolutions of these measures, including the upper measures and the stack measures, whose floor factors are themselves convolutions of s-finite measures. The place gives $`A`$ a Polish Borel topology, so $`G`$ with the topology of matrix units is a second-countable Borel group and multiplication is jointly measurable. The kernels in (a) are jointly measurable by the pairing-kernel hypothesis. Their averages are jointly measurable by [measurable parameter integration, part 1](grh_big_cell_measurable_and_conv_sfinite.md), applied to the complex kernels after simultaneous left translation and to the s-finite upper measures.

By the [near-set measurability lemma](grh_measurable_set_is_near.md) for $`F`$, the near set at $`\ell`$ is Borel. Indeed, the entry conditions make $`Q_\ell`$ closed and the box is compact, so $`Q_\ell^{-1}B_{\mathrm{box}}`$ is closed. For a fixed floor $`a<\varrho`$, the triples $`((y,x),\gamma)`$ with $`\gamma`$ in the [floor values](../definitions/grh_floor_values.md) at $`(y,yx)`$ form an open set. In a witness vector, varying the $`e_a^*`$ coordinate preserves the earlier zero coordinates, and the two open ball conditions persist in a neighborhood by continuity. The section volumes are measurable by nonnegative parameter integration against the place's s-finite Haar volume. Fixed powers and finite products give joint measurability of $`(y,x)\mapsto\wp_\ell(y,yx)`$, as in [Claim A of weighted-square measurability](grh_measurable_weighted_square_sum.md).

For fixed $`x`$, $`\check\wp_{\ell,x}`$ is measurable because reciprocation is measurable on $`[0,\infty]`$ and the reciprocal of $`\wp_\ell(y,yx)`$ is restricted by the near-set indicator. The weighted squares are measurable products of floor weights and squared moduli of averaged kernels. The [weighted-square sum lemma](grh_measurable_weighted_square_sum.md) applies to each pairing kernel in (a), giving measurability of the recursive sums by integration against the s-finite floor measures.

We record standing facts (a)–(f).

(a) *Pairing kernels.* By [the self-pairing lemma](grh_is_pairing_kernel_self.md), $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(\ell,1)`$ for every $`\ell\in\mathbb N`$. By [the translate-pairing lemma](grh_is_pairing_kernel_translate_pairing.md), applied with $`W'=W`$ (which is Bessel of frequency $`g_F^{-1}`$, since $`W`$ is cut), $`k'`$ is a pairing kernel for $`(i+1,d)`$. Axiom 5 of a pairing kernel says that $`K_\ell(y,z)\ne0`$ implies that $`y`$ is [near](../definitions/grh_is_near.md) at $`\ell`$, and likewise for $`K'_\ell`$.

(b) *Involuted Weyl element.* By the definition of the Weyl element, $`w_{T,l}(\bar p)=w_{T,l}(p)^{-1}`$ for every $`l`$, where $`\bar p(a)=\overline{p(a)}`$. In particular $`w_{T,i+1}(\bar p)=w^{-1}`$.

(c) *Heads.* For $`\ell\le i+1`$ we have $`\bigl(\prod_{a<\ell}\bar p_a\bigr)^{-1}=\overline{\bigl(\prod_{a<\ell}p_a\bigr)^{-1}}`$, and $`B_1`$ is closed under the involution (gauge axioms). So $`\bar p`$ is a [head](../definitions/grh_is_head.md) of length $`i+1`$. Trivially $`p`$ is a head of length $`i`$. Since $`\mathrm{mod}_A(\bar y)=\mathrm{mod}_A(y)`$ ([place structure](../definitions/grh_place_2.md)) and $`\bar p_a^{-1}=\overline{p_a^{-1}}`$, we get $`M_{i+1}(\bar p)=M_{i+1}(p)`$.

(d) *Invariance of the inverse weight.* Let $`s\in Q_\ell`$. By [the near-set invariance](grh_is_near_mul_iff.md), $`sz`$ is near at $`\ell`$ if and only if $`z`$ is. By [left invariance of floor weights](grh_floor_weight_mul_left.md), $`\wp_\ell(sz,szx)=\wp_\ell(z,zx)`$. Hence $`\check\wp_{\ell,x}(sz)=\check\wp_{\ell,x}(z)`$ for all $`z\in G`$.

(e) *Positivity.* By [the floor-weight lemma](grh_floor_weight_ne_zero_and_ne_top.md), $`0<\wp_\ell(y,yx)<\infty`$ for all $`\ell`$ and $`y`$. So on the near set at $`\ell`$, $`\check\wp_{\ell,x}(z)=\wp_\ell(z,zx)^{-1}\in(0,\infty)`$. Off it, $`\check\wp_{\ell,x}(z)=0`$.

(f) *Group inclusions.* We have $`H_{\ell+1}\subseteq H_\ell`$, directly from the definition. Also $`H_\ell\subseteq Q_\ell`$ ([floor group](grh_mem_unitri_group_of_mem_floor_group.md) in $`Q`$) and $`\mathcal N_{<\ell}\subseteq Q_{l}`$ for all $`\ell,l`$ ([the inclusion lemma](grh_unipotent_below_le_unitri_group.md)).

**Step 1 (the form modulus).** By [the form-integrand identity](grh_form_integrand_one_eq.md) at floor $`i+1`$, for every $`g\in G`$ the [form integrand](../definitions/grh_form_integrand.md) with constant weight $`1`$ equals $`K_{i+1}(g,gx)\,\overline{K'_{i+1}(w^{-1}g,w^{-1}gx)}`$. Taking moduli, the [form modulus](../definitions/grh_form_modulus.md) is

```math
\mathsf F_{i+1}(x;1)=\int_G^- f\,d\mathsf m_{i+1},\qquad f(g)=|K_{i+1}(g,gx)|\,|K'_{i+1}(w^{-1}g,w^{-1}gx)|.
```

**Step 2 (lowering $`\mathsf Z_0(k)`$).** By (a), $`k`$ is a pairing kernel. Since $`i\le n`$, [self-norm monotonicity](grh_self_norm_le_self_norm_zero.md) gives $`\mathsf Z_i(k)\le\mathsf Z_0(k)`$. Since $`i\le\varrho`$, [the self-norm splitting](grh_self_norm_eq_add_succ.md) gives $`\mathsf Z_i(k)=Y+\mathsf Z_{i+1}(k)\ge Y`$, where $`Y:=\int^-\mathsf A_i(k;g)\,d\nu_{0,i+1}(g)`$. Hence $`Y\le\mathsf Z_0(k)`$.

**Step 3 (two majorants and Cauchy–Schwarz).** Define, for $`h\in G`$,

```math
r(h)=\wp_{i+1}(h,hx)\,\check\wp_{i,x}(w'h),\qquad u(h)=\min\bigl(\infty\cdot\check\wp_{i+1,x}(wh),\ r(h)\,|K'_{i+1}(h,hx)|^2\bigr),
```

and put $`U_1(g)=u(w^{-1}g)`$ and $`U_2(g)=\mathsf A_i(k;g)\,\check\wp_{i+1,x}(w_{T,i+1}(\bar p)g)`$. By Step 0, $`f`$, $`r`$, $`u`$, $`U_1`$ and $`U_2`$ are measurable, using group multiplication, absolute values, products and the minimum. *Claim:* $`f(g)^2\le U_1(g)U_2(g)`$ for every $`g`$.

If $`f(g)=0`$ there is nothing to prove. Otherwise $`K_{i+1}(g,gx)\ne0`$ and $`K'_{i+1}(h,hx)\ne0`$ for $`h=w^{-1}g`$, so by (a) both $`g`$ and $`h`$ are near at $`i+1`$. We now evaluate each factor.

- By (b), $`w_{T,i+1}(\bar p)g=h`$. So by (e), $`\check\wp_{i+1,x}(w_{T,i+1}(\bar p)g)=\wp_{i+1}(h,hx)^{-1}`$.
- Since $`wh=g`$ is near at $`i+1`$, (e) gives $`\check\wp_{i+1,x}(wh)\ne0`$. So $`\infty\cdot\check\wp_{i+1,x}(wh)=\infty`$ and $`u(h)=r(h)|K'_{i+1}(h,hx)|^2`$.
- By [the Weyl recursion](grh_weyl_elem_succ.md), $`w=s_i(p_i)w'`$, where $`s_i(p_i)`$ is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`i`$. So $`w'h=w'w'^{-1}s_i(p_i)^{-1}g=s_i(p_i)^{-1}g`$. By [the floor-Weyl lemma](grh_floor_weyl_mem_floor_group.md), $`s_i(p_i)\in H_i`$, hence $`s_i(p_i)^{-1}\in H_i\subseteq Q_i`$ by (f). By (d), $`\check\wp_{i,x}(w'h)=\check\wp_{i,x}(g)`$.
- Since $`1\in H_i`$ and $`1\cdot g`$ is near at $`i+1\ge i`$, [the near-descent lemma](grh_of_floor_group_mul.md) shows that $`g`$ is near at $`i`$. So $`\check\wp_{i,x}(g)=\wp_i(g,gx)^{-1}`$ by (e).
- Finally $`\mathsf A_i(k;g)=\wp_i(g,gx)|K_{i+1}(g,gx)|^2`$.

Multiplying, and cancelling the finite nonzero weights (e),

```math
U_1(g)U_2(g)=\wp_{i+1}(h,hx)\,\wp_i(g,gx)^{-1}|K'_{i+1}(h,hx)|^2\cdot\wp_i(g,gx)|K_{i+1}(g,gx)|^2\,\wp_{i+1}(h,hx)^{-1}=f(g)^2.
```

This proves the claim. The Cauchy–Schwarz inequality for lower integrals of measurable $`[0,\infty]`$-valued functions (Hölder with exponents $`2,2`$), applied to $`f\le\sqrt{U_1U_2}`$, gives

```math
\mathsf F_{i+1}(x;1)^2\le\int_G^-U_1\,d\mathsf m_{i+1}\cdot\int_G^-U_2\,d\mathsf m_{i+1}.\qquad\text{(1)}
```

**Step 4 (the factor $`\int U_2`$).** By [the stack-measure factorization](grh_stack_measure_zero_eq.md), $`\mathsf m_{i+1}=\eta_{< i+1}*\nu_{0,i+1}`$. Apply [the inverse-weight convolution bound](grh_lintegral_mul_inv_weight_le.md) with the following data:

- length $`j=i+1\le\varrho`$ and head $`\bar p`$ of length $`i+1`$ (by (c));
- the position $`x`$ and $`b=i+1`$;
- $`\Phi=\mathsf A_i(k;\cdot)`$ and $`\rho=\nu_{0,i+1}`$.

By [the weighted-square invariance lemma](grh_weighted_square_invariant_support.md), applied to $`k`$ as a pairing kernel for $`(i,1)`$, $`\Phi`$ is left $`Q_{i+1}`$-invariant and vanishes off the near set at $`i+1`$. It is also measurable. Since $`w_{T,i+1}(\bar p)`$ is the Weyl element of the head $`\bar p`$, the integrand is exactly $`\Phi(g)\check\wp_{i+1,x}(w_{T,i+1}(\bar p)g)=U_2(g)`$. By (c),

```math
\int_G^-U_2\,d\mathsf m_{i+1}\le M_{i+1}(\bar p)\,C_\Gamma\,Y=M_{i+1}(p)\,C_\Gamma\,Y.\qquad\text{(2)}
```

**Step 5 (removing the Weyl translate from $`\int U_1`$).** *Claim:* $`u(sh)=u(h)`$ for all $`s\in H_{i+1}`$ and $`h\in G`$. Fix such $`s`$. By (f), $`s\in H_i`$, $`s\in Q_{i+1}`$ and $`s\in Q_i`$. We check each factor of $`u`$.

- [Weyl elements commute with the floor group](grh_weyl_elem_mul_left_comm.md): $`w(sh)=s(wh)`$ (length $`i+1`$, $`s\in H_{i+1}`$). So by (d) with $`s\in Q_{i+1}`$, $`\check\wp_{i+1,x}(wsh)=\check\wp_{i+1,x}(wh)`$.
- Likewise $`w'(sh)=s(w'h)`$ (length $`i`$, $`s\in H_i`$). So by (d) with $`s\in Q_i`$, $`\check\wp_{i,x}(w'sh)=\check\wp_{i,x}(w'h)`$.
- $`\wp_{i+1}(sh,shx)=\wp_{i+1}(h,hx)`$ ([left invariance](grh_floor_weight_mul_left.md), $`s\in Q_{i+1}`$). Together with the previous item, $`r(sh)=r(h)`$.
- By [the invariance of averaged pairing kernels](grh_upper_pairing_invariant.md), applied to $`k'`$ (a pairing kernel for $`(i+1,d)`$) with $`l=i+1`$ and $`s\in Q_{i+1}\cap H_{i+1}`$, we get $`K'_{i+1}(sh,shx)=K'_{i+1}(h,hx)`$.

This proves the claim. Since $`u`$ is measurable, $`i+1\le\varrho+2`$ and the [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ is Haar, [Weyl translation invariance of stack integrals](grh_lintegral_stack_measure_mul_left.md) gives

```math
\int_G^-U_1\,d\mathsf m_{i+1}=\int_G^-u(w^{-1}g)\,d\mathsf m_{i+1}(g)=\int_G^-u\,d\mathsf m_{i+1}.
```

By the factorization of Step 4 and [the ascending recursion](grh_asc_conv_heisenberg_measure_succ.md) $`\eta_{< i+1}=\eta_i*\eta_{< i}`$, associativity of convolution gives $`\mathsf m_{i+1}=\eta_i*\rho'`$ with $`\rho'=\eta_{< i}*\nu_{0,i+1}`$. Convolution is the pushforward of the product measure under multiplication. So Tonelli's theorem gives

```math
\int_G^-u\,d\mathsf m_{i+1}=\int_G^-\Bigl(\int_G^-u(\nu g)\,d\eta_i(\nu)\Bigr)d\rho'(g).\qquad\text{(3)}
```

**Step 6 (Plancherel on the Heisenberg floor $`i`$).** Fix $`g\in G`$. We apply [the Heisenberg Plancherel bound](grh_parseval_heisenberg_measure_of_box.md) with the following data:

- floor $`a=i<\varrho`$, kernel $`k'`$ (a pairing kernel for $`(a+1,d)=(i+1,d)`$ by (a)), and twist $`d`$;
- the units $`\xi_P=-\xi p_i`$ and $`u_P=p_i^{-1}`$, and $`\varepsilon=1`$;
- the constant $`C=r(g)`$, the points $`x_P=g`$ and $`y_P=gx`$, and $`\Phi(\nu)=u(\nu g)`$;
- the size indices $`i_P=99n^2`$ and $`j_P=198n^2+10n+6`$;
- the set $`S`$ of all $`\mu\in\mathcal N_i`$ such that $`p_i\in B_{10n}`$ and there exists $`\tau\in H_{i+1}`$ for which $`\tau w\mu g`$ [has size](../definitions/grh_has_mat_size.md) $`60n^2`$ and $`\tau\mu g`$ has size $`99n^2`$.

We verify its three hypotheses.

*Hypothesis 1.* Let $`\phi(0),\ldots,\phi(\varrho)=e_0,\ldots,e_{\varrho-1},z`$ be the [Bessel frame](../definitions/grh_bessel_frame.md), and let $`\sigma_T(s)=\sum_{b<\varrho}s_{\phi(b),\phi(b+1)}`$ be the [simple root sum](../definitions/grh_simple_root_sum.md). From the definition of the Weyl element, $`w_{T,i+1}(q)^{-1}=w_{T,i+1}(\bar q)`$ sends $`e_a^*\mapsto q_a^{-1}e_a`$ and $`e_a\mapsto\bar q_ae_a^*`$ for $`a\le i`$. Hence $`d`$ is diagonal:

- $`de_a=p_aq_a^{-1}e_a`$ and $`de_a^*=\bar p_a^{-1}\bar q_ae_a^*`$ for $`a\le i`$;
- $`d`$ fixes every other basis vector.

On the frame, $`d`$ acts by the scalars $`\lambda_b=p_bq_b^{-1}`$ for $`b\le i`$ and $`\lambda_b=1`$ for $`i< b\le\varrho`$ (the vector $`\phi(\varrho)=z`$ is fixed). So $`(dsd^{-1})_{\phi(b),\phi(b+1)}=\lambda_b\lambda_{b+1}^{-1}s_{\phi(b),\phi(b+1)}`$. Let $`s\in\mathcal N_i`$. By [the superdiagonal lemma](grh_floor_unipotent_superdiag_eq_zero.md), $`s_{\phi(b),\phi(b+1)}=0`$ for $`b\ne i`$. Hence, with $`\lambda_{i+1}=1`$,

```math
g_F^{-1}\bigl(\sigma_T(dsd^{-1})-\sigma_T(s)\bigr)=g_F^{-1}(p_iq_i^{-1}-1)\,s_{\phi(i),\phi(i+1)}.
```

On the other hand $`\xi_P\sigma_T(s)=-g_F^{-1}(p_i^{-1}-q_i^{-1})p_i\,s_{\phi(i),\phi(i+1)}=g_F^{-1}(p_iq_i^{-1}-1)\,s_{\phi(i),\phi(i+1)}`$. So the two sides agree, and $`s^\varepsilon=s`$.

*Hypothesis 2.* Let $`\nu\in\mathcal N_i`$ with $`u(\nu g)\ne0`$. Then both terms of the minimum are nonzero. From the first, $`\check\wp_{i+1,x}(w\nu g)\ne0`$, so $`w\nu g`$ is near at $`i+1`$. From the second, $`K'_{i+1}(\nu g,\nu gx)\ne0`$, so $`\nu g=w^{-1}(w\nu g)`$ is near at $`i+1`$ by (a). Apply [the size lemma for near elements](grh_exists_has_mat_size_of_is_near.md) to the element $`w\nu g`$, with length $`i+1\le\varrho`$ and head $`p`$. It gives $`\tau\in H_{i+1}`$ such that $`\tau w\nu g`$ has size $`60n^2`$ and $`\tau w^{-1}(w\nu g)=\tau\nu g`$ has size $`99n^2`$.

Next we show $`p_i\in B_{10n}`$. Pick $`\zeta\in Q_{i+1}`$ with $`\zeta w\nu g\in B_{\mathrm{box}}`$. Every element of the box has all entries in $`B_1`$ (gauge axioms), and $`w^{-1}(w\nu g)`$ is near at $`i+1`$. So [the head-entries lemma](grh_head_entries_mem_of_size.md), with $`K=B_{\mathrm{box}}`$, length $`i+1`$, the element $`w\nu g`$, $`s=\zeta`$ and index $`i< i+1`$, gives $`p_i\in B_{10n}`$. Hence $`\nu\in S`$.

For the inequality, $`u(\nu g)\le r(\nu g)|K'_{i+1}(\nu g,\nu gx)|^2`$. We check that $`r(\nu g)=r(g)`$. We have $`\nu\in H_i`$, and $`\nu\in\mathcal N_{< i+1}\subseteq Q_i\cap Q_{i+1}`$ by (f). Commutation of $`w'`$ with $`H_i`$ and (d) give $`\check\wp_{i,x}(w'\nu g)=\check\wp_{i,x}(\nu w'g)=\check\wp_{i,x}(w'g)`$. Left invariance gives $`\wp_{i+1}(\nu g,\nu gx)=\wp_{i+1}(g,gx)`$. So $`\Phi(\nu)\le C\,|K'_{a+1}(\nu^\varepsilon x_P,\nu y_P)|^2`$.

*Hypothesis 3.* Let $`\mu\in S`$, with witness $`\tau\in H_{i+1}`$. Take $`t=\tau`$ and $`q_P=\mu`$. Then $`t\in Q_{i+1}`$ and $`t\in H_i`$ by (f), $`q_P\in\mathcal N_{< i+1}`$ because $`\mu\in\mathcal N_i`$, and $`tq_Px_P=\tau\mu g`$ has size $`99n^2=i_P`$. Now let $`\nu\in S`$, with witness $`\tau'\in H_{i+1}`$, so $`\tau'\nu g`$ has size $`99n^2`$. Take $`\nu'=1\in\mathcal N_{< i}`$.

The index $`e_i^*`$ has floor $`i< i+1`$. By the definition of $`H_{i+1}`$, the $`e_i^*`$ column of $`\tau^{-1}`$ and of $`\tau'^{-1}`$ is the unit vector at $`e_i^*`$. Hence, for every matrix $`X`$, the matrices $`X\tau^{-1}`$, $`X\tau'^{-1}`$ and $`X`$ have the same $`e_i^*`$ column. With $`X=\tau\mu\nu^{-1}`$, the $`e_i^*`$ column of $`t\mu(t\nu)^{-1}-1=X\tau^{-1}-1`$ equals that of $`Z-1`$, where $`Z=(\tau\mu g)(\tau'\nu g)^{-1}=X\tau'^{-1}`$.

Write $`I_{\mathrm{Bessel}}`$ for the full [basis index set](../definitions/grh_bessel_index.md) of $`J_T`$. The size axioms in the [gauge](../definitions/grh_gauge.md) allow sums of at most $`|I_{\mathrm{Bessel}}|+1`$ terms and give both $`J_T`$ and $`J_T^{-1}`$ size $`1`$.

- If $`X`$ has size $`\alpha`$ and $`Y`$ has size $`\beta`$, then $`XY`$ has size $`\alpha+\beta+1`$. Each entry sums the $`|I_{\mathrm{Bessel}}|`$ products indexed by the full basis, each in $`B_{\alpha+\beta}`$.
- If $`y\in G`$ has size $`\alpha`$, then $`y^{-1}=J_T^{-1}y^{\mathrm H}J_T`$ (from $`y^{\mathrm H}J_Ty=J_T`$) has size $`\alpha+4`$. Indeed $`y^{\mathrm H}J_T`$ has size $`\alpha+2`$, and then $`J_T^{-1}(y^{\mathrm H}J_T)`$ has size $`\alpha+4`$.
- If $`X`$ and $`Y`$ have size $`\alpha`$, then $`X-Y`$ has size $`\alpha+1`$, entrywise by [the difference rule](grh_sub_mem_of_size.md).

So $`(\tau'\nu g)^{-1}`$ has size $`99n^2+4`$, $`Z`$ has size $`198n^2+5`$, and, since [the identity has every size](grh_has_mat_size_one.md), $`Z-1`$ has size $`198n^2+6`$. Multiplying by $`u_P^{-1}=p_i\in B_{10n}`$, every entry of $`u_P^{-1}(t\mu(t\nu)^{-1}-1)e_i^*`$ lies in $`B_{10n+198n^2+6}=B_{j_P}`$.

*Conclusion of Step 6.* By the multiplicativity of $`\mathrm{mod}_A`$ and $`\mathrm{mod}_A(-y)=\mathrm{mod}_A(y)`$ ([place structure](../definitions/grh_place_2.md)), $`\mathrm{mod}_A(\xi_Pu_P)=\mathrm{mod}_A(-\xi)=\mathrm{mod}_A(\xi)`$. Put $`E=100n(i_P+j_P+31)=100n(297n^2+10n+37)`$. Then

```math
\int_G^-u(\nu g)\,d\eta_i(\nu)\le r(g)\,L\int_G^-|K'_{i+2}(\sigma g,\sigma gx)|^2\,d\theta_{i+1}(\sigma),\qquad L=\Bigl(\frac{c}{\mathrm{mod}_A(\xi)}\Bigr)^{|\iota|}\mathrm{mod}^{(i)}(p_i^{-1})\,\Lambda^E.
```

**Step 7 (one floor up).** Since $`i+1\le\varrho`$, [the one-floor bound](grh_lintegral_upper_pairing_sq_le.md) at $`l=i+1`$ gives $`\int^-|K'_{i+2}(\sigma g,\sigma(gx))|^2\,d\theta_{i+1}(\sigma)\le\mathsf b_{i+1}(k';g)\,\wp_{i+1}(g,gx)^{-1}`$. In $`[0,\infty]`$ one always has $`\wp\cdot\wp^{-1}\le1`$. Hence

```math
\int_G^-u(\nu g)\,d\eta_i(\nu)\le L\,\mathsf b_{i+1}(k';g)\,\check\wp_{i,x}(w'g)\qquad(g\in G).
```

Integrate against $`\rho'=\eta_{< i}*\nu_{0,i+1}`$, pull out the constant $`L`$, and apply [the inverse-weight convolution bound](grh_lintegral_mul_inv_weight_le.md) with the following data:

- length $`j=i\le\varrho`$ and head $`p`$ of length $`i`$ (by (c)), so the Weyl element is $`w_{T,i}(p)=w'`$;
- the position $`x`$ and $`b=i+1\ge i`$;
- $`\Phi=\mathsf b_{i+1}(k';\cdot)`$ and $`\rho=\nu_{0,i+1}`$.

By [the weighted-square-sum invariance lemma](grh_weighted_square_sum_invariant_support.md), applied to $`k'`$ as a pairing kernel for $`(i+1,d)`$, $`\Phi`$ is left $`Q_{i+1}`$-invariant and vanishes off the near set at $`i+1`$. It is also measurable. With (3) and Step 5, this gives

```math
\int_G^-U_1\,d\mathsf m_{i+1}\le L\,M_i(p)\,C_\Gamma\int_G^-\mathsf b_{i+1}(k';g)\,d\nu_{0,i+1}(g)=L\,M_i(p)\,C_\Gamma\,\mathsf Z_{i+1}(k').\qquad\text{(4)}
```

**Step 8 (constants).** We have $`L\,M_i(p)=(c/\mathrm{mod}_A\xi)^{|\iota|}\Lambda^EM_{i+1}(p)`$, because $`M_{i+1}(p)=M_i(p)\mathrm{mod}^{(i)}(p_i^{-1})`$. Since $`n\ge1`$,

```math
i_P+j_P+31=297n^2+10n+37\le344n^2,\qquad\text{so}\qquad E\le34400n^3\le10^6n^3.
```

Since $`\Lambda\ge2\ge1`$ (gauge), this gives $`\Lambda^E\le\Lambda^{10^6n^3}=C_\Gamma`$.

**Step 9 (assembly).** Combine (1), (4), (2), Step 8 and Step 2 ($`Y\le\mathsf Z_0(k)`$), using monotonicity of multiplication in $`[0,\infty]`$:

```math
\mathsf F_{i+1}(x;1)^2\le\Bigl(\frac{c}{\mathrm{mod}_A\xi}\Bigr)^{|\iota|}C_\Gamma M_{i+1}(p)C_\Gamma\mathsf Z_{i+1}(k')\cdot M_{i+1}(p)C_\Gamma\mathsf Z_0(k)=\Bigl(\frac{c}{\mathrm{mod}_A\xi}\Bigr)^{|\iota|}\mathsf D_{i+1}(p,q,W,W;x).
```

Since $`j=i+1`$, this is the assertion. $`\blacksquare`$

## Formalization

```lean
lemma Gauge.formModulus_sq_le_of_heads {i} (hi : j = i + 1) (h : ξ =
  F.g⁻¹ * ((p i)⁻¹.1 - (q i)⁻¹.1)) :
  F.formModulus j p q W x 1 ^ 2 ≤ (P.c / P.md ξ) ^ card ι * Γ.selfNormProduct j p q W W x :=
```
