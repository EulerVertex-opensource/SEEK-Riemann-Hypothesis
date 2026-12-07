---
type: lemma
title: "Phase sums of a block are dominated by the top kernel"
status: draft
source:
  kind: note
depends_on: [grh_principal_level_eq_unitary_level, grh_mem_unitary_level_iff, grh_floor_group_zero, grh_stack_measure_mconv_dirac, grh_group_measure_box_set_le, grh_md_eval_places_rpow_half, grh_stack_measure_ne_zero, grh_map_split_gram_lat_middle, grh_mem_lat_stabilizer_iff, grh_ae_asc_conv_mem_unipotent_below, grh_asc_conv_heisenberg_measure_invariant, grh_asc_conv_unitary_level, grh_mem_unitary_level_of_bessel_u_mul, grh_mem_unitri_group_of_mem_bessel_u, grh_mem_bessel_s, grh_floor_form_top_eq_integral, grh_is_cut_bessel_vector, grh_measure_preserving_orbit_point, grh_ae_floor_measure_mem, grh_frame_gram_diag_mul, grh_term_position_floor_group_spec, grh_of_size_bounds, grh_siegel_sum_le_lintegral_quadric, grh_eventually_sum_packets_le_energy, grh_inv_mul_mem_of_orbit_point_eq, grh_unitri_group_inf_floor_group_last, grh_mem_unitri_group_of_mem_floor_group, grh_eq_and_mem_class_unip_of_bessel_s, grh_unipotent_below_eq_bessel_u, grh_eq_one_of_mem_floor_group_inf, grh_correlation_smul_eq_coset_amplitude, grh_floor_group_apply]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_g_idele, grh_lat_basis, grh_is_filling_level, grh_level_2, grh_filling_classes, grh_filling_g_2, grh_frame_products, grh_term_position, grh_pad_tuple, grh_coset_amplitude, grh_weyl_elem, grh_bessel_correlation, grh_bessel_fn, grh_rat_to_inf, grh_head_density, grh_packet_const, grh_shape_k, grh_is_std_level, grh_group_measure, grh_integral_place_phase, grh_tail_vector, grh_siegel_const, grh_unip_order, grh_heisenberg_measure, grh_floor_measure, grh_stack_measure, grh_bessel_u, grh_floor_modulus, grh_semilocal_field, grh_reduced_image, grh_asc_conv, grh_trace_one_2, grh_rat_gram, grh_rat_to_places]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.sum_blocks_le_topKernel"
  module: "New.Filling.FiniteSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FiniteSystem.lean"
  lines: "156-223"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) for $`E`$ and a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, with prime $`N`$, real number $`b`$, classes $`\mathcal C_S`$ ([double cosets](../definitions/grh_filling_classes.md)), rational [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$, reduction $`\mathrm{red}`$ at the chosen places, [Bessel functions](../definitions/grh_bessel_fn.md) $`W_S`$ and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)). Let $`T`$ be a finite set of finite places of $`E`$, stable under conjugation, such that the [idele](../definitions/grh_g_idele.md) $`g^{-1}`$ lies in the ring $`\mathbb A_{E,f}^{\mathrm{int},T}`$ of finite adeles integral away from $`T`$, the [lattice basis](../definitions/grh_lat_basis.md) $`B^{\mathrm{lat}}`$ lies in $`\mathrm{GL}(\mathbb A_{E,f}^{\mathrm{int},T})`$, and $`N^{-1}`$ is integral away from $`T`$. Let $`A=\prod_{w\in T}E_w`$ be the product of the completions at $`T`$, with a fixed integral place structure, let $`F`$ be a [level](../definitions/grh_level_2.md) over $`A`$ that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$, let $`\pi`$ be a side (full or cut), and let $`Z`$ be an intermediate group of $`F`$: a subgroup of the unitary group with $`K(g)\le Z\le K`$, where $`K(g)`$ is the principal congruence subgroup of $`F`$ and $`K`$ the integral unitary group. <!-- lean-cleanup: unsure -->

Let $`T_0\subseteq E^\times`$ be finite, let $`j`$ be a finite index set with an element $`i_0\in j`$, and let $`c,c'\colon j\to\mathcal C_S`$, $`\gamma\colon j\to G_S(E)`$, $`n\colon j\to K^{\mathrm{lat}}`$ (the integral lattice stabilizer) and $`t\in E^\times`$. Assume:

- the map $`i\mapsto(c_i,c'_i,\mathrm{red}(n_i),\gamma_i)`$ is injective;
- each $`\gamma_i`$ fixes all $`e_a`$ and $`e_a^*`$ ($`a<\varrho`$), and its [frame product](../definitions/grh_frame_products.md) $`Z_S(\gamma_i)`$ satisfies $`Z_S(\gamma_i)_{\varrho\varrho}=t`$;
- $`N^2<|\Phi_v(t)|^2`$ for every infinite place $`v`$;
- for every $`i`$, the restriction $`(n_i)_T`$ lies in $`Z`$, and the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c_i,c'_i,\gamma_i)`$ is integral outside $`T`$.

For $`p\colon\{0,\dots,\varrho-1\}\to T_0`$ let $`a(p)=(p,t,1,1,\dots)`$ be the [padded tuple](../definitions/grh_pad_tuple.md) and $`\omega(p)=\iota_T\circ a(p)`$, with $`\iota_T\colon E\to A`$ the diagonal map; let $`w_\varrho(a(p))`$ be the [Weyl element](../definitions/grh_weyl_elem.md). Let $`r\in\mathbb R`$, $`\rho\colon T_0^{\{0,\dots,\varrho-1\}}\to\mathbb R`$ and a complex matrix $`R`$ indexed by such tuples $`p`$ be given, and put
```math
y_i=r^2\Bigl\|\sum_pA^{\mathrm{cos}}_{S,T,\pi}\bigl(c_i,\mathrm{red}(n_i),c'_i,w_\varrho(a(p))\gamma_i\bigr)\Bigr\|^2,\qquad \mathsf G=\Bigl(\prod_v\bigl(|\Phi_v(t)|^2-N^2\bigr)\Bigr)^{k-1},
```
with $`A^{\mathrm{cos}}`$ the [coset amplitude](../definitions/grh_coset_amplitude.md). Assume moreover that for every $`i`$, $`R`$ is the Gram matrix of the vectors $`\rho(p)\,\mathcal C\bigl(W_S,(w_\varrho(a(p))\gamma_i)_\infty\bigr)`$, where $`\mathcal C`$ is the [Bessel correlation](../definitions/grh_bessel_correlation.md) and $`(\cdot)_\infty`$ the [archimedean image](../definitions/grh_rat_to_inf.md); that $`\rho(p)\,\kappa_\varrho(\omega(p),1)=r\sqrt{\mathsf G}`$ for every $`p`$, where $`\kappa_\varrho`$ is the [head density](../definitions/grh_head_density.md) of $`F`$ (taken as a real number); and that $`\mathrm{pos}_S(c_i,c'_i,w_\varrho(a(p))\gamma_i)`$ is integral outside $`T`$ for all $`i`$ and $`p`$.

Then for all sufficiently small sets $`L\subseteq A`$ around $`0`$ (eventually along the small sets of the neighbourhood filter of $`0`$), if $`L`$ is open and compact and contains $`0`$,
```math
\sum_iy_i\le(1+b^{-6})\,a_*\,\mathrm{Re}\sum_{p,q}R_{pq}\,\frac{K^{\mathrm{top}}_L(\omega(p),\omega(q))}{\mathrm{vol}(L)\,\mathsf m(Z)},
```
where $`a_*`$ is the [packet constant](../definitions/grh_packet_const.md) of $`S`$, $`\mathsf m(Z)=\mathsf M(Z)\,\mathsf M(K(g))/\bigl(\prod_{l<\varrho}\mathrm{mod}^{(l)}(g)\bigr)^2`$ is the mass ratio of $`Z`$ (as a real number), and $`K^{\mathrm{top}}_L(\omega,\omega')`$ is the top kernel of $`F`$ and $`Z`$: the integral, over the $`l`$ in the stack measure at floor $`\varrho`$ with $`h(z,l^{-1}z)-\omega_\varrho\in L`$, of the inner product of the correlations $`\kappa_\varrho(\omega,1)\,\mathcal C_{\mathsf M}(W_Z,w_\varrho(\omega)l^{-1})`$ and $`\kappa_\varrho(\omega',1)\,\mathcal C_{\mathsf M}(W_Z,w_\varrho(\omega')l^{-1})`$, with $`W_Z`$ the [finite Bessel vector](grh_is_cut_bessel_vector.md) of $`Z`$. <!-- lean-cleanup: unsure -->

## Proof

**Step 0 (notation).** Write $`G_T`$ for the unitary group over $`A`$ of the split Gram matrix $`J`$ of the lattice middle Gram matrix, $`x\mapsto x_T`$ for the evaluation homomorphism $`G^{\mathrm{lat}}_f\to G_T`$ (entrywise evaluation at the places of $`T`$), $`K(g)=\Gamma_J(g_F)`$ for the principal congruence subgroup of $`F`$, $`K=\Gamma_J(1)`$, $`\mu_H`$ for the middle measure of the level, $`\mathsf M`$ for its [group measure](../definitions/grh_group_measure.md), $`\mathsf H`$ for the Bessel middle subgroup (fixing all $`e_a,e_a^*`$ and $`z`$) and $`H_\varrho`$ for the subgroup fixing all $`e_a,e_a^*`$. Let $`\mathrm{Cos}(Z)`$ be the finite set of right cosets $`K(g)a`$, $`a\in Z`$, with chosen representatives $`c^\circ\in Z`$. Let $`W_Z(y)_c=\chi_g(y(c^\circ)^{-1})`$ be the finite Bessel vector ($`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md)), and $`\mathcal J_Z(q,l)=\kappa_\varrho(q,1)\,\mathcal C_{\mathsf M}(W_Z,w_\varrho(q)l^{-1})`$ the correlation. The top kernel $`K^{\mathrm{top}}_L`$ of the statement is the integral of $`\langle\mathcal J_Z(\omega,l),\mathcal J_Z(\omega',l)\rangle`$ over $`\{l:h(z,l^{-1}z)-\omega_\varrho\in L\}`$ against the stack measure $`\mathsf m_{\varrho,2}`$, as used in Claim H of Step 1′. Put $`\mathsf m(Z)=\mathsf M(Z)\mathsf M(K(g))/v_F^2`$ with $`v_F=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g_F)`$; this is the mass ratio of the statement. Write $`\iota_T\colon E\to A`$, $`t'=\iota_T(t)`$, and for $`p\colon\{0,\dots,\varrho-1\}\to T_0`$ write $`\omega(p)=\iota_T\circ a(p)`$ as in the statement. For $`i\in j`$ let $`L_i=\mathrm{pos}_S(c_i,c'_i,\gamma_i)`$ and let $`\omega^{(i)}\in E^\kappa`$ be the $`z`$-column of $`\gamma_i`$ on $`\kappa`$, $`\omega^{(i)}_m=(\gamma_i)_{x_m,z}`$. Let $`\mathcal E\colon A^I\to[0,\infty]`$ be the energy of $`(Z,R,\omega)`$:
```math
\mathcal E(y)=\inf_{\substack{l\in H_\varrho\\ l^{-1}f_\varrho=y}}\int\sum_{x\in\mathrm{Cos}(Z)^2}\max\bigl\{\mathrm{Re}(v^*Rv),0\bigr\}\,d\mu_H(h),\qquad v_p=\mathcal J_Z(\omega(p),hl)_x .
```
This is the energy appearing in [the packet energy bound](grh_eventually_sum_packets_le_energy.md) and in Claim H of Step 1′, for the index set of tuples $`p`$.

**Step 1 (two criteria at $`T`$).** (a) Let $`x\in G^{\mathrm{lat}}_f`$. By [the principal level equality](grh_principal_level_eq_unitary_level.md), $`x`$ lies in the principal congruence subgroup $`\ker\mathrm{red}`$ of $`S`$ iff $`x\in\Gamma_{J}(g)`$ over $`\widehat{\mathcal O}_E`$. Since $`g^{-1}`$ is integral away from $`T`$, [the level criterion](grh_mem_unitary_level_iff.md) at $`T`$ with $`u=g`$ turns this into two conditions: $`x`$ and $`x^{-1}`$ are integral away from $`T`$, and $`x_T\in\Gamma_{J}(g_T)`$. By condition 3 of a [filling level](../definitions/grh_is_filling_level.md), $`g_T=g_F`$, so the last condition reads $`x_T\in K(g)`$.
(b) Let $`k,l\in K^{\mathrm{lat}}`$. Since $`\mathrm{red}`$ is a homomorphism, $`\mathrm{red}k=\mathrm{red}l`$ iff $`k^{-1}l\in\ker\mathrm{red}`$. Now $`k^{-1}l\in K^{\mathrm{lat}}`$ has integral entries and inverse entries at every finite place, so by (a) this holds iff $`(k^{-1}l)_T=k_T^{-1}l_T\in K(g)`$.

**Step 1′ (auxiliary claims).** Write $`\mathcal O_A`$ for the integral subring of the integral place structure of $`A`$, so that for $`a\in A^\times`$ the group $`\Gamma_J(a)`$ consists of the $`x\in G_T`$ such that the entries of $`x`$, of $`x^{-1}`$ and of $`a^{-1}(x-1)`$ lie in $`\mathcal O_A`$. Write $`o=g^{f\varrho(2k+2\varrho+1)}`$ for the [unipotent order](../definitions/grh_unip_order.md) of $`S`$, $`\theta`$ for the first measure of the level, $`\eta_l`$ for the [Heisenberg measures](../definitions/grh_heisenberg_measure.md), $`\theta_l`$ for the [floor measures](../definitions/grh_floor_measure.md) and $`\mathsf m_{a,i}`$ for the [stack measures](../definitions/grh_stack_measure.md) of $`F`$, so that $`\mathsf M=\mathsf m_{0,\varrho+2}`$. For $`X=\mathbb A_{E,f}`$ or $`X=A`$ write $`\mathsf U(X)`$, $`\mathsf H(X)`$ and $`\mathsf S(X)`$ for the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md), the Bessel middle subgroup $`H_{\varrho+1}`$ and the Bessel subgroup $`Q_{\varrho+1}`$ of the unitary group over $`X`$. The groups $`\mathsf U`$ and $`\mathsf H`$ are cut out by conditions $`x_{ij}=\delta_{ij}`$ for a fixed set of positions $`(i,j)`$: the positions with $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ for $`\mathsf U`$, and those with $`\mathrm{fl}(j)\le\varrho`$ for $`\mathsf H`$. Entrywise evaluation at $`T`$ preserves such conditions, so $`x\in\mathsf U(\mathbb A_{E,f})`$ implies $`x_T\in\mathsf U(A)`$, and likewise for $`\mathsf H`$. For a $`[0,\infty]`$-valued function that need not be measurable, $`\int`$ denotes the lower integral (the supremum of the integrals of measurable minorants), as in (6.1) below.

*Claim A (right invariance of $`\mathsf M`$).* For every $`x\in G_T`$ the pushforward of $`\mathsf M`$ under $`y\mapsto yx`$ is $`\mathsf M`$; equivalently $`\mathsf M*\delta_x=\mathsf M`$.
*Proof.* By [the zeroth floor subgroup lemma](grh_floor_group_zero.md), $`H_0=G_T`$. So [right-translation invariance of the stack measure](grh_stack_measure_mconv_dirac.md) with $`l=0`$, $`i=\varrho+2`$ (so $`l+i=\varrho+2`$) and $`s=x\in H_0`$ gives $`\mathsf m_{0,\varrho+2}*\delta_x=\mathsf m_{0,\varrho+2}`$. The convolution $`\mathsf M*\delta_x`$ is the image of $`\mathsf M\otimes\delta_x`$ under multiplication, which is the pushforward of $`\mathsf M`$ under $`y\mapsto yx`$.

*Claim B (finiteness of $`\mathsf M`$).* If $`H'\le G_T`$ is a subgroup with $`H'\subseteq\Gamma_J(1)`$, then $`\mathsf M(H')<\infty`$.
*Proof.* Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), its box is $`B_{\mathrm{box}}=\Gamma_J(1)`$. By monotonicity and [the box bound](grh_group_measure_box_set_le.md), $`\mathsf M(H')\le\mathsf M(B_{\mathrm{box}})\le1+2^{-(\varrho+1)}<\infty`$.

*Claim C (unipotent order times unipotent mass).* In $`[0,\infty]`$, $`o\,v_F=1`$. In particular $`v_F=1/o\in(0,1]`$.
*Proof.* The natural number $`g=g_0g_1\ge1`$ is integral at every finite place, and $`g^{-1}`$ is integral away from $`T`$ by hypothesis. So [the modulus lemma](grh_md_eval_places_rpow_half.md) with $`x=g`$ gives $`\mathrm{mod}_A(g_T)^{1/2}=\bigl(\prod_v|\Phi_v(g)|\bigr)^{-1}=g^{-f}`$, since $`\Phi_v(g)=g`$ at each of the $`f`$ infinite places. By condition 3 of a [filling level](../definitions/grh_is_filling_level.md), $`g_F=g_T`$, so $`\mathrm{mod}_A(g_F)=g^{-2f}\in(0,\infty)`$. By the definition of the [floor modulus](../definitions/grh_floor_modulus.md), for $`l<\varrho`$,
```math
\mathrm{mod}^{(l)}(g_F)=\mathrm{mod}_A(g_F)^{k+1+2(\varrho-l-1)}\mathrm{mod}_A(g_F)^{1/2}=g^{-f(2k+3+4(\varrho-1-l))}.
```
All quantities lie in $`(0,\infty)`$, where real powers multiply as usual. Since $`\sum_{l<\varrho}\bigl(2k+3+4(\varrho-1-l)\bigr)=\varrho(2k+3)+2\varrho(\varrho-1)=\varrho(2k+2\varrho+1)`$, we get $`v_F=g^{-f\varrho(2k+2\varrho+1)}=1/o`$.

*Claim D (mass ratio).* $`0<\mathsf m(Z)<\infty`$.
*Proof.* (i) $`K(g)`$ is open in $`G_T`$. It is cut out by the conditions that the entries of $`x`$, $`x^{-1}`$ and $`g_F^{-1}(x-1)`$ lie in the open set $`\mathcal O_A`$, and these entries depend continuously on $`x`$ (the topology of $`G_T`$ is induced by $`x\mapsto(x,x^{-1})`$ into $`\mathrm{Mat}_I(A)^2`$).
(ii) $`\mathsf M(K(g))>0`$. The right cosets $`K(g)a`$, $`a\in G_T`$, partition $`G_T`$ into nonempty open sets. The [semilocal field](../definitions/grh_semilocal_field.md) $`A`$ is Polish, so $`\mathrm{Mat}_I(A)^2`$, and hence $`G_T`$, is second countable. A partition of a second countable space into nonempty open sets is countable, since disjoint nonempty open sets contain distinct members of a countable base. So $`G_T=\bigcup_nK(g)a_n`$ for countably many $`a_n`$, and $`\mathsf M(K(g)a_n)=\mathsf M(K(g))`$ by Claim A. If $`\mathsf M(K(g))=0`$, then $`\mathsf M(G_T)=0`$, so $`\mathsf M=0`$, contradicting [nonvanishing of the stack measure](grh_stack_measure_ne_zero.md).
(iii) $`Z\supseteq K(g)`$ is a union of cosets of the open subgroup $`K(g)`$, so $`Z`$ is open, hence measurable, and $`\mathsf M(Z)\ge\mathsf M(K(g))>0`$.
(iv) $`Z`$ and $`K(g)`$ are subgroups contained in $`\Gamma_J(1)`$, so $`\mathsf M(Z),\mathsf M(K(g))<\infty`$ by Claim B.
(v) By Claim C, $`v_F^2\in(0,\infty)`$.
Hence $`\mathsf m(Z)=\mathsf M(Z)\mathsf M(K(g))/v_F^2\in(0,\infty)`$.

*Claim E (lifting from $`T`$).* For every $`y\in G_T`$ there is $`x\in G^{\mathrm{lat}}_f`$ with $`x_T=y`$ such that the entries of $`x`$ and $`x^{-1}`$ are integral at every finite place outside $`T`$. Moreover $`x\in\mathsf U(\mathbb A_{E,f})`$ if $`y\in\mathsf U(A)`$, and $`x\in\mathsf H(\mathbb A_{E,f})`$ if $`y\in\mathsf H(A)`$.
*Proof.* Let $`s_T\colon A\to\mathbb A_{E,f}`$ be extension by zero: $`s_T(a)_w=a_w`$ for $`w\in T`$ and $`s_T(a)_w=0`$ for $`w\notin T`$, a finite adele since $`T`$ is finite. It is additive and multiplicative, and $`s_T(a)_T=a`$. The involution of $`\mathbb A_{E,f}`$ sends the $`\bar w`$-component to the $`w`$-component by complex conjugation. Since $`T`$ is stable under conjugation, $`s_T(\bar a)=\overline{s_T(a)}`$. Put $`x=1+s_T(y-1)`$, entrywise. Then $`x_T=y`$, and $`x_w=1`$ for $`w\notin T`$. Let $`J_f`$ be the split Gram matrix of the lattice middle Gram matrix over $`\mathbb A_{E,f}`$. By [the base-change identity for the split Gram matrix](grh_map_split_gram_lat_middle.md), its image at $`T`$ is $`J`$. We check $`x^*J_fx=J_f`$ componentwise at each finite place $`w`$. The $`w`$-component of $`x^*`$ is the conjugate transpose of $`x_{\bar w}`$. If $`w\in T`$, then $`\bar w\in T`$, and the $`w`$-component of $`x^*J_fx`$ is the $`w`$-component of $`y^*Jy=J`$, that is, of $`J_f`$. If $`w\notin T`$, then $`\bar w\notin T`$, so $`x_w=x_{\bar w}=1`$, and both sides have $`w`$-component $`(J_f)_w`$. Since $`J_f`$ is invertible, $`x`$ is invertible with $`x^{-1}=J_f^{-1}x^*J_f`$, so $`x\in G^{\mathrm{lat}}_f`$. For $`w\notin T`$ we have $`x_w=1`$ and $`(x^{-1})_w=(J_f)_w^{-1}(J_f)_w=1`$, so the entries of $`x`$ and $`x^{-1}`$ are integral there. Finally, if $`y_{ij}=\delta_{ij}`$, then $`x_{ij}=\delta_{ij}+s_T(0)=\delta_{ij}`$. Hence each condition $`y_{ij}=\delta_{ij}`$ defining $`\mathsf U(A)`$ or $`\mathsf H(A)`$ passes to $`x`$.

*Claim F (reduced-image count).* Let $`\Lambda\le G^{\mathrm{lat}}_f`$ be a subgroup and $`\mu`$ an $`s`$-finite measure on $`G_T`$ such that (i) for $`\mu`$-almost every $`z`$ there is $`x\in\Lambda`$ with $`x_T=z`$ whose entries and inverse entries are integral at every finite place outside $`T`$, and (ii) $`\mu*\delta_{x_T}=\mu`$ for every $`x\in\Lambda`$. Then $`|\overline\Lambda|\cdot\mu(K(g))=\mu(\Gamma_J(1))`$, where $`\overline\Lambda`$ is the [reduced image](../definitions/grh_reduced_image.md).
*Proof.* The group $`\mathsf G_S`$ is a finite product of general linear groups over finite residue fields, so $`\overline\Lambda`$ is finite. For each $`\sigma\in\overline\Lambda`$ choose $`k_\sigma\in\Lambda\cap K^{\mathrm{lat}}`$ with $`\mathrm{red}(k_\sigma)=\sigma`$, and put $`Y_\sigma=\{z\in G_T:z\,(k_\sigma)_T\in K(g)\}`$.
(F1) $`Y_\sigma`$ is the preimage of the open set $`K(g)`$ (Claim D(i)) under the homeomorphism $`z\mapsto z(k_\sigma)_T`$, so it is measurable. By (ii), $`\mu(Y_\sigma)=(\mu*\delta_{(k_\sigma)_T})(K(g))=\mu(K(g))`$.
(F2) The $`Y_\sigma`$ are pairwise disjoint. If $`z\in Y_\sigma\cap Y_{\sigma'}`$, then $`(z(k_\sigma)_T)^{-1}z(k_{\sigma'})_T=(k_\sigma)_T^{-1}(k_{\sigma'})_T\in K(g)`$, so $`\mathrm{red}(k_\sigma)=\mathrm{red}(k_{\sigma'})`$ by Step 1(b), that is, $`\sigma=\sigma'`$.
(F3) $`\bigcup_\sigma Y_\sigma\subseteq\Gamma_J(1)`$. By [the lattice stabilizer criterion](grh_mem_lat_stabilizer_iff.md), $`(k_\sigma)_T\in\Gamma_J(1)`$ since $`k_\sigma\in K^{\mathrm{lat}}`$. If $`z(k_\sigma)_T\in K(g)\subseteq\Gamma_J(1)`$, then $`z\in\Gamma_J(1)`$.
(F4) For $`\mu`$-almost every $`z\in\Gamma_J(1)`$, $`z\in\bigcup_\sigma Y_\sigma`$. Take $`x`$ as in (i). By the lattice stabilizer criterion, $`x\in K^{\mathrm{lat}}`$, so $`x^{-1}\in\Lambda\cap K^{\mathrm{lat}}`$ and $`\sigma:=\mathrm{red}(x^{-1})\in\overline\Lambda`$. Since $`\mathrm{red}(x^{-1})=\mathrm{red}(k_\sigma)`$, Step 1(b) gives $`\bigl((x^{-1})_T\bigr)^{-1}(k_\sigma)_T=z(k_\sigma)_T\in K(g)`$, so $`z\in Y_\sigma`$.
By (F3) and (F4) the sets $`\bigcup_\sigma Y_\sigma`$ and $`\Gamma_J(1)`$ differ by a $`\mu`$-null set. By (F1) and (F2), $`\mu(\Gamma_J(1))=\sum_\sigma\mu(Y_\sigma)=|\overline\Lambda|\,\mu(K(g))`$.

*Claim G (reduced Bessel count).* $`|\overline{\mathsf S}|=|\overline{\mathsf H}|\cdot o`$, where $`\overline{\mathsf S}`$, $`\overline{\mathsf H}`$, $`\overline{\mathsf U}`$ are the reduced images of $`\mathsf S(\mathbb A_{E,f})`$, $`\mathsf H(\mathbb A_{E,f})`$, $`\mathsf U(\mathbb A_{E,f})`$.
*Proof.* Let $`\alpha=\eta_0*\cdots*\eta_{\varrho+1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md) of the Heisenberg measures on $`G_T`$. Since $`\eta_\varrho=\eta_{\varrho+1}=\delta_1`$, also $`\alpha=\eta_0*\cdots*\eta_{\varrho-1}`$. It is $`s`$-finite, as a finite convolution of the $`s`$-finite measures $`\eta_l`$ (pushforwards of products of Haar measures, or Dirac masses).
(G1) $`|\overline{\mathsf U}|=o`$. Apply Claim F with $`\Lambda=\mathsf U(\mathbb A_{E,f})`$ and $`\mu=\alpha`$. For (i): by [the support lemma](grh_ae_asc_conv_mem_unipotent_below.md) with $`j=\varrho+2`$, $`\alpha`$-almost every $`z`$ lies in $`\mathcal N_{<\varrho+2}`$. This group equals $`\mathsf U(A)`$ by [the unipotent-below identity](grh_unipotent_below_eq_bessel_u.md), since $`\varrho\le\varrho+2`$. Claim E then gives $`x\in\mathsf U(\mathbb A_{E,f})`$, integral away from $`T`$, with $`x_T=z`$. For (ii): if $`x\in\mathsf U(\mathbb A_{E,f})`$, then $`x_T\in\mathsf U(A)=\mathcal N_{<\varrho+2}`$, so $`\alpha*\delta_{x_T}=\alpha`$ by [invariance of the ascending convolution](grh_asc_conv_heisenberg_measure_invariant.md). Hence $`|\overline{\mathsf U}|\,\alpha(K(g))=\alpha(\Gamma_J(1))`$. By the lattice-level conditions of the standard level $`F`$, $`g_F\in\mathcal O_A`$ and $`\bar g_F=g_F`$. So [the congruence-subgroup measure lemma](grh_asc_conv_unitary_level.md) with $`j=\varrho`$ gives $`\alpha(K(g))=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g_F)=v_F`$. With $`a=1`$ it gives $`\alpha(\Gamma_J(1))=\prod_{l<\varrho}\mathrm{mod}^{(l)}(1)=1`$, because the modulus is multiplicative and so $`\mathrm{mod}_A(1)=1`$. Thus $`|\overline{\mathsf U}|\,v_F=1=o\,v_F`$ by Claim C, and since $`v_F\in(0,\infty)`$, $`|\overline{\mathsf U}|=o`$.
(G2) $`\overline{\mathsf U}\cap\overline{\mathsf H}=\{1\}`$. Let $`\mathrm{red}(u)=\mathrm{red}(h)`$ with $`u\in\mathsf U(\mathbb A_{E,f})\cap K^{\mathrm{lat}}`$ and $`h\in\mathsf H(\mathbb A_{E,f})\cap K^{\mathrm{lat}}`$. Then $`u^{-1}h\in\ker\mathrm{red}`$, which equals $`\Gamma_J(g)`$ over $`\widehat{\mathcal O}_E`$ by [the principal level equality](grh_principal_level_eq_unitary_level.md). Since $`u^{-1}\in\mathsf U(\mathbb A_{E,f})`$ and $`h\in\mathsf H(\mathbb A_{E,f})`$, [the congruence lemma for products](grh_mem_unitary_level_of_bessel_u_mul.md) (over $`\mathbb A_{E,f}`$, with subring $`\widehat{\mathcal O}_E`$ and unit $`g`$) gives $`h\in\Gamma_J(g)=\ker\mathrm{red}`$. So $`\mathrm{red}(h)=1`$.
(G3) $`\overline{\mathsf U}\,\overline{\mathsf H}=\overline{\mathsf S}`$. By [the unitriangularity](grh_mem_unitri_group_of_mem_bessel_u.md) of $`\mathsf U`$ and [floor groups are unitriangular](grh_mem_unitri_group_of_mem_floor_group.md), $`\mathsf U(\mathbb A_{E,f})`$ and $`\mathsf H(\mathbb A_{E,f})=H_{\varrho+1}`$ lie in $`Q_{\varrho+1}=\mathsf S(\mathbb A_{E,f})`$. So $`\overline{\mathsf U},\overline{\mathsf H}\le\overline{\mathsf S}`$ and $`\overline{\mathsf U}\,\overline{\mathsf H}\subseteq\overline{\mathsf S}`$. Conversely, let $`s\in\mathsf S(\mathbb A_{E,f})\cap K^{\mathrm{lat}}`$. The ring $`\mathbb A_{E,f}`$ has the [trace-one element](../definitions/grh_trace_one_2.md) $`1/2`$, and $`J_f`$ is a Hermitian unit. So [the Bessel decomposition](grh_mem_bessel_s.md) gives $`s=uh`$ with $`u\in\mathsf U(\mathbb A_{E,f})`$ and $`h\in\mathsf H(\mathbb A_{E,f})`$. Since $`K^{\mathrm{lat}}=\Gamma_J(1)`$ over $`\widehat{\mathcal O}_E`$, the congruence lemma for products with unit $`1`$ gives $`h\in K^{\mathrm{lat}}`$, and then $`u=sh^{-1}\in K^{\mathrm{lat}}`$. So $`\mathrm{red}(s)=\mathrm{red}(u)\mathrm{red}(h)\in\overline{\mathsf U}\,\overline{\mathsf H}`$.
(G4) The map $`\overline{\mathsf U}\times\overline{\mathsf H}\to\overline{\mathsf S}`$, $`(p,q)\mapsto pq`$, is surjective by (G3). It is injective by (G2): $`pq=p'q'`$ gives $`p'^{-1}p=q'q^{-1}\in\overline{\mathsf U}\cap\overline{\mathsf H}=\{1\}`$. Hence $`|\overline{\mathsf S}|=|\overline{\mathsf U}|\,|\overline{\mathsf H}|=|\overline{\mathsf H}|\,o`$ by (G1).

*Claim H (top kernel bound).* Let $`L\subseteq A`$ be open, and assume that $`R`$ is positive semidefinite and that $`\omega(p)_\varrho=t'`$ for every $`p`$. Put $`Q=\sum_{p,q}R_{pq}K^{\mathrm{top}}_L(\omega(p),\omega(q))`$. Then $`Q`$ is real, $`Q\ge0`$, and, in $`[0,\infty]`$,
```math
\int\mathbf 1\bigl[(Je)_z-t'\in L\bigr]\,\mathcal E(e)\,d\mathsf q_\varrho(e)\le\mathrm{Re}Q,
```
where $`\mathsf q_\varrho`$ is the floor quadric measure of $`F`$ at the top index and $`(Je)_z`$ is the coordinate of $`Je`$ at the index of $`z`$.
*Proof.* (H1) For vectors $`u_p\in\mathbb C^{\mathrm{Cos}(Z)^2}`$, one for each tuple $`p`$, write $`u(x)=(u_p(x))_p`$ for $`x\in\mathrm{Cos}(Z)^2`$. Since $`\langle u_p,u_q\rangle=\sum_x\overline{u_p(x)}\,u_q(x)`$,
```math
\sum_{p,q}R_{pq}\langle u_p,u_q\rangle=\sum_{x\in\mathrm{Cos}(Z)^2}u(x)^*R\,u(x),
```
and every term on the right is real and $`\ge0`$ because $`R`$ is positive semidefinite. For $`l\in G_T`$ put $`\Phi(l)=\sum_{p,q}R_{pq}\langle\mathcal J_Z(\omega(p),l),\mathcal J_Z(\omega(q),l)\rangle`$. Then $`\Phi(l)=\sum_xv_l(x)^*Rv_l(x)`$ with $`v_l(x)_p=\mathcal J_Z(\omega(p),l)_x`$, so $`\Phi(l)`$ is real, $`\Phi(l)\ge0`$, and $`\Phi(l)=\sum_x\max\{\mathrm{Re}(v_l(x)^*Rv_l(x)),0\}`$.
(H2) Let $`\Sigma=\{l\in G_T:h(z,l^{-1}z)-t'\in L\}`$. Since $`\omega(p)_\varrho=t'`$ for all $`p`$, $`K^{\mathrm{top}}_L(\omega(p),\omega(q))=\int_\Sigma\langle\mathcal J_Z(\omega(p),l),\mathcal J_Z(\omega(q),l)\rangle\,d\mathsf m_{\varrho,2}(l)`$ for all $`p,q`$. By [the unfolding of the top floor form](grh_floor_form_top_eq_integral.md) with $`\xi=0`$ (so that $`\varphi\equiv\psi(0)=1`$), each integrand is $`\mathsf m_{\varrho,2}`$-integrable, hence integrable on $`\Sigma`$. By linearity $`Q=\int_\Sigma\Phi\,d\mathsf m_{\varrho,2}`$. As $`\Phi\ge0`$ is real, $`Q`$ is real and $`Q\ge0`$, and $`\mathrm{Re}Q=Q=\int\mathbf 1_\Sigma\Phi\,d\mathsf m_{\varrho,2}`$ as an integral in $`[0,\infty]`$.
(H3) Measurability. The map $`l\mapsto h(z,l^{-1}z)=(Jl^{-1}z)_z`$ is continuous on $`G_T`$ and $`L`$ is open, so $`\Sigma`$ is open. By [the Bessel property](grh_is_cut_bessel_vector.md) of $`W_Z`$, $`W_Z`$ is bounded and measurable. So the integrand defining the [Bessel correlation](../definitions/grh_bessel_correlation.md) $`\mathcal C_{\mathsf M}(W_Z,w_\varrho(\omega(p))l^{-1})`$ is jointly measurable in $`(y,l)`$, and $`l\mapsto\mathcal J_Z(\omega(p),l)`$ is measurable, by the measurability part of Fubini's theorem for the $`s`$-finite measure $`\mathsf M`$. Hence $`\mathbf 1_\Sigma\Phi`$ is measurable.
(H4) By the recursion for the stack measure, $`\mathsf m_{\varrho,2}=\bigl(\delta_1*(\eta_{\varrho+1}*\theta_{\varrho+1})\bigr)*(\eta_\varrho*\theta_\varrho)=\mu_H*\theta`$, because $`\eta_\varrho=\eta_{\varrho+1}=\delta_1`$, $`\theta_{\varrho+1}=\mu_H`$ and $`\theta_\varrho=\theta`$. Since $`\mu_H*\theta`$ is the image of $`\mu_H\otimes\theta`$ under $`(h,x)\mapsto hx`$, Tonelli's theorem gives, for measurable $`f\ge0`$, $`\int f\,d\mathsf m_{\varrho,2}=\int\!\!\int f(hx)\,d\mu_H(h)\,d\theta(x)`$.
(H5) By [the orbit-point law](grh_measure_preserving_orbit_point.md) with $`b=\varrho`$, the measurable map $`x\mapsto x^{-1}f_\varrho`$ carries $`\theta_\varrho=\theta`$ to $`\mathsf q_\varrho`$. For any $`F'\colon A^I\to[0,\infty]`$ this gives $`\int F'\,d\mathsf q_\varrho\le\int F'(x^{-1}f_\varrho)\,d\theta(x)`$: a measurable minorant $`\phi`$ of $`F'`$ yields the measurable minorant $`\phi(x^{-1}f_\varrho)`$ of $`F'(x^{-1}f_\varrho)`$ with the same integral.
(H6) Pointwise bound. By [the support of floor measures](grh_ae_floor_measure_mem.md) with $`l=\varrho`$, $`\theta`$-almost every $`x`$ lies in $`H_\varrho`$. Fix such $`x`$ and put $`e=x^{-1}f_\varrho`$. If $`(Je)_z-t'\notin L`$, the left side below is $`0`$. Otherwise, $`l=x`$ is admissible in the infimum defining $`\mathcal E(e)`$, so by (H1)
```math
\mathcal E(e)\le\int\sum_{x'\in\mathrm{Cos}(Z)^2}\max\bigl\{\mathrm{Re}(v_{h_0x}(x')^*Rv_{h_0x}(x')),0\bigr\}\,d\mu_H(h_0)=\int\Phi(h_0x)\,d\mu_H(h_0).
```
For $`\mu_H`$-almost every $`h_0`$ we have $`h_0\in\mathsf H=H_{\varrho+1}`$ (level axiom), so $`h_0^{-1}\in H_{\varrho+1}=Q_{\varrho+1}\cap H_\varrho`$ by [the last-floor intersection](grh_unitri_group_inf_floor_group_last.md). Then [invariance of the frame Gram entry](grh_frame_gram_diag_mul.md) with $`b=\varrho`$ gives $`Z((h_0x)^{-1})_{\varrho\varrho}=Z(x^{-1}h_0^{-1})_{\varrho\varrho}=Z(x^{-1})_{\varrho\varrho}`$. Since $`Z(y)_{\varrho\varrho}=h(z,yz)=(Jyz)_z`$, this says $`h(z,(h_0x)^{-1}z)=(Je)_z`$, so $`h_0x\in\Sigma`$. In both cases
```math
\mathbf 1\bigl[(Je)_z-t'\in L\bigr]\,\mathcal E(e)\le\int\mathbf 1_\Sigma(h_0x)\,\Phi(h_0x)\,d\mu_H(h_0).
```
(H7) By (H5), (H6), (H4) and (H2),
```math
\int\mathbf 1\bigl[(Je)_z-t'\in L\bigr]\mathcal E(e)\,d\mathsf q_\varrho(e)\le\int\!\!\int\mathbf 1_\Sigma(hx)\Phi(hx)\,d\mu_H(h)\,d\theta(x)=\int\mathbf 1_\Sigma\Phi\,d\mathsf m_{\varrho,2}=\mathrm{Re}Q .
```

**Step 2 (coset bookkeeping).** Fix $`i\in j`$ and $`b\in\mathrm{Cos}(Z)`$. Since $`(n_i)_T\in Z`$ and $`b^\circ\in Z`$, the element $`y=(n_i)_T^{-1}b^\circ`$ lies in $`Z`$; let $`A(i,b)\in\mathrm{Cos}(Z)`$ be its coset $`K(g)y`$. For every $`c\in\mathrm{Cos}(Z)`$ we have $`c=K(g)c^\circ`$, and $`K(g)y=K(g)c^\circ`$ iff $`y(c^\circ)^{-1}\in K(g)`$. Hence
```math
(n_i)_T^{-1}\,b^\circ\,(c^\circ)^{-1}\in K(g)\iff c=A(i,b).\qquad\text{(2.1)}
```

**Step 3 (term positions).** Fix $`i`$. The hypotheses say that $`\gamma_i\in H_\varrho`$ and $`Z(\gamma_i)_{\varrho\varrho}=t`$. So [the term position lemma](grh_term_position_floor_group_spec.md), applied to $`\sigma=\gamma_i`$ and $`c_i,c'_i`$, gives three facts. First, $`L_i\in H_\varrho`$. Second, with $`\bar\pi`$ the conjugate generator of the split prime,
```math
L_if_\varrho=B^{\mathrm{lat}}(\bar\pi)^{-1}\Bigl(r_{c_i}^{-1}\omega^{(i)}_f-(\bar\pi\overline{\bar\pi})^{-1}t\,z\Bigr),
```
which is the [tail vector](../definitions/grh_tail_vector.md) $`\tau(c_i,\omega^{(i)})`$ in the notation of [Siegel's formula](grh_siegel_sum_le_lintegral_quadric.md) at $`T`$. Third, $`N\sum_{m\in\kappa}\overline{\omega^{(i)}_m}\,\omega^{(i)}_m=t\bar t-N^2`$ in $`E`$.

**Step 4 (the constant $`D`$ and the mass bound).** Put $`D=|\overline{\mathsf S}|\cdot g^{f\varrho(2k+2\varrho+1)}\in\mathbb N`$, viewed in $`\mathbb R`$. By the definition of the [packet constant](../definitions/grh_packet_const.md), $`a_*=D\cdot|\mathcal C_S|\cdot c_*`$. Moreover $`D>0`$: by [the size-bound reduction](grh_of_size_bounds.md), applied to the proposition $`D>0`$, we may assume $`2\le g`$ and $`0<|\overline{\mathsf S}|`$, and then $`D>0`$. We claim, in $`[0,\infty]`$,
```math
\mathsf m(Z)\le\mu_H\bigl(K(g)\bigr)\,\mathsf M\bigl(K(g)\bigr)^2\,|\mathrm{Cos}(Z)|\,D.\qquad\text{(4.1)}
```
(a) Every $`y\in Z`$ lies in $`K(g)c^\circ`$ for its coset $`c=K(g)y`$, so $`Z\subseteq\bigcup_{c\in\mathrm{Cos}(Z)}K(g)c^\circ`$. Subadditivity and the right invariance of $`\mathsf M`$ (Claim A) give $`\mathsf M(Z)\le|\mathrm{Cos}(Z)|\,\mathsf M(K(g))`$.
(b) Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), its box is $`\Gamma_J(1)`$ and $`\mu_H(\Gamma_J(1))=1`$.
(c) Apply Claim F with $`\Lambda=\mathsf H(\mathbb A_{E,f})`$ and $`\mu=\mu_H`$, which is $`s`$-finite by the [level](../definitions/grh_level_2.md) axioms. For $`\mu_H`$-almost every $`z`$ we have $`z\in\mathsf H(A)`$ (level axiom), and Claim E gives $`x\in\mathsf H(\mathbb A_{E,f})`$, integral away from $`T`$, with $`x_T=z`$. For $`x\in\mathsf H(\mathbb A_{E,f})`$, also $`x_T\in\mathsf H(A)`$, because membership in $`\mathsf H`$ consists of conditions "entry $`=0`$ or $`1`$", which entrywise evaluation preserves. So $`\mu_H*\delta_{x_T}=\mu_H`$ by the level axiom. Hence $`|\overline{\mathsf H}|\,\mu_H(K(g))=\mu_H(\Gamma_J(1))=1`$.
(d) By Claim G, $`|\overline{\mathsf S}|=|\overline{\mathsf H}|\,g^{f\varrho(2k+2\varrho+1)}`$. By Claim C, $`g^{f\varrho(2k+2\varrho+1)}\,v_F=1`$.
Writing $`o=g^{f\varrho(2k+2\varrho+1)}`$, the chain is
```math
\mathsf M(Z)\mathsf M(K(g))\le|\mathrm{Cos}(Z)|\,\mathsf M(K(g))^2\,(o\,v_F)^2\,|\overline{\mathsf H}|\,\mu_H(K(g))=\mu_H(K(g))\,\mathsf M(K(g))^2\,|\mathrm{Cos}(Z)|\,\bigl(|\overline{\mathsf H}|\,o\bigr)\,o\,v_F^2 .
```
The last expression equals $`\mu_H(K(g))\,\mathsf M(K(g))^2\,|\mathrm{Cos}(Z)|\,D\,v_F^2`$. In $`[0,\infty]`$, $`a\le b\,c`$ implies $`a/c\le b`$, which gives (4.1).

**Step 5 (positivity and finiteness).** $`\mathsf G>0`$, since $`|\Phi_v(t)|^2-N^2>0`$ for every $`v`$. By Claim D, $`0<\mathsf m(Z)<\infty`$. Every element of $`K(g)=\Gamma_J(g_F)`$ has entries and inverse entries in the integers, so $`K(g)\le\Gamma_J(1)`$, and Claim B gives $`\mathsf M(K(g))<\infty`$. Finally $`c_*>0`$ by the formula for the [Siegel constant](../definitions/grh_siegel_const.md), a product of positive reals.

**Step 6 (Siegel's formula).** Let $`\beta(i)=(c_i,\omega^{(i)})`$ and $`s=\{\beta(i):i\in j\}`$, a finite set of pairs (class, vector in $`E^\kappa`$). For $`z\in s`$ put
```math
c(z)=\mathsf G\,\frac{\mathsf m(Z)}{D}\sum_{i\,:\,\beta(i)=z}y_i\in[0,\infty),
```
which is finite by Step 5 and nonnegative since $`y_i\ge0`$. Apply [Siegel's formula](grh_siegel_sum_le_lintegral_quadric.md) at $`T`$ to $`f=\mathcal E`$, $`t`$, $`s`$ and $`c`$; its hypotheses on $`T`$, $`F`$ and $`t`$ are those of the statement. For any $`z\in s`$, choose $`k_1\in j`$ with $`z=\beta(k_1)`$.
- The norm identity for $`\omega^{(k_1)}`$ holds by Step 3.
- Write $`z_{\mathrm{fr}}`$ for the last frame vector and its coordinate index. By Step 3, the vector $`r_{c_{k_1}}^{-1}\omega^{(k_1)}_f-(\bar\pi\overline{\bar\pi})^{-1}t\,z_{\mathrm{fr}}`$ equals $`B^{\mathrm{lat}}(\bar\pi)\,L_{k_1}f_\varrho`$. Its $`\kappa`$-part is $`x(z)=r_{c_{k_1}}^{-1}\omega^{(k_1)}_f`$. The vector $`L_{k_1}f_\varrho`$ is the $`z_{\mathrm{fr}}`$-column of $`L_{k_1}`$, whose entries are integral away from $`T`$ by hypothesis, and $`B^{\mathrm{lat}}`$ has entries integral away from $`T`$ by hypothesis. So every entry of $`x(z)`$ is integral away from $`T`$.
- The neighbourhood condition is Step 7.
Siegel's formula then yields: for all sufficiently small $`L`$ around $`0`$, if $`L`$ is clopen,
```math
  \Bigl(\sum_{z\in s}c(z)\Bigr)\mathrm{vol}(L)\le C_0\int\mathbf 1\bigl[(Je)_{z_{\mathrm{fr}}}-t'\in L\bigr]\,\mathcal E(e)\,d\mathsf q_\varrho(e),\qquad C_0=(1+b^{-6})\,|\mathcal C_S|\,c_*\,\mathsf G>0.\qquad\text{(6.1)}
```

**Step 7 (lower bound for the energy near each orbit point).** Fix $`k_1\in j`$. Let $`\Theta=\{k\in j:\beta(k)=\beta(k_1)\}\times\mathrm{Cos}(Z)`$, with the element $`\theta_0=(k_1,K(g))`$. For $`\theta=(k,b)`$ put $`l_\theta=((L_k)_T)^{-1}`$ and $`n_\theta=(b,A(k,b))`$. We apply [the packet energy bound](grh_eventually_sum_packets_le_energy.md) with $`e=\mathrm{ev}_T\circ\tau(\beta(k_1))`$. Its hypotheses hold:
- $`A=\prod_{w\in T}E_w`$ is a finite product of complete valued fields, hence a complete normed ring for the sup norm. In a complete normed ring the units form an open set and inversion is continuous at $`1`$ (the Neumann series).
- $`L_k\in H_\varrho`$ by Step 3. Evaluation preserves the entry conditions defining $`H_\varrho`$, and $`H_\varrho`$ is a group, so $`l_\theta\in H_\varrho`$. Moreover $`l_\theta^{-1}f_\varrho=(L_k)_Tf_\varrho=\mathrm{ev}_T(L_kf_\varrho)=\mathrm{ev}_T\circ\tau(\beta(k))=e`$, using Step 3 and $`\beta(k)=\beta(k_1)`$; the tail vector depends only on the class and on $`\omega^{(k)}`$.
- Injectivity is Step 8.
Hence there is a neighbourhood of $`e`$ such that for all $`x`$ in it, all $`h\in\mathsf H\cap K(g)`$ and all $`y`$ with $`hy=x`$,

  $`\displaystyle \mu_H(K(g))\sum_{\theta\in\Theta}\max\bigl\{\mathrm{Re}(v_\theta^*Rv_\theta),0\bigr\}\le\mathcal E(y),\qquad v_\theta(p)=\mathcal J_Z(\omega(p),l_\theta)_{n_\theta}.`$

  By Step 9, $`v_\theta^*Rv_\theta=\mathsf G\,\mathsf M(K(g))^2\,y_k\ge0`$ for $`\theta=(k,b)`$. The left side is therefore $`\mu_H(K(g))\,|\mathrm{Cos}(Z)|\,\mathsf G\,\mathsf M(K(g))^2\sum_{k:\beta(k)=\beta(k_1)}y_k`$, which is at least $`c(\beta(k_1))`$ by (4.1). Here $`\mathsf M(K(g))`$ is finite, so its real square is its square in $`[0,\infty]`$. This is the neighbourhood condition of Siegel's formula at $`z=\beta(k_1)`$.

**Step 8 (injectivity).** Let $`\theta=(i,b)`$ and $`\theta'=(k,b')`$ be in $`\Theta`$ with $`l_\theta l_{\theta'}^{-1}\in K(g)`$ and $`n_\theta=n_{\theta'}`$. Then $`b=b'`$ and $`A(i,b)=A(k,b)`$. Also $`\beta(i)=\beta(k)`$, so $`c_i=c_k`$ and $`\omega^{(i)}=\omega^{(k)}`$.
(a) *Equal $`z`$-columns.* Let $`J_N`$ be the [rational split Gram matrix](../definitions/grh_rat_gram.md) over $`E`$, with middle block $`\mathrm{diag}(I_\kappa,-N)`$. For $`\gamma\in H_\varrho`$ in $`G_S(E)`$ and $`a<\varrho`$, $`\gamma`$ fixes both $`e_a`$ and $`e_a^*`$. Thus the $`(e_a,z)`$ and $`(e_a^*,z)`$ entries of $`\gamma^*J_N\gamma=J_N`$ give $`\gamma_{e_a^*,z}=0`$ and $`\gamma_{e_a,z}=0`$, respectively, since $`J_N`$ pairs each hyperbolic basis vector only with its partner. These are the [low-floor row identities](grh_floor_group_apply.md) at floor $`\varrho`$, since both rows have floor $`a<\varrho`$. The top frame vector is $`z`$, and row $`z`$ of $`J_N`$ has sole nonzero entry $`-N`$ at $`z`$. Hence the [frame product](../definitions/grh_frame_products.md) is $`Z(\gamma)_{\varrho\varrho}=(J_N\gamma)_{z,z}=-N\gamma_{z,z}`$. For $`\gamma_i`$ and $`\gamma_k`$ this product equals $`t`$ by hypothesis, so both $`z`$-coordinates equal $`-t/N`$ since $`N\ne0`$ in $`E`$. On $`\kappa`$ the columns are $`\omega^{(i)}=\omega^{(k)}`$. Hence $`\gamma_if_\varrho=\gamma_kf_\varrho`$, that is, the moved frame vectors of $`\gamma_i^{-1}`$ and $`\gamma_k^{-1}`$ at the top agree.
(b) Apply [the orbit-point lemma](grh_inv_mul_mem_of_orbit_point_eq.md) over $`E`$ with middle block $`\mathrm{diag}(I_\kappa,-N)`$, $`b=\varrho`$, $`\sigma=\gamma_i`$ and $`\tau=\gamma_k`$ (both in $`H_\varrho`$). It gives $`\delta:=\gamma_i^{-1}\gamma_k\in Q_{\varrho+1}\cap H_\varrho`$, and this group equals $`H_{\varrho+1}`$ by [the last-floor intersection](grh_unitri_group_inf_floor_group_last.md). By [floor groups are unitriangular](grh_mem_unitri_group_of_mem_floor_group.md), $`\delta\in Q_{\varrho+1}`$. The latter is the Bessel subgroup $`\mathsf S(E)`$: the subgroup unitriangular on the frame $`(e_1,\dots,e_\varrho,z)`$, which is $`Q_n`$ with $`n=\varrho+1`$.
(c) By the definition of the [term position](../definitions/grh_term_position.md) and $`c_i=c_k`$,
```math
\mathrm{pos}_S(c'_i,c'_k,\delta)=h_{c'_i}^{-1}\gamma_{i,f}^{-1}h_{c_i}\,h_{c_k}^{-1}\gamma_{k,f}h_{c'_k}=L_i^{-1}L_k .
```
The entries of $`L_i^{\pm1}`$ and $`L_k^{\pm1}`$ are integral away from $`T`$, so the same holds for $`L_i^{-1}L_k`$ and its inverse. Moreover $`(L_i^{-1}L_k)_T=l_\theta l_{\theta'}^{-1}\in K(g)`$. By Step 1(a), $`L_i^{-1}L_k`$ lies in the principal congruence subgroup of $`S`$.
(d) $`S`$ is admissible, so [the Bessel-class lemma](grh_eq_and_mem_class_unip_of_bessel_s.md) applies with classes $`c'_i,c'_k`$ and $`\gamma=\delta\in\mathsf S(E)`$. It gives $`c'_i=c'_k`$ and $`\delta\in\mathsf U_{c'_i}(g)\subseteq\mathsf U(E)`$.
(e) By [the unipotent-below identity](grh_unipotent_below_eq_bessel_u.md) with $`l=\varrho`$, $`\mathsf U(E)=\mathcal N_{<\varrho}`$. So $`\delta\in H_{\varrho+1}\cap\mathcal N_{<\varrho}`$, and [the triviality lemma](grh_eq_one_of_mem_floor_group_inf.md) with $`l=\varrho+1`$ and $`j=\varrho\le l`$ gives $`\delta=1`$, i.e. $`\gamma_i=\gamma_k`$.
(f) Let $`a=A(i,b)=A(k,b)`$. By (2.1), $`u=(n_i)_T^{-1}b^\circ(a^\circ)^{-1}`$ and $`u'=(n_k)_T^{-1}b^\circ(a^\circ)^{-1}`$ lie in $`K(g)`$, hence so does $`u\,u'^{-1}=(n_i)_T^{-1}(n_k)_T`$. Step 1(b) gives $`\mathrm{red}(n_i)=\mathrm{red}(n_k)`$.
By (c)–(f), $`(c_i,c'_i,\mathrm{red}(n_i),\gamma_i)=(c_k,c'_k,\mathrm{red}(n_k),\gamma_k)`$. The injectivity hypothesis gives $`i=k`$, and with $`b=b'`$ we get $`\theta=\theta'`$.

**Step 9 (packet values).** Let $`\theta=(k,b)`$ and $`a=A(k,b)`$. For each $`p`$ apply [the correlation identity](grh_correlation_smul_eq_coset_amplitude.md) with $`\sigma=\gamma_k\in H_\varrho`$, the sequence $`a(p)\colon\mathbb N\to E^\times`$, classes $`c_k,c'_k`$, the element $`n_k\in K^{\mathrm{lat}}`$ and cosets $`(b,a)`$. Its hypotheses hold: $`\mathrm{pos}_S(c_k,c'_k,w_\varrho(a(p))\gamma_k)`$ is integral away from $`T`$ by hypothesis, and $`(n_k)_T^{-1}b^\circ(a^\circ)^{-1}\in K(g)`$ by (2.1). Since $`\iota_T\circ a(p)=\omega(p)`$ and $`l_\theta=(\mathrm{pos}_S(c_k,c'_k,\gamma_k)_T)^{-1}`$, we get
```math
v_\theta(p)\,\mathcal C\bigl(W_S,(w_\varrho(a(p))\gamma_k)_\infty\bigr)=\kappa_\varrho(\omega(p),1)\,\mathsf M(K(g))\,A_p,\qquad A_p=A^{\mathrm{cos}}_{S,T,\pi}\bigl(c_k,\mathrm{red}(n_k),c'_k,w_\varrho(a(p))\gamma_k\bigr).
```
Put $`u_p=\rho(p)\,\mathcal C(W_S,(w_\varrho(a(p))\gamma_k)_\infty)`$. By hypothesis, applied to the index $`k`$, $`R`$ is the Gram matrix $`R_{pq}=\langle u_p,u_q\rangle`$. For any complex vector $`v`$, since the inner product is conjugate linear in the first variable,
```math
v^*Rv=\sum_{p,q}\overline{v_p}\,\langle u_p,u_q\rangle\,v_q=\Bigl\|\sum_pv_pu_p\Bigr\|^2 .
```
Here $`\sum_pv_\theta(p)u_p=\sum_p\rho(p)\kappa_\varrho(\omega(p),1)\,\mathsf M(K(g))\,A_p=r\sqrt{\mathsf G}\,\mathsf M(K(g))\sum_pA_p`$ by the hypothesis $`\rho(p)\kappa_\varrho(\omega(p),1)=r\sqrt{\mathsf G}`$. Since $`\mathsf G>0`$,
```math
v_\theta^*Rv_\theta=r^2\,\mathsf G\,\mathsf M(K(g))^2\Bigl\|\sum_pA_p\Bigr\|^2=\mathsf G\,\mathsf M(K(g))^2\,y_k\ge0 .
```

**Step 10 (conclusion).** Take $`L`$ in the eventual family of (6.1), and assume $`L`$ is open, compact and contains $`0`$. Since $`A`$ is Hausdorff, $`L`$ is closed, hence clopen, so (6.1) applies. The matrix $`R`$ is positive semidefinite, being a Gram matrix (Step 9 with the given index $`i`$; $`v^*Rv=\|\sum v_pu_p\|^2\ge0`$). By the definition of the [padded tuple](../definitions/grh_pad_tuple.md), $`a(p)_\varrho=t`$, so $`\omega(p)_\varrho=t'`$ for every $`p`$. Hence Claim H, applied to the open set $`L`$, gives two facts for $`Q=\sum_{p,q}R_{pq}K^{\mathrm{top}}_L(\omega(p),\omega(q))`$: $`Q`$ is real with $`Q\ge0`$, and the integral in (6.1) is at most $`\mathrm{Re}Q`$. So
```math
\Bigl(\sum_{z\in s}c(z)\Bigr)\mathrm{vol}(L)\le C_0\mathrm{Re}Q
```
in $`[0,\infty]`$, with both sides finite. Here $`0<\mathrm{vol}(L)<\infty`$: $`L`$ is a nonempty open set and compact, and the volume is a Haar measure. The fibres of $`\beta`$ partition $`j`$, so $`\sum_{z\in s}c(z)=\mathsf G\,\mathsf m(Z)D^{-1}\sum_{i\in j}y_i`$, and in real numbers
```math
\mathsf G\,\frac{\mathsf m(Z)}{D}\,\mathrm{vol}(L)\sum_iy_i\le(1+b^{-6})\,|\mathcal C_S|\,c_*\,\mathsf G\,\mathrm{Re}Q .
```
Multiply by $`D/(\mathsf G\,\mathsf m(Z)\mathrm{vol}(L))>0`$ (Steps 4 and 5) and use $`a_*=D|\mathcal C_S|c_*`$:
```math
\sum_iy_i\le(1+b^{-6})\,a_*\,\frac{\mathrm{Re}Q}{\mathrm{vol}(L)\,\mathsf m(Z)}=(1+b^{-6})\,a_*\,\mathrm{Re}\sum_{p,q}R_{pq}\,\frac{K^{\mathrm{top}}_L(\omega(p),\omega(q))}{\mathrm{vol}(L)\,\mathsf m(Z)} .
```
The last equality holds because $`\mathrm{vol}(L)`$ and $`\mathsf m(Z)`$ are positive reals and $`\mathrm{Re}`$ is $`\mathbb R`$-linear. $`\blacksquare`$

## Formalization

```lean
lemma sum_blocks_le_topKernel {T₀ : Finset _} {j} [Fintype j] {c c' : j → _} {γ : j → S.G E} {n :
  j → _} {t : Eˣ} (h : (fun i ↦ (c i, c' i, S.reduction (n i), γ i)).Injective) (hu : ∀ i, γ i ∈ GT
  𝔰.ϱ) (hs : ∀ i, S.frameProducts (γ i) 𝔰.top 𝔰.top = t) (ht : ∀ v, S.N ^ 2 < ‖Φ v t.1‖ ^ 2) (hn :
  ∀ i, S.toPlaces T (n i) ∈ Z.1) (ho : ∀ i, S.IsIntegralOff T (S.termPosition (c i) (c' i) (γ i)))
  (i : j) {R : Matrix _ _ ℂ} {ρ : _ → ℝ} {r} : let a (p : Fin 𝔰.ϱ → T₀) := padTuple (p · |>.1) t
  let ω p := Units.map (ratToPlaces T) ∘ a p
  let y i := r ^ 2 * ‖∑ p,
    S.cosetAmplitude T (c i) (S.reduction (n i)) (c' i) (weylElem 𝔰.ϱ (a p) * γ i)‖ ^ 2
  let G := (∏ v, (‖Φ v t.1‖ ^ 2 - S.N ^ 2)) ^ (𝔰.k - 1)
  (∀ i, R = .gram ℂ fun p ↦ ρ p • besselCorrelation volume (.toLp 2 <| S.besselFn ·) (S.ratToInf
    (weylElem 𝔰.ϱ (a p) * γ i))) → (∀ p, ρ p * (F.headDensity 𝔰.ϱ (ω p) 1).toReal = r * √G) →
    (∀ i p, S.IsIntegralOff T (S.termPosition (c i) (c' i) (weylElem 𝔰.ϱ (a p) * γ i))) → ∀ᶠ L in
    (𝓝 0).smallSets, IsOpen L ∧ IsCompact L ∧ 0 ∈ L → ∑ i, y i ≤ (1 + S.b⁻¹ ^ 6) * S.packetConst *
    (∑ p, ∑ q, R p q * (F.topKernel L Z (ω p) (ω q) / volume.real L / Z.massRatio.toReal)).re :=
```
