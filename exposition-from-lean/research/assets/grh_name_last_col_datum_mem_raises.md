---
type: lemma
title: "An N-adic Weyl gauge bound for the last-column cutoff"
status: draft
source:
  kind: note
depends_on: [grh_phi_algebra_map, grh_q_eq_of_mod_eq_one, grh_n_mod_eq_one, grh_p_mem_induced_place, grh_not_dvd_n1_mul_d_of_mod_eq_one, grh_exists_modulus_places_eq, grh_is_split_level_lift_fn_eq_residue_datum, grh_lift_fn_eq_residue_datum, grh_is_admissible_comb_name, grh_nat_cast_mem, grh_fin_heis_op_mem_standard_data, grh_proj_on_fin_heis_op, grh_smul_mem_raises, grh_mem_raises_of_standard_data, grh_norm_star_pi_g_le_one, grh_card_x, grh_data_n_prime, grh_n_mono, grh_le_of_has_log_bound, grh_proj_on_vac_elem, grh_is_lift_weight_kappa, grh_finrank_eq_two_mul_card_infinite_place, grh_norm_p_eq_inv, grh_name_mem_finite_part, grh_mu0_has_weight, grh_splitting_char_u1_weights, grh_has_log_bound_scales, grh_has_log_bound_rules]
uses_definitions: [grh_is_split_level_name, grh_last_col_datum, grh_translate_datum, grh_data_lift_kernel, grh_data_n_2, grh_data_f, grh_data_b, grh_twisting_data_p, grh_data_u1d52a, grh_non_induced_places, grh_data_e, grh_int_vacuum, grh_kernel_lift, grh_smooth_form, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_is_split_level, grh_name, grh_column_level, grh_last_entry, grh_weyl_gauge, grh_weyl_index, grh_raises, grh_fin_heis_op, grh_modulus_lift_fn, grh_proj_on, grh_integral_away, grh_is_admissible_comb, grh_translations, grh_standard_data, grh_jet_scale, grh_chain_char, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.name_lastColDatum_mem_raises"
  module: "New.Columns.TwistedHeckeType"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/TwistedHeckeType.lean"
  lines: "46-76"
  statement_hash: "d670aa94a5f0"
  proof_hash: "a21b181a99d0"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be a [weight-zero tame character](../definitions/grh_data_tame_char.md) of $`D`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$, $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md), $`m`$ for its number of theta lifts, $`f=\#\mathrm{Inf}(E)`$ for its [number of infinite places](../definitions/grh_data_f.md), and $`b=\exp(\log b)`$ for its [scale](../definitions/grh_data_b.md). Fix an $`N`$-adic place $`\iota:\mathbb C\to\mathbb C_N`$, given by a ring homomorphism. For each infinite place $`\tau`$ of $`E`$, let $`w_\tau`$ be the finite place induced by $`\iota\circ\Phi_\tau`$, where $`\Phi_\tau:E\to\mathbb C`$ is the chosen embedding. Put $`S=S_N=\{\overline{w_\tau}:\tau\in\mathrm{Inf}(E)\}`$, the [set of conjugates of the induced places](../definitions/grh_non_induced_places.md). Assume that $`(S,N)`$ is a [split level](../definitions/grh_is_split_level.md), so $`S\cap\bar S=\varnothing`$, every $`w\in S`$ has residue field of order $`N`$ and uniformizer $`N`$, and the places above $`N`$ are exactly $`S\cup\bar S`$.

For each $`i\in\mathbb N`$, let $`X_i=\mathrm{Fin}(n_i\mathbin{\dot-}1)\sqcup\{*\}`$, where $`n_i`$ is the rank of $`D`$ at stage $`i`$, $`\dot-`$ is natural-number subtraction truncated at zero, and the extra point is the last index. Let $`x=(x_i)_{i\in\mathbb N}`$ be any family with $`x_i\in\mathrm{Mat}_{X_{i+1}\times X_i}(\mathbb A_{E,f})`$. Given $`j\in\mathbb N`$ with $`j< m`$, let $`V=\mathrm{Hom}(I_{X_j},I_{X_{j+1}})`$ for the standard positive definite Hermitian spaces. Let $`u=\varrho_f(x_j)\theta^{\mathrm{vac}}_V`$ be the [finite Heisenberg translate](../definitions/grh_translate_datum.md) of the [scaled vacuum](../definitions/grh_int_vacuum.md) $`\theta^{\mathrm{vac}}_V`$ by $`x_j`$.

Let $`F=\mathbf 1^{\mathrm{col}}_{e_*}`$ be the complex-valued [indicator](../definitions/grh_last_col_datum.md) on $`X_{j+1}\times X_j`$ matrices over $`\prod_{w\in S}E_w`$ of the matrices integral at every $`w\in S`$ whose last column reduces to the last standard basis vector $`e_*`$ at every such place. Let $`Y=\mathcal N_S(F)u`$, where $`\mathcal N_S`$ is the [split-level naming map](../definitions/grh_is_split_level_name.md). This operator pulls $`F`$ back by componentwise evaluation at $`S`$ and applies the [naming map](../definitions/grh_name.md) on the finite part of the Weil model of $`V`$.

Write $`k_j=\mathcal K^X_{\vartheta,j}`$ for the [theta kernel](../definitions/grh_data_lift_kernel.md) at source level $`K^{\mathrm{col}}_j`$, the [column congruence subgroup](../definitions/grh_column_level.md), with representation $`\omega_j`$ and jet map $`J_j`$. Let $`\kappa`$ be the column multiplicities of $`D`$ and $`e_i`$ the [determinant exponent](../definitions/grh_last_entry.md) at stage $`i`$, so $`e_0(\tau)=0`$ and $`e_i(\tau)=\lfloor n_{i-1}/2\rfloor-w_i(\tau)`$ for $`i>0`$, with this subtraction in $`\mathbb Z`$. Let $`\lVert\cdot\rVert^{e_i}_{\iota,g}`$ be the [Weyl gauge](../definitions/grh_weyl_gauge.md) for $`(\kappa,e_i)`$ at $`g`$. It is the supremum norm of the Weyl coordinates after applying $`\iota`$ and acting by $`g^{-1}`$ in that weight, using the local embeddings induced by $`z\mapsto\iota(\Phi_\tau(\bar z))`$.

For every $`g\in G_f(E,X_j)`$, every $`h\in G_f(E,X_{j+1})`$, and every $`\xi:I_{X_j,\kappa}\to\mathbb C`$, where $`I_{X_j,\kappa}`$ is the [Weyl index set](../definitions/grh_weyl_index.md), one has

```math
\bigl\lVert J_j(\omega_j(g,h)Y)\xi\bigr\rVert^{e_{j+1}}_{\iota,h}
\le N^{fb}\,\lVert\xi\rVert^{e_j}_{\iota,g}.
```

Here $`G_f(E,X_i)`$ is the group of invertible matrices preserving the identity Hermitian form over $`\mathbb A_{E,f}`$. The power $`N^{fb}`$ is real. Equivalently, $`Y\in S^{\le N^{fb}}_{k_j}(1,1)`$, the set of [kernel data raising the gauge by at most](../definitions/grh_raises.md) $`N^{fb}`$.

## Proof

Put $`I=X_{j+1}\times X_j`$, write $`\varrho_f(y)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) on the Weil model of $`V`$ at $`y\in(\mathbb A_{E,f})^I`$, and let $`\theta^\circ=\theta^{\mathrm{vac}}_V`$. Thus $`u=\varrho_f(x_j)\theta^\circ`$. Write $`|z|_\iota=\|\iota(z)\|`$, let $`K=\mathbb Q(i\sqrt d)`$ be the quadratic field of $`P`$, and let $`d`$ be the prime of $`P`$. For $`a\in\mathcal O_K`$, denote its image in $`\mathcal O_E`$ by $`a_E`$.

Let $`q:\mathcal O_K\to\mathcal O_E/w_1`$ be inclusion followed by reduction at the place induced by the identity infinite place. Since [the chosen embeddings restrict to the inclusion](grh_phi_algebra_map.md) of $`K`$, the description of the prime ideal induced by a $`p`$-adic embedding gives, for every $`z\in\mathcal O_K`$,

```math
q(z)=0\quad\Longleftrightarrow\quad |z|_\iota<1.
```

The same equivalence holds for reduction at every $`w_\tau`$, since each $`\Phi_\tau`$ restricts to the given inclusion of $`K`$ in $`\mathbb C`$. Let $`s`$ be the tower exponent of $`D`$. The [chosen level](grh_data_n_prime.md) $`N`$ is prime. The [chosen level satisfies](grh_n_mod_eq_one.md) $`N\equiv1\pmod{N_1(s)d}`$. The place $`w_1`$ lies above $`N`$, since [the induced prime contains](grh_p_mem_induced_place.md) $`N`$. Hence the [residue field size at primes congruent to one modulo](grh_q_eq_of_mod_eq_one.md) $`N_1d`$ gives $`\#(\mathcal O_E/w_1)=N`$. This field has prime order, so every element is the image of a natural number. The parameter conditions $`18480\mid N_0`$ and $`N_0\mid 2(d+1)`$ imply $`4\mid d+1`$. Thus $`c_0=(1+\sqrt{-d})/2`$ belongs to $`\mathcal O_K`$, since it is a root of the monic polynomial $`T^2-T+(d+1)/4`$ in $`\mathbb Z[T]`$. Choose $`c\in\mathbb N`$ with $`q(c)=q(c_0)`$ and set $`a=c_0-c`$. Since $`q(a)=0`$, the same kernel criterion at each $`w_\tau`$ gives $`a_E\in w_\tau`$ for every $`\tau`$. By membership in a conjugate finite-place ideal, $`\overline{a_E}\in w`$ for every $`w\in S`$.

Since $`\bar c_0=1-c_0`$ and conjugation fixes $`c`$, the definition of the square root $`\sqrt{-d}\in\mathcal O_K`$ gives

```math
q(\bar a)=1-q(c_0)-q(c)=1-2q(c_0)=-q(\sqrt{-d}).
```

Since [a prime congruent to one modulo](grh_not_dvd_n1_mul_d_of_mod_eq_one.md) $`N_1(s)d`$ does not divide $`N_1(s)d`$, $`q(d)\ne0`$ in the field of order $`N`$. The square of the image of $`\sqrt{-d}`$ is $`q(\sqrt{-d})^2=-q(d)`$. Thus $`q(\bar a)\ne0`$ and $`q(\bar a d)\ne0`$. In particular $`a\ne0`$, and the description of the kernel of $`q`$ gives $`|\bar a d|_\iota\ge1`$.

Apply the [existence of a modulus with a prescribed finite set of places](grh_exists_modulus_places_eq.md) to the inclusion of $`S`$ into the finite places of $`E`$. Since $`S\cap\bar S=\varnothing`$, this gives a modulus $`\mathfrak m`$ with support $`S`$ whose ideal contains $`\bigcap_{w\in S}w`$. Both $`N`$ and $`\overline{a_E}`$ belong to this intersection, the former because [the level belongs to every prime in the split set](grh_nat_cast_mem.md) and the latter by the preceding calculation. Define $`\Psi`$ on $`(\mathcal O_E/\mathfrak m)^I`$ by reducing the matrix to the residue field at each $`w\in S`$ and testing whether each reduced last column is the last standard basis vector. Use the identification $`k_w\cong\mathbb Z/N\mathbb Z`$ of each residue field. The facts that [the split-level lift agrees with the adelic residue datum](grh_is_split_level_lift_fn_eq_residue_datum.md) and that [the modulus lift equals the local residue datum](grh_lift_fn_eq_residue_datum.md) identify the pullback of $`F`$ with the [inflation](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}(\Psi)`$. Both functions vanish if a matrix entry is nonintegral at some $`w\in S`$. On matrices integral at all those places, the same residue tests determine their values. Write $`\mathcal N_{V,S}`$ for the [full Weil-model naming map](../definitions/grh_name.md) at $`S`$, whose inputs are functions of finite adelic matrices. The equality of the two input functions gives

```math
Y=\mathcal N_{V,S}(\mathrm{infl}_{\mathfrak m}(\Psi))u
```

in the full Weil model. The vector $`u`$ lies in the finite part because it is a scalar multiple of a finite Heisenberg translate of the vacuum. The [naming operator preserves the finite part](grh_name_mem_finite_part.md), so $`Y`$ lies there as well.

Let $`v=P^S_Vu`$, where $`P^S_V`$ is the [finite-place averaging operator](../definitions/grh_proj_on.md), and apply the [admissible Heisenberg expansion of a name](grh_is_admissible_comb_name.md) with its natural-number parameter set to $`1`$ and its algebraic-integer parameter set to $`N`$. The required ideal membership is $`N\in\mathfrak m`$. The values of $`\Psi`$ are $`0`$ and $`1`$, so they belong to the [ring of complex numbers integral away](../definitions/grh_integral_away.md) from $`1`$, $`\mathbb C^{\mathrm{int},1}`$. For the conditional bound, take $`B=0`$ and let the auxiliary proposition be that $`\sum_{T\in(\mathcal O_E/\mathfrak m)^I}|\sigma(\Psi(T))|\le0`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. This proposition is the required bound on $`\Psi`$, so the implication follows. For the integral adele in the kernel of reduction, choose the diagonal image of $`\overline{a_E}`$. It reduces to zero by the adelic reduction of an algebraic integer and $`\overline{a_E}\in\mathfrak m`$.

The resulting [admissible combination](../definitions/grh_is_admissible_comb.md) expresses $`Y`$ in terms of the vectors $`\varrho_f(y)v`$, with denominator multiplier

```math
M=\mathrm N(N\mathcal O_E)^{|I|}.
```

Its allowed translations $`y`$ satisfy that $`a_Ey`$ is integral at every finite place, coordinate by coordinate. Indeed, the [translation subgroup](../definitions/grh_translations.md) uses the conjugate of the chosen integral adele as its multiplier, and every finite place is away from $`1`$.

Let $`\mathcal S^{\mathrm{std}}_a(V)`$ be the [standard data](../definitions/grh_standard_data.md) at the chosen $`N`$-adic place. This is the span over $`\{z\in\mathbb C:|z|_\iota\le1\}`$ of the vectors $`\varrho_f(t)\theta^\circ`$ for which $`a_Et`$ is integral at every place above $`N`$. The projection fixes $`\theta^\circ`$ because [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md), and by linearity. Thus the [projection of a finite Heisenberg translate](grh_proj_on_fin_heis_op.md) gives

```math
v=\mathbf 1_{\{x_j\text{ is integral at every }w\in S\cup\bar S\}}\,\varrho_f(x_j)\theta^\circ.
```

If the indicator is zero, then $`v=0\in\mathcal S^{\mathrm{std}}_a(V)`$. If the indicator is one, then $`x_j`$ is integral at every place above $`N`$, since these places are exactly $`S\cup\bar S`$. Since $`a_E`$ is integral, $`a_Ex_j`$ is integral at those places as well. In this case $`v`$ is one of the generators of $`\mathcal S^{\mathrm{std}}_a(V)`$. Every allowed $`y`$ satisfies the required integrality of $`a_Ey`$ above $`N`$, so the [stability of standard data under finite Heisenberg operators](grh_fin_heis_op_mem_standard_data.md) gives $`\varrho_f(y)v\in\mathcal S^{\mathrm{std}}_a(V)`$. For each coefficient $`r_y`$ of the admissible combination, $`Mr_y`$ is integral away from $`1`$. Since $`N`$ is coprime to $`1`$, each $`Mr_y`$ lies in $`\{z\in\mathbb C:|z|_\iota\le1\}`$. Taking the finite linear combination with these scaled coefficients gives $`MY\in\mathcal S^{\mathrm{std}}_a(V)`$. Also, $`MY`$ belongs to the finite part because $`Y`$ does and the finite part is a complex subspace.

Apply the [Weyl gauge bound for standard theta data](grh_mem_raises_of_standard_data.md) to $`MY`$ with denominator parameter $`a`$ and scale multiplier $`\overline{\pi_G}`$, the conjugate of the level element of $`D`$. The scale in the resulting theta kernel is $`\overline{\pi_G}\,\mathrm{per}_P(s)`$, with $`\mathrm{per}_P`$ the [Taylor expansion scale](../definitions/grh_jet_scale.md), as in $`k_j`$. The two characters of $`k_j`$ are the rank twists by $`X_j`$ and $`X_{j+1}`$ of the [chain character](../definitions/grh_chain_char.md) $`\mu^0_{j+1}\vartheta^{j+1}`$. The [weight formula for the indexed character](grh_mu0_has_weight.md) gives $`\mu^0_{j+1}`$ weight $`-w_{j+1}(\cdot)`$ in $`\mathbb Z`$ and a finitely supported tame part. Raising the character formula for $`\vartheta`$ to the $`(j+1)`$st power preserves weight zero and raises its tame part to that power. Multiplying the character formulas adds the weights and multiplies the tame parts, so the chain character has weight $`-w_{j+1}(\cdot)`$ with a finitely supported tame part. By [part 5 of the splitting-character weight rules](grh_splitting_char_u1_weights.md), each of the finite index sets $`X_j`$ and $`X_{j+1}`$ gives a rank twist that preserves the tame part and adds the floor of half the corresponding rank to the weight. Thus the twist by $`X_j`$ has weight $`e_{j+1}`$, by the [cardinality of the basis index set](grh_card_x.md) and the definition of $`e_{j+1}`$. The twist by $`X_{j+1}`$ supplies the character weight in the fact that [the column counts give a lift weight](grh_is_lift_weight_kappa.md), whose source determinant exponent is $`e_j`$. These are the characters, weights, and scale used by $`\mathcal K^X_{\vartheta,j}`$, so the standard-data bound gives $`MY\in S^{\le C}_{k_j}(1,1)`$, where

```math
C=\left(\frac{|\overline{\pi_G}|_\iota}{|\bar a d|_\iota}\right)^{\mathrm{boxes}(\kappa,|X_{j+1}|)},\qquad
\mathrm{boxes}(\kappa,r)=\sum_{\tau\in\mathrm{Inf}(E)}\sum_{0\le t< r}t\,\kappa(\tau,t).
```

The denominator is at least one, and the numerator is at most one by the $`N`$-adic [norm bound](grh_norm_star_pi_g_le_one.md) for $`\overline{\pi_G}`$. Hence $`0\le C\le1`$, with the zeroth power equal to one.

The ring $`\mathcal O_E`$ is free over $`\mathbb Z`$ of rank $`[E:\mathbb Q]`$, so $`\mathrm N(N\mathcal O_E)=\#(\mathcal O_E/N\mathcal O_E)=N^{[E:\mathbb Q]}`$. Since the CM field $`E`$ is totally complex, the [degree formula for a totally complex field](grh_finrank_eq_two_mul_card_infinite_place.md) gives $`[E:\mathbb Q]=2f`$. In particular $`M=N^{2f|I|}>0`$. The ring homomorphism $`\iota`$ preserves the natural number $`N`$, so the [norm of the prime](grh_norm_p_eq_inv.md) in an $`N`$-adic field gives $`|N|_\iota=N^{-1}`$. Multiplicativity then gives $`|M^{-1}|_\iota=N^{2f|I|}`$.

By the [cardinality of the basis index set](grh_card_x.md) and the [monotonicity of the rank sequence](grh_n_mono.md), the inequalities $`j\le m`$ and $`j+1\le m`$ give $`|I|=n_jn_{j+1}\le n_m^2`$. The subtraction in the basis index sets uses item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Write $`L`$, $`L_1`$, and $`B_0`$ for the three stored logarithms of $`D`$, in order of the first scale, the second scale, and the weight scale. The power condition $`s=22(\ell+1)`$ for some $`\ell\in\mathbb N`$ gives $`s\ge22`$, and $`s\le32L`$ gives $`L\ge22/32>0`$. For the admissible datum $`D`$, [part 13 of the logarithmic scale bounds](grh_has_log_bound_scales.md) gives the upper exponent $`5.5L+12`$ for the nonnegative rank $`n_m`$. In the reals, [parts 2 and 5 of the arithmetic rules](grh_has_log_bound_rules.md) give the upper exponent $`2`$ for the numeral $`2`$ and add the exponents of the factors in $`2n_mn_m`$. Thus $`2n_m^2`$ has upper exponent $`2+2(5.5L+12)=11L+26`$. Since $`b=\exp(B_0)`$, [part 4 of the arithmetic rules](grh_has_log_bound_rules.md) gives lower exponent $`B_0`$ for $`b`$. The scale conditions $`10^6L\le L_1`$ and $`10^6L_1\le B_0`$ imply $`10^{12}L\le B_0`$. As $`39L\ge39\cdot22/32>26`$, we have $`11L+26<50L\le B_0`$. The [weak logarithmic comparison](grh_le_of_has_log_bound.md) gives $`2n_m^2\le b`$, hence $`2|I|\le b`$.

Since $`N>1`$ and $`f\ge0`$, it follows that $`|M^{-1}|_\iota C\le N^{2f|I|}\le N^{fb}`$. Now [scaling kernel data scales the Weyl-gauge bound](grh_smul_mem_raises.md), applied to $`MY`$ with scalar $`M^{-1}`$, gives $`Y\in S^{\le N^{fb}}_{k_j}(1,1)`$. Unfolding the definition of $`S^{\le c}_{k_j}`$ gives the stated inequality because both shifts are identities and $`\max(N^{fb},0)=N^{fb}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/TwistedHeckeType.lean#L46-L76)

```lean
/-- For ι : ℂ → ℂ_N and j < m, cut the j-th datum of x by the indicator of integral matrices
with last column ≡ the last basis vector at the primes `Data.nonInducedPlaces`. Its kernel
multiplies ι-gauges by at most N^{fb}. -/
lemma Data.name_lastColDatum_mem_raises x {j} (hj : j < D.m) :
  l.name (lastColDatum lastBasisVector) (translateDatum x j) ∈ (liftKernel ϑ j).raises 1 1
  (D.N ^ (D.f * D.b)) := let q := algebraMap (𝓞 P.K) (_ ⧸ (D.inducedPlace 1).1)
  have z x : q x = 0 ↔ ‖ιₚ x‖ < 1 := phi_algebraMap .. ▸ eq_zero_iff_mem.trans (mem_placeOfEmb ..)
  have ⟨c, _⟩ := mem_multiples_of_prime_card (g' :=
    q (c₀ _)) (by apply q_eq_of_modEq_one D.N_modEq_one (p_mem_inducedPlace ..)) one_ne_zero
  let a := c₀ P.d - c
  have o : 1 ≤ ‖ιₚ (star ↑a * P.d)‖ := by simpa using (z (star a * P.d)).2.mt (by simp [a]; grind
    [two_mul, map_sqrtNegDInt_sq q, (FinPlace.charP_quotient _ (D.p_mem_inducedPlace 1)).1,
    not_dvd_N₁_mul_d_of_modEq_one D.N_modEq_one])
  have ⟨𝔪, hS, hm⟩ :=
    exists_modulus_places_eq (ι := D.nonInducedPlaces) (w := (↑)) (by simp [star_notMem])
  have := (congrArg _ (by simp [IsSplitLevel.name, lastColDatum,
    IsSplitLevel.liftFn_eq_residueDatum, ← _root_.liftFn_eq_residueDatum hS, *]; rfl)).subst
    ((isAdmissibleComb_name _ 𝔪 (q := 1) (B := 0) (hm (by simpa using IsSplitLevel.natCast_mem)) (by
    grind [one_mem, zero_mem]) id rfl ⟨algebraMap (𝓞 D.E) _ (star (algebraMap _ _ a)), by
    simpa [eq_zero_iff_mem] using hm (by
      simp; simp [nonInducedPlaces, inducedPlace]; intro; erw [phi_algebraMap]; grind [map_natCast])
    ⟩).smul_mem (by simp) fun _ e ↦
    finHeisOp_mem_standardData (fun i w _ ↦ by simpa [one_notMem] using! e i w) (by
    erw [hS, Space.projOn_finHeisOp _ (by simp [intVacuum]), boxIndicator_apply]; split <;> simp
    use Submodule.subset_span ⟨_, fun i w _ ↦ mul_mem (w.coe_algebraMap_mem _ _
      (algebraMap _ _ a)) (idem_mul_mem_Ô.1 (by tauto) w (by simp_all [l.4])), rfl⟩))
  (inv_smul_smul₀ (by simp [NeZero.ne]) _).subst
    (Kernel.smul_mem_raises _ (mem_raises_of_standardData (by norm_num [·, a] at o) this) (by
  grw [norm_star_piG_le_one, ← o, absNorm_span_natCast, RingOfIntegers.rank,
    finrank_eq_two_mul_card_infinitePlace, ← pow_mul]
  simp [norm_p_eq_inv, ← rpow_natCast, ↓card_X, D.N_prime.one_lt]
  grw [D.n_mono hj, n_mono _ hj.le]; use D.le_of_hasLogBound))
```
