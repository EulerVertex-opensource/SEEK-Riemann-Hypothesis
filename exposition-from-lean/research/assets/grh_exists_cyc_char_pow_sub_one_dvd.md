---
type: lemma
title: "A uniform divisibility bound for powers of the cyclotomic character"
status: draft
source:
  kind: note
depends_on: [grh_algebra_map_mem_cyclo_field, grh_nat_le_of_has_log_bound, lib_cyclotomic_character_inertia_surjective, grh_exists_chosen_not_mem_places_dividing, grh_g_pow_sub_one_dvd_chosen_group_order, lib_decomposition_group_onto_residue_automorphisms, grh_has_log_bound_rules, grh_has_log_bound_scales, lib_decomposition_inertia_algebraic_closure]
uses_definitions: [grh_data_2, grh_the_prime, grh_chosen_group_order, grh_data_h2, grh_data_t, grh_parameters_2, grh_cyclo_conductor, grh_place_over, grh_cyc_char, grh_data_x_2, grh_data_b, grh_tower_deg, grh_parameters_c, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_cycChar_pow_sub_one_dvd"
  module: "New.Selmer.DenominatorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/DenominatorBound.lean"
  lines: "26-40"
  statement_hash: "88c89639a0de"
  proof_hash: "74ef29408699"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\ell`$ be a prime natural number. Let $`E`$ be the CM field of $`D`$, viewed in the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ via the embedding associated with $`D`$. Let $`r`$ be the rank of $`D`$ and put $`t=5r`$ and $`h_2=r^8`$. Let $`M=\#\mathcal G_{rt}`$ be the [chosen group order](../definitions/grh_chosen_group_order.md), the product of $`|\mathrm{GL}_{rt}(k_w)|`$ over pairs $`(i,w)`$ where $`i\in\{0,1\}`$ and $`w`$ is a finite place of $`E`$ whose prime ideal contains both $`g_i`$ and the image $`\overline{\pi_G}`$ of the complex conjugate of the level element $`\pi_G`$. Here $`g_0,g_1`$ are the two primes of $`D`$ and $`k_w`$ is the residue field at $`w`$. Write $`\chi_\ell\colon\mathrm{Gal}(\Omega/E)\to\mathbb Z_\ell^\times`$ for the $`\ell`$-adic cyclotomic character.

There exists $`h\in\mathbb N`$ such that $`h\le v_\ell(M)`$ and either $`\ell\le h_2^2`$ or $`h=0`$, and there exists $`\gamma\in\mathrm{Gal}(\Omega/E)`$ such that for every $`a\in\mathbb N`$ with $`0< a< t`$,

```math
\chi_\ell(\gamma)^a-1\mid \ell^h \qquad\text{in }\mathbb Z_\ell.
```

The character value on the left is viewed in the ring $`\mathbb Z_\ell`$, and $`v_\ell(M)`$ is the exponent of $`\ell`$ in the positive integer $`M`$.

## Proof

Set $`N=N_1d`$, the [cyclotomic conductor](../definitions/grh_cyclo_conductor.md) of $`D`$, and $`H=h_2^2=r^{16}`$. Let $`X=\log x`$ and $`Y=\log\log b`$ for the datum's [first scale](../definitions/grh_data_x_2.md) $`x`$ and [weight scale](../definitions/grh_data_b.md) $`b`$. Let $`T`$ be the [tower degree](../definitions/grh_tower_deg.md) at the exponent of $`D`$, so that $`N=N_0Td`$. Both $`N_0`$ and $`d`$ are positive, since $`N_0`$ divides the positive integer $`2(d+1)`$ and $`d`$ is prime. The [constant](../definitions/grh_parameters_c.md) $`c`$ satisfies $`c\ge N_0+2d+6`$ because the remaining summands are nonnegative. Admissibility gives $`10^{12}c\le Y`$ and $`100Y\le X`$, so $`X\ge c\ge6`$ and $`Y\le X/100`$.

By the [constant rule, part 1](grh_has_log_bound_rules.md), $`N_0`$ and $`d`$ have upper logarithmic exponents $`N_0`$ and $`d`$. The [tower-degree bound, part 10](grh_has_log_bound_scales.md) gives $`T`$ upper exponent $`11X+Y/5`$. The [product and natural-product rules, parts 5 and 12](grh_has_log_bound_rules.md) therefore give $`N`$ upper exponent $`N_0+d+11X+Y/5`$. The [half-gap bound, part 16](grh_has_log_bound_scales.md) gives $`h_2`$ lower exponent $`40X`$, so the [power and natural-power rules, parts 10 and 14](grh_has_log_bound_rules.md) give $`H=h_2^2`$ lower exponent $`80X`$. Since
```math
N_0+d+11X+Y/5\le (12+1/500)X<80X,
```
[the natural-number comparison from logarithmic size bounds](grh_nat_le_of_has_log_bound.md) gives $`N\le H`$. Also, by the defining conditions of an admissible datum, $`r=3^{e+1}`$ for some $`e\in\mathbb N`$. Thus $`r\ge3`$, so $`r^{15}\ge9`$ gives $`t=5r\le H`$.

Suppose first that $`H<\ell`$. Take $`h=0`$, which satisfies the valuation bound. Embed $`\Omega`$ over $`\mathbb Q`$ into an algebraic closure of $`\mathbb Q_\ell`$ and pull back its valuation ring to a valuation ring $`B`$ on $`\Omega`$. Since the $`\ell`$-adic absolute value of $`\ell`$ is $`\ell^{-1}<1`$, the multiplicative valuation on $`B`$ satisfies $`v_B(\ell)<1`$. Choose a generator $`\bar b`$ of the cyclic group $`(\mathbb Z/\ell\mathbb Z)^\times`$ and write $`b_0`$ for its least nonnegative integer representative, as in item 12 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`\bar b`$ is a unit, $`1\le b_0<\ell`$, so $`b_0`$ is coprime to $`\ell`$. By [the prescribed values](../library/washington_cyclotomic_fields/assets/lib_cyclotomic_character_inertia_surjective.md) of the $`\ell`$-adic cyclotomic character on inertia, there is an element $`\sigma`$ in the inertia group of $`B`$ in $`\mathrm{Gal}(\Omega/\mathbb Q)`$ whose $`\ell`$-adic cyclotomic character value, viewed in $`\mathbb Z_\ell`$, is $`b_0`$.

The conductor $`N`$ is positive and $`N\le H<\ell`$, so $`N`$ is coprime to $`\ell`$. The maximal ideal of $`B`$ contains $`\ell`$, so a Bézout identity for $`\ell`$ and $`N`$ shows that $`N`$ is a unit in $`B`$ and $`v_B(N)=1`$. In any valuation ring, reduction is injective on the $`n`$-th roots of unity when $`n`$ is a unit. Indeed, if two such roots $`\alpha,\beta`$ have difference $`\delta`$ in the maximal ideal, the binomial expansion gives $`0=\delta(n\beta^{n-1}+\delta z)`$ for some $`z`$ in the ring, and the second factor is a unit. Since $`\sigma`$ acts trivially on the residue field of $`B`$, it fixes every $`N`$-th root. Thus $`\chi_N(\sigma)=1`$, where $`\chi_N`$ is the cyclotomic character modulo $`N`$. Thus $`\sigma`$ fixes the fixed field of $`\ker\chi_N`$, which is the cyclotomic field $`\mathbb Q(\zeta_N)\subset\Omega`$. The image of $`E`$ lies in this field by [the containment of the chosen embedding in the conductor fixed field](grh_algebra_map_mem_cyclo_field.md). Hence $`\sigma`$ defines an element $`\gamma`$ of $`\mathrm{Gal}(\Omega/E)`$ with the same $`\ell`$-adic character value, since the underlying automorphism of $`\Omega`$ is the same.

For every natural $`a`$ with $`0< a< t`$, we have $`a<\ell-1`$ because $`t\le H\le\ell-1`$. The order of $`\bar b`$ is $`\ell-1`$, so $`\bar b^a\ne1`$. As $`\chi_\ell(\gamma)`$ reduces to $`\bar b`$, the reduction of $`\chi_\ell(\gamma)^a-1`$ modulo $`\ell`$ is nonzero. The reduction map $`\mathbb Z_\ell\to\mathbb Z/\ell\mathbb Z`$ has the maximal ideal as its kernel, so this difference is a unit and divides $`1=\ell^h`$.

Now suppose that $`\ell\le H`$. Take $`h=v_\ell(M)`$. By [the existence of a chosen finite place above one of the primes of the data and away](grh_exists_chosen_not_mem_places_dividing.md) from $`\ell`$, there are a chosen finite place $`w`$ of $`E`$ whose prime ideal does not contain $`\ell`$ and an index $`i\in\{0,1\}`$ for which the residue field at $`w`$ has cardinality $`g_i`$. Since $`E`$ is a number field and $`\Omega`$ is its algebraic closure, [the finite place](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_inertia_algebraic_closure.md) $`w`$ extends to $`\Omega`$. Thus the [chosen valuation ring](../definitions/grh_place_over.md) $`A=A_w`$ lies over $`w`$ by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). [There is an arithmetic Frobenius](../library/neukirch_algebraic_number_theory/assets/lib_decomposition_group_onto_residue_automorphisms.md) $`\gamma\in\mathrm{Gal}(\Omega/E)`$ at $`A`$ with residue exponent $`g_i`$, since $`\Omega/E`$ is normal algebraic and the residue field of $`w`$ has $`g_i`$ elements. The exclusion of $`\ell`$ from the prime ideal at $`w`$ gives $`v_A(\ell)=1`$ because $`\ell`$ is integral and the maximal ideal of $`A`$ lies over that prime ideal. For every $`k\ge1`$, the integer $`\ell^k`$ is therefore a unit in $`A`$. The injectivity of reduction on $`\ell^k`$-th roots of unity shows that the congruence $`\gamma(\zeta)\equiv\zeta^{g_i}`$ at $`A`$ is an equality for every such root $`\zeta`$. Thus $`\chi_\ell(\gamma)\equiv g_i\pmod{\ell^k}`$ for every $`k\ge1`$, giving $`\chi_\ell(\gamma)=g_i`$ in $`\mathbb Z_\ell`$.

The [block-size bound, part 8](grh_has_log_bound_scales.md) gives $`t`$ upper exponent $`5X+8`$ and lower exponent $`5X`$. The [rank bound, part 5](grh_has_log_bound_scales.md) gives $`r`$ lower exponent $`5X`$. The [product and natural-product rules, parts 5 and 12](grh_has_log_bound_rules.md) give $`rt`$ lower exponent $`10X`$. Since $`X\ge6`$, we have $`5X+8<10X`$, and [the natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`t\le rt`$. Thus for every natural $`a`$ with $`0< a< t`$, we have $`1\le a\le rt`$. By [the divisibility of the chosen group order by a prime power minus one](grh_g_pow_sub_one_dvd_chosen_group_order.md), $`g_i^a-1`$ divides $`M`$ in $`\mathbb N`$. Since $`g_i`$ is prime and $`a\ge1`$, we have $`g_i^a\ge1`$, so the natural difference maps to the ordinary difference in $`\mathbb Z_\ell`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The divisibility relation thus gives $`\chi_\ell(\gamma)^a-1\mid M`$ in $`\mathbb Z_\ell`$. Since $`M>0`$ and $`\ell`$ is prime, item 11 of the [total-function conventions](../definitions/grh_formalization_conventions.md) gives $`M=\ell^h u`$ for an integer $`u`$ coprime to $`\ell`$ by the maximality of $`h=v_\ell(M)`$. Thus $`u`$ is a unit in $`\mathbb Z_\ell`$. Multiplying the quotient in the divisibility relation by $`u^{-1}`$ gives $`\chi_\ell(\gamma)^a-1\mid\ell^h`$. The same $`\gamma`$ works for every such $`a`$, and $`\ell\le H`$ gives the required disjunction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/DenominatorBound.lean#L26-L40)

```lean
/-- There are h ≤ v_ℓ(`Data.chosenGroupOrder`), with h = 0 unless ℓ ≤ h₂², and γ in the Galois group
of E such that
cyc(γ)^a − 1 divides ℓ^h in ℤ_ℓ for all 0 < a < t. -/
lemma exists_cycChar_pow_sub_one_dvd {P} (D : Data P) ℓ [ThePrime ℓ] : ∃ h ≤ padicValNat ℓ
  D.chosenGroupOrder, (ℓ ≤ D.h₂ ^ 2 ∨ h = 0) ∧ ∃ γ : AbsGal D, ∀ a ∈ Set.Ioo 0 D.t, (cycChar Ω ℓ γ ^
  a).1 - 1 ∣ ℓ ^ h := if l : D.h₂ ^ 2 < ℓ then IsCyclic.exists_ofOrder_eq_natCard.elim fun b hb ↦
  (exists_inertia_cycChar_eq (valuation_comap_intQpBar_lt_one
  (IsAlgClosed.lift (R := ℚ)).1) (ZMod.val_coe_unit_coprime b).symm).elim fun γ i ↦ ⟨0, bot_le,
  .inr rfl, {γ with commutes' x := D.algebraMap_mem_cycloField x ⟨γ, cycCharMod_of_mem_inertiaGroup
  i.1 ((Nat.coprime_of_lt_prime out (D.nat_le_of_hasLogBound.trans_lt l) Fact.out).valuation_eq_one
  (valuation_comap_intQpBar_lt_one _))⟩}, fun a h ↦ (IsUnit.of_map toZMod _ (by
    erw [val_pow_eq_pow_val, i.2]
    simpa using pow_ne_one_of_lt_orderOf h.1.ne' (by grind [orderOf_units, Nat.card_units,
      Nat.card_zmod, Nat.le_self_pow]))).dvd⟩ else (exists_chosen_notMem_placesDividing D ℓ).elim
  fun v ⟨i, _, hw, hi⟩ ↦ ⟨_, le_rfl, by lia, (v.isPlaceOver_placeOver.exists_isFrob _).imp
  fun φ hφ a ha ↦ by simpa [hφ.cycChar_eq ℓ (v.isPlaceOver_placeOver.valuation_natCast_eq_one_iff.2
  hw.2), hi, pos, valuation] using (g_pow_sub_one_dvd_chosenGroupOrder D ⟨ha.1,
  ha.2.le.trans D.nat_le_of_hasLogBound⟩).natCast.trans (unitCoeff_spec (p := ℓ) out).dvd⟩
```
