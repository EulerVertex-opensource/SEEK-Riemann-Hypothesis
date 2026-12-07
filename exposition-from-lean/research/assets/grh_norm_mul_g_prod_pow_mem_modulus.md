---
type: lemma
title: "The level norm times a power of the prime product belongs to the modulus ideal"
status: draft
source:
  kind: note
depends_on: [grh_span_pi_g_bar, grh_pi_g_bar_mul_star]
uses_definitions: [grh_g_prod, grh_data_u1d52a, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_chosen_place, grh_pi_g_bar, grh_data_level_places, grh_level_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.norm_mul_gProd_pow_mem_modulus"
  module: "New.Rows.LineArithmetic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineArithmetic.lean"
  lines: "20-23"
  statement_hash: "97d5c358f5d7"
  proof_hash: "c3323770d528"
---

## Statement

For every [parameter set](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, with CM field $`E`$, every [tame character](../definitions/grh_data_tame_char.md) $`\vartheta`$ of $`D`$, and every $`c\in\mathbb N`$, the natural number $`\mathrm{N}(\vartheta)\,g^c`$, viewed in $`R=\mathcal O_E`$, belongs to the ideal of the [level modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m_{\mathsf P_\vartheta}(c)`$.

Here $`g=g_0g_1`$ is the [product of the two primes](../definitions/grh_g_prod.md) $`g_0,g_1`$ of $`D`$, and $`\mathrm{N}(\vartheta)=\prod_{w\in Q_\vartheta}|R/\mathfrak p_w|`$, where $`Q_\vartheta`$ is the finite set of places of $`\vartheta`$ and $`\mathfrak p_w`$ is the prime ideal corresponding to the finite place $`w`$. The modulus uses its default flag value $`\mathrm{true}`$, so its ideal is

```math
M^c\prod_{w\in Q_\vartheta}\mathfrak p_w,
\qquad
M=\prod_{(i,w)\in\bigsqcup_{i\in\{0,1\}}\mathcal P_i}\mathfrak p_w.
```

The family $`\mathcal P_i`$ of [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$ consists of the finite places $`w`$ for which $`\mathfrak p_w`$ contains both the [conjugate generator](../definitions/grh_pi_g_bar.md) $`\overline{\pi_G}`$ and the image of $`g_i`$ in $`R`$. Empty products are $`1`$, with $`1=R`$ for ideal products.

## Proof

Let $`\alpha=\overline{\pi_G}\in R`$, and write $`\bar\alpha`$ for its complex conjugate. By the [prime ideal factorization of the conjugate generator](grh_span_pi_g_bar.md), the chosen-place product $`M`$ is the principal ideal $`(\alpha)`$. The [conjugate-product identity for the image](grh_pi_g_bar_mul_star.md) of $`\pi_G`$ gives $`\alpha\bar\alpha=(g_0g_1)_R`$, where the subscript denotes the image of a natural number in $`R`$. Thus $`(g_0g_1)_R\in M`$. Taking the $`c`$-th power gives $`((g_0g_1)_R)^c\in M^c`$. This also covers $`c=0`$, when the element is $`1`$ and $`M^0=R`$.

For each $`w\in Q_\vartheta`$, set $`q_w=|R/\mathfrak p_w|`$. The additive group of $`R/\mathfrak p_w`$ has order $`q_w`$, so $`q_w`$ times the class of $`1`$ is zero by Lagrange's theorem. Hence $`(q_w)_R\in\mathfrak p_w`$. Multiplying these memberships over the finite set $`Q_\vartheta`$ gives

```math
\prod_{w\in Q_\vartheta}(q_w)_R\in\prod_{w\in Q_\vartheta}\mathfrak p_w.
```

Indeed, the product of an element of one ideal and an element of another lies in the product ideal. Iterating this rule from $`1\in R`$ proves the finite-product assertion, including the case $`Q_\vartheta=\varnothing`$.

Multiplying by $`((g_0g_1)_R)^c`$ gives membership in $`M^c\prod_{w\in Q_\vartheta}\mathfrak p_w`$ by the same ideal multiplication rule and commutativity. The map from $`\mathbb N`$ to $`R`$ preserves products and powers, so the resulting element is the image of $`\mathrm{N}(\vartheta)\,g^c`$ in $`R`$. By the definitions of the [level places](../definitions/grh_data_level_places.md) $`\mathsf P_\vartheta`$ and of the [level modulus](../definitions/grh_level_modulus.md), the product ideal is exactly the ideal of $`\mathfrak m_{\mathsf P_\vartheta}(c)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineArithmetic.lean#L20-L23)

```lean
lemma Data.norm_mul_gProd_pow_mem_modulus {ϑ c} : ↑(ϑ.levelNorm * D.gProd ^ c) ∈ (D.𝔪 ϑ
  c).ideal := by with_unfolding_all simpa [← ϑ.Q.prod_coe_sort] using! mul_mem_mul_rev (pow_mem_pow
  (span_piGBar D ▸ mem_span_singleton.2 ⟨_, D.piGBar_mul_star.symm⟩) c) (prod_mem_prod fun _ _ ↦
  absNorm_mem _)
```
