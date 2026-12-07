---
type: lemma
title: "Prime ideal factorization of the conjugate generator"
status: draft
source:
  kind: note
depends_on: [grh_q_eq_g, grh_is_chosen_star_iff, grh_pi_g_bar_ne_zero, grh_range_chosen, grh_is_chosen_iff, grh_int_valuation_eq_of_mul_star, grh_exists_cofactor]
uses_definitions: [grh_data_2, grh_pi_g_bar, grh_data_chosen, grh_is_conj_apart, grh_is_chosen, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "span_piGBar"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "66-70"
  statement_hash: "6df0da3912db"
  proof_hash: "9c5013850320"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with exponent $`s`$, primes $`g(0),g(1)`$ and generator $`\pi_G\in\mathcal O_K`$. Write $`K=\mathbb Q(i\sqrt d)`$ and $`E=K(\zeta_{N_1(s)})`$, the extension of $`K`$ obtained by adjoining a primitive $`N_1(s)`$-th root of unity. Let $`\overline{\pi_G}\in\mathcal O_E`$ be the [complex conjugate of the image](../definitions/grh_pi_g_bar.md) of $`\pi_G`$ under the canonical map $`\mathcal O_K\to\mathcal O_E`$, and write $`g_i=g(i)`$ for $`i\in\{0,1\}`$. For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its nonzero prime ideal in $`\mathcal O_E`$. Set $`W_i=\{w\mid \overline{\pi_G}\in\mathfrak p_w\text{ and }g_i\in\mathfrak p_w\}`$, where $`g_i`$ is viewed in $`\mathcal O_E`$. Then, as ideals of $`\mathcal O_E`$,
```math
(\overline{\pi_G})=\prod_{i\in\{0,1\}}\prod_{w\in W_i}\mathfrak p_w.
```

## Proof

By [the nonvanishing of the conjugate](grh_pi_g_bar_ne_zero.md) of $`\pi_G`$, $`\overline{\pi_G}\ne0`$. Suppose that $`w`$ is a finite place with $`\overline{\pi_G}\in\mathfrak p_w`$. The definition of [chosen places](../definitions/grh_is_chosen.md) and [the fact that every chosen place lies above one of the two primes](grh_is_chosen_iff.md) give an index $`i\in\{0,1\}`$ with $`g_i\in\mathfrak p_w`$. The data give that $`g_i`$ is prime and that $`g_i\equiv1\pmod{N_1(s)d}`$. By [the existence of a coprime cofactor](grh_exists_cofactor.md) there is a natural number $`c`$ coprime to $`g_i`$ such that $`\overline{\pi_G}\,\pi_G=g_ic`$ in $`\mathcal O_E`$. Applying [the valuation formula for an integer whose product with its conjugate is a prime times a coprime factor](grh_int_valuation_eq_of_mul_star.md) with this congruence, cofactor, and the two ideal memberships shows that $`\mathrm{ord}_w(\overline{\pi_G})=1`$, that is, $`\lvert\overline{\pi_G}\rvert_w=\exp(-1)`$ in multiplicative form. This holds at every finite place whose ideal contains $`\overline{\pi_G}`$.

Let $`x\in\mathcal O_E`$, and write $`\widehat{\mathcal O}_E`$ for the ring of finite adeles integral at every finite place. The element $`x`$ lies in $`(\overline{\pi_G})`$ if and only if $`\overline{\pi_G}`$ divides $`x`$ in $`\mathcal O_E`$. Since $`\overline{\pi_G}\ne0`$, divisibility in $`\mathcal O_E`$ agrees with divisibility in $`\widehat{\mathcal O}_E`$, so this is divisibility of the diagonal image of $`x`$ by the diagonal image of $`\overline{\pi_G}`$ in $`\widehat{\mathcal O}_E`$. The valuation condition just proved allows us to apply the residue-field criterion for divisibility in $`\widehat{\mathcal O}_E`$. It makes this divisibility equivalent to the diagonal image of $`x`$ reducing to zero in the residue field at every $`w`$ with $`\overline{\pi_G}\in\mathfrak p_w`$. On a diagonal element, the reduction $`\mathrm{red}_w`$ evaluates the component at $`w`$ and then takes its residue, so it agrees with the canonical map from $`\mathcal O_E`$ to that residue field. Since an integer reduces to zero exactly when it lies in $`\mathfrak p_w`$, the condition is therefore $`x\in\mathfrak p_w`$ for every $`w`$ with $`\overline{\pi_G}\in\mathfrak p_w`$.

Each $`W_i`$ is finite because its places correspond to prime ideal divisors of the nonzero ideal $`(\overline{\pi_G})`$. By [the description of the range of the chosen-place projection](grh_range_chosen.md), the map $`(i,w)\mapsto w`$ from the pairs with $`w\in W_i`$ has range exactly the places with $`\overline{\pi_G}\in\mathfrak p_w`$. If $`(i,w)`$ and $`(j,w)`$ project to the same place, then $`g_i,g_j\in\mathfrak p_w`$. Applying the [absolute norm formula](grh_q_eq_g.md) to each membership gives $`g_i=q_w=g_j`$, where $`q_w`$ is the size of the residue field at $`w`$. The datum makes $`i\mapsto g_i`$ injective, so $`i=j`$ and the two pairs coincide. The family is also [conjugate-disjoint](../definitions/grh_is_conj_apart.md). For $`w\in W_i`$, the place $`w`$ is chosen and $`g_i\in\mathfrak p_w`$, so [conjugation interchanges chosen and unchosen places above](grh_is_chosen_star_iff.md) $`g_i`$ and $`\bar w`$ lies in no $`W_j`$. By injectivity the prime ideals in the product are distinct, hence pairwise coprime. Their product therefore equals their intersection, so the condition on $`x`$ is precisely membership in the displayed product. The two ideals have the same elements, so they are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L66-L70)

```lean
/-- For admissible data D, the ideal of 𝓞_E generated by `Data.piGBar`, the complex conjugate of
`Data.piG`, is the product, over i = 0, 1, of the prime ideals containing both it and g_i. -/
lemma span_piGBar (D : Data P) : .span {D.piGBar} = ∏ i, (D.chosen i).1 := by
  ext; simpa [mem_prod_finPlace_iff D.isConjApart_chosen.1, mem_span_singleton,
    ← dvd_iff_Ô D.piGBar_ne_zero, D.range_chosen, dvd_iff_reduceAt_eq_zero fun h ↦
    (D.isChosen_iff.1 h).rec fun _ ↦ (Parameters.intValuation_eq_of_mul_star (D.g_modEq_one _) ·.2
    D.exists_cofactor h)] using! Set.forall_mem_range (f := D.chosen)
```
