---
type: definition
title: "Fit families of $m$-fold twists"
status: draft
depends_on: [grh_prime_padic_iso, grh_m_fold_twist, grh_data_b0, grh_denominator_le, grh_data_e0, grh_good_lift, grh_height_le, grh_data_x_2, grh_data_pair, grh_aux_pair, grh_aux_lift, grh_good_tuple_families, grh_rank_one_index, grh_budget, grh_form_v, grh_test_value]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsFitFamily"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "256-263"
  statement_hash: "bd3cbecc26dd"
  proof_hash: "f110526a979e"
uses_definitions: [grh_tuple_idem, grh_l_value_data_2, grh_l_value_data, grh_data_level_places, grh_l_value_data_aux_pair, grh_trivial_lift, grh_formalization_conventions]
---

## Statement

Fix parameters $`P`$ and admissible data $`D`$ over $`P`$. Let $`\mathcal I`$ be the [set of pairs](grh_prime_padic_iso.md) $`\iota=(\ell,\sigma_\iota)`$ consisting of a natural prime $`\ell`$ and a field isomorphism $`\sigma_\iota\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Write $`\ell(\iota)=\ell`$. Let $`\mathfrak t`$ assign an $`m`$-fold [twist](grh_m_fold_twist.md) $`\mathfrak t_\iota\in\mathrm{Twist}^{(m)}`$ of $`D`$ to each $`\iota\in \mathcal I`$. Write $`Q_\iota`$ for its finite set of twist places and $`\vartheta_{\iota,j}`$ for its $`j`$th power as a twist, with the same set $`Q_\iota`$. Here $`j`$ ranges over the natural numbers with $`1\le j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. We say that $`\mathfrak t`$ is a fit family if the following three conditions hold.

1. For every $`\iota\in \mathcal I`$, the prime $`\ell(\iota)`$ is coprime to $`\prod_{w\in Q_\iota}q_w`$, where $`q_w`$ is the absolute norm of the place $`w`$.

2. For every $`j`$, there exists a function $`\gamma\colon\mathbb N\to\mathbb R`$ such that $`\sum_{\ell\in T}\gamma(\ell)\le B_0`$ for every finite subset $`T`$ of $`\mathbb N`$ consisting of primes, including the empty subset, where $`B_0`$ is the [congruence budget](grh_data_b0.md). For this same $`\gamma`$, the following two requirements hold for every $`\iota\in \mathcal I`$.

   - In the [auxiliary pair](grh_aux_pair.md) $`O`$ of $`D`$ at $`(\vartheta_{\iota,j},j)`$, the image of the [good lift](grh_good_lift.md) $`\theta_{\vartheta_{\iota,j},j}^{*}\big|_{\mathcal F_D^{\mathrm{good}}(W_j)}`$ satisfies the denominator condition below with group-algebra element $`e_0`$ and bound parameter $`\gamma(\ell(\iota))`$. The good lift is the restriction of the [adjoint auxiliary theta lift](grh_aux_lift.md) $`\theta_{\vartheta_{\iota,j},j}^{*}`$ to the good forms on $`W_j`$. The [element](grh_data_e0.md) $`e_0`$ is the sum of the tensor products of label idempotents $`e_{\mathbf c}`$ indexed by the set $`\mathcal T^{\mathrm{good}}`$ of [good tuple families](grh_good_tuple_families.md).
   - For every [pair](grh_data_pair.md) $`p\in \mathrm{Pair}`$ and every witness $`H`$ that $`p`$ is rank one at $`j`$, form the [twisted](grh_l_value_data_2.md) $`L`$-value datum $`\mathcal X=\mathcal D_L(p,H_{\mathrm{lift\ rank}},\vartheta_{\iota,j})`$, where $`H_{\mathrm{lift\ rank}}`$ is the component of $`H`$ witnessing $`|\mathcal I^{(1)}_{z_p}|=2z_p`$ and $`z_p\ge2`$. This is a [level, jet, and character datum](grh_l_value_data.md) over the CM field $`E`$ of $`D`$, indexed by $`\mathcal I^{(1)}_{z_p}`$. Its [level places](grh_data_level_places.md) are the chosen places of $`D`$ and the twist places $`Q_\iota`$. At each infinite place $`v`$ its jet degree is $`c_p(v)-z_p`$, a nonnegative difference since $`z_p\le c_p(v)`$. Its global character is $`\nu_p`$ times the underlying character of $`\vartheta_{\iota,j}`$ and has weight $`-c_p(v)`$ at $`v`$, since the twist has weight zero. Writing $`\psi_{\mathfrak t_\iota,w}`$ for the residue character of $`\mathfrak t_\iota`$ at $`w`$, the tame character of $`\mathcal X`$ at each finite place $`w`$ is $`\psi_{p,w}\,\psi_{\mathfrak t_\iota,w}^{\,j}`$. Outside the union of the chosen places and $`Q_\iota`$, both factors are trivial. In the [rank-one auxiliary pair](grh_l_value_data_aux_pair.md) $`O_{\mathcal X}`$ of $`\mathcal X`$, the subspace $`\mathbb C\,\Xi_{\mathcal X}`$ satisfies the denominator condition below with bound parameter $`\gamma(\ell(\iota))`$ and with the [tensor product of the label idempotents](grh_tuple_idem.md) for the polynomial $`X-1`$ at all chosen places. The vector $`\Xi_{\mathcal X}`$ is the [class-sum lift of the trivial character](grh_trivial_lift.md), obtained by summing the kernel form of the datum over $`U(1)`$ at the chosen principal level. Its span is the zero subspace if $`\Xi_{\mathcal X}=0`$.

   The rank-one condition means that the [rank-one index set](grh_rank_one_index.md) $`\mathcal I^{(1)}_{z_p}`$ has cardinality $`2z_p`$ and $`z_p\ge2`$, that $`m< z_p\le r`$, that $`1\le j\le m`$ and $`\psi_p=\omega^j`$, and that at every infinite place $`v`$ both $`c_p(v)\le w(j,v)`$ and $`w(j,v)+r\le c_p(v)+t`$. Here $`r`$ is the row rank, $`t=5r`$, $`w(j,v)`$ is the stage weight, $`\omega`$ is the family of residue characters of $`D`$, and $`\psi_p`$ is the tame part of $`\nu_p`$. The index set has disjoint blocks of sizes $`12`$, $`4`$, $`4`$, and $`\max(2z_p-20,0)`$. The budget $`B_0`$ is $`f\,a\,(\log b)^3/(mk)`$ in $`\mathbb R`$, where $`f\,a\,(\log b)^3`$ is the [error budget](grh_budget.md), with $`k=\max(r+1-m,0)`$. The block sizes and $`k`$ use natural-number subtraction, and $`B_0`$ uses real division, as in items 7 and 2 of the [total-function conventions](grh_formalization_conventions.md), respectively.

   For an auxiliary pair $`O`$ with source index set $`R`$, a subspace $`Z\subseteq \mathcal F_V`$ of the space of [algebraic forms at auxiliary level](grh_form_v.md) of $`O`$, and a group-algebra element $`e`$, the [denominator condition](grh_denominator_le.md) with bound parameter $`\beta`$ is as follows. For every $`d\in\mathbb N`$ equal to the complex dimension of $`Z`$ (zero for infinite-dimensional $`Z`$ by item 14 of the [total-function conventions](grh_formalization_conventions.md)), take any two families $`y_a,y'_b`$ of forms in $`\mathcal F_V`$ indexed by $`a,b\in\{0,\ldots,d-1\}`$. Suppose each $`y_a`$ is integral at every ring embedding $`\mathbb C\to\mathbb C_\ell`$, and each $`y'_b`$ is integral at the embedding obtained by composing $`\sigma_\iota`$ with the map into the completion $`\mathbb C_\ell`$. Integrality at an embedding means that the Weyl gauge of the value at every argument is at most $`1`$ for that embedding. Require also that each $`y'_b`$ be orthogonal to the intersection of the image of the action of $`e`$, the kernel of the Hecke polynomial operator evaluated at the [test value](grh_test_value.md) $`X_O(w)`$, and $`Z^\perp`$, for every split finite place $`w`$ outside the level places of $`O`$ and their conjugates. Under these hypotheses one requires

   $`\displaystyle \left\|\sigma_\iota\!\left(\det\big[\langle y_a,\mathrm{pr}_Z y'_b\rangle\big]_{a,b}\right)\right\|_\ell \le \exp\bigl(d(|R|\beta)\bigr).`$

   Here $`\mathrm{pr}_Z`$ is the orthogonal projection. The index set is empty for $`d=0`$ and the empty determinant is $`1`$. The cardinality in the exponent is that of the source index set of the auxiliary pair used in each requirement, which is a singleton for the datum $`\mathcal X`$.

3. For every $`j`$, every pair $`p\in \mathrm{Pair}`$, and every unit $`s\in\mathbb Z^\times=\{-1,1\}`$, if $`\psi_p(w)\ne1`$ holds exactly at the chosen places, then the family $`y\colon \mathcal I\to\mathbb C`$ given by

   $`\displaystyle y_\iota=\left(\frac{\left|L_{M\cup Q_\iota}\bigl(z_p,(\nu_p\vartheta_{\iota,j}^{s})^{-1}\bigr)\right|}{\left|L_M\bigl(z_p,\nu_p^{-1}\bigr)\right|}\right)^{-1}`$

   has [height at most](grh_height_le.md) $`x^{999}`$, where $`x=\exp(\log x)`$ is the [scale](grh_data_x_2.md) $`x`$ of $`D`$ and $`M`$ is the set of chosen places. In this formula $`\vartheta_{\iota,j}`$ denotes its underlying automorphic character, and $`L_S(z,\chi)`$ is the partial Hecke $`L`$-function for the base change of $`\chi`$, with the Euler factors at $`S`$ and its conjugates omitted. The quotient is real and is then viewed in $`\mathbb C`$ before inversion. The division and inversion use items 2 and 1 of the [total-function conventions](grh_formalization_conventions.md), respectively.

   The height bound means that there exist $`A\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`u\colon\mathbb N\to\mathbb R`$ such that $`|\tau(A)|\le e^\alpha`$ for every field automorphism $`\tau`$ of $`\mathbb C`$, and $`\|\sigma_\iota(Ay_\iota)\|_{\ell(\iota)}\le e^{u(\ell(\iota))}`$ for every $`\iota\in \mathcal I`$. These witnesses must also satisfy

   $`\displaystyle \alpha+\sum_{\substack{\ell< N\\\ell\ \mathrm{prime}}}u(\ell)\le x^{999}`$

   for all sufficiently large natural numbers $`N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L256-L263)

```lean
/-- Q_ι is prime to ℓ, and for 1 ≤ j ≤ m, at the twists ϑ_ι^j: 𝒵_j and the rank-one lines ℂΞ_p
of index j have denominators ≤ rγ_ℓ, γ_ℓ with ∑γ_ℓ ≤ B₀; inverse ratios of ramified pairs
have height ≤ x⁹⁹⁹. Here 𝒵_j is the image of `Data.goodLift`, Ξ_p = `LValueData.trivialLift`,
denominators are as in `DenominatorLe`, and ratios as in `Data.Pair.ratio`. -/
structure Data.IsFitFamily (θ : PrimePadicIso → D.MFoldTwist) where
  coprime ι : Nat.Coprime ι.1.1 (θ ι).levelNorm
  denominator_le j : ∃ γ, (∀ T : Finset ℕ, (∀ l ∈ T, l.Prime) → T.sum γ ≤ D.B₀) ∧ ∀ ι, DenominatorLe
    ι.2 _ D.e₀ (D.goodLift ((θ ι).powTwist j) j).range (γ ι.1) ∧ ∀ p : D.Pair, ∀ H : p.IsRankOne j,
    DenominatorLe ι.2 _ (tupleIdem _ fun _ ↦
    .X - 1) (ℂ ∙ (p.lValueData H.1 ((θ ι).powTwist j)).trivialLift) (γ ι.1)
  height_le j (p : D.Pair) s : p.IsRamified → HeightLe (D.x ^ 999) fun ι ↦
    (p.ratio ((θ ι).powTwist j) s)⁻¹
```
