---
type: lemma
title: "Frequency bound for the floor forms of the finite Bessel vector"
status: draft
source:
  kind: note
depends_on: [grh_enorm_floor_form_le, grh_is_cut_bessel_vector, grh_lintegral_shells_le, grh_gap_form_modulus_sq_le_of_heads, grh_gap_form_modulus_sq_le_of_char, grh_is_std_level_gauge, grh_exists_ne_zero_of_pivot_modulus, grh_of_floor_group_mul, grh_minors_mem_of_size, grh_weyl_elem_mul_left_comm, grh_mem_unitri_group_of_mem_bessel_u, grh_one_le_gen_index, grh_is_mul_right_invariant_group_measure, grh_group_measure_box_set_le, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_stack_measure_ne_zero, grh_ae_stack_measure_mem, grh_exists_ne_zero_of_ae]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_n, grh_shape_k, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_floor_modulus, grh_floor_form, grh_form_frame_gram, grh_gen_index_2, grh_denom_index, grh_fin_head_weight, grh_place_2, grh_is_adelic, grh_is_valuation_pair, grh_form_majorant, grh_pivot_modulus, grh_form_modulus, grh_form_integrand, grh_upper_pairing, grh_translate_pairing, grh_weyl_elem, grh_weyl_ratio, grh_gauge, grh_size_2, grh_is_head, grh_is_near, grh_bessel_u, grh_is_bessel, grh_volume_exponent, grh_self_norm_product, grh_head_density, grh_floor_of, grh_floor_measure, grh_upper_measure, grh_stack_measure, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.enorm_floorForm_le"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "349-382"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$, additive character $`\psi`$ and modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)) and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, and $`W_Z(y)_c=\chi_g(ya_c^{-1})`$ with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md). Let $`\mathcal M(Z)=\mathsf M(Z)\,\mathsf M(K_F(g))/v^2\in[0,\infty]`$ be the mass ratio, where $`v=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g)`$ is the product of the [floor moduli](../definitions/grh_floor_modulus.md).

Let $`j,t,K\in\mathbb N`$ with $`j\le\varrho`$, $`t+10^{10}n^4\le k`$ and $`10^{10}n^4\le K`$. Let $`p,q\colon\mathbb N\to A^\times`$, $`\xi\in A^\times`$ and $`\omega\colon G\to\mathbb C`$, and assume one of the following:

- (a) $`\omega(x)=\psi\bigl(\xi\,Z_T(x)_{jj}\bigr)`$ for all $`x\in G`$, where $`Z_T(x)`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md) of the matrix of $`x`$ and $`j`$ is read as an index of the frame $`\{0,\ldots,\varrho\}`$;
- (b) there is $`i\in\mathbb N`$ with $`j=i+1`$, $`\omega\equiv1`$ and $`\xi=g^{-1}\bigl(p_i^{-1}-q_i^{-1}\bigr)`$.

Then, in $`[0,\infty]`$,

```math
\bigl|\mathcal Q_j(p,q;W_Z,\omega)\bigr|
\le\mathcal M(Z)\Bigl(\sqrt{\mathrm{ind}_A(\xi)}^{\,t}\,D_R(\xi)^{-6}\,\Bigl(\frac{2}{\mathrm{mod}_A(g)}\Bigr)^{K}\,\Lambda^{\mathrm{fin}}_K(j,p)\,\Lambda^{\mathrm{fin}}_K(j,q)\Bigr).
```

Here $`\mathcal Q_j`$ is the [floor form](../definitions/grh_floor_form.md) of $`F`$, $`\mathrm{ind}_A`$ is the [generalised index](../definitions/grh_gen_index_2.md), $`D_R(\xi)=[R:\{r\in R:\xi r\in R\}]`$ is the [denominator index](../definitions/grh_denom_index.md), and $`\Lambda^{\mathrm{fin}}_K`$ is the [head weight](../definitions/grh_fin_head_weight.md). The real numbers $`\sqrt{\mathrm{ind}_A(\xi)}`$ and $`\Lambda^{\mathrm{fin}}_K(j,p)\Lambda^{\mathrm{fin}}_K(j,q)`$ are viewed in $`[0,\infty]`$.

## Proof

Arithmetic is in $`[0,\infty]`$, with $`0\cdot\infty=0`$, $`a/b=a\cdot b^{-1}`$, $`0^{-1}=\infty`$, $`\infty^{-1}=0`$, and natural powers with $`a^0=1`$. Write $`W=W_Z`$, $`K_g=K_F(g)`$, $`\mathrm{mod}=\mathrm{mod}_A`$, $`\mathrm{ind}=\mathrm{ind}_A`$, and $`\mu_Z=\mathcal M(Z)=\mathsf M(Z)\mathsf M(K_g)/v^2`$. Let $`\kappa_j=\kappa_j(p,q)`$ be the [head density](../definitions/grh_head_density.md), $`\mathsf F_j(x;\omega)`$ the [form modulus](../definitions/grh_form_modulus.md) for $`p,q,W`$, and $`\mathcal Q^+_j(x)`$ the [form majorant](../definitions/grh_form_majorant.md) for $`p,q`$ and $`W'=W`$. Let $`w_p=w_{T,j}(p)`$ and $`w_q=w_{T,j}(q)`$ be the [Weyl elements](../definitions/grh_weyl_elem.md) and $`d=w_q^{-1}w_p`$. Put $`k_0(u,u')=\langle W(u),W(u')\rangle`$ and $`k_1(u,u')=\langle W(u),W(du')\rangle`$, so that $`k_0=\langle W,W\rangle_1`$ and $`k_1=\langle W,W\rangle_d`$ are the [translate pairings](../definitions/grh_translate_pairing.md). Their [upper averages](../definitions/grh_upper_pairing.md) are $`K_1=\mathrm{av}_{\ge j+1}k_0`$ and $`K_d=\mathrm{av}_{\ge j+1}k_1`$. For $`a\in\mathbb N`$ let $`P_a=\prod_{b< a}p_b`$ and $`Q_a=\prod_{b< a}q_b`$ in $`A^\times`$, with $`P_0=Q_0=1`$.

**Step 0 (standing facts).**

(a) *Modulus and index.* By the [place structure](../definitions/grh_place_2.md), $`\mathrm{mod}`$ is a multiplicative monoid homomorphism $`A\to[0,\infty]`$ with $`\mathrm{mod}(\bar x)=\mathrm{mod}(x)`$. By requirement 3 of an [integral place](../definitions/grh_integral_place.md), $`\mathrm{mod}(x)=\max(\mathrm{ind}(x),0)^{-1}`$. Let $`u\in A^\times`$. Then $`\mathrm{ind}(u)>0`$, since it is the reciprocal of the Haar modulus of multiplication by $`u`$ ([generalised index](../definitions/grh_gen_index_2.md)). Hence $`\mathrm{mod}(u)=\mathrm{ind}(u)^{-1}\in(0,\infty)`$, $`\mathrm{mod}(u^{-1})=\mathrm{mod}(u)^{-1}`$, and

```math
\mathrm{mod}(u)^{-1}=\bigl(\sqrt{\mathrm{ind}(u)}\bigr)^2\qquad\text{in }[0,\infty].
```

The index $`\mathrm{ind}`$ is multiplicative. If moreover $`u\in R`$, then $`\mathrm{ind}(u)\ge1`$ by [the index lower bound](grh_one_le_gen_index.md) ($`R`$ is adelic), so $`\sqrt{\mathrm{ind}(u)}\ge1`$ and $`\mathrm{mod}(u)\le1`$. The subring $`R`$ is stable under the involution (adelic condition). The Plancherel constant is $`c(A)=1`$ (requirement 1). Self-duality (requirement 2) gives $`\psi(a)=\psi(1\cdot a)=1`$ for every $`a\in R`$.

(b) *Level data.* $`F`$ is a [standard level](../definitions/grh_is_std_level.md). Its lattice-level conditions give $`g\in R`$ and $`\bar g=g`$, and its box is $`B_{\mathrm{box}}=\Gamma_{J_T}(1)`$. Write $`C_{\mathrm{pos}}`$ for the set of positions supplied by $`F`$.

(c) *Gauges.* By [the gauges of a standard level](grh_is_std_level_gauge.md), for every $`\alpha'\in A^\times`$ with $`\alpha'\in R`$ and $`\overline{\alpha'}=\alpha'`$ there is a [gauge](../definitions/grh_gauge.md) $`\Gamma_{\alpha'}`$ for $`F`$. Its [size](../definitions/grh_size_2.md) sets are $`B_i^{\alpha'}=\{x\in A:\alpha'^ix\in R\}`$ and its constant is $`\Lambda_{\alpha'}=2/\mathrm{mod}(\alpha')`$. By the definition of a gauge, $`\Lambda_{\alpha'}\ge2`$, every unit $`u`$ with $`u\in B_i^{\alpha'}`$ has $`\mathrm{mod}(u)\le\Lambda_{\alpha'}^i`$, and every matrix entry of every element of $`B_{\mathrm{box}}`$ lies in $`B_1^{\alpha'}`$. Since $`\alpha'\in R`$, $`B_i^{\alpha'}\subseteq B_{i'}^{\alpha'}`$ for $`i\le i'`$ (multiply by $`\alpha'^{i'-i}\in R`$), and $`B_i^{\alpha'}B_{i'}^{\alpha'}\subseteq B_{i+i'}^{\alpha'}`$. For $`\alpha'=1`$ all sets $`B_i^1`$ equal $`R`$.

(d) *Cut property.* By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W`$ is a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`g^{-1}`$, hence bounded and measurable. Moreover, whenever $`W(z)\ne0`$, some $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ has $`uz\in B_{\mathrm{box}}`$. Write $`\mathsf Q_j`$ for the subgroup unitriangular on the first $`j`$ frame vectors, as in the [definition of nearness](../definitions/grh_is_near.md). Since $`\mathsf U\subseteq\mathsf Q_j`$ by [unitriangularity](grh_mem_unitri_group_of_mem_bessel_u.md), $`W(z)\ne0`$ implies that $`z`$ is near at $`j`$.

(e) *The weight.* $`|\omega(x)|\le1`$ for all $`x`$. In case (a), $`|\psi|=1`$; in case (b), $`\omega\equiv1`$.

(f) *Numbers.* $`n=\varrho+1\ge1`$, so $`12+10^8n^4\le10^{10}n^4`$ and $`t+12+10^8n^4\le k`$. The [volume exponent](../definitions/grh_volume_exponent.md) is $`s_F=\max\{0,|\iota|-(3n+1+m+1)\}\le|\iota|`$.

**Claim 1 ($`\mathsf M`$ is a Haar measure).** In the full matrix space $`\mathrm{Mat}_{\mathcal I}(A)`$ on the full index set $`\mathcal I`$, the equation $`x^*J_Tx=J_T`$ defines a closed set by continuity of the conjugate transpose and matrix multiplication. Since $`\det J_T`$ is a unit, taking determinants and cancelling gives $`\overline{\det x}\det x=1`$. Thus every solution is invertible, and the solution set is the matrix image of $`G`$. On this set the inverse matrix is $`J_T^{-1}x^*J_T`$, a continuous function of $`x`$. Hence the map recording both a matrix and its inverse is a continuous graph over the solution set, so the group topology agrees with its matrix subspace topology. The finite matrix space is locally compact and second countable because $`A`$ is locally compact and Polish. Its closed subspace $`G`$ inherits both properties, and multiplication and inversion are continuous, hence measurable. The standard level provides a left Haar measure $`\nu`$ on $`G`$ that is also right invariant; $`\nu`$ is $`\sigma`$-finite. By [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md), $`\mathsf M`$ is right invariant. For this level the [floor measures, part 1](grh_level_gauge_measure_sfinite_and_right_invariant.md) are s-finite, as are the Heisenberg measures by [part 3 of the convolution facts](grh_big_cell_measurable_and_conv_sfinite.md). The product and pushforward of s-finite measures preserve s-finiteness in the convolution defining each stack factor. By part 6 of the same convolution facts their descending convolution $`\mathsf M`$ is s-finite. Let $`K_0=B_{\mathrm{box}}=\Gamma_{J_T}(1)`$. It is compact (level data), open (the entries of $`x`$ and $`x^{-1}`$ lie in the open set $`R`$) and contains $`1`$, so $`0<\nu(K_0)<\infty`$. By [the mass of the box](grh_group_measure_box_set_le.md), $`\mathsf M(K_0)\le1+2^{-n}<\infty`$. For a Borel set $`E\subseteq G`$, compute $`\Phi=\int\!\int\mathbf 1_E(x)\mathbf 1_{K_0}(xy)\,d\nu(y)\,d\mathsf M(x)`$ in two orders (Tonelli). For fixed $`x`$, the inner integral is $`\mathbf 1_E(x)\nu(x^{-1}K_0)=\mathbf 1_E(x)\nu(K_0)`$ by left invariance, so $`\Phi=\mathsf M(E)\nu(K_0)`$. For fixed $`y`$, right invariance of $`\mathsf M`$ gives $`\mathsf M(E\cap K_0y^{-1})=\int\mathbf 1_{K_0}(x)\mathbf 1_E(xy^{-1})\,d\mathsf M(x)`$. Therefore $`\Phi=\int\mathbf 1_{K_0}(x)\,\nu(E^{-1}x)\,d\mathsf M(x)=\mathsf M(K_0)\nu(E^{-1})`$, using right invariance of $`\nu`$. Hence $`\mathsf M=c_H\,\check\nu`$ with $`c_H=\mathsf M(K_0)/\nu(K_0)\in[0,\infty)`$ and $`\check\nu(E)=\nu(E^{-1})`$. The measure $`\check\nu`$ is the image of $`\nu`$ under the homeomorphism $`x\mapsto x^{-1}`$, so it is finite on compacts and positive on nonempty open sets. It is left invariant, since $`\check\nu(xE)=\nu(E^{-1}x^{-1})=\nu(E^{-1})`$. For this level, $`\mathsf M=\mathsf m_{0,\varrho+2}`$ is nonzero by [nonvanishing of the stack measure](grh_stack_measure_ne_zero.md) with starting floor $`0`$ and length $`\varrho+2`$. Thus $`c_H>0`$ and $`\mathsf M`$ is a Haar measure.

**Claim 2 ($`\mathsf F_j(x;\omega)\le\mathcal Q^+_j(x)`$ for every $`x\in G`$).** Write $`\theta_j`$ for the [floor measure](../definitions/grh_floor_measure.md), $`\theta_{\ge j+1}`$ for the [upper measure](../definitions/grh_upper_measure.md), and $`\mathsf m_j=\mathsf m_{0,j}`$ for the [stack measure](../definitions/grh_stack_measure.md). Fix $`x`$ and $`h\in G`$. By the definitions of the [form integrand](../definitions/grh_form_integrand.md) and the form modulus, the integrand of $`\mathsf F_j(x;\omega)`$ at $`h`$ is $`|I(h)|`$, where

```math
I(h)=\int\!\!\int\omega(\sigma\tau^{-1})\,K_1(\sigma h,\sigma hx)\,\overline{K_d(\tau w_p^{-1}h,\tau w_p^{-1}hx)}\,d\theta_j(\tau)\,d\theta_j(\sigma).
```

Put $`a(\sigma)=|K_1(\sigma h,\sigma hx)|`$ and $`b(\tau)=|K_d(\tau w_p^{-1}h,\tau w_p^{-1}hx)|`$, both finite. The upper measure $`\theta_{\ge j+1}`$ is a descending convolution of the s-finite floor measures, so it is s-finite by part 6 of the convolution facts used in Claim 1. The kernel of the parameter integral for $`K_1(\sigma h,\sigma hx)`$ is jointly measurable in the integration variable and $`\sigma`$ because $`W`$ is measurable and multiplication in $`G`$ is continuous. Thus $`a`$ is measurable by [measurability of parameter integrals, part 1](grh_big_cell_measurable_and_conv_sfinite.md). For each application of $`|\int f|\le\int^-|f|`$, if $`f`$ is Bochner integrable, use the triangle inequality and identify the integral of $`|f|`$ with its lower integral. Otherwise the integral on the left is zero by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), and the lower integral on the right is nonnegative, possibly infinite. Applying this twice and using $`|\omega|\le1`$ gives

```math
|I(h)|\le\int^-\!\Bigl(\int^- a(\sigma)b(\tau)\,d\theta_j(\tau)\Bigr)d\theta_j(\sigma)=\int^- a(\sigma)\,C\,d\theta_j(\sigma)=\Bigl(\int^- a\,d\theta_j\Bigr)C,\qquad C=\int^- b\,d\theta_j.
```

The first equality pulls out the finite constant $`a(\sigma)`$; the second pulls out the constant $`C\in[0,\infty]`$, which is allowed because $`a`$ is measurable. By the definition of the [pivot modulus](../definitions/grh_pivot_modulus.md), $`\int^-a\,d\theta_j=|k_0|_j(h,hx)`$ and $`C=|k_1|_j(w_p^{-1}h,w_p^{-1}hx)`$. Integrating over $`h`$ against $`\mathsf m_j`$ gives $`\mathsf F_j(x;\omega)\le\mathcal Q^+_j(x)`$.

**Claim 3 (vanishing majorant).** If $`\mathcal Q^+_j(x)=0`$ for all $`x`$, then by [the modulus bound for the floor form](grh_enorm_floor_form_le.md) and Claim 2, $`|\mathcal Q_j(p,q;W,\omega)|\le\kappa_j\int^-\mathsf F_j\,d\mathsf M\le\kappa_j\int^-0\,d\mathsf M=0`$, and the statement holds. **From now on fix $`x_0\in G`$ with $`\mathcal Q^+_j(x_0)\ne0`$.**

**Claim 4 (near points).** *There are $`y\in G`$ and $`\sigma,\tau\in H_j`$, the subgroup fixing the basis vectors of floor less than $`j`$, with $`W(\sigma y)`$, $`W(\sigma yx_0)`$, $`W(\tau w_p^{-1}y)`$ and $`W(\tau w_q^{-1}yx_0)`$ all nonzero. Consequently $`y`$, $`w_p^{-1}y`$, $`yx_0`$ and $`w_q^{-1}yx_0`$ are near at $`j`$.*

By [almost-everywhere membership for the stack measure](grh_ae_stack_measure_mem.md) with starting floor $`0`$ and length $`j`$, $`\mathsf m_j`$-almost every $`y`$ belongs to $`H_0`$. The lower integral $`\mathcal Q^+_j(x_0)`$ is nonzero, so [nonvanishing on an almost-everywhere predicate](grh_exists_ne_zero_of_ae.md) gives such a $`y`$ at which the integrand is nonzero. Both factors $`|k_0|_j(y,yx_0)`$ and $`|k_1|_j(w_p^{-1}y,w_p^{-1}yx_0)`$ are nonzero. Apply [the nonvanishing of the pivot modulus](grh_exists_ne_zero_of_pivot_modulus.md) with $`l=j`$. For $`k_0`$ it gives $`\sigma\in H_j`$ with $`\langle W(\sigma y),W(\sigma yx_0)\rangle\ne0`$, so $`W(\sigma y)\ne0`$ and $`W(\sigma yx_0)\ne0`$. For $`k_1`$ it gives $`\tau\in H_j`$ with $`\langle W(\tau w_p^{-1}y),W(d\tau w_p^{-1}yx_0)\rangle\ne0`$. By [the commutation of Weyl elements](grh_weyl_elem_mul_left_comm.md) with $`H_j`$ ($`l=j`$, $`s=\tau`$), first with $`w_p`$ and $`g=w_p^{-1}yx_0`$, and then with $`w_q^{-1}`$ and $`g=yx_0`$, we get

```math
d\tau w_p^{-1}yx_0=w_q^{-1}\bigl(w_p(\tau\,w_p^{-1}yx_0)\bigr)=w_q^{-1}(\tau yx_0)=\tau\,w_q^{-1}yx_0 .
```

So $`W(\tau w_p^{-1}y)\ne0`$ and $`W(\tau w_q^{-1}yx_0)\ne0`$. By Step 0(d) the four points $`\sigma y`$, $`\sigma yx_0`$, $`\tau w_p^{-1}y`$ and $`\tau w_q^{-1}yx_0`$ are near at $`j`$. Since $`\sigma,\tau\in H_j`$, [nearness passes](grh_of_floor_group_mul.md) from $`sg`$ to $`g`$ (with $`i=j`$), so $`y`$, $`yx_0`$, $`w_p^{-1}y`$ and $`w_q^{-1}yx_0`$ are near at $`j`$.

**Claim 5 (integral prefixes).** *$`P_l\in R`$ and $`Q_l\in R`$ for every $`l\le j`$.*

Apply [the size bound for partial products](grh_minors_mem_of_size.md) with the size of $`\Gamma_1`$ (all sets equal to $`R`$), the box $`B_{\mathrm{box}}`$ as its subset argument, and $`j\le\varrho`$. The entries of box elements lie in $`B_1^1=R`$ by Step 0(c). For $`p`$, take $`g:=y`$. Since $`y`$ is near at $`j`$, there is $`s\in\mathsf Q_j`$ with $`sy\in B_{\mathrm{box}}`$. Since $`w_p^{-1}y`$ is near at $`j`$, there is $`\eta'\in\mathsf Q_j`$ with $`\eta'(w_p^{-1}y)\in B_{\mathrm{box}}`$. The lemma gives $`P_l\in B^1_{9n}=R`$ for $`l\le j`$. For $`q`$, take $`g:=yx_0`$ and use the nearness of $`yx_0`$ and of $`w_q^{-1}yx_0`$; this gives $`Q_l\in R`$.

**Claim 6 (the products $`\beta,\gamma`$).** Put $`\beta=\prod_{l=0}^{j}P_l`$ and $`\gamma=\prod_{l=0}^{j}Q_l`$ in $`A^\times`$. *Then $`\beta\in R`$, $`\beta P_l^{-1}\in R`$ for $`l\le j`$, $`\beta p_i^{-1}\in R`$ for $`i< j`$, and $`\Lambda^{\mathrm{fin}}_K(j,p)=\sqrt{\mathrm{ind}(\beta)}^{\,K}`$. The same holds for $`\gamma`$, $`Q_l`$, $`q`$.*

By Claim 5 every factor of $`\beta`$ lies in $`R`$, so $`\beta\in R`$ and $`\beta P_l^{-1}=\prod_{l'\le j,\,l'\ne l}P_{l'}\in R`$. For $`i< j`$, $`P_{i+1}=P_ip_i`$, so $`\beta p_i^{-1}=(\beta P_{i+1}^{-1})P_i\in R`$. In the [head weight](../definitions/grh_fin_head_weight.md), $`D_l=\prod_{a\le l}p_a=P_{l+1}`$, and $`P_{l+1}\in R=O`$ for $`l< j`$. Therefore

```math
\Lambda^{\mathrm{fin}}_K(j,p)=\prod_{l=1}^{j}\sqrt{\mathrm{ind}(P_l)}^{\,K}=\Bigl(\sqrt{\textstyle\prod_{l=0}^{j}\mathrm{ind}(P_l)}\Bigr)^{K}=\sqrt{\mathrm{ind}(\beta)}^{\,K}.
```

Here we used $`\mathrm{ind}(P_0)=\mathrm{ind}(1)=1`$, the multiplicativity of $`\mathrm{ind}`$, and the multiplicativity of $`\sqrt{\cdot}`$ on nonnegative reals. The argument for $`q`$ is the same.

**Claim 7 (the gauge of depth $`\alpha`$).** Put $`\alpha=g\,\overline{\beta\gamma}\,\beta\gamma\in A^\times`$, $`\Gamma=\Gamma_\alpha`$, $`B_i=B_i^\alpha`$ and $`\Lambda=\Lambda_\alpha`$. *Then $`\alpha\in R`$ and $`\bar\alpha=\alpha`$. Moreover $`p`$ and $`q`$ are [heads of length](../definitions/grh_is_head.md) $`j`$ for $`\Gamma`$, $`g^{-1}\in B_1`$, $`p_i^{-1}-q_i^{-1}\in B_1`$ for $`i< j`$, and for every $`E\in\mathbb N`$ with $`4E\le K`$,*

```math
\Lambda^E\le\Bigl(\frac{2}{\mathrm{mod}(g)}\Bigr)^K\Lambda^{\mathrm{fin}}_K(j,p)\,\Lambda^{\mathrm{fin}}_K(j,q).
```

We have $`g,\beta,\gamma\in R`$, and $`R`$ is stable under the involution, so $`\alpha\in R`$. Also $`\bar\alpha=\bar g\,\beta\gamma\,\overline{\beta\gamma}=\alpha`$, since $`\bar g=g`$ and $`A`$ is commutative. For $`l\le j`$, $`\alpha P_l^{-1}=g\,\overline{\beta\gamma}\,\gamma\,(\beta P_l^{-1})\in R`$, so $`P_l^{-1}\in B_1`$ and $`p`$ is a head; similarly $`\alpha Q_l^{-1}\in R`$, so $`q`$ is a head. Next, $`\alpha g^{-1}=\overline{\beta\gamma}\beta\gamma\in R`$. For $`i< j`$, $`\alpha p_i^{-1}=g\,\overline{\beta\gamma}\,\gamma\,(\beta p_i^{-1})\in R`$ and $`\alpha q_i^{-1}=g\,\overline{\beta\gamma}\,\beta\,(\gamma q_i^{-1})\in R`$, so $`\alpha(p_i^{-1}-q_i^{-1})\in R`$. For the bound, Step 0(a) gives

```math
\mathrm{mod}(\alpha)^{-1}=\mathrm{mod}(g)^{-1}\bigl(\mathrm{mod}(\beta)^{-1}\bigr)^2\bigl(\mathrm{mod}(\gamma)^{-1}\bigr)^2=\mathrm{mod}(g)^{-1}\sqrt{\mathrm{ind}\beta}^{\,4}\sqrt{\mathrm{ind}\gamma}^{\,4},
```

so $`\Lambda^E=2^E\,(\mathrm{mod}(g)^{-1})^E\sqrt{\mathrm{ind}\beta}^{\,4E}\sqrt{\mathrm{ind}\gamma}^{\,4E}`$. Each base is at least $`1`$: $`2\ge1`$, $`\mathrm{mod}(g)\le1`$ because $`g\in R`$, and $`\sqrt{\mathrm{ind}\beta},\sqrt{\mathrm{ind}\gamma}\ge1`$ because $`\beta,\gamma\in R`$. Each exponent is at most $`K`$ (as $`E\le4E\le K`$). Hence $`\Lambda^E\le2^K(\mathrm{mod}(g)^{-1})^K\sqrt{\mathrm{ind}\beta}^{\,K}\sqrt{\mathrm{ind}\gamma}^{\,K}`$, which is the right-hand side by Claim 6.

**Claim 8 (truncating $`\xi`$).** Put $`\beta_0=\alpha^{200n^2}\in A^\times\cap R`$, and $`\varepsilon(u)=\sqrt{\mathrm{ind}(u)}\in[0,\infty)`$ for $`u\in A^\times`$. *There are $`\eta,w\in A^\times`$ with:*

1. *$`w\in R`$ and $`\xi w\in R`$;*
2. *for every $`x\in C_{\mathrm{pos}}`$, $`\mathsf F_j(x;\omega)^2\le\mathrm{mod}(\eta)^{-|\iota|}\,\mathsf D_j(x)`$, where $`\mathsf D_j(x)=\mathsf D_j(p,q,W,W;x)`$ is the [self-norm product](../definitions/grh_self_norm_product.md) for $`\Gamma`$;*
3. *$`\xi\eta^{-1}\in R`$;*
4. *$`\min(1,\varepsilon(\eta))^2\le\mathrm{mod}(w)\mathrm{mod}(\beta_0^{-1})`$.*

Note that the hypotheses of the two local theorems hold here. $`\mathsf M`$ is Haar (Claim 1); $`W`$ is a cut Bessel function (Step 0(d)); $`\Gamma`$ is a gauge for $`F`$; $`j\le\varrho`$; and $`p`$ is a head for $`\Gamma`$ (Claim 7).

*Case (b):* $`j=i+1`$, $`\omega\equiv1`$ and $`\xi=g^{-1}(p_i^{-1}-q_i^{-1})`$. Take $`\eta=\xi`$ and $`w=\beta_0`$. (1) $`w\in R`$. By Claim 7, $`g^{-1}\in B_1`$ (as $`j\ne0`$) and $`p_i^{-1}-q_i^{-1}\in B_1`$ (as $`i< j`$). So $`\xi\in B_2\subseteq B_{200n^2}`$, that is, $`\xi w=\alpha^{200n^2}\xi\in R`$. (2) This is [the local theorem for unequal heads](grh_gap_form_modulus_sq_le_of_heads.md), with $`c(A)=1`$. (3) $`\xi\eta^{-1}=1\in R`$. (4) $`\min(1,\varepsilon(\eta))^2\le1=\mathrm{mod}(\beta_0)\mathrm{mod}(\beta_0^{-1})`$.

*Case (a):* $`\omega(x)=\psi(\xi Z_T(x)_{jj})`$. The [valuation-pair](../definitions/grh_is_valuation_pair.md) condition, applied to $`(\xi,\beta_0)`$, gives $`e\in R`$ with $`e^2=e`$ and $`R\xi+R\beta_0\subseteq R\delta`$, where $`\delta=\xi-e(\xi-\beta_0)=(1-e)\xi+e\beta_0`$. Since $`e(1-e)=0`$, we get $`\delta\bigl((1-e)\xi^{-1}+e\beta_0^{-1}\bigr)=(1-e)^2+e^2=1`$, so $`\delta\in A^\times`$. Put $`\eta=\delta`$. Write $`\xi=x_1\eta`$ and $`\beta_0=y_1\eta`$ with $`x_1,y_1\in R`$, and put $`w=\eta^{-1}\beta_0=y_1\in R`$. (1) $`w\in R`$, and $`\xi w=x_1\beta_0\in R`$. (3) $`\xi\eta^{-1}=x_1\in R`$. (4) Step 0(a) gives

```math
\min(1,\varepsilon(\eta))^2\le\varepsilon(\eta)^2=\mathrm{mod}(\eta)^{-1}=\mathrm{mod}(\eta^{-1})=\mathrm{mod}(w\beta_0^{-1})=\mathrm{mod}(w)\mathrm{mod}(\beta_0^{-1}).
```

(2) Using $`e^2=e`$ and $`e(1-e)=0`$, we get $`e\xi=x_1e\eta=x_1e\bigl((1-e)\xi+e\beta_0\bigr)=x_1e\beta_0`$. Hence

```math
\eta-\xi=e\beta_0-e\xi=(e-x_1e)\beta_0 .
```

For $`z\in B_{200n^2}`$ we have $`\beta_0z\in R`$, so $`(\eta-\xi)z=(e-x_1e)(\beta_0z)\in R`$. Step 0(a) then gives $`\psi((\eta-\xi)z)=1`$, so $`\psi(\eta z)=\psi(\xi z)\psi((\eta-\xi)z)=\psi(\xi z)`$. Now apply [the local theorem with a character weight](grh_gap_form_modulus_sq_le_of_char.md), with its $`\eta`$ equal to our $`\xi`$ and its $`\xi`$ equal to our $`\eta`$. Its weight $`y\mapsto\psi(\xi Z_T(y)_{jj})`$, with the zero-based frame index $`j`$, is our $`\omega`$. It gives $`\mathsf F_j(x;\omega)^2\le(c(A)/\mathrm{mod}(\eta))^{|\iota|}\mathsf D_j(x)`$ with $`c(A)=1`$.

**Claim 9 (shell bound).** Put $`\varepsilon=\varepsilon(\eta)`$. *Then $`\kappa_j\int^-\mathsf F_j(x;\omega)\,d\mathsf M(x)\le\min(1,\varepsilon)^{t+12}\,\mu_Z\,\Lambda^{10^9n^4}`$.*

Apply [the shell bound](grh_lintegral_shells_le.md) with $`t+12`$ in place of $`t`$, depth $`\alpha`$ ($`\alpha\in A^\times\cap R`$ and $`\bar\alpha=\alpha`$ by Claim 7), $`f=\mathsf F_j(\cdot;\omega)`$ and $`e=\varepsilon`$. Its hypotheses hold:
- $`j\le\varrho`$, and $`t+12+10^8n^4\le k`$ by Step 0(f);
- $`p,q`$ are heads for $`\Gamma`$, and $`g^{-1}\in B_1`$ (Claim 7);
- $`f\le\mathcal Q^+_j`$ by Claim 2;
- if $`\varepsilon<1`$ and $`x\in C_{\mathrm{pos}}`$, then by Claim 8(2) and Step 0(a), $`f(x)^2\le\bigl(\varepsilon^2\bigr)^{|\iota|}\mathsf D_j(x)=\bigl(\varepsilon^{|\iota|}\bigr)^2\mathsf D_j(x)\le\bigl(\varepsilon^{s_F}\bigr)^2\mathsf D_j(x)`$, because $`\varepsilon\le1`$ and $`s_F\le|\iota|`$.

Its conclusion is the claim, since $`\mathsf M(Z)\mathsf M(K_g)/v^2=\mu_Z`$.

**Claim 10 (volume of $`wR`$).** *For $`u\in A^\times`$, $`\mathrm{vol}_A(\{x\in A:ux\in R\})=\mathrm{mod}(u)^{-1}`$. In particular $`\mathrm{vol}_A(wR)=\mathrm{mod}(w)`$.*

Apply the place axiom on volumes to a one-element index set $`I`$ and the $`1\times1`$ matrix $`(u)`$, whose determinant is a unit. The pushforward of $`\mathrm{vol}_A`$ under $`x\mapsto ux`$ is $`\mathrm{mod}(u)^{-1}\mathrm{vol}_A`$; here we identify $`A^I`$ with $`A`$, which preserves measure. Evaluating at the Borel set $`R`$ gives $`\mathrm{vol}_A(\{x:ux\in R\})=\mathrm{mod}(u)^{-1}\mathrm{vol}_A(R)=\mathrm{mod}(u)^{-1}`$. With $`u=w^{-1}`$ we have $`\{x:w^{-1}x\in R\}=wR`$, and its volume is $`\mathrm{mod}(w^{-1})^{-1}=\mathrm{mod}(w)`$.

**Claim 11 (the denominator index).** Let $`H=\{r\in R:\xi r\in R\}`$. *Then $`\mathrm{vol}_A(H)=D_R(\xi)^{-1}`$, and $`\mathrm{mod}(w)\le D_R(\xi)^{-1}`$.*

$`H`$ is an additive subgroup of $`R`$. It is open, being the intersection of the open set $`R`$ with the preimage of $`R`$ under the continuous map $`r\mapsto\xi r`$. The cosets $`r+H`$ with $`r\in R`$ form a disjoint open cover of the compact set $`R`$, so there are finitely many. Their number is $`N=[R:H]`$, with $`1\le N<\infty`$, and $`N=D_R(\xi)`$ by the definition of the [denominator index](../definitions/grh_denom_index.md). Each coset lies in $`R`$ and has volume $`\mathrm{vol}_A(H)`$, by translation invariance of Haar measure. So $`1=\mathrm{vol}_A(R)=N\mathrm{vol}_A(H)`$, and $`\mathrm{vol}_A(H)=N^{-1}`$. Finally, $`wR\subseteq H`$: for $`r\in R`$, $`wr\in R`$ and $`\xi wr\in R`$ by Claim 8(1). With Claim 10, $`\mathrm{mod}(w)=\mathrm{vol}_A(wR)\le\mathrm{vol}_A(H)=D_R(\xi)^{-1}`$.

**Conclusion.** Combine [the modulus bound for the floor form](grh_enorm_floor_form_le.md) with Claim 9 and write $`t+12=t+2\cdot6`$:

```math
|\mathcal Q_j(p,q;W,\omega)|\le\kappa_j\int^-\mathsf F_j\,d\mathsf M\le\mu_Z\,\min(1,\varepsilon)^t\,\bigl(\min(1,\varepsilon)^2\bigr)^6\,\Lambda^{10^9n^4}.
```

We bound the factors one at a time.
- $`\min(1,\varepsilon)^t\le\varepsilon^t=\sqrt{\mathrm{ind}\eta}^{\,t}`$. Since $`\xi\eta^{-1}\in R`$ is a unit (Claim 8(3)), $`\mathrm{ind}(\xi\eta^{-1})\ge1`$, so $`\mathrm{ind}(\xi)=\mathrm{ind}(\xi\eta^{-1})\mathrm{ind}(\eta)\ge\mathrm{ind}(\eta)`$ (as $`\mathrm{ind}\eta>0`$). Hence $`\min(1,\varepsilon)^t\le\sqrt{\mathrm{ind}\xi}^{\,t}`$.
- $`\bigl(\min(1,\varepsilon)^2\bigr)^6\le\mathrm{mod}(w)^6\mathrm{mod}(\beta_0^{-1})^6`$ by Claim 8(4). Here $`\mathrm{mod}(w)\le D_R(\xi)^{-1}`$ by Claim 11. Also $`\beta_0^{-1}\in B_{200n^2}`$, since $`\alpha^{200n^2}\beta_0^{-1}=1\in R`$, so Step 0(c) gives $`\mathrm{mod}(\beta_0^{-1})\le\Lambda^{200n^2}`$.
- Since $`\Lambda\ge1`$ and $`1200n^2+10^9n^4\le2\cdot10^9n^4`$, we get $`\Lambda^{1200n^2}\Lambda^{10^9n^4}\le\Lambda^{2\cdot10^9n^4}`$. As $`4\cdot2\cdot10^9n^4\le10^{10}n^4\le K`$, Claim 7 with $`E=2\cdot10^9n^4`$ gives $`\Lambda^{2\cdot10^9n^4}\le(2/\mathrm{mod}(g))^K\Lambda^{\mathrm{fin}}_K(j,p)\Lambda^{\mathrm{fin}}_K(j,q)`$.

Multiplying these bounds (multiplication in $`[0,\infty]`$ is monotone) gives

```math
|\mathcal Q_j(p,q;W,\omega)|\le\mu_Z\Bigl(\sqrt{\mathrm{ind}_A(\xi)}^{\,t}\,D_R(\xi)^{-6}\Bigl(\frac{2}{\mathrm{mod}_A(g)}\Bigr)^K\Lambda^{\mathrm{fin}}_K(j,p)\,\Lambda^{\mathrm{fin}}_K(j,q)\Bigr).
```

The real numbers $`\sqrt{\mathrm{ind}\xi}`$ and $`\Lambda^{\mathrm{fin}}_K(j,p)\Lambda^{\mathrm{fin}}_K(j,q)`$ are nonnegative, so their images in $`[0,\infty]`$ multiply as reals do. This is the statement. $`\blacksquare`$

## Formalization

```lean
lemma enorm_floorForm_le {ω} (hK : 10 ^ 10 * 𝔰.n ^ 4 ≤ K)
    (H : (ω = fun x ↦ P.ψ (ξ * (T.frameGram x.1.1).diag ⟨j, by lia⟩)) ∨ ∃ i, j = i + 1 ∧ ω = 1 ∧ ξ =
    F.g⁻¹ * ((p i)⁻¹.1 - (q i)⁻¹.1)) : ‖F.floorForm j p q Z.besselVector ω‖ₑ ≤
  Z.massRatio * (.ofReal √(_root_.genIndex ξ.1) ^ t * (denomIndex R ξ.1 : ℝ≥0∞)⁻¹ ^ 6 *
  (2 / P.md F.g) ^ K * .ofReal (finHeadWeight K j p * finHeadWeight K j q)) :=
```
