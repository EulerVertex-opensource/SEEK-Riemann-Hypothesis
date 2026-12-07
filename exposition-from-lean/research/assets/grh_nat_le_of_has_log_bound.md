---
type: lemma
title: "Natural-number comparison from logarithmic size bounds: A ≤ B"
status: draft
source:
  kind: note
depends_on: [grh_nat_lt_of_has_log_bound, grh_lt_of_has_log_bound]
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_upper, grh_has_log_lower]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.nat_le_of_hasLogBound"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "125-125"
  statement_hash: "5655b2ed8105"
  proof_hash: "5acca0cc0e08"
---

## Statement

**Context.** Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`A,B\in\mathbb N`$ and $`l,l'\in\mathbb R`$. Assume that $`A`$ has the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`l`$, i.e. $`|A|\le e^{l}`$ with $`A`$ viewed as a real number, and that $`B`$ has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`l'`$, i.e. $`e^{l'}\le B`$. Assume also $`l< l'`$ (by default obtained from the scale conditions of $`D`$).

**Claim.** $`A\le B`$ in $`\mathbb N`$.

## Proof

By the [strict comparison of natural numbers from logarithmic bounds](grh_nat_lt_of_has_log_bound.md), under the same hypotheses $`A< B`$ in $`\mathbb N`$. That result views $`A`$ and $`B`$ as real numbers and applies the [strict comparison of reals from an upper and a lower logarithmic bound](grh_lt_of_has_log_bound.md). Since $`A< B`$ implies $`A\le B`$, we get $`A\le B`$.

For intuition, in $`\mathbb R`$ we have $`A\le e^{l}< e^{l'}\le B`$. The strict inequality uses that $`\exp`$ is strictly increasing and $`l< l'`$. This gives $`A< B`$ as reals, hence in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L125-L125)

```lean
lemma nat_le_of_hasLogBound : A ≤ B := (D.nat_lt_of_hasLogBound e).le
```
