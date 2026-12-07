---
type: lemma
title: "Positivity of the class sum of the constant one function"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_sum, grh_has_finite_type]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "classSum_one_pos"
  module: "Lib.Adelic.Hecke.ClassMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/ClassMean.lean"
  lines: "146-146"
---

## Statement

Let $`G`$ be a group equipped with a topology, and let $`\Gamma, K \le G`$ be subgroups such that $`(\Gamma, K)`$ is of [finite type](../definitions/grh_has_finite_type.md). Then the real-valued [class sum](../definitions/grh_class_sum.md) of the constant function $`1`$ is strictly positive: $`\mathrm{classSum}(\Gamma, K, 1) > 0`$.

## Proof

By definition, $`\mathrm{classSum}(\Gamma, K, 1) = \sum_{c \in \Gamma \backslash G / K} |\mathrm{Aut}(c)|^{-1}`$, where for each $`c`$ we fix a representative $`g_c\in G`$ and write $`\mathrm{Aut}(c)=\Gamma\cap g_c K g_c^{-1}`$ for the stabilizer of $`g_c K`$ under left multiplication by $`\Gamma`$. The set of double cosets is nonempty (containing the identity double coset $`\Gamma 1 K`$), and by the [finite-type hypothesis](../definitions/grh_has_finite_type.md) every stabilizer $`\mathrm{Aut}(c)`$ is finite (hence has positive cardinality), so the sum of positive terms is strictly positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/ClassMean.lean#L146-L146)

```lean
lemma classSum_one_pos : (0 : ℝ) < classSum Γ K 1 := by simp; positivity
```
