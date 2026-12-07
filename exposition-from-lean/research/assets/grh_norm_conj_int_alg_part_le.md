---
type: lemma
title: "Exponential bound for conjugates of the cleared flat L-value"
status: draft
source:
  kind: note
depends_on: [grh_class_sum_le_card_mul_sq, grh_sqrt_weyl_norm_sq_sum_le, grh_is_admissible_comb_vacuum_datum, grh_norm_jet_le_of_is_admissible_comb, grh_l_value_data_is_lift_weight, grh_prod_q_chosen_place, grh_weyl_norm_sq_weyl_eval_perm_array, grh_twist_one_spec, grh_card_std_classes_le_exp, grh_principal_level_le_chosen_level, grh_principal_level_le_level_of, grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_has_log_bound_scales, grh_has_log_bound_chosen_place_levels, grh_has_log_bound_rules, grh_adelic_cutoff_finite_volume_level, grh_class_aut_eq_bot_of_le_chosen_level, grh_upsilon_eq_sum, grh_mod_datum_vac_vector, grh_schur_jet_jet_series_eq_smul, grh_splitting_char_u1_weights, grh_inner_at_eq_std_class_sum, grh_weyl_gram_pos_def]
uses_definitions: [grh_data_2, grh_data_pair, grh_int_alg_part, grh_trivial_lift_2, grh_tame_char_one, grh_data_x_2, grh_norm_sq_at, grh_vacuum_datum, grh_parameters_2, grh_has_lift_rank, grh_chosen_group_order, grh_denom_bound, grh_inner_at, grh_level_indicator, grh_aux_pair_kappa, grh_data_f, grh_g_prod, grh_parameters_n1, grh_parameters_c, grh_data_t, grh_data_n, grh_data_b, grh_l_value_data_2, grh_l_value_data_aux_pair, grh_level_modulus, grh_pair_theta_kernel, grh_vacuum_scale, grh_jet_scale, grh_trivial_lift, grh_std_class_sum, grh_chosen_level, grh_kernel_form, grh_aux_datum, grh_jet_series, grh_schur_jet, grh_twist_gl, grh_twist_lift, grh_mod_datum, grh_vac_vector, grh_kernel_value, grh_nabla_basis, grh_perm_array, grh_weyl_eval, grh_pi_g_bar, grh_data_pi]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.Pair.norm_conj_intAlgPart_le"
  module: "New.Rows.MonomialCoefficientVector"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/MonomialCoefficientVector.lean"
  lines: "20-36"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$, $`p=(\nu,c,\psi_p,z)`$ a [pair](../definitions/grh_data_pair.md) for $`D`$, and $`n`$ a finite index set. Assume $`p`$ is flat for $`n`$: that is, $`c(\tau)=z`$ at every infinite place $`\tau`$, and $`p`$ satisfies the [lift rank condition](../definitions/grh_has_lift_rank.md) $`|n|=2z`$ with $`z\ge 2`$. Write $`1`$ for the [trivial tame character](../definitions/grh_tame_char_one.md) and $`x`$ for the [scale](../definitions/grh_data_x_2.md) of $`D`$. Then for every field automorphism $`\sigma\in\mathrm{Aut}(\mathbb C)`$, the [normalized algebraic part](../definitions/grh_int_alg_part.md) $`\mathcal A_p(1)`$ of $`p`$ at $`1`$ satisfies

```math
\bigl|\sigma\bigl(\mathcal A_p(1)\bigr)\bigr| \le \exp(x^{34}).
```

## Proof

Let $`E`$ be the CM field of $`D`$ at its tower exponent $`s`$, let $`\Phi`$ be the set of infinite places of $`E`$, and set $`f=|\Phi|`$ for the [number of infinite places](../definitions/grh_data_f.md), $`g=g_0g_1`$ for the [product of the chosen primes](../definitions/grh_g_prod.md), $`N_1(s)`$ for the [cyclotomic order](../definitions/grh_parameters_n1.md) of $`P`$ at $`s`$, $`c_P`$ for the [parameter constant](../definitions/grh_parameters_c.md) of $`P`$, and $`N=|n|=2z\ge 4`$. Write $`M`$ for the [chosen group order](../definitions/grh_chosen_group_order.md) of $`D`$ and $`\mathrm{den}(p)`$ for the [denominator bound](../definitions/grh_denom_bound.md) of $`p`$. Let $`\mathcal X_1`$ be the [twisted L-value data](../definitions/grh_l_value_data_2.md) of $`p`$ and $`1`$, let $`O`$ be its [rank-one auxiliary pair](../definitions/grh_l_value_data_aux_pair.md), and let $`\Xi_1`$ be the [scaled trivial-character lift](../definitions/grh_trivial_lift_2.md) of $`p`$ twisted by $`1`$. By [the specification of the trivial twist](../assets/grh_twist_one_spec.md), the trivial tame character $`1`$ has underlying automorphic character $`1`$ and empty set of twist places $`Q_1=\varnothing`$, so its level norm is the empty product $`1`$. Unfolding the [normalized algebraic part](../definitions/grh_int_alg_part.md) and using $`\|\Xi_1\|^2=\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}`$ in the [index-normalized twisted pairing](../definitions/grh_inner_at.md) at the identity automorphism gives

```math
\bigl|\sigma\bigl(\mathcal A_p(1)\bigr)\bigr|
=M\,\mathrm{den}(p)^2\,\bigl|\sigma\bigl(\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}\bigr)\bigr|,
```

because $`\sigma`$ fixes the nonnegative integer $`M\,\mathrm{den}(p)^2`$.

Put $`\xi=\log x`$ and $`\beta=\log b`$, where $`b`$ is the [weight scale](../definitions/grh_data_b.md) of $`D`$. By the conditions on [admissible parameters](../definitions/grh_parameters_2.md) ($`18480\mid N_0\mid 2(d+1)`$ with $`d`$ prime, hence $`N_0\ge 18480`$ and $`d\ge 2`$) and the definition of the [parameter constant](../definitions/grh_parameters_c.md), we have $`N_0\le c_P`$ and $`c_P\ge 2d+6+N_0>64`$. The scale inequalities of [admissible data](../definitions/grh_data_2.md) give $`10^{12}c_P\le\log\beta`$ and $`100\log\beta\le\xi`$, whence $`\log\beta>64\cdot 10^{12}`$, $`\xi>64\cdot 10^{14}>100`$, and $`x=e^\xi>1`$. Let $`t`$ be the [block size](../definitions/grh_data_t.md) of $`D`$ and $`n_m`$ its [rank at the last lift](../definitions/grh_data_n.md). By [parts 8 and 13 of the logarithmic size bounds for the datum](../assets/grh_has_log_bound_scales.md), $`t`$ has upper logarithmic exponent $`5\xi+8`$ and $`n_m`$ has lower logarithmic exponent $`5.5\xi`$. Using [parts 2, 3, 5, and 12 of the arithmetic rules for logarithmic bounds](../assets/grh_has_log_bound_rules.md), $`1`$ has upper exponent $`0<5.5\xi`$, so the [natural-number size comparison](../assets/grh_nat_le_of_has_log_bound.md) yields $`1\le n_m\le 2n_m`$. Likewise, the pair condition $`z\le t`$ gives $`N=2z\le 2t`$, and $`2t`$ has upper exponent $`2+(5\xi+8)=5\xi+10<5.5\xi`$ (since $`\xi>100`$), so $`N\le 2t\le e^{5\xi+10}`$ and the same comparison gives $`N\le n_m`$.

We now expand $`\Xi_1`$ as a finite sum of point kernels using the squarefree presentation of the vacuum datum. Let $`I_{\mathrm{ch}}`$ be the finite tagged index set of chosen places of $`D`$, with finite places $`w_j`$ and prime ideals $`\mathfrak p_{w_j}\subseteq\mathcal O_E`$ for $`j\in I_{\mathrm{ch}}`$, and define the ideals

```math
\mathfrak m_1=\prod_{j\in I_{\mathrm{ch}}}\mathfrak p_{w_j},\qquad \mathfrak m_2=\mathfrak m_1^2.
```

Since $`Q_1=\varnothing`$, the [level moduli](../definitions/grh_level_modulus.md) of the level places $`\mathsf P_1`$ of $`\mathcal X_1`$ at exponents $`1`$ and $`2`$ are $`\mathfrak m_1`$ and $`\mathfrak m_2`$, respectively. Write $`V=\mathrm{Hom}(I_1,I_n)`$ for the Hom space of $`O`$ (indexed by $`n\times\{*\}`$), $`\omega_O`$ for the determinant-twisted Weil representation of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$ on $`\mathcal S(V)`$, $`\kappa_O`$ for the [mixed weight](../definitions/grh_aux_pair_kappa.md) of $`O`$, $`\kappa_0`$ for the [rank-one vacuum scale](../definitions/grh_vacuum_scale.md) of $`P`$ at $`s`$, $`\mathrm{per}`$ for the [jet scale](../definitions/grh_jet_scale.md) of $`P`$ at $`s`$, and $`\pi_G`$ for the level element of $`D`$ (with complex conjugate $`\overline{\pi_G}\in\mathbb C`$). By flatness, $`c(\tau)-z=0`$ for every $`\tau\in\Phi`$, so $`\sum_{\tau\in\Phi}(c(\tau)-z)=0`$. By definition of the [scaled trivial-character lift](../definitions/grh_trivial_lift_2.md) and the [class-sum lift of the trivial character](../definitions/grh_trivial_lift.md),

```math
\Xi_1=\kappa_0^N\bigl(\overline{\pi_G}\,\mathrm{per}\bigr)^0\,\Xi^0_1,
```

where $`\Xi^0_1`$ is the [standard class sum](../definitions/grh_std_class_sum.md) over the rank-one double-coset space $`\mathcal C_1=\Gamma_{I_1,f}\backslash G_f(E,\{*\})/K_{\mathrm{chosen}}`$ at the rank-one [chosen congruence level](../definitions/grh_chosen_level.md) $`K_{\mathrm{chosen}}`$ of the [algebraic theta-kernel forms](../definitions/grh_kernel_form.md) $`u\mapsto K_{\mathcal X_1,u}`$. Since $`K_{\mathrm{chosen}}`$ is a congruence level subgroup defined by reduction at the finite family of chosen places, [parts 6 and 7 of the adelic level-subgroup finiteness theorem](../assets/grh_adelic_cutoff_finite_volume_level.md) show that $`K_{\mathrm{chosen}}`$ is open and compact and that $`\mathcal C_1`$ is finite. For each $`\alpha\in\mathcal C_1`$, let $`u_\alpha\in G_f(E,\{*\})`$ be the exact representative selected by the quotient construction in the class sum defining $`\Xi^0_1`$ (not a newly chosen representative; the point-kernel bound proved below is uniform in the source argument $`u\in G_f(E,\{*\})`$). Because $`|\{*\}|=1\le 2n_m`$ and $`K_{\mathrm{chosen}}\subseteq K_{\mathrm{chosen}}`$, [triviality of rational stabilizers below the chosen congruence level](../assets/grh_class_aut_eq_bot_of_le_chosen_level.md) gives $`\Gamma_{I_1,f}\cap u_\alpha K_{\mathrm{chosen}}u_\alpha^{-1}=\{1\}`$ for every $`\alpha\in\mathcal C_1`$. Every stabilizer weight in the class sum is therefore $`1`$. Since evaluation at any $`h\in G_f(E,n)`$ is a $`\mathbb C`$-linear map on the space of algebraic forms, it commutes with scalar multiplication and the finite class sum, yielding the unweighted sum

```math
\Xi_1(h)=\kappa_0^N\bigl(\overline{\pi_G}\,\mathrm{per}\bigr)^0\sum_{\alpha\in\mathcal C_1}K_{\mathcal X_1,u_\alpha}(h).
```

By definition of the [algebraic theta-kernel form](../definitions/grh_kernel_form.md), for each $`u\in G_f(E,\{*\})`$ and $`h\in G_f(E,n)`$,

```math
K_{\mathcal X_1,u}(h)=\mathcal J_{\kappa_O}\!\left(T_{V,1}\!\left(\omega_O\bigl((1,u),(1,h)\bigr)\Upsilon_O\right)\right)\mathbf 1,
```

where $`\Upsilon_O\in\mathcal S(V)`$ is the [auxiliary finite datum](../definitions/grh_aux_datum.md) of $`O`$ (defined as a [vacuum datum](../definitions/grh_vacuum_datum.md) at the squared modulus $`\mathfrak m_2`$), $`T_{V,1}`$ is the scale-one [formal theta Taylor series](../definitions/grh_jet_series.md), $`\mathcal J_{\kappa_O}`$ is the [Schur jet matrix map](../definitions/grh_schur_jet.md), and $`\mathbf 1\in\mathbb C^{I_{\{*\},\kappa_O}}`$ is the all-ones source Weyl vector. Let $`\mathcal G^{\mathrm{tw}}=\prod_{w\in Q_1}\mathrm{GL}_{\{*\}}(k_w)`$ be the [twist-place matrix group](../definitions/grh_twist_gl.md), which is a singleton since $`Q_1=\varnothing`$, and for $`A\in\mathcal G^{\mathrm{tw}}`$ let $`k_A\in K_0(E,\{*\})`$ be its [chosen integral adelic lift](../definitions/grh_twist_lift.md). By [the decomposition of the auxiliary datum into Weil translates](../assets/grh_upsilon_eq_sum.md), we have in $`\mathcal S(V)`$

```math
\Upsilon_O=\sum_{A\in\mathcal G^{\mathrm{tw}}}\omega_O\bigl((1,k_A),(1,1)\bigr)\bigl(v_0\otimes\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ\bigr),
```

where $`v_0\otimes\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) on $`V`$ at the squarefree modulus $`\mathfrak m_1`$ built from the [Gaussian vacuum vector](../definitions/grh_vac_vector.md) $`v_0`$ and the [level indicator](../definitions/grh_level_indicator.md) $`\mathbf 1^{\mathrm{lev}}_O\colon\mathrm{Mat}_{n\times\{*\}}(\mathcal O_E/\mathfrak m_1)\to\mathbb C`$. Here the full adelic element $`((1,k_A),(1,1))`$ has archimedean identity and finite component $`k_A`$ on the source $`U(I_1)`$ and identity $`(1,1)`$ on the target $`U(I_n)`$, so in the finite source–target coordinates $`(u,h)`$ the translate is $`(k_A,1)`$. By [the identification of the Gaussian modulus datum with the vacuum datum](../assets/grh_mod_datum_vac_vector.md), the vector $`v_0\otimes\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ`$ equals the underlying vector in $`\mathcal S(V)`$ of the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ`$ at the squarefree modulus $`\mathfrak m_1`$.

Set $`\varphi_{\mathrm{pt}}=\kappa_0^N(\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ)\in\mathcal S(V)`$. For any $`u\in G_f(E,\{*\})`$ and $`h\in G_f(E,n)`$, form the scaled Taylor series $`F_{u,h}=T_{V,\overline{\pi_G}\,\mathrm{per}}\bigl(\omega_O((1,u),(1,h))\varphi_{\mathrm{pt}}\bigr)`$ and the [one-row Schur-jet kernel value](../definitions/grh_kernel_value.md)

```math
\mathsf K_{\mathrm{pt}}(u,h)=\mathcal J_{\kappa_O}(F_{u,h})\,\mathbf 1\in\mathbb C^{I_{n,\kappa_O}},
```

obtained by applying the Schur jet matrix $`\mathcal J_{\kappa_O}(F_{u,h})`$ to the all-ones source Weyl vector $`\mathbf 1\in\mathbb C^{I_{\{*\},\kappa_O}}`$. Acting on the translate decomposition of $`\Upsilon_O`$ by $`\omega_O((1,u_\alpha),(1,h))`$ multiplies $`u_\alpha`$ on the right by $`k_A`$, giving

```math
\omega_O\bigl((1,u_\alpha),(1,h)\bigr)\Upsilon_O
=\sum_{A\in\mathcal G^{\mathrm{tw}}}\omega_O\bigl((1,u_\alpha k_A),(1,h)\bigr)\bigl(\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ\bigr).
```

By $`\mathbb C`$-linearity of $`\omega_O`$, $`T_{V,1}`$, $`\mathcal J_{\kappa_O}`$, and matrix-vector multiplication by $`\mathbf 1`$, the factor $`\kappa_0^N`$ moves onto $`\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ`$ to give $`\varphi_{\mathrm{pt}}`$. By flatness, the jet degrees of $`\mathcal X_1`$ are $`c(\tau)-z=0`$ at every $`\tau\in\Phi`$, so by definition of the [rank-one auxiliary pair](../definitions/grh_l_value_data_aux_pair.md) and its [mixed weight](../definitions/grh_aux_pair_kappa.md) we have $`\kappa_O(\tau,\ell)=0`$ for every $`\tau\in\Phi`$ and $`\ell\in\mathbb N`$. By [the lift-weight condition for the auxiliary pair](../assets/grh_l_value_data_is_lift_weight.md), $`(\kappa_O,0,0)`$ is a lift weight from $`\{*\}`$ to $`n`$ with box count $`\sum_{\tau\in\Phi}\sum_{0\le\ell< N}\ell\,\kappa_O(\tau,\ell)=0`$. Applying [scaling of Schur jets of the formal Taylor series](../assets/grh_schur_jet_jet_series_eq_smul.md) with scalar $`\overline{\pi_G}\,\mathrm{per}`$ absorbs the factor $`(\overline{\pi_G}\,\mathrm{per})^0`$ into the Taylor series scale, yielding $`\mathcal J_{\kappa_O}(T_{V,1}(\omega_O((1,u_\alpha k_A),(1,h))\varphi_{\mathrm{pt}}))=\mathcal J_{\kappa_O}(F_{u_\alpha k_A,h})`$ (with the convention $`0^0=1`$ if the scalar vanishes). Multiplying on the right by $`\mathbf 1`$ and summing over $`\alpha\in\mathcal C_1`$ and $`A\in\mathcal G^{\mathrm{tw}}`$ gives

```math
\Xi_1(h)=\sum_{(\alpha,A)\in\mathcal C_1\times\mathcal G^{\mathrm{tw}}}\mathsf K_{\mathrm{pt}}(u_\alpha k_A,h)
\qquad\text{for every }h\in G_f(E,n).
```

Next we bound the twisted Weyl norm of $`\mathsf K_{\mathrm{pt}}(u,h)`$ uniformly in $`u\in G_f(E,\{*\})`$, $`h\in G_f(E,n)`$, and $`\rho\in\mathrm{Aut}(\mathbb C)`$. Because $`\mathfrak m_1`$ is the [level modulus](../definitions/grh_level_modulus.md) of the conjugate-apart places $`\mathsf P_1`$ at exponent $`1`$, it is a nonzero ideal of $`\mathcal O_E`$ with no prime and its conjugate both dividing it. The [level indicator](../definitions/grh_level_indicator.md) $`\mathbf 1^{\mathrm{lev}}_O`$ takes only the values $`0`$ and $`1`$, which are fixed by every field automorphism of $`\mathbb C`$, so every conjugate of every value of $`\mathbf 1^{\mathrm{lev}}_O`$ has modulus at most $`1`$. Applying [the admissible-combination estimate for a vacuum datum](../assets/grh_is_admissible_comb_vacuum_datum.md) to $`\mathbf 1^{\mathrm{lev}}_O`$ on $`V=\mathrm{Hom}(I_1,I_n)`$ at modulus $`\mathfrak m_1`$ with bound $`1`$ shows that $`\varphi_{\mathrm{pt}}=\kappa_0^{|n\times\{*\}|}(\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ)`$ is an admissible combination of finite Heisenberg translates of the scaled vacuum (with natural-number parameters $`0,0`$ and unrestricted support) with coefficient bound $`|(\mathcal O_E/\mathfrak m_1)^{n\times\{*\}}|=|\mathcal O_E/\mathfrak m_1|^N`$. Since $`\mathfrak m_1=\prod_{j\in I_{\mathrm{ch}}}\mathfrak p_{w_j}`$ is a product of nonzero prime ideals of $`\mathcal O_E`$ (the twist-place product being empty), multiplicativity of the absolute ideal norm $`|\mathcal O_E/\mathfrak a|`$ together with [the product of chosen residue-field sizes](../assets/grh_prod_q_chosen_place.md) gives

```math
|\mathcal O_E/\mathfrak m_1|=\prod_{j\in I_{\mathrm{ch}}}|\mathcal O_E/\mathfrak p_{w_j}|=g^f,
```

so the coefficient bound is $`(g^f)^N=g^{fN}`$.

To apply part 2 of [the jet estimate for admissible combinations](../assets/grh_norm_jet_le_of_is_admissible_comb.md) to $`\omega_O`$, we verify the weight hypotheses on the two splitting characters $`a_O,b_O`$ of $`O`$. The source line $`I_1`$ has sign $`+1`$ (zero negative signs), so $`a_O=1=\upsilon_{U(1)}^0`$ has constant weight $`0`$ and trivial tame residue family $`1`$ by [part 3 of the splitting-character weight formulas](../assets/grh_splitting_char_u1_weights.md). The character of $`\mathcal X_1`$ is $`\nu\cdot 1=\nu`$, which has weight $`-c`$ (constant $`-z`$ by flatness) and tame family $`\psi_p`$; since $`N=2z`$, the rank twist $`b_O=\nu\,\upsilon_{U(1)}^{\lfloor N/2\rfloor}=\nu\,\upsilon_{U(1)}^z`$ has weight $`z+(-c(\tau))=-(c(\tau)-z)=0`$ at every $`\tau\in\Phi`$ and tame family $`\psi_p`$ by [part 5 of the same weight formulas](../assets/grh_splitting_char_u1_weights.md). Since $`|\{*\}|=1< N`$ (as $`N=2z\ge 4`$), we may apply part 2 of [the jet estimate](../assets/grh_norm_jet_le_of_is_admissible_comb.md) with coefficient bound $`g^{fN}`$, scale parameter $`\overline{\pi_G}`$, positive integer $`L=1`$, the lift weight $`(\kappa_O,0,0)`$ from $`\{*\}`$ to $`n`$, and the input vector $`\mathbf 1\in\mathbb C^{I_{\{*\},\kappa_O}}`$. Here $`|n\times\{*\}|=N`$, $`|\Phi\times n\times\{*\}|=fN`$, and $`\log(2\cdot 1+2)=\log 4`$. Because $`\kappa_O\equiv 0`$, the partial sums $`\ell_{\tau,0}=\sum_{0< k< N}\kappa_O(\tau,k)`$ all vanish, so $`\log(\ell_{\tau,0}!)=\log(0!)=0`$ and the weight exponent $`w_{\kappa_O}`$ vanishes as well. Moreover, $`\rho`$ fixes $`1`$, so $`\rho\circ\mathbf 1=\mathbf 1`$ on $`I_{\{*\},\kappa_O}`$. For every $`i\in I_{\{*\},\kappa_O}`$, the [basis minor product](../definitions/grh_nabla_basis.md) $`b_i^{\mathbb C,\{*\},\kappa_O}`$ has only height $`0<|\{*\}|=1`$ in its product, with multiplicity $`\kappa_O(\tau,0)=0`$ at every $`\tau\in\Phi`$, so $`b_i^{\mathbb C,\{*\},\kappa_O}=1`$. Letting $`e_\tau\colon\{*\}\to\{0\}`$ be the unique bijection at each $`\tau\in\Phi`$ and $`\delta_e`$ its [permutation array](../definitions/grh_perm_array.md), the [Weyl evaluation vector](../definitions/grh_weyl_eval.md) $`b^{\{*\},\kappa_O}(\delta_e)`$ therefore equals $`\mathbf 1=\rho\circ\mathbf 1`$. By [the norm identity for Weyl evaluation on a permutation array](../assets/grh_weyl_norm_sq_weyl_eval_perm_array.md), $`\|\rho\circ\mathbf 1\|_{G_{\{*\},\kappa_O}}^2=1`$, whose square root is $`1`$. Hence, for every $`\rho\in\mathrm{Aut}(\mathbb C)`$, $`u\in G_f(E,\{*\})`$, and $`h\in G_f(E,n)`$,

```math
\sqrt{\bigl\|\rho\circ\mathsf K_{\mathrm{pt}}(u,h)\bigr\|_{G_{n,\kappa_O}}^2}
\le J:=g^{fN}\exp\!\left(c_P\bigl(N_1(s)N+1\bigr)^2+fN\log 4\right).
```

Let $`C_1=|\mathcal C_1|`$, let $`K_O\le G_f(E,n)`$ be the congruence level subgroup of $`O`$ on the target $`I_n`$, and set $`\mathcal C_n=\Gamma_{I_n,f}\backslash G_f(E,n)/K_O`$ and $`C_n=|\mathcal C_n|`$. Since $`|\mathcal G^{\mathrm{tw}}|=1`$, applying the [Weyl-norm triangle inequality](../assets/grh_sqrt_weyl_norm_sq_sum_le.md) to the expansion of $`\Xi_1(h)`$ gives

```math
\sqrt{\bigl\|\rho\circ\Xi_1(h)\bigr\|_{G_{n,\kappa_O}}^2}
\le \sum_{(\alpha,A)\in\mathcal C_1\times\mathcal G^{\mathrm{tw}}}\sqrt{\bigl\|\rho\circ\mathsf K_{\mathrm{pt}}(u_\alpha k_A,h)\bigr\|_{G_{n,\kappa_O}}^2}
\le C_1 J
```

for every $`\rho\in\mathrm{Aut}(\mathbb C)`$ and every $`h\in G_f(E,n)`$. Because $`K_O`$ is a congruence level subgroup defined by reduction at the finite place family of $`\mathsf P_1`$, [parts 6 and 7 of the adelic level-subgroup finiteness theorem](../assets/grh_adelic_cutoff_finite_volume_level.md) imply that $`K_O`$ is open and compact, that $`\mathcal C_n`$ is finite, and that every stabilizer $`\Gamma_{I_n,f}\cap hK_Oh^{-1}`$ ($`h\in G_f(E,n)`$) is finite. By definition of the [squared Gram norm](../definitions/grh_norm_sq_at.md) at $`\rho`$ and [the upper bound for a class sum from a square-root bound](../assets/grh_class_sum_le_card_mul_sq.md), we obtain

```math
\|\Xi_1\|_\rho^2 \le B:=C_n(C_1 J)^2
\qquad\text{for every }\rho\in\mathrm{Aut}(\mathbb C).
```

Now define $`\sigma'\in\mathrm{Aut}(\mathbb C)`$ by $`\sigma'(\lambda)=\overline{\sigma(\bar\lambda)}`$ for $`\lambda\in\mathbb C`$, so that $`\sigma(\bar\lambda)=\overline{\sigma'(\lambda)}`$. For each $`\delta\in\mathcal C_n`$, let $`h_\delta\in G_f(E,n)`$ be the representative selected by the quotient construction in the target class sum (the same representatives used in the definition of the [squared Gram norm](../definitions/grh_norm_sq_at.md) at $`\rho`$). Write $`o_\delta=|\Gamma_{I_n,f}\cap h_\delta K_Oh_\delta^{-1}|\ge 1`$ for its stabilizer order, and write $`G=G_{n,\kappa_O}`$ for the integer Weyl Gram matrix viewed over $`\mathbb C`$. By [the class-sum formula for the twisted pairing](../assets/grh_inner_at_eq_std_class_sum.md) at the identity automorphism,

```math
\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}
=\sum_{\delta\in\mathcal C_n}o_\delta^{-1}\,\overline{\Xi_1(h_\delta)}^{\mathsf T}G\,\Xi_1(h_\delta).
```

Applying $`\sigma`$ fixes the rational numbers $`o_\delta^{-1}`$ and the integer entries of $`G`$. Setting $`\eta_\delta=\sigma'\circ\Xi_1(h_\delta)`$ and $`\zeta_\delta=\sigma\circ\Xi_1(h_\delta)`$, we have $`\sigma\circ(\overline{\Xi_1(h_\delta)})=\overline{\eta_\delta}`$, so

```math
\sigma\bigl(\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}\bigr)
=\sum_{\delta\in\mathcal C_n}o_\delta^{-1}\,\overline{\eta_\delta}^{\mathsf T}G\,\zeta_\delta.
```

By [positive definiteness of the complex Weyl Gram matrix](../assets/grh_weyl_gram_pos_def.md), the pairing $`(y_1,y_2)\mapsto\overline{y_1}^{\mathsf T}Gy_2`$ is a positive definite Hermitian inner product on $`\mathbb C^{I_{n,\kappa_O}}`$, so $`\overline{\eta_\delta}^{\mathsf T}G\eta_\delta=\|\eta_\delta\|_G^2\ge 0`$, $`\overline{\zeta_\delta}^{\mathsf T}G\zeta_\delta=\|\zeta_\delta\|_G^2\ge 0`$, and the Hermitian Cauchy–Schwarz inequality gives $`\bigl|\overline{\eta_\delta}^{\mathsf T}G\zeta_\delta\bigr|\le\sqrt{\|\eta_\delta\|_G^2}\,\sqrt{\|\zeta_\delta\|_G^2}`$ for each $`\delta\in\mathcal C_n`$. By the triangle inequality and the finite Cauchy–Schwarz inequality,

```math
\begin{aligned}
\bigl|\sigma\bigl(\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}\bigr)\bigr|
&\le \sum_{\delta\in\mathcal C_n}\bigl(o_\delta^{-1/2}\sqrt{\|\eta_\delta\|_G^2}\bigr)\bigl(o_\delta^{-1/2}\sqrt{\|\zeta_\delta\|_G^2}\bigr) \\
&\le \sqrt{\sum_{\delta\in\mathcal C_n}o_\delta^{-1}\|\eta_\delta\|_G^2}\;
     \sqrt{\sum_{\delta\in\mathcal C_n}o_\delta^{-1}\|\zeta_\delta\|_G^2}
 =\sqrt{\|\Xi_1\|_{\sigma'}^2}\,\sqrt{\|\Xi_1\|_\sigma^2}.
\end{aligned}
```

Applying $`\|\Xi_1\|_\rho^2\le B`$ at $`\rho=\sigma'`$ and $`\rho=\sigma`$ yields $`\bigl|\sigma\bigl(\langle\Xi_1,\Xi_1\rangle_{\mathrm{id}}\bigr)\bigr|\le\sqrt B\,\sqrt B=B`$ (since $`B\ge 0`$).

Let $`\overline{\pi_G}\in\mathcal O_E`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ and let $`\pi\in\mathcal O_E`$ be the [chosen algebraic integer](../definitions/grh_data_pi.md) of $`D`$ attached to the level prime. Since $`\overline{\pi_G}\mid\overline{\pi_G}\,\pi`$, [the principal-level inclusion for the chosen level](../assets/grh_principal_level_le_chosen_level.md) gives $`K(\overline{\pi_G}\,\pi)\subseteq K_{\mathrm{chosen}}`$ in $`G_f(E,\{*\})`$. For the target level $`K_O\le G_f(E,n)`$, the twist-place family $`Q_1`$ is empty, and every chosen place $`w_j`$ ($`j\in I_{\mathrm{ch}}`$) satisfies $`\overline{\pi_G}\in\mathfrak p_{w_j}`$ and hence $`\overline{\pi_G}\,\pi\in\mathfrak p_{w_j}`$; therefore [the principal-level inclusion for a congruence level](../assets/grh_principal_level_le_level_of.md) gives $`K(\overline{\pi_G}\,\pi)\subseteq K_O`$ in $`G_f(E,n)`$. Since we already proved $`1\le n_m`$ and $`N\le n_m`$, [the exponential bound on standard class counts](../assets/grh_card_std_classes_le_exp.md) yields $`C_1\le\exp(x^{30})`$ and $`C_n\le\exp(x^{30})`$.

Combining the preceding inequalities gives

```math
\bigl|\sigma\bigl(\mathcal A_p(1)\bigr)\bigr|
\le M\,\mathrm{den}(p)^2\,B
=M\,\mathrm{den}(p)^2\,C_n C_1^2 J^2
\le U:=M\,\mathrm{den}(p)^2\exp(3x^{30})\,J^2.
```

Here $`M\ge 1`$ (as a finite product of finite group orders), $`g=g_0g_1\ge 4>1`$ (as a product of two primes), and flatness ($`c(\tau)=z`$ for all $`\tau\in\Phi`$, with $`N=2z`$) simplifies the [denominator bound](../definitions/grh_denom_bound.md) to $`\mathrm{den}(p)=g^{2fN}\ge 1`$. Since $`J>0`$, we have $`U>0`$, and its logarithm is the positive real number

```math
\Lambda=\log U
=\log M+2\log\mathrm{den}(p)+3x^{30}+2\log J
=\log M+6fN\log g+3x^{30}+2c_P\bigl(N_1(s)N+1\bigr)^2+2fN\log 4.
```

By [part 2 of the logarithmic bound for the chosen group order](../assets/grh_has_log_bound_chosen_place_levels.md), $`\log M\le x^{32}`$. From [parts 6, 10, 11, and 15 of the logarithmic bounds for the datum](../assets/grh_has_log_bound_scales.md), together with $`c_P\le 10^{-12}\log\beta\le 10^{-14}\xi`$, $`\log\beta\le 0.01\,\xi`$, and $`\xi>64\cdot 10^{14}`$:

- $`c_P\le\beta=e^{\log\beta}\le e^{0.01\xi}=x^{0.01}\le x^{0.1}`$;
- $`g\le e^{22\beta}`$, so $`\log g\le 22\beta=e^{\log 22+\log\beta}\le e^{0.1\xi}=x^{0.1}`$ (since $`\log 22<4<0.09\,\xi`$);
- $`f\le\exp\bigl(11\xi+(\log\beta)/5+c_P\bigr)\le\exp(11.1\,\xi)=x^{11.1}`$ (since $`(\log\beta)/5+c_P\le 0.002\,\xi+10^{-14}\xi<0.1\,\xi`$);
- writing $`T_s=3^{\lfloor\log_3 s\rfloor+5}2^s`$ for the tower degree, $`N_1(s)=N_0 T_s`$ satisfies $`N_0\le c_P\le e^{c_P}`$ and $`T_s\le\exp\bigl(11\xi+(\log\beta)/5\bigr)`$, hence $`N_1(s)\le\exp\bigl(11\xi+(\log\beta)/5+c_P\bigr)\le x^{11.1}`$;
- $`N\le e^{5\xi+10}\le e^{5.1\xi}=x^{5.1}`$ (since $`10<0.1\,\xi`$) and $`\log 4<2< e^{0.1\xi}=x^{0.1}`$;
- consequently, $`N_1(s)N+1\le x^{16.2}+1\le 2x^{16.2}\le x^{16.3}`$ (since $`2< e^{0.1\xi}=x^{0.1}`$).

Substituting these bounds into $`\Lambda`$ and using $`x>1`$ and $`14< e^3< e^{0.3\xi}=x^{0.3}`$ yields

```math
|\Lambda|=\Lambda
\le x^{32}+6x^{16.3}+3x^{30}+2x^{32.7}+2x^{16.3}
\le 14x^{32.7}
\le x^{33}=e^{33\xi}.
```

Thus $`\Lambda`$ has upper logarithmic exponent $`33\xi`$, while $`x^{34}=e^{34\xi}`$ has lower logarithmic exponent $`34\xi`$ (by [part 4 of the arithmetic rules](../assets/grh_has_log_bound_rules.md)). Since $`33\xi<34\xi`$, the [logarithmic-bound comparison](../assets/grh_le_of_has_log_bound.md) gives $`\Lambda\le x^{34}`$. Exponentiating yields $`\bigl|\sigma\bigl(\mathcal A_p(1)\bigr)\bigr|\le U=\exp(\Lambda)\le\exp(x^{34})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/MonomialCoefficientVector.lean#L20-L36)

```lean
lemma Data.Pair.norm_conj_intAlgPart_le {P} {D} {p : @Pair P D} {n} [Fintype n] (H :
  p.IsFlat n) (σ : ℂ ≃+* ℂ) : ‖σ (intAlgPart H.2 .one)‖ ≤ exp (D.x ^ 34) := by
  let X := trivialLift H.2 .one
  have k σ : X.normSqAt σ ≤ _ :=
    classSum_le_card_mul_sq fun _ ↦ by grw (transparency := default) [trivialLift_apply,
    sqrt_weylNormSq_sum_le, (P.norm_jet_le_of_isAdmissibleComb (hb := b_hasWeight _)
    (P.isAdmissibleComb_vacuumDatum 1 (by grind [levelIndicator, norm_one, norm_zero])) ..).2 1
    (LValueData.isLiftWeight _), Fintype.card_fun, card_levelModulus_resRing, prod_q_chosenPlace,
    prod_eq_one _ nofun, (by aesop : AuxPair.κ _ = 0), (congrArg _ (by simp [_root_.funext_iff,
    weylEval, nablaBasis_eq_one])).trans (weylNormSq_weylEval_permArray (rowPos _))]
  have := X.norm_map_inner_le X
  simp [intAlgPart, twist_one_spec, diagramWeight, ← card_eq_fintype_card, Nat.card_pi] at *
  grw [this, k, k, mul_self_sqrt (by bound),
    D.card_stdClasses_le_exp (D.principalLevel_le_chosenLevel ⟨_, rfl⟩), prod_eq_one _ nofun,
    D.card_stdClasses_le_exp (principalLevel_le_levelOf (·.rec (mul_mem_right _ _ ·.2.2.1) nofun))
    (H.2.1 ▸ D.nat_le_of_hasLogBound), ← le_exp_of_log_le]
  simpa [denomBound, H, log_mul, NeZero.ne] using D.le_of_hasLogBound
```
