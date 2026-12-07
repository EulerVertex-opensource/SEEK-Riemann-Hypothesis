---
type: lemma
title: "A filling level gives a finite sieve system of normalized floor forms"
status: draft
source:
  kind: note
depends_on: [grh_exists_intermediate_group_lines, grh_is_cut_bessel_vector, grh_is_std_level_gauge, grh_is_std_level_enorm_floor_form_le, grh_denom_index_ne_zero, grh_is_std_level_lintegral_form_majorant_ne_top, grh_floor_form_top_eq_integral, grh_continuous_top_kernel, grh_enorm_floor_form_le, grh_form_integrand_one_eq, grh_enorm_integral_phase_eq_upper_pairing, grh_gap_floor_zero_form_le_main_term, grh_group_measure_box_set_le, grh_gen_index_eq_inv_prod_norm, grh_group_measure_ne_top, grh_stack_measure_ne_zero, grh_is_mul_right_invariant_group_measure, grh_gap_integral_succ_floor_eq, grh_ae_mem_floor_unipotent, grh_unipotent_below_le_unitri_group, grh_weyl_elem_succ, grh_commute_weyl_elem, grh_desc_conv_succ]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_filling_2, grh_filling_is_admissible, grh_shape_k, grh_shape_n, grh_integral_place, grh_level_2, grh_is_filling_level, grh_g_idele, grh_filling_g, grh_fixing_set, grh_sieve_system, grh_unit_or_one, grh_floor_form, grh_group_measure, grh_integral_place_phase, grh_stack_measure, grh_floor_modulus, grh_char_on_places, grh_fin_head_weight, grh_frequency_gain, grh_semilocal_field, grh_place_2, grh_integral_place_r, grh_is_std_level, grh_is_lattice_level, grh_gauge, grh_is_bessel, grh_gen_index_2, grh_denom_index, grh_form_frame_gram, grh_shape_top, grh_head_density, grh_weyl_elem, grh_weyl_ratio, grh_bessel_correlation, grh_form_majorant, grh_form_modulus, grh_form_integrand, grh_form_integrand_one, grh_upper_pairing, grh_translate_pairing, grh_floor_zero_form, grh_floor_weyl, grh_weyl_law, grh_floor_measure, grh_heisenberg_measure, grh_floor_unipotent, grh_rat_to_places]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsFillingLevel.exists_finite_sieveSystem"
  module: "New.Filling.FiniteSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FiniteSystem.lean"
  lines: "235-293"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md), $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with [number of indices](../definitions/grh_shape_k.md) $`k`$ and [number of frame vectors](../definitions/grh_shape_n.md) $`n`$, and $`S`$ an [admissible](../definitions/grh_filling_is_admissible.md) [filling datum](../definitions/grh_filling_2.md) with scale $`b`$ and [level element](../definitions/grh_filling_g.md) $`g`$, also viewed as a [finite idele](../definitions/grh_g_idele.md). Let $`T`$ be a finite set of finite places stable under complex conjugation, $`R_T=\prod_{w\in T}E_w`$ the product of the completions with an [integral place](../definitions/grh_integral_place.md) structure, and $`F`$ a [level](../definitions/grh_level_2.md) that is a [filling level](../definitions/grh_is_filling_level.md) for $`S`$ on $`T`$. Let $`\Sigma\subseteq\mathcal P_0`$ be finite and $`d`$ a family as in the [fixing set](../definitions/grh_fixing_set.md) $`\mathsf G_S^{\Sigma,d}`$. Assume that $`g^{-1}`$ lies in the ring $`\mathbb A_{E,f}^{\mathrm{int},T}`$ of finite adeles integral off $`T`$.

Then there is a subgroup $`Z`$ of the unitary group of $`F`$ with $`K_F(g)\le Z\le K`$, between the principal congruence subgroup $`K_F(g)`$ of $`F`$ and its integral unitary group $`K`$, such that:

1. for every $`x`$ in the lattice stabilizer $`K^{\mathrm{lat}}`$ whose reduction lies in $`\mathsf G_S^{\Sigma,d}`$, its restriction to the places of $`T`$ $`x_T`$ lies in $`Z`$;
2. for every compact open additive subgroup $`L\le R_T`$,

```math
\Bigl(\mathrm{unit},\ y\mapsto\iota_T(g^{-1})\,y^{-1},\ \varrho,\ J,\ \psi_{S,T},\ \frac{1+b^{-6}}{(b^{6k})^{|\Sigma|}},\ \Lambda^{\mathrm{fin}}_{n^6},\ \beta_{S,T}\Bigr)
```

is a [sieve system](../definitions/grh_sieve_system.md), where $`\mathrm{unit}`$ is the [unit lift defaulting to the identity](../definitions/grh_unit_or_one.md), $`\iota_T`$ is the diagonal map $`E\to R_T`$, $`\psi_{S,T}`$ is the [character of the filling](../definitions/grh_char_on_places.md) on $`R_T`$, $`\Lambda^{\mathrm{fin}}_{n^6}`$ is the [head weight](../definitions/grh_fin_head_weight.md), $`\beta_{S,T}`$ is the [frequency gain](../definitions/grh_frequency_gain.md), and

```math
J_j(p,q)=\begin{cases}\mathcal Q_j(p,q;W_Z,1)/\mathcal M(Z),& j\le\varrho,\\[2pt] \mathcal K_L(Z;p,q)/\bigl(\mathrm{vol}(L)\,\mathcal M(Z)\bigr),& j>\varrho.\end{cases}
```

Here $`\mathcal Q_j`$ is the [floor form](../definitions/grh_floor_form.md) of $`F`$ at $`(p,q)`$ for the vector function $`W_Z`$; $`W_Z(y)`$ is the finite Bessel vector of $`Z`$, whose coordinate at a coset $`K_F(g)a`$ of $`Z`$ (with chosen representative $`a`$) is $`\chi_g(ya^{-1})`$, $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md); $`\mathcal M(Z)=\mathsf M(Z)\,\mathsf M(K_F(g))/v^2`$ is the mass ratio, with $`\mathsf M`$ the [group measure](../definitions/grh_group_measure.md) and $`v`$ the product of the [floor moduli](../definitions/grh_floor_modulus.md) of the floors $`l<\varrho`$, read as a real number; and $`\mathcal K_L(Z;p,q)`$ is the top kernel, the integral over the $`l`$ with $`h(z,l^{-1}z)-p_\varrho\in L`$, for the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{\varrho,2}`$, of the inner product of the correlations of $`W_Z`$ at $`(p,l)`$ and $`(q,l)`$. <!-- lean-cleanup: unsure -->

## Proof

We follow the Lean proof `Filling.IsFillingLevel.exists_finite_sieveSystem` (New/Filling/FiniteSystem.lean:235-293). Throughout, $`A=R_T`$ carries its [semilocal-field](../definitions/grh_semilocal_field.md) structure with additive Haar volume $`\mathrm{vol}_A`$ and distinguished compact open subring $`O_T=\prod_{w\in T}\mathcal O_{E_w}`$, $`\mathrm{vol}_A(O_T)=1`$. By the definition of an [integral place](../definitions/grh_integral_place.md), the [integral subring](../definitions/grh_integral_place_r.md) $`R`$ of the given structure $`P`$ is this subring, $`R=O_T`$. Write $`\psi_P`$ for the character of $`P`$ and $`\mathrm{mod}_A`$ for its modulus. Let $`G`$ be the unitary group of $`F`$ and write $`\Gamma_J(a)`$ for its [principal congruence subgroup](../definitions/grh_is_lattice_level.md) at $`a\in A^\times`$, with the split Gram matrix understood in the subscript. Let $`g_F\in A^\times`$ the unit of $`F`$, $`\mathsf M`$ its group measure, $`n=\varrho+1`$, $`f`$ the number of infinite places of $`E`$, $`K=\Gamma_J(1)`$, $`K_F(g)=\Gamma_J(g_F)`$, and $`v=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g_F)`$.

**Step 0 (facts used throughout).**

- (F1) Since $`F`$ is a [filling level](../definitions/grh_is_filling_level.md), $`F`$ is a [standard level](../definitions/grh_is_std_level.md) at $`P`$, $`\psi_P=\psi_{S,T}`$, and $`g_F`$ is the image at the places of $`T`$ of the finite idele $`g`$. The [finite idele](../definitions/grh_g_idele.md) $`g`$ is the diagonal image of $`g\in E^\times`$, so $`g_F=\iota_T(g)`$ and $`g_F^{-1}=\iota_T(g^{-1})`$. Hence the second entry of the tuple is $`\iota(y)=g_F^{-1}y^{-1}`$, and in all conditions below we may replace $`\psi_{S,T}`$ by $`\psi_P`$. All results stated for standard levels apply to $`F`$.
- (F2) The [filling datum](../definitions/grh_filling_2.md) gives $`10^5\le\varrho`$, $`1000(2\varrho+2)\le k\le f`$, $`10^{10}n^4\le n^6`$, $`n^7\le k`$, $`1000\le b`$ (so $`1\le b`$ and $`2\le b`$), $`g\le b^{23}`$ and $`(2^{-1})^{\varrho}\le(b^{-1})^6`$. In particular $`f\ge k\ge1`$, $`n^6\le n^7\le k`$ and $`n^3\ge47`$.
- (F3) By [the gauge of a standard level](grh_is_std_level_gauge.md) with $`\alpha=1`$ (which lies in $`R`$ and is self-conjugate), $`F`$ has a gauge $`\Gamma`$.
- (F4) $`v\in(0,\infty)`$. Indeed, $`g_F`$ is a unit, so by requirement 3 of an [integral place](../definitions/grh_integral_place.md) $`\mathrm{mod}_A(g_F)=\mathrm{ind}_A(g_F)^{-1}`$ with $`\mathrm{ind}_A(g_F)\in(0,\infty)`$ (the [generalised index](../definitions/grh_gen_index_2.md) of a unit). Each [floor modulus](../definitions/grh_floor_modulus.md) $`\mathrm{mod}^{(l)}(g_F)`$ is a product of powers of $`\mathrm{mod}_A(g_F)`$, so it lies in $`(0,\infty)`$.

**Step 0′ (three inline claims).**

*Claim M (masses).* For every subgroup $`Z'`$ with $`K_F(g)\le Z'\le K`$ we have $`0<\mathsf M(K_F(g))\le\mathsf M(Z')\le\mathsf M(K)<\infty`$. Consequently the mass ratio $`\mathcal M(Z')=\mathsf M(Z')\,\mathsf M(K_F(g))/v^2`$ lies in $`(0,\infty)`$.

*Proof of Claim M.* The middle inequalities are monotonicity of $`\mathsf M`$. [Finiteness of the group measure](grh_group_measure_ne_top.md), applied to $`H=K\le\Gamma_J(1)`$, gives $`\mathsf M(K)<\infty`$. For positivity, first note that $`K_F(g)`$ is open in $`G`$. It is cut out by the conditions that the entries of $`x`$, of $`x^{-1}`$ and of $`g_F^{-1}(x-1)`$ lie in the open set $`R`$, and these entries are continuous functions of $`x\in G`$. Next, $`\mathsf M=\mathsf m_{0,\varrho+2}`$ is a stack measure, so it is nonzero by [nonvanishing of stack measures](grh_stack_measure_ne_zero.md). Hence $`\mathsf M(G)>0`$. The group $`G`$ is second countable: $`x\mapsto(x,x^{-1})`$ embeds it in $`A^{I\times I}\times A^{I\times I}`$, and $`A=\prod_{w\in T}E_w`$ is a finite product of second countable local fields. So the open cover $`\{K_F(g)y:y\in G\}`$ of $`G`$ has a countable subcover $`G=\bigcup_iK_F(g)y_i`$ (Lindelöf). By [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md), the pushforward of $`\mathsf M`$ under $`y\mapsto yy_i`$ is $`\mathsf M`$, so $`\mathsf M(By_i^{-1})=\mathsf M(B)`$ for every measurable $`B`$. With $`B=K_F(g)y_i`$ this gives $`\mathsf M(K_F(g)y_i)=\mathsf M(K_F(g))`$. Countable subadditivity gives $`0<\mathsf M(G)\le\sum_i\mathsf M(K_F(g))`$, so $`\mathsf M(K_F(g))>0`$. Finally $`v\in(0,\infty)`$ by (F4), so $`\mathcal M(Z')\in(0,\infty)`$. $`\square`$

*Claim G (modulus of the unit).* $`\mathrm{mod}_A(g_F)=\bigl((g^f)^{-1}\bigr)^2=g^{-2f}`$ in $`[0,\infty]`$.

*Proof of Claim G.* The natural number $`g`$ is nonzero, since its diagonal image $`g_F=\iota_T(g)`$ is a unit (F1). By requirement 3 of an [integral place](../definitions/grh_integral_place.md), $`\mathrm{mod}_A(g_F)=\mathrm{ind}_A(g_F)^{-1}`$. By [the generalised index on a product of completions](grh_gen_index_eq_inv_prod_norm.md), $`\mathrm{ind}_A(g_F)=\bigl(\prod_{w\in T}\lVert g\rVert_w\bigr)^{-1}`$. For a finite place $`w\notin T`$, $`g\in\mathcal O_{E_w}`$ because $`g`$ is a rational integer, and $`g^{-1}\in\mathcal O_{E_w}`$ because $`g^{-1}`$ is integral off $`T`$; hence $`\lVert g\rVert_w=1`$. The product formula over the finite places, $`\prod_{w\nmid\infty}\lVert x\rVert_w=|N_{E/\mathbb Q}(x)|^{-1}`$ for $`x\in E^\times`$ (Neukirch, *Algebraic Number Theory*, Ch. III, Prop. 1.3, together with the description of the archimedean absolute values), applied to $`x=g`$, therefore gives $`\prod_{w\in T}\lVert g\rVert_w=N_{E/\mathbb Q}(g)^{-1}=g^{-[E:\mathbb Q]}`$. Since $`E`$ is a CM field, it is totally imaginary, so all $`f`$ of its infinite places are complex and $`[E:\mathbb Q]=2f`$. Hence $`\mathrm{ind}_A(g_F)=g^{2f}`$ and $`\mathrm{mod}_A(g_F)=g^{-2f}`$. $`\square`$

*Claim D (descent from floor $`a+1`$ to floor $`a`$).* Let $`W`$ be a cut Bessel function for $`F`$ (Step 1), $`a<\varrho`$, $`t\in\mathbb C`$, $`\eta\in A`$ and $`p,q\in(A^\times)^{\mathbb N}`$. Assume $`\int^-\mathcal Q^+_a\,d\mathsf M<\infty`$, where $`\mathcal Q^+_a`$ is the [form majorant](../definitions/grh_form_majorant.md) of $`F`$ at $`(a,p,q)`$ for the pair $`W'=W`$. Write $`p_c=p[a\mapsto\mathrm{unit}(c)]`$ and $`q_c=q[a\mapsto\mathrm{unit}(c)]`$. Then

```math
f_a(c)=\psi_P(\eta c)\bigl(t\,\mathcal Q_{a+1}(p_c,q_c;W,1)\bigr)
```

is $`\mathrm{vol}_A`$-integrable and $`\int_Af_a(c)\,dc=t\,\mathcal Q_a(p,q;W,\omega_\eta)`$, where $`\omega_\eta(x)=\psi_P(\eta Z_{T^{\mathrm{lat}}}(x)_{aa})`$, writing $`T^{\mathrm{lat}}=T^{\mathrm{lat}}_{S,A}`$ for the middle Gram matrix of the level $`F`$.

*Proof of Claim D.* We apply [the descent lemma](grh_gap_integral_succ_floor_eq.md) with $`b=a`$, the gauge $`\Gamma`$ of (F3), the cut function $`W`$, and the following data. Let $`\zeta=\eta_a`$ be the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at floor $`a`$, $`v(c)=s_a(c)`$ the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`a`$, $`\rho(c)=\mathrm{mod}_A(c)^{d_a}`$ with $`d_a=k+1+2\max\{\varrho-(a+1),0\}`$, and $`\Psi=f_a`$. We check its hypotheses.

- The majorant hypothesis is our assumption.
- $`\zeta`$ is s-finite, as a pushforward of a $`\sigma`$-finite product of Haar measures. By [the support of the Heisenberg measure](grh_ae_mem_floor_unipotent.md), $`\eta_a`$-a.e. $`x`$ lies in the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md) $`\mathcal N_a=H_a\cap\mathcal N_{< a+1}`$, and $`\mathcal N_{< a+1}\subseteq Q_{a+1}`$ by [the unitriangularity lemma](grh_unipotent_below_le_unitri_group.md). So $`\zeta`$-a.e. $`x`$ lies in $`Q_{a+1}\cap H_a`$.
- $`v`$ is measurable: it is continuous on the open set $`A^\times`$ (inversion is continuous there) and constant on its complement. $`\rho`$ is measurable because $`\mathrm{mod}_A`$ is. For a unit $`c`$, $`\mathrm{mod}_A(c)<\infty`$ (as in (F4)), and the units have full $`\mathrm{vol}_A`$-measure ([place structure](../definitions/grh_place_2.md)); so $`\rho<\infty`$ a.e.
- Since $`a<\varrho`$, the [floor measure](../definitions/grh_floor_measure.md) is $`\theta_a=\omega_a*\eta_a`$, and the [Weyl law](../definitions/grh_weyl_law.md) $`\omega_a`$ is the pushforward of $`\rho\,dc`$ under $`c\mapsto s_a(c)^{-1}=v(c)^{-1}`$. So $`\theta_a=(c\mapsto v(c)^{-1})_*(\rho\,dc)*\zeta`$.
- The identity for $`\Psi`$. Let $`c\in A^\times`$, so $`\mathrm{unit}(c)=c`$. The families $`p_c,p`$ agree below $`a`$, and likewise $`q_c,q`$. Hence $`w_{T^{\mathrm{lat}},a}(p_c)=w_{T^{\mathrm{lat}},a}(p)`$ and $`\kappa_a(p_c,q_c)=\kappa_a(p,q)`$. By [the successor formula for Weyl elements](grh_weyl_elem_succ.md), $`w_{T^{\mathrm{lat}},a+1}(p_c)=s_a(c)\,w_{T^{\mathrm{lat}},a}(p)`$ and $`w_{T^{\mathrm{lat}},a+1}(q_c)=s_a(c)\,w_{T^{\mathrm{lat}},a}(q)`$. Hence the Weyl ratio is $`w_{T^{\mathrm{lat}},a+1}(q_c)^{-1}w_{T^{\mathrm{lat}},a+1}(p_c)=w_{T^{\mathrm{lat}},a}(q)^{-1}w_{T^{\mathrm{lat}},a}(p)`$. The element $`s_a(c)`$ moves only the pair with index $`a`$, which has floor $`a`$, so it fixes every basis vector of floor $`< a`$ and lies in $`H_a`$. By [commutation with Weyl elements](grh_commute_weyl_elem.md), $`w_{T^{\mathrm{lat}},a+1}(p_c)=w_{T^{\mathrm{lat}},a}(p)\,v(c)`$. Since $`p_c(a)q_c(a)=c^2`$ and $`\mathrm{mod}_A`$ is multiplicative, the [head density](../definitions/grh_head_density.md) satisfies $`\kappa_{a+1}(p_c,q_c)=\kappa_a(p,q)\,\bigl(\mathrm{mod}_A(c\cdot c)^{1/2}\bigr)^{d_a}=\kappa_a(p,q)\,\mathrm{mod}_A(c)^{d_a}=\kappa_a(p,q)\,\rho(c)`$. By [the successor formula for descending convolutions](grh_desc_conv_succ.md), applied to the s-finite measures $`\eta_l*\theta_l`$, $`\mathsf m_{0,a+1}=(\eta_a*\theta_a)*\mathsf m_{0,a}`$. Next, $`s_a(c)`$ sends the frame vector $`f(a)`$ to $`c`$ times its partner, and the split Gram matrix pairs these two by the entry $`1`$. So the [frame Gram matrix](../definitions/grh_form_frame_gram.md) gives $`Z_{T^{\mathrm{lat}}}(v(c))_{aa}=c`$. Finally, the floor form is $`\mathcal Q_{a+1}(p_c,q_c;W,1)=\kappa_{a+1}(p_c,q_c)^{\mathbb R}\int\mathcal Q^\circ_{a+1}(x,1;h)\,d(\mathsf M\otimes\mathsf m_{0,a+1})(x,h)`$. Here the [form integrand](../definitions/grh_form_integrand.md) is built from $`p_c,q_c`$, the point $`x`$ carries $`\mathsf M`$ and the base point $`h`$ carries the stack measure, as in Step 5 of the descent lemma. By [the identity for the form integrand](grh_form_integrand_one_eq.md) (gauge $`\Gamma`$, $`W`$ cut, $`j=a+1`$), $`\mathcal Q^\circ_{a+1}(x,1;h)=\mathcal Q^{(1)}_{a+1}[x](d_c,w_{T^{\mathrm{lat}},a+1}(p_c),h)`$ with $`d_c`$ the Weyl ratio. Combining these facts,

```math
f_a(c)=t\,\bigl(\kappa_a\rho(c)\bigr)^{\mathbb R}\,\psi_P\bigl(\eta\,Z_{T^{\mathrm{lat}}}(v(c))_{aa}\bigr)\int_{G\times G}\mathcal Q^{(1)}_{a+1}[x]\bigl(w_{T^{\mathrm{lat}},a}(q)^{-1}w_{T^{\mathrm{lat}},a}(p),\,w_{T^{\mathrm{lat}},a}(p)v(c),\,h\bigr)\,d\bigl(\mathsf M\otimes((\zeta*\theta_a)*\mathsf m_{0,a})\bigr)(x,h)
```

for every unit $`c`$, hence for a.e. $`c`$.

The descent lemma now shows that $`f_a=\Psi`$ is integrable with $`\int_Af_a\,dc=t\,\mathcal Q_a(p,q;W,\omega_\eta)`$. $`\square`$

**Step 1 (choice of $`Z`$).** Apply [the existence of an intermediate group fixing lines](grh_exists_intermediate_group_lines.md) to the present data. Its hypotheses are exactly those of the statement. It gives a subgroup $`Z`$ with $`K_F(g)\le Z\le K`$ that satisfies conclusion 1 of the statement, together with

```math
\mathcal Q^0_F(Z)\,\mathsf M(K)\,B\le\mathcal Q^0_F(K)\,\mathsf M(Z),\qquad B=\bigl(b^{6k}\bigr)^{|\Sigma|},
\qquad\text{(1.1)}
```

where $`\mathcal Q^0_F`$ is the [floor-zero integral](../definitions/grh_floor_zero_form.md). Fix a compact open additive subgroup $`L\le A`$; it remains to verify the six conditions of a [sieve system](../definitions/grh_sieve_system.md) for the tuple, with $`\varrho`$ as the sieve level parameter, $`C=A`$ with $`\mathrm{vol}_A`$, and $`U=A^\times`$. Write $`W=W_Z`$ and $`\mathcal M=\mathcal M(Z)`$. By Claim M, $`\mathcal M\in(0,\infty)`$; let $`M>0`$ be its real value. By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W`$ is a cut Bessel function for $`F`$. Put $`\lambda=\mathrm{vol}_A(L)`$. Since $`L`$ is open and contains $`0`$, and $`\mathrm{vol}_A`$ is a Haar measure, $`\lambda>0`$; since $`L`$ is compact, $`\lambda<\infty`$.

**Step 2 (two auxiliary estimates).**

(N) If $`x\in\mathbb C`$ and $`D\in[0,\infty)`$ satisfy $`|x|\le\mathcal M\,D`$ in $`[0,\infty]`$, then $`|x/M|\le D`$. This follows by dividing by $`M\in(0,\infty)`$.

(E) Let $`j\le\varrho`$, let $`\xi\in A`$ be a unit, and let $`\omega\colon G\to\mathbb C`$ satisfy alternative (a) or (b) of [the frequency bound for floor forms](grh_is_std_level_enorm_floor_form_le.md), that is, (a) $`\omega(x)=\psi_P(\xi Z_{T^{\mathrm{lat}}}(x)_{jj})`$ for all $`x`$, or (b) $`j=i+1`$, $`\omega\equiv1`$ and $`\xi=g_F^{-1}(p_i^{-1}-q_i^{-1})`$. Then, with $`\Lambda=\Lambda^{\mathrm{fin}}_{n^6}`$,

```math
\bigl|\mathcal Q_j(p,q;W,\omega)/M\bigr|\le\beta_{S,T}(\xi)\,\Lambda(j,p)\,\Lambda(j,q).
```

Proof of (E). Take $`t=k-n^7`$ and $`K_0=n^6`$. By (F2), $`t+10^{10}n^4\le k-n^7+n^6\le k`$ and $`10^{10}n^4\le K_0`$. The frequency bound gives $`|\mathcal Q_j(p,q;W,\omega)|\le\mathcal M\,X`$ with

```math
X=\sqrt{\mathrm{ind}_A(\xi)}^{\,t}\,D_R(\xi)^{-6}\,\bigl(2/\mathrm{mod}_A(g_F)\bigr)^{n^6}\,\Lambda(j,p)\,\Lambda(j,q).
```

By Claim G, $`\mathrm{mod}_A(g_F)=g^{-2f}`$, so $`2/\mathrm{mod}_A(g_F)=2g^{2f}<\infty`$. By [the denominator index lemma](grh_denom_index_ne_zero.md), $`D_R(\xi)\ge1`$. Hence $`X<\infty`$, and (N) gives $`|\mathcal Q_j/M|\le X`$. By (F2), $`2g^{2f}\le b\cdot b^{46f}\le b^{47f}`$ (using $`2\le b`$, $`g\le b^{23}`$, $`f\ge1`$, $`b\ge1`$). Then $`(2g^{2f})^{n^6}\le b^{47fn^6}\le b^{n^9f}`$, because $`47\le n^3`$ and $`b\ge1`$. The remaining factors of $`X`$ are nonnegative; the head weight is a product of nonnegative reals. So

```math
X\le\frac{\sqrt{\mathrm{ind}_A(\xi)}^{\,k-n^7}}{D_R(\xi)^6}\,b^{n^9f}\,\Lambda(j,p)\Lambda(j,q)=\beta_{S,T}(\xi)\,\Lambda(j,p)\Lambda(j,q).
```

This is the [frequency gain](../definitions/grh_frequency_gain.md), whose denominator index is taken in $`O_T=R`$ and whose exponent $`\max\{k-n^7,0\}`$ equals $`k-n^7`$ by (F2).

**Step 3 (normalization).** $`\psi_{S,T}(0)=1`$ because $`\psi_{S,T}`$ is an additive [character](../definitions/grh_char_on_places.md).

**Step 4 (step condition for $`i<\varrho`$).** Let $`i<\varrho`$, $`p,q\in(A^\times)^{\mathbb N}`$ and $`\xi\in A`$, and write $`p_c=p[i\mapsto\mathrm{unit}(c)]`$ and $`q_c=q[i\mapsto\mathrm{unit}(c)]`$. Since $`i+1\le\varrho`$, the function of the step condition is

```math
f(c)=\psi_P(\xi c)\bigl(M^{-1}\,\mathcal Q_{i+1}(p_c,q_c;W,1)\bigr).
```

Apply Claim D with the cut function $`W`$, $`a=i`$, $`t=M^{-1}`$ and $`\eta=\xi`$. Its hypothesis $`\int^-\mathcal Q^+_i\,d\mathsf M<\infty`$ holds by [finiteness of the form-majorant integral](grh_is_std_level_lintegral_form_majorant_ne_top.md), with $`j=i\le\varrho`$ and $`r=0`$ ($`10^8n^4\le10^{10}n^4\le n^6\le k`$). So $`f`$ is integrable and

```math
\int_A f(c)\,dc=M^{-1}\,\mathcal Q_i(p,q;W,\omega_\xi),\qquad\omega_\xi(x)=\psi_P\bigl(\xi Z_{T^{\mathrm{lat}}}(x)_{ii}\bigr).
```

If $`\xi=0`$, then $`\omega_0\equiv\psi_P(0)=1`$, so $`\int f=\mathcal Q_i(p,q;W,1)/M=J_i(p,q)`$, since $`i\le\varrho`$. If $`\xi`$ is a unit, (E) with $`j=i`$ and alternative (a) gives $`|\int f|\le\beta_{S,T}(\xi)\Lambda(i,p)\Lambda(i,q)`$.

**Step 5 (step condition for $`i=\varrho`$).** Write $`\mathcal J(p,l)`$ for the correlation of $`W`$ at $`(p,l)`$ (as in [the unfolding of the top floor form](grh_floor_form_top_eq_integral.md)), $`h_{pq}(l)=\langle\mathcal J(p,l),\mathcal J(q,l)\rangle`$, $`z(l)=Z_{T^{\mathrm{lat}}}(l^{-1})_{\varrho\varrho}`$ (the quantity $`h(z,l^{-1}z)`$ of the statement), and $`\mathsf m=\mathsf m_{\varrho,2}`$. Thus

```math
\mathcal K_L(Z;p,q)=\int_{\{z(l)-p_\varrho\in L\}}h_{pq}\,d\mathsf m.
```

(5a) The unfolding lemma with $`\xi=0`$ has $`\varphi\equiv\psi_P(0)=1`$. Hence every $`h_{pq}`$ is $`\mathsf m`$-integrable and $`\mathcal Q_\varrho(p,q;W,1)=\int h_{pq}\,d\mathsf m`$.

(5b) The [head density](../definitions/grh_head_density.md) $`\kappa_\varrho(p,1)`$ and the [Weyl element](../definitions/grh_weyl_elem.md) $`w_{T^{\mathrm{lat}},\varrho}(p)`$ involve only $`p_a`$ with $`a<\varrho`$. Hence $`\mathcal J(p[\varrho\mapsto s],l)=\mathcal J(p,l)`$ for every $`s\in A^\times`$. Consequently, for $`c\in A^\times`$ (where $`\mathrm{unit}(c)=c`$), with $`p_c=p[\varrho\mapsto\mathrm{unit}(c)]`$ and $`q_c`$ likewise,

```math
\mathcal K_L(Z;p_c,q_c)=\int_G\mathbf 1_L\bigl(z(l)-c\bigr)\,h_{pq}(l)\,d\mathsf m(l).
```

(5c) Let $`\xi\in A`$ and $`\Phi(l,c)=\psi_P(\xi c)\,\mathbf 1_L(z(l)-c)\,h_{pq}(l)`$ on $`G\times A`$. The function $`z`$ is continuous, since inversion and matrix entries are continuous. Moreover $`L`$ is open, $`\psi_P`$ is continuous, and $`h_{pq}`$ is a.e. strongly measurable, so $`\Phi`$ is a.e. strongly measurable for $`\mathsf m\otimes\mathrm{vol}_A`$. The measure $`\mathsf m`$ is s-finite: by the recursion defining [stack measures](../definitions/grh_stack_measure.md) it is a convolution of the s-finite measures $`\mu_H`$, $`\theta`$ of the level and Dirac masses. Also $`\mathrm{vol}_A`$ is $`\sigma`$-finite. The Haar measure of the locally compact abelian group $`A`$ is invariant under translations and under $`x\mapsto-x`$, hence under $`c\mapsto a-c`$. Since $`|\psi_P|=1`$, Tonelli gives

```math
\iint|\Phi|\,d\mathrm{vol}_A\,d\mathsf m\le\int_G|h_{pq}(l)|\,\mathrm{vol}_A\bigl(z(l)-L\bigr)\,d\mathsf m(l)=\lambda\int_G|h_{pq}|\,d\mathsf m<\infty .
```

So $`\Phi`$ is $`\mathsf m\otimes\mathrm{vol}_A`$-integrable, and Fubini applies. For fixed $`l`$, the substitution $`c=z(l)-u`$ and additivity of $`\psi_P`$ give

```math
\int_A\Phi(l,c)\,dc=h_{pq}(l)\int_L\psi_P\bigl(\xi(z(l)-u)\bigr)\,du=\psi_P\bigl(\xi z(l)\bigr)\,h_{pq}(l)\,I(\xi),\qquad I(\xi)=\int_L\psi_P(-\xi u)\,du .
```

For fixed $`c\in A^\times`$, (5b) gives $`\int_G\Phi(l,c)\,d\mathsf m=\psi_P(\xi c)\,\mathcal K_L(Z;p_c,q_c)`$. Since $`\varrho+1>\varrho`$, the function of the step condition is $`f(c)=\psi_P(\xi c)\,\mathcal K_L(Z;p_c,q_c)/(\lambda M)`$. So $`f(c)=(\lambda M)^{-1}\int_G\Phi(l,c)\,d\mathsf m`$ for all $`c\in A^\times`$. The units have full $`\mathrm{vol}_A`$-measure ([place structure](../definitions/grh_place_2.md)), so by Fubini $`f`$ is integrable and

```math
\int_Af\,dc=\frac{I(\xi)}{\lambda M}\int_G\psi_P\bigl(\xi z(l)\bigr)h_{pq}(l)\,d\mathsf m(l)=\frac{I(\xi)}{\lambda M}\,\mathcal Q_\varrho(p,q;W,\varphi_\xi).
```

The last equality is the unfolding lemma for this $`\xi`$, with $`\varphi_\xi(x)=\psi_P(\xi Z_{T^{\mathrm{lat}}}(x)_{\varrho\varrho})`$ and $`\varphi_\xi(l^{-1})=\psi_P(\xi z(l))`$. If $`\xi=0`$, then $`I(0)=\lambda`$ and $`\varphi_0\equiv1`$, so $`\int f=\mathcal Q_\varrho(p,q;W,1)/M=J_\varrho(p,q)`$. If $`\xi`$ is a unit, then $`|I(\xi)|\le\int_L|\psi_P|=\lambda`$, so $`|\int f|\le|\mathcal Q_\varrho(p,q;W,\varphi_\xi)/M|\le\beta_{S,T}(\xi)\Lambda(\varrho,p)\Lambda(\varrho,q)`$ by (E) with $`j=\varrho`$ and alternative (a).

**Step 6 (positive semidefiniteness).** Let $`\kappa'`$ be finite, $`a\colon\kappa'\to(A^\times)^{\mathbb N}`$ and $`t\in A^\times`$ with $`a_k(\varrho)=t`$ for all $`k`$. Put $`D=\{l:z(l)-t\in L\}`$, a measurable set common to all $`k`$, and $`c_0=(\lambda M)^{-1}>0`$. Then $`J_{\varrho+1}(a_k,a_l)=c_0\int_Dh_{a_ka_l}\,d\mathsf m`$, and every $`h_{a_ka_l}`$ is integrable on $`D`$ by (5a). Since $`h_{a_la_k}=\overline{h_{a_ka_l}}`$ and integration commutes with conjugation, the matrix is Hermitian. For $`x\in\mathbb C^{\kappa'}`$, sesquilinearity of the inner product (conjugate-linear in the first slot) and linearity of the integral over the finitely many integrable terms give

```math
\sum_{k,l}\overline{x_k}\,J_{\varrho+1}(a_k,a_l)\,x_l=c_0\int_D\Bigl\|\sum_kx_k\,\mathcal J(a_k,l)\Bigr\|^2d\mathsf m(l)\ge0 .
```

So the matrix is positive semidefinite.

**Step 7 (continuity).** $`J_{\varrho+1}(p,q)=\mathcal K_L(Z;p,q)/(\lambda M)`$. This is continuous on $`(A^\times)^{\mathbb N}\times(A^\times)^{\mathbb N}`$ by [continuity of the top kernel](grh_continuous_top_kernel.md), since $`L`$ is an open additive subgroup.

**Step 8 (bound at level 0).** Let $`p,q`$ be given. Since $`0\le\varrho`$, $`J_0(p,q)=\mathcal Q_0(p,q;W,1)/M`$.

(8a) By [the modulus bound for floor forms](grh_enorm_floor_form_le.md), $`|\mathcal Q_0(p,q;W,1)|\le\kappa_0\int^-\mathsf F_0(x;1)\,d\mathsf M(x)`$, and the [head density](../definitions/grh_head_density.md) $`\kappa_0`$ is an empty product, equal to $`1`$.

(8b) Fix $`x\in G`$. Since $`\mathsf m_{0,0}=\delta_1`$, the [form modulus](../definitions/grh_form_modulus.md) is $`\mathsf F_0(x;1)=|\mathcal Q^\circ_0(x,1;1)|`$. By [the identity for the form integrand](grh_form_integrand_one_eq.md) (gauge $`\Gamma`$, $`W`$ cut, $`j=0`$), $`\mathcal Q^\circ_0(x,1;\cdot)=\mathcal Q^{(1)}_0(d,w_p,\cdot)`$ with $`w_p=w_{T^{\mathrm{lat}},0}(p)=1`$ and $`d=w_{T^{\mathrm{lat}},0}(q)^{-1}w_p=1`$, since the [Weyl element](../definitions/grh_weyl_elem.md) of length $`0`$ is the identity. Hence $`\mathcal Q^\circ_0(x,1;1)=K_{0,1}(1,x)\,\overline{K_{0,1}(1,x)}=|K_{0,1}(1,x)|^2`$, with $`K_{0,1}`$ the [upper average](../definitions/grh_upper_pairing.md) of $`\langle W,W\rangle_1`$. By [the phase-integral identity](grh_enorm_integral_phase_eq_upper_pairing.md), $`|\int_Z\chi_{g_F}(yxy^{-1})\,d\mathsf M(y)|=|K_{0,1}(1,x)|\,v`$. Therefore

```math
v^2\,\mathsf F_0(x;1)=\Bigl|\int_Z\chi_{g_F}(yxy^{-1})\,d\mathsf M(y)\Bigr|^2 .
```

Integrating, and using $`c\int^-\phi\le\int^-c\,\phi`$ for the constant $`c=v^2`$, we get $`v^2|\mathcal Q_0(p,q;W,1)|\le\mathcal Q^0_F(Z)`$.

(8c) Every element of $`K_F(g)`$ has matrix in $`\mathrm{GL}(R)`$, so $`K_F(g)\le K`$, and $`K`$ is itself an intermediate group. [The main-term bound](grh_gap_floor_zero_form_le_main_term.md) with $`Z:=K`$ and $`t:=0`$ (valid since $`10^{10}n^4\le k`$) gives

```math
\mathcal Q^0_F(K)\le\mathsf M(K)\,\mathsf M(K_F(g))\bigl(\mathsf M(K)+\mathrm{vol}_A(R\setminus R^\times)\,2^{-n}\bigr).
```

Here $`\mathrm{vol}_A(R\setminus R^\times)\le\mathrm{vol}_A(R)=1`$. The [lattice-level](../definitions/grh_is_lattice_level.md) condition $`B_{\mathrm{box}}=\Gamma_J(1)`$ and [the box measure bound](grh_group_measure_box_set_le.md) give $`\mathsf M(K)=\mathsf M(B_{\mathrm{box}})\le1+2^{-n}`$. So the bracket is at most $`1+2\cdot2^{-n}=1+2^{-\varrho}\le1+b^{-6}`$ by (F2). Hence $`\mathcal Q^0_F(K)\le\mathsf M(K)\,\mathsf M(K_F(g))(1+b^{-6})`$.

(8d) Claim M applied to $`Z`$ and to $`K`$ gives $`\mathsf M(Z),\mathsf M(K),\mathsf M(K_F(g))\in(0,\infty)`$.

(8e) Combining (8b), (1.1) and (8c), in $`[0,\infty]`$:

```math
v^2\,|\mathcal Q_0|\,\mathsf M(K)\,B\le\mathcal Q^0_F(Z)\,\mathsf M(K)\,B\le\mathcal Q^0_F(K)\,\mathsf M(Z)\le\mathsf M(K)\,\mathsf M(K_F(g))\,(1+b^{-6})\,\mathsf M(Z)<\infty .
```

Divide by $`\mathsf M(K)\,v^2B\in(0,\infty)`$; here $`B\ge1`$. This gives $`|\mathcal Q_0(p,q;W,1)|\le\mathcal M\,(1+b^{-6})/B`$. By (N), $`|J_0(p,q)|\le(1+b^{-6})/(b^{6k})^{|\Sigma|}`$, which is the required level-$`0`$ bound.

**Step 9 (off-diagonal bound).** Let $`i<\varrho`$ and suppose $`\xi=\iota(p_i)-\iota(q_i)`$ is a unit. By (F1), $`\xi=g_F^{-1}p_i^{-1}-g_F^{-1}q_i^{-1}=g_F^{-1}(p_i^{-1}-q_i^{-1})`$. Since $`i+1\le\varrho`$, $`J_{i+1}(p,q)=\mathcal Q_{i+1}(p,q;W,1)/M`$. Then (E) with $`j=i+1`$ and alternative (b) gives $`|J_{i+1}(p,q)|\le\beta_{S,T}(\xi)\Lambda(i+1,p)\Lambda(i+1,q)`$.

Steps 3 to 9 verify all six conditions for every compact open $`L`$. Together with Step 1 this proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma Filling.IsFillingLevel.exists_finite_sieveSystem {E 𝔰} [Field E] [CMType E] [WeilData E] {S :
  Filling E 𝔰} [S.IsAdmissible] {T : Finset _} [T.StarStable] {P : IntegralPlace (LocProd T)} {F}
  (hF : S.IsFillingLevel T F) Sg d [Fact (↑S.gIdele⁻¹ ∈ integralOff T)] : ∃ Z, (∀
  k, S.reduction k ∈ S.fixingSet Sg d → S.toPlaces T k ∈ Z.1) ∧ ∀ L : OpenAddSubgroup (LocProd T),
  IsCompact L.carrier → SieveSystem unitOrOne (ratToPlaces T S.g⁻¹ * ·⁻¹.1) 𝔰.ϱ (fun j p q ↦ (if j ≤
  𝔰.ϱ then F.floorForm j p q Z.besselVector 1 else F.topKernel L Z p q / volume.real L.carrier) /
  Z.massRatio.toReal) (S.charOnPlaces T) ((1 + S.b⁻¹ ^ 6) / (S.b ^ (6 * 𝔰.k)) ^ #Sg) (finHeadWeight
  (𝔰.n ^ 6)) (S.frequencyGain T) :=
```
