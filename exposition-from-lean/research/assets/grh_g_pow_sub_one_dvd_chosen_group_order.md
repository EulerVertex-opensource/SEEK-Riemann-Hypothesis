---
type: lemma
title: "Divisibility of the chosen group order by a prime power minus one"
status: draft
source:
  kind: note
depends_on: [grh_card_gl_dvd_chosen_group_order, grh_q_eq_g]
uses_definitions: [grh_data_t, grh_chosen_group_order, grh_chosen_equiv, grh_data_chosen, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "g_pow_sub_one_dvd_chosenGroupOrder"
  module: "New.Selmer.AptTuples"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTuples.lean"
  lines: "15-20"
  statement_hash: "e7df8c72a3c9"
  proof_hash: "16ecffb7334e"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`E`$ be the CM field of $`D`$, $`r`$ its rank, $`t=5r`$, and $`g_0,g_1`$ its two primes. For each $`a\in\{0,1\}`$, let $`W_a`$ be the set of finite places of $`E`$ whose corresponding prime ideals contain both $`g_a`$ and the complex conjugate $`\overline{\pi_G}`$ of the image of the level element $`\pi_G`$ in $`\mathcal O_E`$. Write $`k_w`$ for the residue field of the ring of integers of the completion $`E_w`$. The [chosen group order](../definitions/grh_chosen_group_order.md) is

```math
\#\mathcal G_{rt}=\prod_{a\in\{0,1\}}\prod_{w\in W_a}|\mathrm{GL}_{rt}(k_w)|.
```

For every $`i\in\{0,1\}`$ and every $`d\in\mathbb N`$ with $`1\le d\le rt`$, one has $`g_i^d-1\mid \#\mathcal G_{rt}`$ in $`\mathbb N`$. Since $`g_i`$ is prime and $`d\ge 1`$, the natural-number subtraction agrees with ordinary subtraction.

## Proof

Fix $`i`$ and $`d`$ in the stated ranges. The set $`\{0,\ldots,d-1\}`$ has cardinality $`d\le rt`$, so [the divisibility of the order](grh_card_gl_dvd_chosen_group_order.md) of $`\prod\mathrm{GL}_n`$ over the chosen residue fields into $`\#\mathcal G_{rt}`$, applied to this matrix index set, gives

```math
\prod_{a\in\{0,1\}}\prod_{w\in W_a}|\mathrm{GL}_d(k_w)|\mid \#\mathcal G_{rt}.
```

Here the cardinality of the product of groups is the product of their orders. The index set is finite, and each residue field is finite.

The group of infinite places of $`E`$ has an identity element $`1`$. The [chosen bijection](../definitions/grh_chosen_equiv.md) $`v\mapsto\mathfrak p_{i,v}`$ for $`i`$ sends $`1`$ to a place $`w_i=\mathfrak p_{i,1}\in W_i`$. Thus $`|\mathrm{GL}_d(k_{w_i})|`$ divides the product on the left, since it is the factor indexed by $`(i,w_i)`$. Membership in $`W_i`$ gives $`g_i\in w_i`$ with $`g_i`$ viewed in $`\mathcal O_E`$. Consequently [the absolute norm of a finite place above a designated prime](grh_q_eq_g.md) gives $`q(w_i)=g_i`$, and the cardinality of the residue field at a finite place identifies $`q(w_i)`$ with $`|k_{w_i}|`$.

An invertible $`d\times d`$ matrix over $`k_{w_i}`$ is an ordered basis of $`k_{w_i}^{d}`$ written in columns. After $`j`$ independent columns have been chosen, their span contains $`g_i^j`$ vectors, so there are $`g_i^d-g_i^j`$ choices for the next column. Multiplying these counts gives the standard formula for the order of a general linear group over a finite field in this case.

```math
|\mathrm{GL}_d(k_{w_i})|=\prod_{j=0}^{d-1}(g_i^d-g_i^j).
```

Since $`d\ge 1`$, the factor with $`j=0`$ is present and equals $`g_i^d-1`$. It divides $`|\mathrm{GL}_d(k_{w_i})|`$, so transitivity of divisibility gives $`g_i^d-1\mid \#\mathcal G_{rt}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTuples.lean#L15-L20)

```lean
/-- For 1 ≤ d ≤ rt, g_i^d − 1 divides `Data.chosenGroupOrder`. -/
lemma g_pow_sub_one_dvd_chosenGroupOrder {i d} (hd : d ∈ Set.Icc 1 (D.r * D.t)) :
  D.g i ^ d - 1 ∣ D.chosenGroupOrder := by
  grw [← D.card_GL_dvd_chosenGroupOrder (card_fin d ▸ hd.2), Nat.card_pi,
    ← dvd_prod_of_mem _ (mem_univ ⟨i, D.chosenEquiv i 1⟩),
    Subsingleton.elim (Classical.decEq _), card_GL_field, ← dvd_prod_of_mem _ (mem_univ ⟨0, hd.1⟩)]
  grind [chosen, Fintype.card_eq_nat_card, card_ResField, q_eq_g, dvd_rfl]
```
