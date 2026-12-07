---
type: lemma
title: "A finite correlation entry times the archimedean correlation is a coset amplitude"
status: draft
source:
  kind: note
depends_on: [grh_term_position_floor_group_spec, grh_principal_level_eq_unitary_level, grh_mem_unitary_level_iff, grh_inv_mul_simple_root_sum_mem, grh_simple_root_sum_mul, grh_simple_root_sum_inv, grh_mem_unitri_group_of_mem_bessel_u, grh_to_lat_basis_mem_bessel_u, grh_incl_h_fin_mem_bessel_h, grh_mem_unitri_group_of_mem_floor_group, grh_bessel_s_le_normalizer_bessel_u, grh_unipotent_char_eq_of_mem_principal_level, lib_finite_adele_character_annihilator_inverse_different, grh_exists_to_places_eq, grh_exists_rat_approx_unipotent_char_eq, grh_tsum_class_cutoff_eq_one, grh_bessel_kernel_bessel_u_mul, grh_is_mul_right_invariant_group_measure, grh_group_measure_ne_top, grh_is_haar_measure_haar_u, grh_big_cell_unique, grh_amplitude_abs_lt_top_and_cut_le, grh_exists_cutoff_class_unip, grh_is_box_partition_epsilon]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_g_idele, grh_is_filling_level, grh_level_2, grh_filling_classes, grh_filling_g_2, grh_term_position, grh_weyl_elem, grh_coset_amplitude, grh_bessel_correlation, grh_bessel_fn, grh_rat_to_inf, grh_head_density, grh_integral_place_phase, grh_group_measure, grh_is_std_level, grh_integral_place, grh_filling_g_fin, grh_amplitude, grh_amplitude_abs, grh_bessel_kernel, grh_terms_over, grh_class_unip, grh_class_cutoff, grh_rat_to_fin, grh_unipotent_char, grh_char_on_places, grh_self_dual_char, grh_simple_root_sum, grh_bessel_u, grh_incl_h_fin, grh_formalization_conventions, grh_rat_to_places]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.correlation_smul_eq_cosetAmplitude"
  module: "New.Filling.GlobalToLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalToLocal.lean"
  lines: "302-376"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md), let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) for $`E`$ and a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, with [classes](../definitions/grh_filling_classes.md) $`\mathcal C_S`$, rational [unitary group](../definitions/grh_filling_g_2.md) $`G_S(E)`$, lattice stabilizer $`K^{\mathrm{lat}}`$, reduction $`\mathrm{red}`$ and [Bessel functions](../definitions/grh_bessel_fn.md) $`W_S`$, and fix a side $`\pi`$. Let $`T`$ be a finite set of finite places of $`E`$, stable under conjugation, such that the [idele](../definitions/grh_g_idele.md) $`g^{-1}`$ is integral at every finite place outside $`T`$. Let $`A=\prod_{w\in T}E_w`$ carry an [integral place](../definitions/grh_integral_place.md) structure $`P`$, let $`\iota_T\colon E\to A`$ be the diagonal map, $`x\mapsto x_T`$ the evaluation at $`T`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) over $`A`$ that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$, with principal congruence subgroup $`K(g)`$, integral unitary group $`K`$, and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$.

Let $`Z`$ be an intermediate group, $`K(g)\le Z\le K`$. Write $`\mathrm{Cos}(Z)`$ for the finite set of right cosets $`K(g)a`$, $`a\in Z`$, with chosen representatives $`c^\circ\in Z`$, and $`W_Z`$ for the finite Bessel vector of $`Z`$, $`W_Z(y)_c=\chi_g(y\,(c^\circ)^{-1})`$, with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md) of $`F`$. For a sequence $`q\colon\mathbb N\to A^\times`$ and $`l`$ in the unitary group over $`A`$ put
```math
\mathcal J_Z(q,l)=\kappa_\varrho(q,1)\,\mathcal C_{\mathsf M}\bigl(W_Z,w_\varrho(q)\,l^{-1}\bigr)\in\mathbb C^{\mathrm{Cos}(Z)\times\mathrm{Cos}(Z)},
```
with $`\kappa_\varrho`$ the [head density](../definitions/grh_head_density.md) of $`F`$ (taken as a real number), $`\mathcal C_{\mathsf M}`$ the [Bessel correlation](../definitions/grh_bessel_correlation.md) for $`\mathsf M`$ and $`w_\varrho`$ the [Weyl element](../definitions/grh_weyl_elem.md).

Let $`\sigma\in G_S(E)`$ fix all $`e_a`$ and $`e_a^*`$ ($`a<\varrho`$), let $`p\colon\mathbb N\to E^\times`$, $`c,c'\in\mathcal C_S`$, $`k\in K^{\mathrm{lat}}`$, and $`a,b\in\mathrm{Cos}(Z)`$. Assume that the [term position](../definitions/grh_term_position.md) $`\mathrm{pos}_S(c,c',w_\varrho(p)\sigma)`$ and its inverse have entries integral at every finite place outside $`T`$, and that $`(k_T)^{-1}a^\circ(b^\circ)^{-1}\in K(g)`$. Put $`q=\iota_T\circ p`$ and $`\gamma=w_\varrho(p)\sigma`$. Then
```math
\mathcal J_Z\bigl(q,(\mathrm{pos}_S(c,c',\sigma)_T)^{-1}\bigr)_{(a,b)}\cdot\mathcal C\bigl(W_S,\gamma_\infty\bigr)=\kappa_\varrho(q,1)\,\mathsf M\bigl(K(g)\bigr)\,A^{\mathrm{cos}}_{S,T,\pi}\bigl(c,\mathrm{red}(k),c',\gamma\bigr),
```
where $`\mathcal C(W_S,\gamma_\infty)`$ is the [Bessel correlation](../definitions/grh_bessel_correlation.md) for the Haar measure at the [archimedean image](../definitions/grh_rat_to_inf.md) $`\gamma_\infty`$, $`A^{\mathrm{cos}}`$ is the [coset amplitude](../definitions/grh_coset_amplitude.md), and $`\kappa_\varrho(q,1)`$ and $`\mathsf M(K(g))`$ are taken as real numbers.

## Proof

**Step 0 (notation and standing facts).**

*Groups.* Write $`G_f=G^{\mathrm{lat}}_f`$ for the [finite adelic unitary group in the lattice basis](../definitions/grh_filling_g_fin.md) and $`G_T`$ for the unitary group over $`A`$ of the split Gram matrix with the lattice middle block. The map $`x\mapsto x_T`$ evaluates every entry at the places of $`T`$. It is induced by a unital ring homomorphism $`\mathbb A_{E,f}\to A`$ that commutes with the involution, so it is a group homomorphism $`G_f\to G_T`$. It maps the identity entries and the zero entries of a matrix to identity and zero entries. Let $`O=\prod_{w\in T}\mathcal O_w`$ be the compact open subring of the semilocal field $`A`$. By the definition of an [integral place](../definitions/grh_integral_place.md), $`O`$ is the integral subring of $`P`$. For $`a\in A^\times`$ let $`\Gamma(a)\le G_T`$ be the principal congruence subgroup modulo $`a`$ with respect to $`O`$. Then $`K(g)=\Gamma(g_F)`$, with $`g_F`$ the unit of $`F`$, and $`K=\Gamma(1)`$. The group $`\Gamma(g_F)`$ is open in $`G_T`$, because $`O`$ is open. By the definition of a [filling level](../definitions/grh_is_filling_level.md), $`g_F=g_T`$ and $`\psi_P=\psi_{S,T}`$, where $`\psi_{S,T}(y)=\psi_S(s_T(y))`$ is the [pulled-back character](../definitions/grh_char_on_places.md), $`s_T`$ is extension by zero, and $`\psi_S(x)=\psi_f(-\varpi^{-1}x)`$ is the [self-dual character](../definitions/grh_self_dual_char.md).

*Integrality off $`T`$.* An element $`x\in G_f`$ is *integral off $`T`$&#8203;* if the entries of $`x`$ and $`x^{-1}`$ lie in the subring $`\mathbb A^{\mathrm{int},T}_{E,f}`$ of adeles integral at all finite places outside $`T`$. These elements form a subgroup of $`G_f`$, which contains $`K^{\mathrm{lat}}`$. Let $`K_S(g)=\ker(\mathrm{red})\le K^{\mathrm{lat}}`$ be the principal congruence subgroup of $`S`$. By [the principal level as a unitary level](grh_principal_level_eq_unitary_level.md), $`K_S(g)=\{h\in G_f: h,h^{-1}\in\mathrm{GL}(\widehat{\mathcal O}_E),\ g^{-1}(h-1)\in\mathrm{Mat}(\widehat{\mathcal O}_E)\}`$.

*Unipotent groups and characters.* Write $`\mathsf U(E)`$, $`\mathsf U_f`$, $`\mathsf U_T`$ for the [Bessel unipotent subgroups](../definitions/grh_bessel_u.md) of $`G_S(E)`$, $`G_f`$, $`G_T`$, and $`\mathsf U_d(g)=\{u\in\mathsf U(E):\mathrm{pos}_S(d,d,u)\in K_S(g)\}`$ for the [class unipotent group](../definitions/grh_class_unip.md) of $`d\in\mathcal C_S`$. Note that $`\mathrm{pos}_S(d,d,u)=h_d^{-1}u_fh_d`$. Let $`\mathrm{sr}(\cdot)`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md) (in any of the groups), and $`\chi_S(x)=\psi_S(g^{-1}\mathrm{sr}(x))`$ the [unipotent character](../definitions/grh_unipotent_char.md) on $`G_f`$. Since $`\psi_f`$ takes values in the unit circle, $`|\chi_S|=1`$. The [Bessel phase](../definitions/grh_integral_place_phase.md) $`\chi_g`$ on $`G_T`$ is defined as follows. Put $`S_y=\{u\in\mathsf U_T:u^{-1}y\in K(g)\}`$. Then $`\chi_g(y)=\psi_P(g_F^{-1}\mathrm{sr}(u_y))`$ for the chosen $`u_y\in S_y`$ if $`S_y\ne\varnothing`$, and $`\chi_g(y)=0`$ otherwise. In particular $`|\chi_g|\le1`$.

*Archimedean objects.* Let $`\mu`$ be the measure on $`G_\infty=\prod_vG_1`$ used in the amplitude and in $`\mathcal C(W_S,\cdot)`$: the product of the Cayley-chart measures. Each factor is a left Haar measure by [the Haar property of the Cayley-chart measure](grh_is_haar_measure_haar_u.md), and is $`\sigma`$-finite. So $`\mu`$ is left invariant: for fixed $`x`$, the image of $`\mu`$ under $`y\mapsto xy`$ agrees with $`\mu`$ on measurable rectangles, hence everywhere by uniqueness of $`\sigma`$-finite product measures. The maps $`\gamma\mapsto\gamma_\infty`$ and $`\gamma\mapsto\gamma_f`$ are homomorphisms. Let $`B=\prod_{v\mid\infty} I_v`$, where $`I_v`$ is the finite coordinate set of the local Bessel system at $`v`$. For $`\delta\in G_S(E)`$ write $`\mathcal K(\delta,y)\in\mathbb C^{B\times B}`$ for the [Bessel kernel](../definitions/grh_bessel_kernel.md) $`\mathcal K(\delta,y)_{(i,j)}=(W_S)_i(y)\overline{(W_S)_j(\delta_\infty^{-1}y)}`$. Write $`A(c,c',\delta)`$ for the [amplitude](../definitions/grh_amplitude.md) and $`A^{\mathrm{abs}}(c,c',\delta)`$ for the [absolute amplitude](../definitions/grh_amplitude_abs.md). Write $`\tau\colon[0,\infty]\to\mathbb R`$ for conversion to a real number as in item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The cutoffs $`\beta_d`$ are measurable: by definition $`\beta_d`$ is the product of the cutoff of [the class unipotent cutoff lemma](grh_exists_cutoff_class_unip.md), which is measurable, and the chosen box partition, which is measurable by [the box-partition lemma](grh_is_box_partition_epsilon.md). The local Bessel maps are continuous by the definition of the [Bessel function](../definitions/grh_bessel_fn.md), so $`W_S`$ is continuous.

*Data of the statement.* Put $`\gamma=w_\varrho(p)\sigma`$, $`P=\mathrm{pos}_S(c,c',\gamma)\in G_f`$ (integral off $`T`$ by hypothesis), $`s=\mathrm{red}(k)`$, and $`X=\mathcal T(c,s,c')`$, the set of [terms over](../definitions/grh_terms_over.md) $`(c,s,c')`$. For $`w=(u,u')\in\mathcal W:=\mathsf U(E)\times\mathsf U(E)`$ put $`\delta(w)=u\gamma u'^{-1}`$. Let $`Q(w)`$ be the condition defining the [coset amplitude](../definitions/grh_coset_amplitude.md): $`\mathrm{pos}_S(c,c,u)`$ is integral off $`T`$ and $`\delta(w)\in X`$. Thus $`A^{\cos}=A^{\cos}_{S,T,\pi}(c,s,c',\gamma)=\sum'_{w\in\mathcal W}\mathbf 1_{Q(w)}A(c,c',\delta(w))`$. The set $`\mathcal W`$ is countable, since $`E`$ is countable.

*Measure theory.* $`G_T`$ is a second countable locally compact group: it is a closed subgroup of $`\mathrm{GL}_I(A)`$, and $`A`$ is a finite product of local fields. Its Borel $`\sigma`$-algebra on $`G_T\times G_T`$ is the product $`\sigma`$-algebra, and multiplication and inversion are continuous. The [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ is s-finite. It is built from the s-finite measures $`\theta,\mu_H`$ of the level, Dirac masses and pushforwards of Haar volumes by densities, products, pushforwards and convolutions, all of which preserve s-finiteness. So Tonelli's and Fubini's theorems apply to $`\mathsf M\otimes\mu`$. We use the Bochner integral of item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). We use two standard facts.

(P) *Product formula.* For s-finite $`\mu_1,\mu_2`$ and measurable $`f_1\colon X_1\to\mathbb C`$, $`f_2\colon X_2\to\mathbb C`$ (or $`\mathbb C^{B\times B}`$, coordinatewise), $`\int f_1(x_1)f_2(x_2)\,d(\mu_1\otimes\mu_2)=\int f_1\,d\mu_1\cdot\int f_2\,d\mu_2`$. Proof: by Tonelli, $`\int|f_1\otimes f_2|=\int|f_1|\cdot\int|f_2|`$ in $`[0,\infty]`$. If both $`f_i`$ are integrable, the formula is Fubini. If one $`f_i`$ vanishes a.e., both sides are $`0`$. Otherwise both $`\int|f_i|>0`$ and one of them is $`\infty`$. Then $`f_1\otimes f_2`$ is not integrable and one factor on the right is not integrable, so both sides are $`0`$.

(S) *Series.* If $`(g_w)_{w\in\mathcal W}`$ is a countable family of measurable integrable functions with $`\sum_w\int\|g_w\|<\infty`$, then $`\sum_wg_w`$ converges absolutely a.e. to an integrable function and $`\int\sum_wg_w=\sum_w\int g_w`$. This is [Folland, *Real Analysis*, 2nd ed., Theorem 2.25], applied coordinatewise.

**Step 1 (facts on the Bessel phase).**

(1a) *If $`u\in\mathsf U_T`$ and $`u^{-1}y\in K(g)`$, then $`\chi_g(y)=\psi_P(g_F^{-1}\mathrm{sr}(u))`$.* Here $`S_y\ni u`$ is nonempty. Let $`u_0=u_y`$ be the chosen element, so $`\chi_g(y)=\psi_P(g_F^{-1}\mathrm{sr}(u_0))`$. Then $`v:=u_0^{-1}u=(u_0^{-1}y)(u^{-1}y)^{-1}\in K(g)\cap\mathsf U_T`$. By [integrality of the scaled simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (ring $`A`$, subring $`O`$, unit $`g_F`$; $`v`$ and $`v^{-1}`$ have entries in $`O`$ and $`g_F^{-1}(v-1)`$ has entries in $`O`$), $`g_F^{-1}\mathrm{sr}(v)\in O`$. Elements of $`\mathsf U_T`$ lie in the Bessel subgroup $`\mathsf S=Q_{\varrho+1}`$ by [unitriangularity of Bessel unipotents](grh_mem_unitri_group_of_mem_bessel_u.md). So by [additivity](grh_simple_root_sum_mul.md) of $`\mathrm{sr}`$ on $`\mathsf S`$ and $`\mathrm{sr}`$ [of an inverse](grh_simple_root_sum_inv.md), $`\mathrm{sr}(v)=\mathrm{sr}(u)-\mathrm{sr}(u_0)`$. Condition 2 of an [integral place](../definitions/grh_integral_place.md), with $`r=1\in O`$, gives $`\psi_P=1`$ on $`O`$. Hence $`\psi_P(g_F^{-1}\mathrm{sr}(u))=\psi_P(g_F^{-1}\mathrm{sr}(u_0))\,\psi_P(g_F^{-1}\mathrm{sr}(v))=\chi_g(y)`$.

(1b) *For $`u\in\mathsf U_T`$ and $`y\in G_T`$, $`\chi_g(uy)=\psi_P(g_F^{-1}\mathrm{sr}(u))\,\chi_g(y)`$.* If $`S_y\ni u_0`$, then $`uu_0\in\mathsf U_T`$ and $`(uu_0)^{-1}uy=u_0^{-1}y\in K(g)`$. By (1a) and additivity of $`\mathrm{sr}`$ on $`\mathsf S`$, $`\chi_g(uy)=\psi_P(g_F^{-1}\mathrm{sr}(u))\psi_P(g_F^{-1}\mathrm{sr}(u_0))=\psi_P(g_F^{-1}\mathrm{sr}(u))\chi_g(y)`$. If $`S_y=\varnothing`$, then $`S_{uy}=\varnothing`$: from $`v\in S_{uy}`$ we would get $`u^{-1}v\in S_y`$. So both sides are $`0`$.

(1c) *For $`k'\in K(g)`$, $`\chi_g(yk')=\chi_g(y)`$.* Since $`u^{-1}yk'\in K(g)\iff u^{-1}y\in K(g)`$, we have $`S_{yk'}=S_y`$. If this set is empty both values are $`0`$. Otherwise both equal $`\psi_P(g_F^{-1}\mathrm{sr}(u))`$ for any $`u\in S_y`$, by (1a). As $`K(g)`$ is open, $`\chi_g`$ is locally constant, hence continuous.

(1d) *If $`\chi_g(y)\ne0`$, there is $`u\in\mathsf U_T`$ with $`u^{-1}y\in K(g)`$.* This is the definition.

**Step 2 (dictionary between $`G_f`$ and $`G_T`$).**

(2a) *For $`x\in G_f`$: $`x\in K_S(g)`$ if and only if $`x`$ is integral off $`T`$ and $`x_T\in K(g)`$.* By Step 0, $`K_S(g)=\Gamma_{J_{\mathbb A_{E,f}}}(g)`$. Since $`g^{-1}`$ is integral off $`T`$, [membership in unitary levels](grh_mem_unitary_level_iff.md) (with $`u=g`$) gives: $`x\in K_S(g)`$ if and only if $`x`$ is integral off $`T`$ and $`x_T\in\Gamma(g_T)`$. Finally $`\Gamma(g_T)=\Gamma(g_F)=K(g)`$.

(2b) *For $`x\in G_f`$ integral off $`T`$: $`\psi_P(g_F^{-1}\mathrm{sr}(x_T))=\chi_S(x)`$.* Put $`a=g^{-1}\mathrm{sr}(x)\in\mathbb A_{E,f}`$. Then $`a`$ is integral off $`T`$, since $`g^{-1}`$ and the entries of $`x`$ are. Since evaluation is a ring homomorphism and $`\mathrm{sr}`$ is a sum of entries, $`a_T=g_T^{-1}\mathrm{sr}(x_T)=g_F^{-1}\mathrm{sr}(x_T)`$. The adele $`a-s_T(a_T)`$ has component $`0`$ at the places of $`T`$ and $`a_w`$ at the other places, so it lies in $`\widehat{\mathcal O}_E`$. The character $`\psi_S(x)=\psi_f(-\varpi^{-1}x)`$, with $`\varpi`$ the generator of the different, is trivial on $`\widehat{\mathcal O}_E`$ by [the annihilator of the finite adelic character](../library/tate_fourier_analysis/assets/lib_finite_adele_character_annihilator_inverse_different.md) (case $`c=-1`$). Hence $`\psi_P(a_T)=\psi_S(s_T(a_T))=\psi_S(a)\,\psi_S(s_T(a_T)-a)=\psi_S(a)=\chi_S(x)`$.

(2c) *For $`u\in\mathsf U(E)`$ and $`d\in\mathcal C_S`$: $`u_f\in\mathsf U_f`$ and $`\mathrm{pos}_S(d,d,u)\in\mathsf U_f`$. Moreover $`x_T\in\mathsf U_T`$ for every $`x\in\mathsf U_f`$.* By [definition](../definitions/grh_rat_to_fin.md), $`u_f=(B^{\mathrm{lat}})^{-1}u_{\mathbb A}B^{\mathrm{lat}}`$, where $`u_{\mathbb A}`$ is the entrywise image of $`u`$ under the unital ring homomorphism $`E\to\mathbb A_{E,f}`$. So $`u_{\mathbb A}\in\mathsf U_{\mathrm{std}}`$, and $`u_f\in\mathsf U_f`$ by [the lattice-basis criterion](grh_to_lat_basis_mem_bessel_u.md). The element $`h_d`$ lies in the Bessel middle subgroup $`\mathsf H=H_{\varrho+1}`$ by [the inclusion lemma](grh_incl_h_fin_mem_bessel_h.md), hence in $`Q_{\varrho+1}=\mathsf S`$ by [floor groups are unitriangular](grh_mem_unitri_group_of_mem_floor_group.md). So is $`h_d^{-1}`$. Since $`\mathsf S`$ normalizes $`\mathsf U_f`$ ([normalizer lemma](grh_bessel_s_le_normalizer_bessel_u.md)), $`\mathrm{pos}_S(d,d,u)=h_d^{-1}u_fh_d\in\mathsf U_f`$. The last assertion holds because $`\mathsf U`$ is defined by entries equal to $`\delta_{ij}`$ on a fixed pattern, and evaluation preserves $`0`$ and $`1`$.

(2d) *$`\mathsf M`$ is left invariant: $`\mathsf M(xB)=\mathsf M(B)`$ for $`x\in G_T`$ and Borel $`B`$.* Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), $`G_T`$ carries a Haar measure $`\nu`$ (left invariant, finite on compacts, positive on nonempty open sets, $`\sigma`$-finite) that is also right invariant. The measure $`\mathsf M`$ is s-finite and right invariant by [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md). Let $`A',B`$ be Borel and compute $`I=\int\!\!\int\mathbf 1_{A'}(x)\mathbf 1_B(y)\,d\nu(y)\,d\mathsf M(x)=\mathsf M(A')\nu(B)`$ in a second way. Left invariance of $`\nu`$ gives $`\int\mathbf 1_B(xy)\,d\nu(y)=\nu(x^{-1}B)=\nu(B)`$. Then Tonelli, followed by right invariance of $`\mathsf M`$ under $`x\mapsto xy^{-1}`$ for fixed $`y`$, gives

```math
I=\int\!\!\int\mathbf 1_{A'}(x)\mathbf 1_B(xy)\,d\mathsf M(x)\,d\nu(y)=\int\!\!\int\mathbf 1_{A'}(xy^{-1})\mathbf 1_B(x)\,d\mathsf M(x)\,d\nu(y)=\int\mathbf 1_B(x)\,\nu(A'^{-1}x)\,d\mathsf M(x)=\nu(A'^{-1})\,\mathsf M(B),
```

using Tonelli again and right invariance of $`\nu`$. So $`\mathsf M(A')\nu(B)=\nu(A'^{-1})\mathsf M(B)`$ for all Borel $`A',B`$. Fix $`B`$ with $`0<\nu(B)<\infty`$, for example a compact neighbourhood of $`1`$. For $`x\in G_T`$, right invariance of $`\nu`$ gives $`\mathsf M(xA')\nu(B)=\nu(A'^{-1}x^{-1})\mathsf M(B)=\nu(A'^{-1})\mathsf M(B)=\mathsf M(A')\nu(B)`$. Dividing by $`\nu(B)`$ gives $`\mathsf M(xA')=\mathsf M(A')`$.

**Step 3 (the phase on cells).** *Let $`d\in\mathcal C_S`$, $`u\in\mathsf U(E)`$, and $`x\in G_f`$ integral off $`T`$ with $`\mathrm{pos}_S(d,d,u)\,x\in K_S(g)`$. Then $`\chi_g(x_T)=\chi_S(u_f)^{-1}`$.*

Put $`\pi=\mathrm{pos}_S(d,d,u)`$. By (2a), $`\pi x`$ is integral off $`T`$ and $`(\pi x)_T\in K(g)`$. Since $`x`$ is integral off $`T`$, so is $`\pi`$. By (2c), $`\pi,u_f\in\mathsf U_f`$. Since $`\pi^{-1}(h_d^{-1}u_fh_d)=1\in K_S(g)`$, [the unipotent character on principal levels](grh_unipotent_char_eq_of_mem_principal_level.md) (with $`m`$ the representative of $`d`$) gives $`\chi_S(u_f)=\chi_S(\pi)`$, and (2b) gives $`\chi_S(\pi)=\psi_P(g_F^{-1}\mathrm{sr}(\pi_T))`$. Next, $`(\pi x)_T\in K(g)`$ means $`1^{-1}(\pi x)_T\in K(g)`$, so (1a) with $`u=1`$ gives $`\chi_g((\pi x)_T)=\psi_P(0)=1`$, since $`\mathrm{sr}(1)=0`$. Finally, $`\pi_T\in\mathsf U_T`$ by (2c), and (1b) gives

```math
1=\chi_g(\pi_Tx_T)=\psi_P(g_F^{-1}\mathrm{sr}(\pi_T))\,\chi_g(x_T)=\chi_S(u_f)\,\chi_g(x_T).
```

As $`|\chi_S(u_f)|=1`$, this gives $`\chi_g(x_T)=\chi_S(u_f)^{-1}`$.

**Step 4 (partition of unity).** *Let $`d\in\mathcal C_S`$ and $`x\in G_f`$. For $`u\in\mathsf U(E)`$ and $`y\in G_\infty`$ put $`B_d(x,u,y)=\beta_d(u_\infty y)`$ if $`\mathrm{pos}_S(d,d,u)x\in K_S(g)`$, and $`B_d(x,u,y)=0`$ otherwise. If $`x`$ is integral off $`T`$ and $`\chi_g(x_T)\ne0`$, then $`\sum_{u\in\mathsf U(E)}B_d(x,u,y)=1`$ in $`[0,\infty]`$ for every $`y`$.*

By (1d) there is $`u_T\in\mathsf U_T`$ with $`u_T^{-1}x_T\in K(g)`$. By [lifting from the places](grh_exists_to_places_eq.md) of $`T`$ there is $`\tilde u\in\mathsf U_f`$, integral off $`T`$, with $`\tilde u_T=u_T`$. Then $`\tilde u^{-1}x`$ is integral off $`T`$ and $`(\tilde u^{-1}x)_T=u_T^{-1}x_T\in K(g)`$, so $`\tilde u^{-1}x\in K_S(g)`$ by (2a). By [rational approximation](grh_exists_rat_approx_unipotent_char_eq.md) there is $`v\in\mathsf U(E)`$ with $`\tilde u^{-1}\mathrm{pos}_S(d,d,v)\in K_S(g)`$. Hence

```math
\mathrm{pos}_S(d,d,v)^{-1}x=\bigl(\tilde u^{-1}\mathrm{pos}_S(d,d,v)\bigr)^{-1}\bigl(\tilde u^{-1}x\bigr)\in K_S(g).
```

For $`w\in\mathsf U(E)`$, $`\mathrm{pos}_S(d,d,wv^{-1})\,x=\mathrm{pos}_S(d,d,w)\,\bigl(\mathrm{pos}_S(d,d,v)^{-1}x\bigr)`$. So $`\mathrm{pos}_S(d,d,wv^{-1})x\in K_S(g)`$ if and only if $`\mathrm{pos}_S(d,d,w)\in K_S(g)`$, that is, if and only if $`w\in\mathsf U_d(g)`$. The substitution $`u=wv^{-1}`$ is a bijection of $`\mathsf U(E)`$, and $`(wv^{-1})_\infty y=w_\infty(v_\infty^{-1}y)`$. So

```math
\sum_{u\in\mathsf U(E)}B_d(x,u,y)=\sum_{w\in\mathsf U_d(g)}\beta_d\bigl(w_\infty(v_\infty^{-1}y)\bigr)=1
```

by [the class cutoff partition of unity](grh_tsum_class_cutoff_eq_one.md) at the point $`v_\infty^{-1}y`$. That lemma's hypotheses hold because $`S`$ is admissible, and the Weil datum makes $`E`$ contain a primitive $`5040`$th root of unity.

**Step 5 (reduction).** Since $`\sigma\in GT(\varrho)`$, [the term-position lemma](grh_term_position_floor_group_spec.md) gives $`\mathrm{pos}_S(c,c',w_\varrho(p)\sigma)=w_\varrho(p_{\mathbb A})\mathrm{pos}_S(c,c',\sigma)`$ in $`G_f`$. Apply $`x\mapsto x_T`$. The entries of $`w_\varrho(p_{\mathbb A})`$ are $`0`$, $`1`$, or one of the coefficients $`p_{\mathbb A}(j)`$ and $`\overline{p_{\mathbb A}(j)}^{-1}`$ with $`0\le j<\varrho`$. Evaluation commutes with the involution, and for each such $`j`$ the $`T`$-component of $`p_{\mathbb A}(j)`$ is $`\iota_T(p(j))=q(j)`$. So $`w_\varrho(p_{\mathbb A})_T=w_\varrho(q)`$ and $`w_\varrho(q)\mathrm{pos}_S(c,c',\sigma)_T=P_T`$. With $`l=(\mathrm{pos}_S(c,c',\sigma)_T)^{-1}`$ this gives $`w_\varrho(q)l^{-1}=P_T`$. Hence $`\mathcal J_Z(q,l)=\kappa_\varrho(q,1)\,\mathcal C_{\mathsf M}(W_Z,P_T)`$. Both sides of the statement carry the real factor $`\kappa_\varrho(q,1)`$, so it suffices to prove, in $`\mathbb C^{B\times B}`$,

```math
\mathcal C_{\mathsf M}(W_Z,P_T)_{(a,b)}\cdot\mathcal C(W_S,\gamma_\infty)=\mathsf M(K(g))\,A^{\cos}.\qquad\text{(★)}
```

Here $`\mathsf M(K(g))<\infty`$ by [finiteness of the group measure on integral subgroups](grh_group_measure_ne_top.md), since $`K(g)\le\Gamma(1)`$.

**Step 6 (the summands as integrals).** For $`w=(u,u')\in\mathcal W`$ put $`\pi_w=\mathrm{pos}_S(c,c,u)_T\in G_T`$, and define on $`G_\infty`$ and on $`G_T\times G_\infty`$

```math
h_w(y)=\mathbf 1_{Q(w)}\,\tau\bigl(\beta_c(y)\beta_{c'}(\delta(w)_\infty^{-1}y)\bigr)\,\mathcal K(\delta(w),y),\qquad g_w(z,y)=\mathbf 1_{K(g)}(\pi_wz)\,h_w(u_\infty y).
```

These functions are measurable by Step 0, since $`K(g)`$ is open and $`\tau`$ is measurable. We claim

```math
\int g_w\,d(\mathsf M\otimes\mu)=\mathsf M(K(g))\,\mathbf 1_{Q(w)}\,A(c,c',\delta(w)).
```

Indeed $`g_w(z,y)=\mathbf 1_{\pi_w^{-1}K(g)}(z)\,h_w(u_\infty y)`$. By (P), the integral is $`\mathsf M(\pi_w^{-1}K(g))\int h_w(u_\infty y)\,d\mu(y)`$. Here $`\mathsf M(\pi_w^{-1}K(g))=\mathsf M(K(g))`$ by (2d). The integral $`\int h_w(u_\infty y)\,d\mu(y)`$ equals $`\int h_w\,d\mu`$, because $`y\mapsto u_\infty y`$ preserves $`\mu`$; this holds for totalized integrals as well. By the definition of the amplitude, $`\int h_w\,d\mu=\mathbf 1_{Q(w)}A(c,c',\delta(w))`$. Consequently

```math
\mathsf M(K(g))\,A^{\cos}=\sum_{w\in\mathcal W}{}^{'}\int g_w\,d(\mathsf M\otimes\mu),
```

since multiplying an unordered sum by a real scalar commutes with summation: if the scalar is $`0`$ both sides vanish, and otherwise summability is unaffected, with both sums equal to zero in the nonsummable case by item 17 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

**Step 7 (absolute convergence).** We have $`\|g_w(z,y)\|\le\mathbf 1_{K(g)}(\pi_wz)\|h_w(u_\infty y)\|`$. By Tonelli, (2d) and the left invariance of $`\mu`$, $`\int\|g_w\|\le\mathsf M(K(g))\int\|h_w\|\,d\mu`$. Since $`0\le\tau(t)\le t`$ and $`Q(w)`$ implies $`\delta(w)\in X`$,

```math
\int\|h_w\|\,d\mu\le\mathbf 1_X(\delta(w))\int\beta_c(y)\beta_{c'}(\delta(w)_\infty^{-1}y)\,\|\mathcal K(\delta(w),y)\|\,d\mu(y)=\mathbf 1_X(\delta(w))\,A^{\mathrm{abs}}(c,c',\delta(w)).
```

The map $`w\mapsto\delta(w)`$ is injective on $`\mathcal W`$. Indeed, if $`u\gamma u'^{-1}=v\gamma v'^{-1}`$ with $`\gamma=w_\varrho(p)\sigma`$ and $`\sigma\in GT(\varrho)`$, then $`(u,u')=(v,v')`$ by [uniqueness in the big cell](grh_big_cell_unique.md) (over the field $`E`$, with $`q=p`$). Hence

```math
\sum_w\int\|g_w\|\,d(\mathsf M\otimes\mu)\le\mathsf M(K(g))\sum_{\gamma'\in X}A^{\mathrm{abs}}(c,c',\gamma')<\infty.
```

The last sum is finite by [absolute convergence of amplitudes](grh_amplitude_abs_lt_top_and_cut_le.md), applied with the subset $`G_S(E)`$, the class $`c`$, the element $`s`$ and $`c'`$. Its hypotheses are admissibility and the $`5040`$th roots of unity from the Weil datum. Also $`\mathsf M(K(g))<\infty`$ by Step 5. In particular each $`g_w`$ is integrable, and the family $`\bigl(\int g_w\bigr)_w`$ is absolutely summable.

**Step 8 (the pointwise identity).** Put

```math
\Phi(z,y)=\chi_g(z)\,\overline{\chi_g\bigl(P_T^{-1}z\,a^\circ(b^\circ)^{-1}\bigr)}\,\mathcal K(\gamma,y).
```

We show that for every $`(z,y)\in G_T\times G_\infty`$ the family $`(g_w(z,y))_w`$ is absolutely summable with sum $`\Phi(z,y)`$. Fix $`(z,y)`$. By [lifting from the places](grh_exists_to_places_eq.md) of $`T`$ choose $`x\in G_f`$ integral off $`T`$ with $`x_T=z`$. Put $`\xi=P^{-1}xk\in G_f`$. It is integral off $`T`$, because $`P`$ and $`x`$ are and $`k\in K^{\mathrm{lat}}`$. Then $`\xi_T\cdot k_T^{-1}a^\circ(b^\circ)^{-1}=P_T^{-1}z\,a^\circ(b^\circ)^{-1}`$. By hypothesis $`k_T^{-1}a^\circ(b^\circ)^{-1}\in K(g)`$, so (1c) gives $`\chi_g(P_T^{-1}za^\circ(b^\circ)^{-1})=\chi_g(\xi_T)`$. Thus $`\Phi(z,y)=\chi_g(x_T)\overline{\chi_g(\xi_T)}\,\mathcal K(\gamma,y)`$.

(8a) *For $`w=(u,u')`$: [$`\pi_wz\in K(g)`$ and $`Q(w)`$] holds if and only if [$`\mathrm{pos}_S(c,c,u)x\in K_S(g)`$ and $`\mathrm{pos}_S(c',c',u')\xi\in K_S(g)`$].* Since $`x`$ is integral off $`T`$, $`\mathrm{pos}_S(c,c,u)`$ is integral off $`T`$ if and only if $`\mathrm{pos}_S(c,c,u)x`$ is. Since $`\pi_wz=(\mathrm{pos}_S(c,c,u)x)_T`$, (2a) shows that [$`\pi_wz\in K(g)`$ and $`\mathrm{pos}_S(c,c,u)`$ integral off $`T`$] is equivalent to $`L:=\mathrm{pos}_S(c,c,u)x\in K_S(g)`$. Assume this and put $`m=\mathrm{pos}_S(c,c',\delta(w))=h_c^{-1}u_f\gamma_fu'^{-1}_fh_{c'}`$. From $`P^{-1}=h_{c'}^{-1}\gamma_f^{-1}h_c`$ one computes

```math
\mathrm{pos}_S(c',c',u')\,\xi=h_{c'}^{-1}u'_f\gamma_f^{-1}h_c\,x\,k=m^{-1}L\,k.
```

If $`\delta(w)\in X`$, then $`m\in K^{\mathrm{lat}}`$ with $`\mathrm{red}(m)=\mathrm{red}(k)`$. So $`m^{-1}Lk\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(m^{-1}Lk)=\mathrm{red}(k)^{-1}\cdot1\cdot\mathrm{red}(k)=1`$, that is, $`m^{-1}Lk\in K_S(g)`$. Conversely, if $`n:=m^{-1}Lk\in K_S(g)`$, then $`m=Lkn^{-1}\in K^{\mathrm{lat}}`$ and $`\mathrm{red}(m)=\mathrm{red}(k)`$, so $`\delta(w)\in X`$.

(8b) *For every $`w=(u,u')`$,*

```math
g_w(z,y)=\tau\bigl(B_c(x,u,y)\,B_{c'}(\xi,u',\gamma_\infty^{-1}y)\bigr)\,\chi_g(x_T)\overline{\chi_g(\xi_T)}\,\mathcal K(\gamma,y),
```

*with $`B_d`$ as in Step 4.* Since $`\delta(w)_\infty=u_\infty\gamma_\infty u'^{-1}_\infty`$, we have $`\delta(w)_\infty^{-1}u_\infty y=u'_\infty(\gamma_\infty^{-1}y)`$. By definition and (8a),

```math
g_w(z,y)=\mathbf 1\bigl[\mathrm{pos}_S(c,c,u)x\in K_S(g),\ \mathrm{pos}_S(c',c',u')\xi\in K_S(g)\bigr]\ \tau\bigl(\beta_c(u_\infty y)\beta_{c'}(u'_\infty\gamma_\infty^{-1}y)\bigr)\,\mathcal K(\delta(w),u_\infty y).
```

If one of the two conditions fails, both sides of the claim are $`0`$. If both hold, [the Bessel kernel under unipotents](grh_bessel_kernel_bessel_u_mul.md) gives $`\mathcal K(\delta(w),u_\infty y)=\chi_S(u_f)^{-1}\chi_S(u'_f)\,\mathcal K(\gamma,y)`$. Step 3 applied to $`(c,u,x)`$ and to $`(c',u',\xi)`$ gives $`\chi_g(x_T)=\chi_S(u_f)^{-1}`$ and $`\chi_g(\xi_T)=\chi_S(u'_f)^{-1}`$. As $`|\chi_S(u'_f)|=1`$, $`\chi_S(u'_f)=\chi_g(\xi_T)^{-1}=\overline{\chi_g(\xi_T)}`$. Moreover, under the two conditions $`B_c(x,u,y)B_{c'}(\xi,u',\gamma_\infty^{-1}y)=\beta_c(u_\infty y)\beta_{c'}(u'_\infty\gamma_\infty^{-1}y)`$. This proves (8b).

(8c) *Summation.* Put $`r=\chi_g(x_T)\overline{\chi_g(\xi_T)}\,\mathcal K(\gamma,y)=\Phi(z,y)`$ and $`f(w)=B_c(x,u,y)B_{c'}(\xi,u',\gamma_\infty^{-1}y)\in[0,\infty]`$. If either phase vanishes, Step 3 rules out its cell condition for every rational unipotent, since the inverse of a unit-circle character value is nonzero. Thus (8a) forces $`g_w(z,y)=0`$ for every $`w`$, and the sum is $`0=r`$. Otherwise Step 4, applied to $`(c,x,y)`$ and to $`(c',\xi,\gamma_\infty^{-1}y)`$, gives $`\sum_uB_c(x,u,y)=1`$ and $`\sum_{u'}B_{c'}(\xi,u',\gamma_\infty^{-1}y)=1`$. Since sums of nonnegative extended reals over a product split as products, $`\sum_{w\in\mathcal W}f(w)=1`$. Then each $`f(w)\le1`$ is finite, $`\sum_w\tau(f(w))=\tau\bigl(\sum_wf(w)\bigr)=1`$ as a convergent series of nonnegative reals, and by (8b) the family $`g_w(z,y)=\tau(f(w))\,r`$ is absolutely summable with sum $`r=\Phi(z,y)`$.

**Step 9 (conclusion).** By Steps 6, 7 and (S),

```math
\mathsf M(K(g))\,A^{\cos}=\sum_w{}^{'}\int g_w\,d(\mathsf M\otimes\mu)=\int\sum_wg_w\,d(\mathsf M\otimes\mu)=\int\Phi\,d(\mathsf M\otimes\mu),
```

the last equality by Step 8. The function $`\Phi`$ is measurable, because $`\chi_g`$ is continuous by (1c) and $`W_S`$ is continuous. Fix a coordinate $`i=(i_1,i_2)\in B\times B`$. By (P),

```math
\int\Phi_i\,d(\mathsf M\otimes\mu)=\int\chi_g(z)\overline{\chi_g\bigl(P_T^{-1}za^\circ(b^\circ)^{-1}\bigr)}\,d\mathsf M(z)\cdot\int(W_S)_{i_1}(y)\overline{(W_S)_{i_2}(\gamma_\infty^{-1}y)}\,d\mu(y).
```

The second factor is $`\mathcal C(W_S,\gamma_\infty)_i`$ by the definition of the [Bessel correlation](../definitions/grh_bessel_correlation.md). For the first factor, the image of $`\mathsf M`$ under $`z\mapsto z(a^\circ)^{-1}`$ is $`\mathsf M`$ ([right invariance](grh_is_mul_right_invariant_group_measure.md)). So it equals

```math
\int\chi_g\bigl(z(a^\circ)^{-1}\bigr)\overline{\chi_g\bigl(P_T^{-1}z(b^\circ)^{-1}\bigr)}\,d\mathsf M(z)=\int W_Z(z)_a\,\overline{W_Z(P_T^{-1}z)_b}\,d\mathsf M(z)=\mathcal C_{\mathsf M}(W_Z,P_T)_{(a,b)}.
```

Hence the $`i`$-th coordinate of $`\mathsf M(K(g))A^{\cos}`$ is $`\mathcal C_{\mathsf M}(W_Z,P_T)_{(a,b)}\,\mathcal C(W_S,\gamma_\infty)_i`$ for every $`i`$. This is (★). Multiplying (★) by $`\kappa_\varrho(q,1)`$ and using Step 5 gives the statement. $`\blacksquare`$

## Formalization

```lean
lemma IsFillingLevel.correlation_smul_eq_cosetAmplitude [S.IsAdmissible] [Side] {σ p c c'} {Z :
  F.IntermediateGroup} {k : S.latStabilizer} (u : σ ∈ GT 𝔰.ϱ) (o : S.IsIntegralOff T
  (S.termPosition c c' (weylElem 𝔰.ϱ p * σ))) {a b : Z.Cosets} (e : (S.toPlaces T k)⁻¹ * a.out.1 *
  b.out.1⁻¹ ∈ F.congGroup) : let q := Units.map (ratToPlaces T) ∘ p; let γ := weylElem 𝔰.ϱ p * σ
    F.correlation Z q (S.toPlaces T (S.termPosition c c' σ))⁻¹ (a, b) • besselCorrelation volume
      (.toLp 2 <| S.besselFn ·) (S.ratToInf γ) = (F.headDensity 𝔰.ϱ q 1).toReal •
      F.groupMeasure.real F.congGroup • S.cosetAmplitude T c (S.reduction k) c' γ
```
