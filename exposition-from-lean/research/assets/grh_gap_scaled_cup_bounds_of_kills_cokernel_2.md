---
type: lemma
title: "Scaled cup bounds when the cokernels are killed"
status: draft
source:
  kind: note
depends_on: [grh_gap_scaled_cup_bounds_of_kills_cokernel]
uses_definitions: [grh_group_over_gp, grh_kummer_chart, grh_kummer_chart_letter, grh_different_exp, grh_pairing_side, grh_lift_pairing, grh_cup_bounds, grh_kills_cokernel, grh_no_multiple_near, grh_is_in_jump_window, grh_kummer_chart_is_unramified]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.PairingSide.SidePairing.scaledCupBounds_of_killsCokernel"
  module: "New.Lift.LongGap"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/LongGap.lean"
  lines: "331-350"
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a [group](../definitions/grh_group_over_gp.md) over $`G_p`$ with homomorphism $`j\colon\Gamma\to G_p`$, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with [letters](../definitions/grh_kummer_chart_letter.md) $`i\in\mathbb F_{p^f}^\times`$, ramification number $`e_k`$ (the natural number $`e`$ of its chart) and [different exponent](../definitions/grh_different_exp.md) $`\delta_k`$. Let $`S`$ and $`S'`$ be [pairing sides](../definitions/grh_pairing_side.md) over the coefficient ring $`O`$ of $`k`$, with jump sets $`U_i,U'_i\subseteq\mathbb Z`$ at the letters $`i`$, class sets $`C_S,C_{S'}`$ and class maps $`\alpha_S,\alpha_{S'}`$, and let $`P`$ be a [pairing](../definitions/grh_lift_pairing.md) of the Galois lattices of $`S`$ and $`S'`$. For $`H\in\mathbb N`$, $`c\in C_S`$ and $`c'\in C_{S'}`$, say that the scaled cup bound $`(H,c,c')`$ holds for $`P`$ if for every topology on $`\Gamma`$ making $`j`$ an open embedding, the cup product under $`P`$ of $`\alpha_S(c)`$ and $`p^H\alpha_{S'}(c')`$ is a [continuous coboundary](../definitions/grh_cup_bounds.md).

The third side of $`P`$ is the pairing side whose lattice is the Tate dual $`(Y\otimes_OY')^\vee(1)`$ of the tensor product of the kernel lattices of $`S`$ and $`S'`$, with class set $`O`$ (trivial action), class map $`o\mapsto o\,c_P`$ for the cocycle $`c_P`$ of $`P`$, and jump sets $`\{0\}\cup\{-(u+u')-1:u\in U_i,\ u'\in U'_i\}`$. Let $`a,\kappa,\eta,W,H\in\mathbb N`$, let $`b`$ assign a natural number $`b_i`$ to each letter, and let $`\varepsilon`$ assign a sign $`\varepsilon_i\in\{\pm1\}`$ to each letter. Assume:

- for every letter $`i`$, the element $`p^\kappa E^a`$ [kills the cokernel](../definitions/grh_kills_cokernel.md) at $`i`$ for the third side of $`P`$, for $`S`$ and for $`S'`$;
- for every letter $`i`$, [no nonzero multiple](../definitions/grh_no_multiple_near.md) of $`p`$ lies within $`6(a+\eta+W)`$ of $`0`$, $`b_i`$ or $`-b_i`$;
- for every letter $`i`$, $`U_i`$ [lies in the jump window](../definitions/grh_is_in_jump_window.md) $`(\eta,-\varepsilon_i,b_i,W)`$ and $`U'_i`$ lies in the jump window $`(\eta,\varepsilon_i,b_i,W)`$;
- either no element of any $`U_i`$ or $`U'_i`$ lies in the integer interval $`[-a,0)`$, or $`k`$ is [unramified](../definitions/grh_kummer_chart_is_unramified.md), $`p\ge5`$, $`\eta\ge1`$ and $`U'_i\subseteq[-\eta,0]`$ for every letter $`i`$;
- $`3\bigl(\kappa+(8\cdot6(a+\eta+W)+4)\,\delta_k\bigr)\le H`$.

Then the scaled cup bound $`(H,c,c')`$ holds for $`P`$, for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Proof

The statement coincides word for word with that of [scaled cup bounds when the cokernels are killed and the jumps lie in windows](grh_gap_scaled_cup_bounds_of_kills_cokernel.md): the data, the five hypotheses and the conclusion are the same. That result therefore gives the scaled cup bound $`(H,c,c')`$ for every $`c\in C_S`$ and $`c'\in C_{S'}`$.

## Formalization

```lean
lemma SidePairing.scaledCupBounds_of_killsCokernel (hK : ∀ i, h.thirdSide.KillsCokernel i κ a ∧
  S.KillsCokernel i κ a ∧ S'.KillsCokernel i κ a) (hs : ∀ i, NoMultipleNear p (6 * (a + η + W)) (b
  i)) (hU : ∀ i, IsInJumpWindow η (-ε i) (b i) W (S.U i) ∧ IsInJumpWindow η (ε i) (b i) W (S'.U i))
  (h₀ : (∀ i u, u ∈ S.U i ∨ u ∈ S'.U i → u ∉ Ico (-↑a) 0) ∨ IsUnramified ∧ 5 ≤ p ∧ 1 ≤ η ∧ ∀ i,
  S'.U i ⊆ .Icc (-η) 0) (hH : 3 * (κ + (8 * (6 * (a + η + W)) + 4) * differentExp) ≤ H) c c' :
  h.ScaledCupBounds H c c' :=
```
