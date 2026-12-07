---
type: lemma
title: "An integral interpolating function for the twisted L-value ratios of a ramified pair"
status: draft
source:
  kind: note
depends_on: [grh_is_integral_measure_int_alg_part, grh_int_alg_part_eq_mul_l, grh_l_ne_zero, grh_euler_prod_erase, grh_std_class_sum_det_mod_kernel_eq, grh_exists_mod_kernel_integral_bound, grh_det_period_eq_std_class_sum_sum, grh_det_period_insert, grh_det_kernel_emb_fin_mul, grh_is_tame_for_of_has_weight, grh_places_modulus_eq_union, grh_level_norm_mem_and_not_mem_of_mem_q, grh_norm_mul_g_prod_pow_mem_modulus, grh_card_class_aut_dvd_chosen_group_order, grh_exists_mul_mem_integral_above, grh_div_mem_integral_away, grh_mod_kernel_twist, grh_char_unramified_at, grh_pi_g_bar_ne_zero, lib_finite_class_number_definite_groups, grh_gap_inst_weil_data_e, grh_splitting_char_u1_weights, grh_quad_twist_apply]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_pair, grh_is_chosen, grh_data_tame_char, grh_data_twist, grh_aut_char, grh_integral_away, grh_at_unif, grh_aut_char_l, lib_base_change_u1_gl1, grh_has_weight, grh_has_lift_rank, grh_int_alg_part, grh_euler_prod_2, grh_data_u1d52a, grh_modulus_2, grh_char_of_tame_part, grh_det_kernel, grh_det_period, grh_std_class_sum, grh_mod_kernel, grh_std_space_2, grh_lift_mod, grh_is_tame_for, grh_l_value_prod, grh_upsilon_u1, grh_weil_data, grh_frob_value, grh_trivial_hecke, grh_chosen_group_order, grh_g_prod, lib_unitary_group_hermitian_adelic, grh_parameters_e, grh_cm_type_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.Pair.exists_isIntegralMeasure"
  module: "New.Selmer.ValueFamilies"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ValueFamilies.lean"
  lines: "30-80"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$. For a finite place $`v`$ of $`E`$ write $`q_v`$ for its absolute norm, and let $`C`$ be the set of [chosen](../definitions/grh_is_chosen.md) finite places.

Write $`\mathrm{Tame}(D)`$ for the set of [weight-zero tame characters](../definitions/grh_data_tame_char.md) for $`D`$. For $`\vartheta\in\mathrm{Tame}(D)`$ write $`\mu_\vartheta\in\widehat{[U(1)]}`$ for its [underlying character](../definitions/grh_aut_char.md) of $`U(1)(\mathbb A_E)`$, $`Q_\vartheta`$ for its finite set of places, $`\psi_\vartheta=(\psi_{\vartheta,w})_w`$ for its residue-field characters, and

```math
N(\vartheta)=\prod_{w\in Q_\vartheta}q_w\in\mathbb N
```

for its level norm (the empty product is $`1`$). Let $`\mathbf 1\in\mathrm{Tame}(D)`$ be the trivial tame character: $`\mu_{\mathbf 1}=1`$, $`Q_{\mathbf 1}=\varnothing`$ and $`\psi_{\mathbf 1,w}=1`$ for every $`w`$. A [twist](../definitions/grh_data_twist.md) for $`D`$ is regarded as an element of $`\mathrm{Tame}(D)`$ by forgetting the condition $`\psi_w\ne1`$ for $`w\in Q`$.

For $`\mu\in\widehat{[U(1)]}`$ write $`\mathrm{BC}(\mu)`$ for its [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md), $`y\mapsto\mu(y/\bar y)`$, and $`\mathrm{BC}(\mu)(\varpi_v)`$ for its [value at the chosen uniformizer](../definitions/grh_at_unif.md) of $`E_v`$. For a [pair](../definitions/grh_data_pair.md) $`p=(\nu_p,c_p,\psi_p,z_p)`$ of $`D`$, for $`\vartheta\in\mathrm{Tame}(D)`$ and $`s\in\{1,-1\}`$ put

```math
\rho_p(\vartheta,s)=\frac{\bigl|L^{C\cup Q_\vartheta}\bigl((\nu_p\,\mu_\vartheta^{s})^{-1},z_p\bigr)\bigr|}{\bigl|L^{C}(\nu_p^{-1},z_p)\bigr|}\in\mathbb C,
```

where $`L^S`$ is the [partial Hecke L-function](../definitions/grh_aut_char_l.md) and division by zero gives zero.

Let $`p`$ be a pair of $`D`$ that is ramified, meaning that for every finite place $`u`$ one has $`\psi_{p,u}\ne1`$ exactly when $`u`$ is chosen. Then there are a function $`F\colon\mathrm{Tame}(D)\to\mathbb C`$, a subset $`K\subseteq\{0,1\}`$ and a natural number $`m`$ with the following four properties.

1. $`F(\mathbf 1)\ne0`$.
2. For every $`\vartheta\in\mathrm{Tame}(D)`$ there are a finite set $`\alpha`$ and maps $`u\colon\alpha\to U(1)(\mathbb A_E)`$ and $`c\colon\alpha\to\mathbb C`$ such that every $`c(a)`$ lies in the ring $`\mathbb C^{\mathrm{int},N(\vartheta)}`$ [↗](../definitions/grh_integral_away.md) of complex numbers integral at all primes coprime to $`N(\vartheta)`$, and such that

   $`\displaystyle F(\vartheta')=\sum_{a\in\alpha}c(a)\,\mu_{\vartheta'}\bigl(u(a)\bigr)`$

   for every $`\vartheta'\in\mathrm{Tame}(D)`$ with $`Q_{\vartheta'}=Q_\vartheta`$.
3. Let $`\vartheta,\vartheta'\in\mathrm{Tame}(D)`$ and let $`v`$ be a finite place with $`v\notin Q_\vartheta`$, $`Q_{\vartheta'}=Q_\vartheta\cup\{v\}`$, $`\mu_{\vartheta'}=\mu_\vartheta`$ and $`\psi_{\vartheta'}=\psi_\vartheta`$. Then

   $`\displaystyle F(\vartheta')=F(\vartheta)\prod_{k\in K}\ \prod_{\varepsilon\in\{1,-1\}}\left(1-\frac{\mathrm{BC}(\nu_p\,\mu_\vartheta)(\varpi_v)^{\varepsilon}}{q_v^{\,z_p-k}}\right).`$

   Here $`z_p-k\ge0`$ because $`z_p\ge1`$, and the power with exponent $`\varepsilon`$ is taken in $`\mathbb C`$.
4. For every twist $`\vartheta`$ for $`D`$,

   $`\displaystyle F(\vartheta)=F(\mathbf 1)\,\Bigl(N(\vartheta)^m\,\rho_p(\vartheta,1)^{m+1}\Bigr).`$

## Proof

Write $`p=(\nu,c_p,\psi_p,z)`$ with $`z=z_p`$, so that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`\tau\mapsto-c_p(\tau)`$ with tame part $`\psi_p`$, $`\psi_{p,w}=1`$ for every non-chosen $`w`$, $`1\le z`$ and $`z\le c_p(\tau)`$ for every infinite place $`\tau`$. For $`\vartheta\in\mathrm{Tame}(D)`$ we write $`\mu=\mu_\vartheta`$, $`Q=Q_\vartheta`$, $`\psi_\vartheta`$ as in the statement. The proof distinguishes $`z\ge2`$ (Case A) and $`z=1`$ (Case B). Step 0 collects facts used in both cases.

**Step 0 (standing facts).**

(0a) *Chosen places.* The chosen places are the prime ideals containing $`\overline{\pi_G}`$, which is nonzero by [the nonvanishing](grh_pi_g_bar_ne_zero.md) of $`\overline{\pi_G}`$. A nonzero element of the Dedekind domain $`\mathcal O_E`$ lies in only finitely many prime ideals, so $`C`$ is finite. For a tame character $`\vartheta`$ and $`w\in Q_\vartheta`$, [the level-norm lemma](grh_level_norm_mem_and_not_mem_of_mem_q.md) gives $`\overline{\pi_G}\notin\mathfrak p_w`$, so $`w\notin C`$. Hence $`C\cap Q_\vartheta=\varnothing`$.

(0b) *Moduli.* For $`c\ne0`$, the [level modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m_\vartheta(c)`$ has ideal $`M_C^{\,c}\prod_{w\in Q_\vartheta}\mathfrak p_w`$, with $`M_C`$ the product of the chosen primes. It therefore depends on $`\vartheta`$ only through $`Q_\vartheta`$. Since a [modulus](../definitions/grh_modulus_2.md) is determined by its ideal, $`Q_{\vartheta'}=Q_\vartheta`$ implies $`\mathfrak m_{\vartheta'}(c)=\mathfrak m_\vartheta(c)`$. By [the description of its prime divisors](grh_places_modulus_eq_union.md), its set of places is $`C\cup Q_\vartheta`$.

(0c) *A new place.* Let $`\vartheta,\vartheta'\in\mathrm{Tame}(D)`$ and $`v`$ be as in property 3, so $`v\notin Q_\vartheta`$, $`Q_{\vartheta'}=Q_\vartheta\cup\{v\}`$, $`\mu_{\vartheta'}=\mu_\vartheta`$ and $`\psi_{\vartheta'}=\psi_\vartheta`$. Then:

- $`v\in Q_{\vartheta'}`$, so $`\bar v\notin Q_{\vartheta'}`$ by the definition of a tame character. In particular $`\bar v\ne v`$ and $`\bar v\notin Q_\vartheta`$.
- Applying the level-norm lemma to $`\vartheta'`$ with $`w=v`$ ($`v\in Q_{\vartheta'}`$) and with $`w=\bar v`$ ($`\overline{\bar v}=v\in Q_{\vartheta'}`$) gives $`\overline{\pi_G}\notin\mathfrak p_v`$ and $`\overline{\pi_G}\notin\mathfrak p_{\bar v}`$. So $`v,\bar v\notin C`$.
- Hence $`v,\bar v\notin C\cup Q_\vartheta`$. Consequently $`\psi_{p,v}=\psi_{p,\bar v}=1`$ (non-chosen) and $`\psi_{\vartheta,v}=\psi_{\vartheta,\bar v}=1`$ (outside $`Q_\vartheta`$).
- $`q_{\bar v}=q_v`$: complex conjugation is a ring automorphism of $`\mathcal O_E`$ carrying $`\mathfrak p_v`$ onto $`\mathfrak p_{\bar v}`$, so it induces an isomorphism $`\mathcal O_E/\mathfrak p_v\cong\mathcal O_E/\mathfrak p_{\bar v}`$.

*Weil datum.* By definition of [admissible data](../definitions/grh_data_2.md), $`E=E(P,s)`$ is the [cyclotomic splitting field](../definitions/grh_parameters_e.md) attached to $`P`$ and the exponent $`s`$ of $`D`$, equipped with the [CM type](../definitions/grh_cm_type_2.md) of complex embeddings extending $`K(P)\subseteq\mathbb C`$ (the same CM type used to define weights on $`E`$). By [the construction of Weil data](grh_gap_inst_weil_data_e.md) on $`E(P,s)`$, $`E`$ carries a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ for this CM type, with splitting character $`\upsilon`$. We fix this Weil datum throughout, in particular for $`\upsilon_{U(1)}`$ [↗](../definitions/grh_upsilon_u1.md) below and for the determinant period in Case B.

(0d) *Weights.* Let $`\alpha,\beta\in\widehat{[U(1)]}`$ have weights $`e,e'`$ with tame parts $`\psi,\psi'`$. Let $`u\in U(1)(\mathbb A_E)`$ have integral finite part. From $`u\bar u=1`$ the component $`u_w`$ at each finite place $`w`$ is integral with integral inverse $`\overline{u}_w`$, so it is a unit, and $`\mathrm{red}_w(u_f)\in k_w^\times`$. Also $`|u_\tau|=1`$ at every infinite place $`\tau`$.

- *Product.* $`\alpha\beta`$ has weight $`e+e'`$ with tame part $`(\psi_w\psi'_w)_w`$. Indeed, $`\{w:\psi_w\psi'_w\ne1\}`$ lies in the finite set $`F=\{\psi_w\ne1\}\cup\{\psi'_w\ne1\}`$. For $`w\notin F`$ every factor $`\psi_w(\mathrm{red}_wu_f)`$, $`\psi'_w(\mathrm{red}_wu_f)`$ equals $`1`$, because the trivial character is $`1`$ on $`k_w^\times`$. So both finite-support products equal ordinary products over $`F`$, and $`\alpha(u)\beta(u)=\prod_\tau u_\tau^{e(\tau)+e'(\tau)}\prod_{w\in F}(\psi_w\psi'_w)(\mathrm{red}_wu_f)`$.
- *Inverse.* $`\alpha^{-1}`$ has weight $`-e`$ with tame part $`(\psi_w^{-1})_w`$, where $`\psi_w^{-1}`$ is the inverse character on $`k_w^\times`$, extended by $`0`$. Indeed, all factors are nonzero, so inverting the formula for $`\alpha(u)`$ over the finite set $`\{\psi_w\ne1\}=\{\psi^{-1}_w\ne1\}`$ gives the formula for $`\alpha^{-1}(u)=\alpha(u)^{-1}`$.
- *Splitting character.* By [weights of the splitting character](grh_splitting_char_u1_weights.md), part 1, $`\upsilon_{U(1)}`$ [↗](../definitions/grh_upsilon_u1.md) has weight $`1`$ and trivial tame part (for such $`u`$ the idele $`\eta(u)`$ has unit finite components, so the [Weil datum](../definitions/grh_weil_data.md) gives $`\upsilon(\eta(u))=\prod_\tau u_\tau/|u_\tau|=\prod_\tau u_\tau^{1}`$, and the empty finite-support product is $`1`$).

(0e) *Base change.* For $`\alpha\in\widehat{[U(1)]}`$, the [base change](../library/rogawski_automorphic_representations_unitary/definitions/lib_base_change_u1_gl1.md) $`\mathrm{BC}(\alpha)(x)=\alpha(x/\bar x)`$ is multiplicative in $`\alpha`$, $`\mathrm{BC}(\alpha^{-1})=\mathrm{BC}(\alpha)^{-1}`$, and its values have modulus $`1`$. The value at the chosen uniformizer $`\mathrm{BC}(\alpha)(\varpi_w)`$ is $`\mathrm{BC}(\alpha)`$ at the idele $`[\varpi_w]_w`$ with component $`\varpi_w`$ at $`w`$ and $`1`$ elsewhere, including the infinite places ([definition](../definitions/grh_at_unif.md)), so it inherits these properties. Moreover $`\mathrm{BC}(\upsilon_{U(1)})(x)=\upsilon(x\bar x^{-1})=\upsilon(x)\upsilon(\bar x)^{-1}=\upsilon(x)^2`$, because the Weil datum gives $`\upsilon(\bar x)=\upsilon(x)^{-1}`$. Hence $`\mathrm{BC}(\upsilon_{U(1)})(\varpi_w)=\upsilon(\varpi_w)^2`$.

(0f) *Claim U.* Let $`\alpha\in\widehat{[U(1)]}`$ have some weight with tame part $`\psi`$, and let $`w`$ be a finite place with $`\psi_w=\psi_{\bar w}=1`$. Then $`\mathrm{BC}(\alpha)(\varpi_{\bar w})=\mathrm{BC}(\alpha)(\varpi_w)^{-1}`$.

*Proof.* The CM involution of $`\mathbb A_E`$ sends the finite idele $`[t]_w`$ (component $`t\in E_w^\times`$ at $`w`$, $`1`$ elsewhere) to $`[c_w(t)]_{\bar w}`$. Here $`c_w\colon E_w\to E_{\bar w}`$ is the continuous extension of complex conjugation, an isomorphism of valued fields because conjugation maps $`\mathfrak p_w`$ onto $`\mathfrak p_{\bar w}`$. Thus $`c_w(\varpi_w)`$ is a uniformizer of $`E_{\bar w}`$, and $`s=\varpi_{\bar w}/c_w(\varpi_w)`$ is a unit of $`E_{\bar w}`$. Put $`y=[\varpi_w]_w`$. Then $`[\varpi_{\bar w}]_{\bar w}=[s]_{\bar w}\,\bar y`$. Moreover $`\mathrm{BC}(\alpha)(\bar y)\mathrm{BC}(\alpha)(y)=\mathrm{BC}(\alpha)(y\bar y)=\alpha\bigl(y\bar y/(\bar yy)\bigr)=\alpha(1)=1`$. [Unramifiedness of base change](grh_char_unramified_at.md) at the place $`\bar w`$, whose hypotheses $`\psi_{\bar w}=1`$ and $`\psi_{\overline{\bar w}}=\psi_w=1`$ hold, gives $`\mathrm{BC}(\alpha)([s]_{\bar w})=1`$. Hence $`\mathrm{BC}(\alpha)(\varpi_{\bar w})=\mathrm{BC}(\alpha)(\bar y)=\mathrm{BC}(\alpha)(\varpi_w)^{-1}`$. $`\square`$

**Case A: $`z\ge2`$.**

**Step A1 (choice).** Let $`n=\{0,\dots,2z-1\}`$. Then $`|n|=2z`$ and $`z\ge2`$, so $`p`$ [has lift rank](../definitions/grh_has_lift_rank.md) $`n`$. Put $`F(\vartheta)=\mathcal A_p(\vartheta)`$, the [normalized algebraic part](../definitions/grh_int_alg_part.md) of $`p`$ at $`\vartheta`$ formed with $`n`$, and take $`K=\{0\}`$ and $`m=0`$. By its definition, $`F(\vartheta)=(M\mathrm{den}(p)^2)\|\Xi_\vartheta\|^2/N(\vartheta)^{|n|-1}`$ is a nonnegative real number. By [the L-value formula for the normalized algebraic part](grh_int_alg_part_eq_mul_l.md) there is $`A\ne0`$ with

```math
F(\vartheta)=A\,L^{C\cup Q_\vartheta}\bigl((\nu\mu_\vartheta)^{-1},z\bigr)\quad\text{for every }\vartheta\in\mathrm{Tame}(D).\qquad\text{(A.1)}
```

**Step A2 (property 1).** For $`\vartheta=\mathbf 1`$, ([A.1](grh_quad_twist_apply.md)) reads $`F(\mathbf 1)=A\,L^C(\nu^{-1},z)`$. By (0d), $`\nu^{-1}`$ has weight $`c_p`$ with tame part $`(\psi_{p,w}^{-1})_w`$. This weight is a nonzero function, because $`E`$ has an infinite place $`\tau`$ and $`c_p(\tau)\ge z\ge1`$. The set $`C`$ is finite by (0a), and $`z\ge1`$. Hence [nonvanishing](grh_l_ne_zero.md) on $`s\ge1`$ gives $`L^C(\nu^{-1},z)\ne0`$, and $`F(\mathbf 1)\ne0`$ because $`A\ne0`$.

**Step A3 (property 2).** Property 2 is exactly [the integral-measure property of the normalized algebraic parts](grh_is_integral_measure_int_alg_part.md), applied with the index set $`n`$ to each $`\vartheta\in\mathrm{Tame}(D)`$.

**Step A4 (property 3).** Let $`\vartheta,\vartheta',v`$ be as in property 3, put $`\chi=(\nu\mu_\vartheta)^{-1}=(\nu\mu_{\vartheta'})^{-1}`$, $`S=C\cup Q_\vartheta`$ and $`S'=C\cup Q_{\vartheta'}=S\cup\{v\}`$. By the [definition of the partial L-function](../definitions/grh_aut_char_l.md), $`L^S(\chi,\cdot)`$ is the [Euler product](../definitions/grh_euler_prod_2.md) $`L(a^S,\cdot)`$ of the coefficients $`a^S(w)=0`$ for $`w\in T_S=S\cup\bar S`$ and $`a^S(w)=\mathrm{BC}(\chi)(\varpi_w)`$ otherwise. By (0e), $`|a^S(w)|\le1`$ for all $`w`$. By (0c), $`v,\bar v\notin S`$, and therefore also $`v,\bar v\notin\bar S`$. Since $`T_{S'}=T_S\cup\{v,\bar v\}`$, we get $`a^{S'}=\mathbf 1_{\Sigma_f\setminus\{v,\bar v\}}\,a^S`$. Removing Euler factors ([Euler-product lemma](grh_euler_prod_erase.md), part 3, with the two-element set $`\{v,\bar v\}`$, using $`\bar v\ne v`$, and the real number $`z>1`$) gives

```math
L^{S'}(\chi,z)=L^S(\chi,z)\bigl(1-a^S(v)\,q_v^{-z}\bigr)\bigl(1-a^S(\bar v)\,q_{\bar v}^{-z}\bigr).
```

Put $`y=\mathrm{BC}(\nu\mu_\vartheta)(\varpi_v)`$. Then $`a^S(v)=\mathrm{BC}(\chi)(\varpi_v)=y^{-1}`$ by (0e). The character $`\nu\mu_\vartheta`$ has tame part $`(\psi_{p,w}\psi_{\vartheta,w})_w`$ by (0d), which is trivial at $`v`$ and $`\bar v`$ by (0c). So Claim U gives $`\mathrm{BC}(\nu\mu_\vartheta)(\varpi_{\bar v})=y^{-1}`$, hence $`a^S(\bar v)=y`$. With $`q_{\bar v}=q_v`$ and $`q_v^{-z}=1/q_v^{\,z}`$ for the positive integer $`q_v`$, ([A.1](grh_quad_twist_apply.md)) for $`\vartheta`$ and $`\vartheta'`$ yields

```math
F(\vartheta')=A\,L^{S'}(\chi,z)=F(\vartheta)\prod_{\varepsilon\in\{1,-1\}}\Bigl(1-\frac{y^{\varepsilon}}{q_v^{\,z}}\Bigr)=F(\vartheta)\prod_{k\in\{0\}}\ \prod_{\varepsilon\in\{1,-1\}}\Bigl(1-\frac{\mathrm{BC}(\nu\mu_\vartheta)(\varpi_v)^{\varepsilon}}{q_v^{\,z-k}}\Bigr).
```

**Step A5 (property 4).** Let $`\vartheta`$ be a twist. With $`L_\vartheta=L^{C\cup Q_\vartheta}((\nu\mu_\vartheta)^{-1},z)`$ and $`L_{\mathbf 1}=L^C(\nu^{-1},z)\ne0`$ (Step A2), we have $`\rho_p(\vartheta,1)=|L_\vartheta|/|L_{\mathbf 1}|`$. Since $`F(\vartheta)`$ and $`F(\mathbf 1)`$ are nonnegative reals, ([A.1](grh_quad_twist_apply.md)) gives $`F(\vartheta)=|F(\vartheta)|=|A|\,|L_\vartheta|`$ and $`F(\mathbf 1)=|A|\,|L_{\mathbf 1}|`$. Hence $`F(\mathbf 1)\bigl(N(\vartheta)^0\rho_p(\vartheta,1)^{1}\bigr)=|A|\,|L_{\mathbf 1}|\cdot|L_\vartheta|/|L_{\mathbf 1}|=F(\vartheta)`$, which is property 4 with $`m=0`$.

**Case B: $`z=1`$.**

**Step B1 (choice).** Let $`n=\{0,1\}`$ and $`c^-(\tau)=c_p(\tau)-1\in\mathbb N`$ (recall $`c_p(\tau)\ge z=1`$). For $`\vartheta\in\mathrm{Tame}(D)`$ put

```math
\alpha_\vartheta=\nu\,\mu_\vartheta\,\upsilon_{U(1)},\qquad \mathfrak m_\vartheta=\mathfrak m_\vartheta(2),\qquad \Lambda(\vartheta)=\Lambda_n\bigl(\alpha_\vartheta,c^-,\mathfrak m_\vartheta,\psi_p\psi_\vartheta\bigr),
```

the [determinant period](../definitions/grh_det_period.md). By (0d), $`\alpha_\vartheta`$ has weight $`-c_p+0+1=-c^-`$ with tame part $`\psi_p\psi_\vartheta`$. This tame part is trivial outside $`C\cup Q_\vartheta`$, which by (0b) is the set of places of $`\mathfrak m_\vartheta`$. Note $`\mu_{\mathbf 1}=1`$, so $`\alpha_{\mathbf 1}=\nu\upsilon_{U(1)}`$ and $`\alpha_\vartheta=\alpha_{\mathbf 1}\mu_\vartheta`$.

Let $`N_0\ne0`$ be the constant of [the integrality bound for theta kernels](grh_exists_mod_kernel_integral_bound.md) for the index sets $`L=N=n`$, the data $`D`$ and the degree $`d=2\sum_\tau c^-(\tau)`$. Let $`C_0\in\mathbb R`$ be the constant of [the class-sum normalization](grh_std_class_sum_det_mod_kernel_eq.md) in matrix size two (so the L-value argument is one) and for the function $`c^-`$. Let $`M`$ be the [chosen group order](../definitions/grh_chosen_group_order.md). The chosen places form a finite set (0a), and each $`\mathrm{GL}_{rt}(k_x)`$ is a finite group. So $`M`$ is the order of a finite nonempty group, and $`M\ge1`$. Define

```math
F(\vartheta)=\bigl|M\,N_0\,\Lambda(\vartheta)\bigr|^2\in\mathbb R_{\ge0}\subseteq\mathbb C,\qquad K=\{0,1\},\qquad m=1.
```

**Step B2 (the twisted values).** Let $`\vartheta`$ be a twist. Since $`p`$ is ramified, $`\psi_{p,w}\ne1`$ exactly when $`w`$ is chosen. With $`\alpha_\vartheta`$ of weight $`-c^-`$ and tame part $`\psi_p\psi_\vartheta`$, [tameness at the modulus of a twist](grh_is_tame_for_of_has_weight.md) (with $`c=2`$) shows that $`\alpha_\vartheta`$ is [tame for](../definitions/grh_is_tame_for.md) $`\mathfrak m_\vartheta`$, the weight $`-c^-`$ and the character $`\chi_\vartheta=\prod_{w\mid\mathfrak m_\vartheta}(\psi_p\psi_\vartheta)_w`$. The class-sum normalization then gives $`\gamma_\vartheta\in\mathbb C`$ with

```math
|\gamma_\vartheta|^2=\frac{C_0}{\mathcal L\bigl(C\cup Q_\vartheta,\ \alpha_\vartheta^{-1}\upsilon_{U(1)},\ 1\bigr)},
```

using that the places of $`\mathfrak m_\vartheta`$ are $`C\cup Q_\vartheta`$ (0b). Moreover $`\gamma_\vartheta`$ times the class sum of $`h\mapsto\theta^{I_2,I_2}_{\alpha_\vartheta,\alpha_\vartheta}[x\mapsto\chi_\vartheta(\det x),P_{c^-}](g,(1,h))`$ equals $`1`$ for every $`g`$. At $`g=1`$, this class sum is by definition ([determinant kernel](../definitions/grh_det_kernel.md), [determinant period](../definitions/grh_det_period.md), with $`\chi_\vartheta`$ the [character of the tame part](../definitions/grh_char_of_tame_part.md)) exactly $`\Lambda(\vartheta)`$. Hence $`\gamma_\vartheta\Lambda(\vartheta)=1`$. Also $`\alpha_\vartheta^{-1}\upsilon_{U(1)}=(\nu\mu_\vartheta)^{-1}`$. Since $`\gamma_\vartheta\ne0`$, the real quotient above is nonzero. So $`C_0\ne0`$ and

```math
\mathcal L_\vartheta:=\mathcal L\bigl(C\cup Q_\vartheta,(\nu\mu_\vartheta)^{-1},1\bigr)\ne0,\qquad |\Lambda(\vartheta)|^2=\frac1{|\gamma_\vartheta|^2}=\frac{\mathcal L_\vartheta}{C_0},\qquad F(\vartheta)=\frac{M^2|N_0|^2}{C_0}\,\mathcal L_\vartheta.\qquad\text{(B.1)}
```

**Step B3 (property 1).** The trivial character $`\mathbf 1`$ is a twist, so $`\gamma_{\mathbf 1}\Lambda(\mathbf 1)=1`$ gives $`\Lambda(\mathbf 1)\ne0`$. With $`M\ne0`$ and $`N_0\ne0`$ this gives $`F(\mathbf 1)\ne0`$.

**Step B4 (property 4).** By the [definition of the L-value product](../definitions/grh_l_value_prod.md) at $`e=1`$, for the finite set $`S=C\cup Q_\vartheta`$ we have $`\mathcal L_\vartheta=\bigl(\prod_{w\in S}q_w\bigr)\,|L^{S}((\nu\mu_\vartheta)^{-1},1)|^2`$. Since $`C\cap Q_\vartheta=\varnothing`$ (0a), $`\prod_{w\in S}q_w=P_C\,N(\vartheta)`$ with $`P_C=\prod_{w\in C}q_w`$. For $`\vartheta=\mathbf 1`$ this reads $`\mathcal L_{\mathbf 1}=P_C\,|L^C(\nu^{-1},1)|^2\ne0`$, so $`L_{\mathbf 1}:=L^C(\nu^{-1},1)\ne0`$. With $`L_\vartheta=L^{C\cup Q_\vartheta}((\nu\mu_\vartheta)^{-1},1)`$ and $`z=1`$, $`\rho_p(\vartheta,1)=|L_\vartheta|/|L_{\mathbf 1}|`$. By (B.1),

```math
F(\mathbf 1)\,N(\vartheta)\,\rho_p(\vartheta,1)^2=\frac{M^2|N_0|^2}{C_0}P_C|L_{\mathbf 1}|^2\cdot N(\vartheta)\cdot\frac{|L_\vartheta|^2}{|L_{\mathbf 1}|^2}=\frac{M^2|N_0|^2}{C_0}P_C\,N(\vartheta)\,|L_\vartheta|^2=F(\vartheta),
```

which is property 4 with $`m=1`$.

**Step B5 (property 3).** Let $`\vartheta,\vartheta',v`$ be as in property 3. Then $`\alpha_{\vartheta'}=\alpha_\vartheta`$ and $`\psi_p\psi_{\vartheta'}=\psi_p\psi_\vartheta`$. By (0b) the places of $`\mathfrak m_{\vartheta'}`$ are $`C\cup Q_\vartheta\cup\{v\}`$. By (0c), $`v\notin C\cup Q_\vartheta`$, the places of $`\mathfrak m_\vartheta`$. The tame part $`\psi_p\psi_\vartheta`$ is trivial off the places of $`\mathfrak m_\vartheta`$ (Step B1). So [the norm relation on adding a place](grh_det_period_insert.md) with $`|n|=2`$ gives

```math
\Lambda(\vartheta')=(1-X^{-1})(1-q_vX^{-1})\,\Lambda(\vartheta),\qquad X=q_v^{2/2}\chi_{\alpha_\vartheta,2}(\varpi_v),
```

the [Frobenius value](../definitions/grh_frob_value.md), using the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md) $`\prod_{l=0}^{1}(1-q_v^lX^{-1})`$. By definition, $`\chi_{\alpha,2}(\varpi_v)=\mathrm{BC}(\alpha)(\varpi_v)\,\upsilon(\varpi_v)^{-2}`$ and $`X=\chi_{\alpha_\vartheta,2}(\varpi_v)\,(\sqrt{q_v})^2`$. By (0e), with $`y=\mathrm{BC}(\nu\mu_\vartheta)(\varpi_v)`$,

```math
X=y\,\upsilon(\varpi_v)^2\,\upsilon(\varpi_v)^{-2}\,q_v=y\,q_v,\qquad X^{-1}=\frac{y^{-1}}{q_v}.
```

Since $`|y|=1`$, $`\overline{y^{-1}}=y`$, and $`|1-\omega|^2=(1-\omega)(1-\bar\omega)`$ gives

```math
F(\vartheta')=F(\vartheta)\,\Bigl|1-\frac{y^{-1}}{q_v}\Bigr|^2\,|1-y^{-1}|^2=F(\vartheta)\Bigl(1-\frac{y^{-1}}{q_v}\Bigr)\Bigl(1-\frac{y}{q_v}\Bigr)(1-y^{-1})(1-y).
```

The last product is $`\prod_{k\in\{0,1\}}\prod_{\varepsilon\in\{1,-1\}}\bigl(1-y^{\varepsilon}/q_v^{\,1-k}\bigr)`$, which is property 3 with $`K=\{0,1\}`$ and $`z=1`$.

**Step B6 (property 2).** Fix $`\vartheta\in\mathrm{Tame}(D)`$ and write $`R=\mathbb C^{\mathrm{int},N(\vartheta)}`$, a subring of $`\mathbb C`$ ([definition](../definitions/grh_integral_away.md)). Let $`\mathfrak m=\mathfrak m_\vartheta`$, let $`\Gamma`$ be the image of the rational unitary group of $`I_2`$ in $`G_f=G_f(E,2)`$, and let $`K_0`$ be the [stabilizer of the standard lattice](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). The double coset set $`\Gamma\backslash G_f/K_0`$ is finite by [finiteness of class numbers](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md), part 1. This applies to the unitary group of the identity form, a linear algebraic group over the totally real subfield of $`E`$ with rational points $`\Gamma`$ and finite adelic points $`G_f`$, and to its compact open subgroup $`K_0`$. For each double coset $`\kappa`$ let $`g_\kappa`$ be its chosen representative and $`\Gamma_\kappa=\Gamma\cap g_\kappa K_0g_\kappa^{-1}`$. By [the stabilizer divisibility](grh_card_class_aut_dvd_chosen_group_order.md), applicable because $`K_0\le K_0`$ and $`|n|=2\le2n_{m_D}`$, where $`r_D,m_D`$ are the row rank and number of lifts of $`D`$, $`k_D=\max\{r_D+1-m_D,0\}`$, $`t_D=5r_D`$, and $`n_{m_D}=k_D+m_D(t_D+1)\ge1`$ (if $`m_D=0`$ then $`k_D=r_D+1\ge1`$, and otherwise $`m_D(t_D+1)\ge1`$), we have $`\#\Gamma_\kappa\mid M`$. As $`M\ne0`$, $`\#\Gamma_\kappa`$ is a positive integer. Let

```math
\alpha_{\mathrm{ind}}=(\Gamma\backslash G_f/K_0)\times\mathrm{GL}_2(\mathcal O_E/\mathfrak m),\qquad g(\kappa,y)=g_\kappa\,\widetilde y,
```

with $`\widetilde y\in K_0`$ the [chosen lift](../definitions/grh_lift_mod.md) of $`y`$. For $`h\in G_f`$ write $`\det(1,h)\in U(1)(\mathbb A_E)`$ for the norm-one adele with component $`1`$ at every infinite place and $`\det h`$ at the finite places. Set

```math
u(\kappa,y)=\det\bigl(1,g(\kappa,y)\bigr),\qquad c_0(\kappa,y)=\frac{M}{\#\Gamma_\kappa}\cdot N_0\,\Theta^{\det}_{n,\alpha_{\mathbf 1},c^-,\mathfrak m}[\mathbf 1_1]\bigl(g(\kappa,y)\bigr),
```

where $`\mathbf 1_1`$ is the indicator function of the identity matrix in $`\mathrm{Mat}_{2\times2}(\mathcal O_E/\mathfrak m)`$ and $`\Theta^{\det}`$ is the [determinant kernel](../definitions/grh_det_kernel.md).

*Claim B6.1 (expansion).* For every $`\vartheta'\in\mathrm{Tame}(D)`$ with $`Q_{\vartheta'}=Q_\vartheta`$,

```math
M\,N_0\,\Lambda(\vartheta')=\sum_{a\in\alpha_{\mathrm{ind}}}c_0(a)\,\mu_{\vartheta'}\bigl(u(a)\bigr).
```

*Proof.* By (0b), $`\mathfrak m_{\vartheta'}=\mathfrak m`$. The character $`\alpha_{\vartheta'}`$ has weight $`-c^-`$ with tame part $`\psi_p\psi_{\vartheta'}`$, trivial off the places of $`\mathfrak m`$ (Step B1). So [the twist-free expansion](grh_det_period_eq_std_class_sum_sum.md) writes $`\Lambda(\vartheta')`$ as the [class sum](../definitions/grh_std_class_sum.md) at level $`K_0`$ of $`g\mapsto\sum_y\Theta^{\det}_{n,\alpha_{\vartheta'},c^-,\mathfrak m}[\mathbf 1_1](g\widetilde y)`$. The double coset set is finite, so the finite-support sum is the ordinary sum $`\sum_\kappa(\#\Gamma_\kappa)^{-1}\sum_y\Theta^{\det}_{n,\alpha_{\vartheta'},c^-,\mathfrak m}[\mathbf 1_1](g(\kappa,y))`$. Since $`\alpha_{\vartheta'}=\alpha_{\mathbf 1}\mu_{\vartheta'}`$, [twisting the theta kernel](grh_mod_kernel_twist.md) with $`\mu=\mu'=\mu_{\vartheta'}`$ at the points $`1`$ and $`(1,h)`$ gives $`\Theta^{\det}_{n,\alpha_{\vartheta'},c^-,\mathfrak m}[\mathbf 1_1](h)=\mu_{\vartheta'}(\det(1,h))\,\mu_{\vartheta'}(1)^{-1}\,\Theta^{\det}_{n,\alpha_{\mathbf 1},c^-,\mathfrak m}[\mathbf 1_1](h)`$, and $`\mu_{\vartheta'}(1)=1`$. Multiplying by $`MN_0`$ gives the claim. $`\square`$

*Claim B6.2 (integrality).* Every $`c_0(a)`$ lies in $`R`$.

*Proof.* The factor $`M/\#\Gamma_\kappa`$ lies in $`R`$ by [integrality of quotients](grh_div_mem_integral_away.md), since $`\#\Gamma_\kappa\mid M=M\cdot N(\vartheta)^0`$. For the second factor, let $`\ell`$ be a prime coprime to $`N(\vartheta)`$ and $`\iota\colon\mathbb C\to\mathbb C_\ell`$ a ring homomorphism, and put $`h=g(\kappa,y)`$. By [weak approximation above](grh_exists_mul_mem_integral_above.md) $`\ell`$ (for the standard definite space and with the identity as the conjugating element) there is a rational unitary $`\gamma`$ with $`\gamma_fh`$ integral above $`\ell`$. The character $`\alpha_{\mathbf 1}`$ has weight $`-c^-`$, so [left invariance](grh_det_kernel_emb_fin_mul.md) gives $`\Theta^{\det}[\mathbf 1_1](h)=\Theta^{\det}[\mathbf 1_1](\gamma_fh)=\theta^{I_2,I_2}_{\alpha_{\mathbf 1},\alpha_{\mathbf 1}}[\mathbf 1_1,P_{c^-}]((1,1),(1,\gamma_fh))`$. We apply part 1 of the integrality bound with $`a=b=\alpha_{\mathbf 1}`$ (weight $`-c^-`$, tame part $`\psi_p`$), the modulus $`\mathfrak m`$, $`q=N(\vartheta)`$, $`\Psi=\mathbf 1_1`$, $`Q=P_{c^-}`$, $`x=1`$ and $`h`$ replaced by $`\gamma_fh`$. Its hypotheses hold:

- $`N(\vartheta)(g_0g_1)^2\in\mathfrak m`$, by [the level-norm membership](grh_norm_mul_g_prod_pow_mem_modulus.md) with $`c=2`$.
- The values $`0,1`$ of $`\mathbf 1_1`$ lie in $`R`$.
- $`P_{c^-}=\prod_\tau\det(X_\tau)^{c^-(\tau)}`$ is homogeneous of degree $`d`$, since $`\det(\lambda X_\tau)=\lambda^2\det X_\tau`$ for $`2\times2`$ matrices.
- $`\ell\nmid N(\vartheta)`$.
- $`1`$ and $`\gamma_fh`$ are integral above $`\ell`$.
- The coefficients of $`P_{c^-}`$ are integers, and $`\|\iota(b)\|\le1`$ for $`b\in\mathbb Z`$.

Hence $`\|\iota(N_0\Theta^{\det}[\mathbf 1_1](h))\|\le1`$. So the second factor lies in $`R`$, and $`c_0(a)\in R`$ because $`R`$ is a ring. $`\square`$

*Claim B6.3 (squares).* Let $`G\colon\mathrm{Tame}(D)\to\mathbb C`$, a finite set $`\alpha`$, $`u\colon\alpha\to U(1)(\mathbb A_E)`$ and $`c\colon\alpha\to R`$ satisfy $`G(\vartheta')=\sum_ac(a)\mu_{\vartheta'}(u(a))`$ whenever $`Q_{\vartheta'}=Q_\vartheta`$. Then $`|G|^2`$ has the same property with the finite set $`\alpha\times\alpha`$, the points $`u(a)u(b)^{-1}`$ and the coefficients $`c(a)\overline{c(b)}`$.

*Proof.* If $`z\in R`$ then $`\bar z\in R`$: for a ring homomorphism $`\iota\colon\mathbb C\to\mathbb C_\ell`$, $`\iota\circ(\text{conjugation})`$ is again one, so $`\|\iota(\bar z)\|\le1`$. Hence $`c(a)\overline{c(b)}\in R`$. Since $`\mu_{\vartheta'}`$ takes values on the unit circle, $`\overline{\mu_{\vartheta'}(u(b))}=\mu_{\vartheta'}(u(b)^{-1})`$. Therefore $`|G(\vartheta')|^2=G(\vartheta')\overline{G(\vartheta')}=\sum_{a,b}c(a)\overline{c(b)}\,\mu_{\vartheta'}(u(a)u(b)^{-1})`$. $`\square`$

Applying Claim B6.3 to $`G(\vartheta')=MN_0\Lambda(\vartheta')`$ with the data of Claims B6.1 and B6.2 gives property 2 for $`F=|G|^2`$ at $`\vartheta`$.

**Conclusion.** In Case A, Steps A2 to A5 establish properties 1 to 4 for $`(F,K,m)=(\mathcal A_p,\{0\},0)`$. In Case B, Steps B3 to B6 establish them for $`(F,K,m)=(|MN_0\Lambda|^2,\{0,1\},1)`$. Since $`z\ge1`$, one of the two cases occurs. $`\blacksquare`$

## Formalization

```lean
lemma Data.Pair.exists_isIntegralMeasure (p : D.Pair) (r : p.IsRamified) : ∃ F K m, F .one ≠ 0 ∧
    (∀ ϑ : D.TameChar, ϑ.IsIntegralMeasure F) ∧ (∀ ϑ ϑ', ∀ v ∉ ϑ.Q, ϑ'.Q = insert v ϑ.Q →
  ϑ'.toAutChar = ϑ.toAutChar → ϑ'.ψ = ϑ.ψ → F ϑ' = F ϑ * ∏ k ∈ K, ∏ ε : ℤˣ,
  (1 - (p.ν * ϑ.toAutChar).baseChange.atUnif v ^ ε.1 / v.q ^ (p.z - @Fin.val 2 k))) ∧
  ∀ ϑ : D.Twist, F ϑ = F .one * (ϑ.levelNorm ^ m * p.ratio ϑ ^ (m + 1))
```

Here `Data.TameChar.IsIntegralMeasure F` (New/Exchange/TriangleLevelExponent.lean:25-27) is property 2, `Data.TameChar.levelNorm` is $`N(\vartheta)`$ and `Data.Pair.ratio` (New/Exchange/LValueRatio.lean:47-48) is $`\rho_p`$.
