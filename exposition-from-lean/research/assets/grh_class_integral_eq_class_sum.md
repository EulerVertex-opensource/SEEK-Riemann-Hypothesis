---
type: lemma
title: "The class integral equals the class sum at a right-invariant level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_class_integral, grh_class_sum]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "classIntegral_eq_classSum"
  module: "Lib.Adelic.Hecke.ClassMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Hecke/ClassMean.lean"
  lines: "86-87"
---

## Statement

Let $`G`$ be a group, let $`\Gamma, K \le G`$ be subgroups, and let $`f \colon G \to W`$ be a function valued in a $`\mathbb{Q}`$-vector space $`W`$ whose right stabilizer contains $`K`$ ($`K \le \mathrm{rightStab}(f)`$). Define the [class integral](../definitions/grh_class_integral.md) of $`f`$ as $`\mathrm{classIntegral}(\Gamma, K, f) = [K : H]^{-1} \cdot \mathrm{classSum}(\Gamma, H, f)`$, where $`H = \mathrm{rightStab}(f) \cap K`$ and the same double-coset representative system is used as in the [class sum](../definitions/grh_class_sum.md) $`\mathrm{classSum}(\Gamma, H, f)`$. Then

```math
\mathrm{classIntegral}(\Gamma, K, f) = \mathrm{classSum}(\Gamma, K, f).
```

## Proof

By definition, $`\mathrm{classIntegral}(\Gamma, K, f) = [K : H]^{-1} \cdot \mathrm{classSum}(\Gamma, H, f)`$ with $`H = \mathrm{rightStab}(f) \cap K`$ and the representative system of $`\mathrm{classSum}(\Gamma, H, f)`$. Since $`K \le \mathrm{rightStab}(f)`$, we have $`H = \mathrm{rightStab}(f) \cap K = K`$ and relative index $`[K : K] = 1`$, so $`[K : H]^{-1} = 1`$ and $`\mathrm{classIntegral}(\Gamma, K, f) = \mathrm{classSum}(\Gamma, K, f)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Hecke/ClassMean.lean#L86-L87)

```lean
lemma classIntegral_eq_classSum : classIntegral Γ K f =
  classSum Γ K f := by simp [relIndex_eq_one.2 hK, inf_eq_right.2 hK]
```
