---
type: lemma
title: "The normalized algebraic parts at a fixed tame modulus form an integral measure"
status: draft
source:
  kind: note
depends_on: [grh_upsilon_eq_sum, grh_mod_datum_vac_vector, grh_schur_jet_jet_series_eq_smul, grh_norm_mul_g_prod_pow_mem_modulus, grh_smul_vacuum_datum_mem_standard_data, grh_mem_raises_of_dvd, grh_norm_star_pi_g_le_one, grh_gram_form_mem_emb_val_ring, grh_class_aut_eq_bot_of_le_chosen_level, grh_card_class_aut_dvd_chosen_group_order, grh_inner_at_eq_std_class_sum, lib_finite_class_number_definite_groups, grh_level_of_le_kf, grh_pair_weil_apply, grh_smul_class_sum_mem, grh_splitting_char_u1_weights, grh_has_log_bound_scales, grh_has_log_bound_triangle_level_exponent, grh_has_log_bound_rules, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_pair, grh_has_lift_rank, grh_data_tame_char, grh_int_alg_part, grh_integral_away, grh_aut_char, grh_kernel_value, grh_level_indicator, grh_vacuum_datum, grh_denom_bound, grh_trivial_lift_2, grh_l_value_data_2, grh_std_class_sum, grh_pair_weil, grh_chosen_group_order, grh_form_v, grh_twist_lift, grh_chosen_level, grh_g_prod, grh_data_n, grh_std_classes, grh_rank_twist, grh_twist_gl]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.Pair.isIntegralMeasure_intAlgPart"
  module: "New.Exchange.TriangleLevelExponent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleLevelExponent.lean"
  lines: "94-107"
---

## Statement

Fix [admissible parameters](../definitions/grh_parameters_2.md) $`P`$ and [admissible data](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$. Let $`p`$ be a [pair](../definitions/grh_data_pair.md) of $`D`$ and let $`n`$ be a finite index set such that $`p`$ [has lift rank](../definitions/grh_has_lift_rank.md) $`n`$, that is, $`|n|=2z_p`$ and $`z_p\ge2`$. For a [weight-zero tame character](../definitions/grh_data_tame_char.md) $`\eta`$ for $`D`$ write $`\mu_\eta`$ for its underlying character of $`U(1)(\mathbb A_E)`$, $`Q_\eta`$ for its finite set of places, $`N(\eta)=\prod_{w\in Q_\eta}q_w`$ for its level norm, and $`\mathcal A_p(\eta)`$ for the [normalized algebraic part](../definitions/grh_int_alg_part.md) of $`p`$ at $`\eta`$ (formed with the index set $`n`$).

Let $`\vartheta`$ be a weight-zero tame character for $`D`$. Then there are a finite set $`\alpha`$ and maps $`u\colon\alpha\to U(1)(\mathbb A_E)`$ and $`c\colon\alpha\to\mathbb C`$ such that every $`c(a)`$ lies in the ring $`\mathbb C^{\mathrm{int},N(\vartheta)}`$ [↗](../definitions/grh_integral_away.md) of complex numbers integral at all primes coprime to $`N(\vartheta)`$, and

```math
\mathcal A_p(\vartheta')=\sum_{a\in\alpha}c(a)\,\mu_{\vartheta'}\bigl(u(a)\bigr)
```

for every weight-zero tame character $`\vartheta'`$ for $`D`$ with $`Q_{\vartheta'}=Q_\vartheta`$.

## Proof

Put $`r=|n|=2z_p`$, $`Q=Q_\vartheta`$, $`N=N(\vartheta)`$,
$`g=g_0g_1`$, $`f=|\Phi|`$, and
```math
L=\sum_{\tau\in\Phi}(c(\tau)-z_p),\qquad
d_0=g^{2fr},\qquad
d_p=d_0(gd)^L=\mathrm{den}(p),\qquad
M=\#\mathcal G_{r_Dt_D}.
```
In the last expression $`t_D=5r_D`$ and $`r_D`$ is the rank parameter of $`D`$;
thus $`M`$ is precisely the [chosen group order](../definitions/grh_chosen_group_order.md),
not a general linear group formed with our temporary notation $`r=|n|`$.
The prime $`d`$ belongs to $`P`$.

First keep the modulus fixed while making the character trivial. Let $`\eta_0`$
have underlying automorphic character $`1`$, trivial residue characters, and
prescribed set of places $`Q`$. This is a valid tame character: its prescribed
set need only contain the nontrivial residue characters, and all the
conjugate-apart and coprimality conditions depend only on $`Q`$.
The auxiliary pairs of $`\eta_0`$ and of every $`\eta`$ with $`Q_\eta=Q`$ therefore
have the same source and target spaces, one-row weight, inclusion of the source
line, level indicator, and target level subgroup $`K`$. Only their characters
and level characters can vary.

Let $`K_1`$ be the principal chosen congruence level on the source line and
choose representatives $`v_c`$ for
```math
C=U(1)(E)\backslash U(1)(\mathbb A_{E,f})/K_1.
```
This set is finite by [finite definite class numbers](../library/borel_finiteness_properties/assets/lib_finite_class_number_definite_groups.md).
Its rational stabilizers are trivial by
[triviality below the chosen level](grh_class_aut_eq_bot_of_le_chosen_level.md).
Put $`\xi=\log x`$ and $`n_m=k+m(t_D+1)`$. The [scale bounds, parts 8 and 13](grh_has_log_bound_scales.md), give $`t_D`$ upper exponent $`5\xi+8`$ and $`n_m`$ lower exponent $`5.5\xi`$. Since $`z_p\le t_D`$, the [pair bound, part 1](grh_has_log_bound_triangle_level_exponent.md), gives $`z_p`$ the same upper exponent. By the [constant and product rules, parts 2, 3, 5 and 12](grh_has_log_bound_rules.md), the upper exponents for $`1`$ and $`2z_p`$ are respectively $`0`$ and $`2+(5\xi+8)`$, and the lower exponent for $`2n_m`$ is $`0+5.5\xi`$. Both upper exponents are strictly smaller since the scale inequalities give $`\xi\ge100\log\log b\ge10^{14}c_P>20`$, where the parameter constant satisfies $`c_P\ge64`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le2n_m`$ for the source and $`r=2z_p\le2n_m`$ for the target.

Let
```math
A_Q=\prod_{w\in Q}k_w^\times,\qquad I=C\times A_Q.
```
Fix once and for all the [integral inverse twist lifts](../definitions/grh_twist_lift.md)
$`s_A`$ on the source line, and put $`v_{(c,A)}=v_c s_A`$.
Both $`I`$ and these finite adelic points depend only on $`Q`$ and the fixed data.
The set $`I`$ is finite, including when $`Q`$ is empty.

Write $`\mathfrak m`$ for the product of the chosen and twist prime ideals,
each with exponent one, and write $`\mathbf1^{\mathrm{lev}}`$ for the
[level indicator](../definitions/grh_level_indicator.md) on matrices modulo
$`\mathfrak m`$. Form the fixed finite datum
```math
F=\kappa_0^r\bigl(\mathbf1^{\mathrm{lev}}\otimes\varphi^\circ\bigr)
\quad\text{on }\mathrm{Hom}(I_1,I_n),
```
where the tensor is the [vacuum datum](../definitions/grh_vacuum_datum.md).
For each $`\eta`$ with prescribed set $`Q`$, define
```math
K_\eta(v,h)=
\mathsf K_{X_\eta,\overline{\pi_G}\mathrm{per}}(F;v,h).
```
Here $`\mathsf K`$ is the [one-row Schur-jet kernel](../definitions/grh_kernel_value.md),
$`X_\eta`$ is the [twisted L-value datum](../definitions/grh_l_value_data_2.md),
and both infinite group components are the identity.

The [decomposition of the auxiliary datum](grh_upsilon_eq_sum.md),
the [identification of the Gaussian modulus datum with the vacuum datum](grh_mod_datum_vac_vector.md),
and [homogeneity of Schur jets](grh_schur_jet_jet_series_eq_smul.md) give
```math
\Xi_\eta(h)=\sum_{a\in I}K_\eta(v_a,h).                    \qquad\text{(1)}
```
Indeed, decompose the auxiliary datum into its translates by $`(s_A,1)`$.
Acting next by $`(v_c,h)`$ replaces the source point by $`v_cs_A`$.
The source class sum has no stabilizer denominators, as proved above.
Finally each entry of the Schur matrix has total degree $`L`$: the only
nonzero column multiplicity is $`\kappa_\tau(1)=c(\tau)-z_p`$.
Moving the factor $`(\overline{\pi_G}\mathrm{per})^L`$ in the definition of
the scaled lift into the jet scale, and $`\kappa_0^r`$ into its datum,
gives exactly (1). This also treats $`L=0`$.

Put $`K_0=K_{\eta_0}`$. The [determinant-twisted Weil action](../definitions/grh_pair_weil.md)
shows, before taking any jets, that
```math
K_\eta(v,h)=\mu_\eta(\det(1,v))^{-1}K_0(v,h).             \qquad\text{(2)}
```
For this rank-one auxiliary pair the character on the target determinant
is $`1`$; the character on the source determinant is the fixed character
$`\nu\upsilon_{U(1)}^{r/2}`$ multiplied by $`\mu_\eta`$.
All other factors in the action and the datum $`F`$ are fixed. Linearity
of the jet map proves (2). Notice that no determinant of $`h`$ occurs.

We next establish the integrality needed for the coefficients. Fix any
prime $`\ell`$ coprime to $`N`$ and any ring homomorphism
$`j:\mathbb C\to\mathbb C_\ell`$. The integer $`Ng`$ belongs to
$`\mathfrak m`$ by [the modulus containment](grh_norm_mul_g_prod_pow_mem_modulus.md)
with exponent one. The indicator $`\mathbf1^{\mathrm{lev}}`$ takes only the
values zero and one. Apply [vacuum denominator clearing](grh_smul_vacuum_datum_mem_standard_data.md)
with standard-data parameter $`g`$, coefficient modulus $`N`$, and
$`|n\times\{*\}|=r`$. It gives
```math
d_0 F\in\mathcal S^{\mathrm{std}}_g.
```
The scalar $`\overline{\pi_G}`$ has $`j`$-norm at most one by
[the conjugate level-element bound](grh_norm_star_pi_g_le_one.md).
Apply [the divisibility criterion for nonexpanding kernels](grh_mem_raises_of_dvd.md)
with standard-data parameter $`g`$, clearing scalar $`d_0`$, and final
integer $`d_p=d_0(gd)^L`$. The only nonzero column multiplicities have height one, and their number $`c(\tau)-z_p`$ cancels the weight of $`b`$ to give source determinant exponent zero. To check the character hypotheses for $`K_0`$, let $`u`$ be a norm-one adele with integral finite part $`u_f`$. Its inverse $`\bar u_f`$ is integral, so each reduction $`\mathrm{red}_w(u_f)`$ is nonzero. The source line has no negative signs, hence $`a=\upsilon_{U(1)}^0=1`$ has weight zero and trivial residue characters at every place by [part 3 of the splitting-character weight formulas](grh_splitting_char_u1_weights.md). Their nontrivial support is empty and each contributes $`1`$ on these reductions.

For $`b`$, the trivial twist leaves $`\nu`$ and its residue family $`\psi_p`$ unchanged. By [parts 1 and 5 of the same formulas](grh_splitting_char_u1_weights.md), the Weil datum gives $`\upsilon_{U(1)}(u)=\prod_{\tau\in\Phi}u_\tau`$, since $`u_f`$ is an integral unit and $`|u_\tau|=1`$. The rank-twist power is $`\lfloor r/2\rfloor=z_p`$. Multiplying the pair's weight formula for $`\nu(u)`$ by this power of the infinite product gives
```math
b(u)=\nu(u)\upsilon_{U(1)}(u)^{z_p}
=\left(\prod_{\tau\in\Phi}u_\tau^{-(c(\tau)-z_p)}\right)
 \prod_{w:\,\psi_{p,w}\ne1}\psi_{p,w}\bigl(\mathrm{red}_w(u_f)\bigr).
```
The product is finite by the pair hypothesis. Thus $`b`$ has the required weight and the same tame family $`\psi_p`$. The source Weyl space is a line with trivial
weight representation, so the gauge of its input $`1`$ is one at every
source point $`v`$. Consequently
```math
\bigl\|d_p K_0(v,h)\bigr\|_{j,h}\le1
\qquad\text{for every }v,h.                              \qquad\text{(3)}
```
The same argument applies to $`j\circ\mathrm{conj}`$, since it is another
ring homomorphism to $`\mathbb C_\ell`$. Thus (3) supplies both conjugate
gauges required by [integrality of the Gram pairing](grh_gram_form_mem_emb_val_ring.md).
Writing $`G_\kappa`$ for the integral Weyl Gram matrix, we obtain, for all
$`a,b\in I`$ and every $`h`$,
```math
B_{a,b}(h)=
\bigl\langle d_p K_0(v_a,h),d_p K_0(v_b,h)\bigr\rangle_{G_\kappa}
\in\mathcal O_j.                                         \qquad\text{(4)}
```
The first argument of this Hermitian pairing is conjugate linear.
The integer $`d_p`$ is real, so this is $`d_p^2`$ times the unscaled pairing.

Choose representatives $`h_e`$ for the finite set
```math
J=U(I_n)(E)\backslash U(I_n)(\mathbb A_{E,f})/K,
```
and let $`a_e`$ be the order of their rational stabilizers. The target
level subgroup is contained in the standard integral level and is
independent of the tame character with prescribed set $`Q`$; its
description fixes the distinguished vector at the chosen places and
preserves the complementary span at the twist places. Its stabilizers
are finite and nonempty. Since $`r\le2n_m`$,
[stabilizer-order divisibility](grh_card_class_aut_dvd_chosen_group_order.md)
gives $`a_e\mid M`$ for every $`e`$.
For $`(a,b)\in\alpha=I\times I`$ define
```math
u(a,b)=\det\bigl((1,v_a)(1,v_b)^{-1}\bigr),\qquad
c(a,b)=\frac{1}{N^{r-1}}
\sum_{e\in J}\frac{M}{a_e}\,B_{a,b}(h_e).                 \qquad\text{(5)}
```
These are fixed norm-one adeles and fixed complex coefficients.
In (5), $`M/a_e`$ is a natural number. Also $`N\ge1`$, and $`N`$ is an
$`\ell`$-adic unit whenever $`\ell`$ is coprime to $`N`$. By (4), each
summand and then $`c(a,b)`$ belongs to $`\mathcal O_j`$. This holds for
every such $`\ell`$ and $`j`$, proving
$`c(a,b)\in\mathbb C^{\mathrm{int},N}`$.

It remains to verify the equality with the exact normalization.
Apply the [class-sum formula for the level-form pairing](grh_inner_at_eq_std_class_sum.md)
at the identity automorphism to $`\Xi_\eta`$. Use (1) and (2) in both
arguments of each Gram pairing. Since the character values lie on
the unit circle, their scalar product is
```math
\overline{\mu_\eta(\det(1,v_a))^{-1}}
\,\mu_\eta(\det(1,v_b))^{-1}
=\mu_\eta\!\left(\det((1,v_a)(1,v_b)^{-1})\right).
```
This is exactly $`\mu_\eta(u(a,b))`$ in (5). Finite distributivity
and the definition of the [normalized algebraic part](../definitions/grh_int_alg_part.md)
give
```math
\mathcal A_p(\eta)
=\frac{Md_p^2}{N^{r-1}}\|\Xi_\eta\|^2
=\sum_{(a,b)\in\alpha}c(a,b)\,\mu_\eta(u(a,b)).
```
The construction is uniform for every $`\eta`$ with $`Q_\eta=Q`$, as required.

## Formalization

```lean
lemma isIntegralMeasure_intAlgPart : ϑ.IsIntegralMeasure (intAlgPart H)
```

Here `H : p.HasLiftRank n`, and `Data.TameChar.IsIntegralMeasure F` (New/Exchange/TriangleLevelExponent.lean:25-27) is the displayed property: `∃ (α : Type) (_ : Fintype α) (u c : α → _), (∀ a, c a ∈ integralAway ϑ.levelNorm) ∧ ∀ ϑ', ϑ'.Q = ϑ.Q → F ϑ' = ∑ a, c a * ϑ'.toAutChar.1 (u a)`.
