---
type: lemma
title: "Definiteness of the vacuum model pairing"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_model_inner]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.eq_zero_of_modelInner_self"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "156-158"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, and let $`\mu`$ be a measure on $`W`$. Let $`H`$ be a [Heisenberg datum](../definitions/grh_heisenberg_2.md) on $`W`$ and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. For every $`v`$ in the [reproducing model](../definitions/grh_is_vacuum_model.md) $`M=\mathcal S(H)`$ associated with $`e`$, if the [model pairing](../definitions/grh_model_inner.md) satisfies $`\langle v,v\rangle_H=0`$, then $`v=0`$.

## Proof

By the [definition of the model pairing](../definitions/grh_model_inner.md), $`\langle v,v\rangle_H=\int_W |v(x)|^2\,d\mu(x)`$. The squared modulus is nonnegative and is integrable by the [pointwise bound for the vacuum model](grh_norm_apply_le.md) and the integrability of the model function. Since the integrand is nonnegative and has integral zero, it follows that $`|v(x)|^2=0`$ for $`\mu`$-almost every $`x`$. Thus $`|v(x)|=0`$ for $`\mu`$-almost every $`x`$. By definition, the model norm is $`\|v\|_M=\int_W |v(x)|\,d\mu(x)=0`$. Since the model norm is zero, $`v=0`$ as a model function.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L156-L158)

```lean
omit [μ.IsAddHaarMeasure] in
lemma eq_zero_of_modelInner_self {v} (h : he.modelInner v v = 0) : v = 0 :=
  norm_eq_zero.1 (by simp_all [↓modelInner_self, norm_eq, integral_eq_zero_iff_of_nonneg, Pi.le_def,
  integrable_norm_sq, v.2.1, Filter.EventuallyEq])
```
