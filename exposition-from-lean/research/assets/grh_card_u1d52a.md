---
type: lemma
title: "Cardinality of the residue ring of the tame level modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_u1d52a, grh_data_chosen, grh_data_level_places, grh_data_tame_char, grh_level_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_𝔪"
  module: "New.Exchange.CostOfSquares"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CostOfSquares.lean"
  lines: "28-29"
  statement_hash: "1359e95b02a1"
  proof_hash: "75a1d301732b"
---

## Statement

Let $`P`$ be a parameter datum and let $`D`$ be admissible data for $`P`$. Write $`E`$ for the CM field of $`D`$ and let $`\mathcal O_E`$ be its ring of integers. For a finite place $`w`$ of $`E`$, write $`\mathfrak p_w`$ for its prime ideal and $`q_w=\#(\mathcal O_E/\mathfrak p_w)`$. Let $`I`$ consist of the pairs $`(i,w)`$ with $`i\in\{0,1\}`$ and $`w`$ a finite place satisfying $`g_i\in\mathfrak p_w`$ and $`\overline{\pi_G}\in\mathfrak p_w`$, where $`g_i`$ and $`\overline{\pi_G}`$ are viewed in $`\mathcal O_E`$. Put $`\mathfrak M=\prod_{(i,w)\in I}\mathfrak p_w`$.

For every $`e\in\mathbb N`$ and every [tame character](../definitions/grh_data_tame_char.md) datum $`\vartheta`$ for $`D`$, let $`Q=Q_\vartheta`$ be its finite set of places and let $`\mathfrak m=\mathfrak M^e\prod_{w\in Q}\mathfrak p_w`$ be the ideal of the [level modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m_{\mathsf P_\vartheta}(e)`$ with its default flag. Then

```math
\#(\mathcal O_E/\mathfrak m)=\left(\prod_{(i,w)\in I}q_w\right)^e\prod_{w\in Q}q_w.
```

Empty products are $`1`$, and $`e=0`$ is included.

## Proof

Take $`X=\mathsf P_\vartheta`$, the [level places](../definitions/grh_data_level_places.md) of $`D`$ and $`\vartheta`$. By its definition and that of the [underlying place of an indexed chosen place](../definitions/grh_data_chosen.md), its chosen index set is $`I`$, with place map $`(i,w)\mapsto w`$. Its twist index set consists of the elements of the finite set $`Q`$, and its twist place map sends each index to its underlying place. The definition of the [level modulus](../definitions/grh_level_modulus.md) $`\mathfrak m_X(e)`$, with the twist places included, gives the ideal $`\mathfrak M^e\prod_{w\in Q}\mathfrak p_w`$. Thus the definitions of $`\mathfrak m_{\mathsf P_\vartheta}(e)`$ and of the residue ring of a modulus identify the residue ring of $`\mathfrak m_X(e)`$ with $`\mathcal O_E/\mathfrak m`$.

The displayed ideal $`\mathfrak m`$ is nonzero, since each $`\mathfrak p_w`$ is nonzero and $`\mathcal O_E`$ is a domain. Thus $`\#(\mathcal O_E/\mathfrak m)`$ is its absolute ideal norm $`N(\mathfrak m)`$. By multiplicativity, the chosen factor contributes $`N(\mathfrak M)^e=(\prod_{(i,w)\in I}q_w)^e`$, since $`N(\mathfrak p_w)=q_w`$. Each twist index corresponds to one $`w\in Q`$, so the twist factor contributes $`\prod_{w\in Q}q_w`$, the level norm of $`\vartheta`$. Multiplying these contributions gives the asserted equality, including empty products and $`e=0`$ since the unit ideal has norm $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CostOfSquares.lean#L28-L29)

```lean
/-- The residue ring of `Data.𝔪` = M^e·Q attached to ϑ has order (∏ N w)^e · ∏_{w ∈ Q} N w, the
first product running over the chosen places w above g. -/
lemma card_𝔪 e ϑ : card (D.𝔪 ϑ e).ResRing = (∏ i, (D.chosen i).q) ^ e * ϑ.levelNorm := by
  erw [LevelPlaces.card_levelModulus_resRing, prod_coe_sort, levelPlaces]
```
