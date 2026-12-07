---
type: lemma
title: "Strict comparison of reals from an upper and a lower logarithmic bound"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2, grh_has_log_upper, grh_has_log_lower, grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lt_of_hasLogBound"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "117-117"
  statement_hash: "e7b8fb9d387a"
  proof_hash: "e44f2945c611"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ an [admissible datum](../definitions/grh_data_2.md) over $`P`$. Let $`F, G, l, l'`$ be real numbers. Assume that $`F`$ has the [logarithmic upper bound](../definitions/grh_has_log_upper.md) $`l`$, meaning $`|F|\le\exp(l)`$, and that $`G`$ has the [logarithmic lower bound](../definitions/grh_has_log_lower.md) $`l'`$, meaning $`\exp(l')\le G`$. Assume also $`l < l'`$; by default this hypothesis is obtained from the scale inequalities of $`D`$. Then $`F < G`$.

## Proof

Unfold the two properties. The logarithmic upper bound $`l`$ for $`F`$ is the [logarithmic bound](../definitions/grh_has_log_bound.md) of type true, whose requirement is $`|F|\le\exp(l)`$. The logarithmic lower bound $`l'`$ for $`G`$ is the logarithmic bound of type false, whose requirement is $`\exp(l')\le G`$. Since $`l < l'`$ and $`\exp`$ is strictly increasing on $`\mathbb R`$, $`\exp(l) < \exp(l')`$. Then $`F \le |F| \le \exp(l) < \exp(l') \le G`$, so $`F < G`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L117-L117)

```lean
protected lemma lt_of_hasLogBound : F < G := by grind [=_ exp_lt_exp]
```
