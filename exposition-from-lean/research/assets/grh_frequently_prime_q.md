---
type: lemma
title: "Infinitely many finite places have prime absolute norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "frequently_prime_q"
  module: "Lib.ClassField.HeckeL.EulerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/EulerProduct.lean"
  lines: "274-275"
---

## Statement

Let $`K`$ be a number field. There are infinitely many [finite places](../definitions/grh_fin_place.md) $`w`$ of $`K`$ (frequently along the cofinite filter) whose absolute norm $`q_w = \mathrm{N}(w)`$ is a prime number.

## Proof

For real $`s > 1`$, taking logarithms in the Euler product of the Dedekind zeta function $`\zeta_K(s) = \prod_w (1 - q_w^{-s})^{-1}`$ yields
```math
\log \zeta_K(s) = \sum_w \sum_{m \ge 1} \frac{q_w^{-ms}}{m}.
```
Above each rational prime $`p`$, there are at most $`[K : \mathbb{Q}]`$ finite places $`w`$ of $`K`$, and each has $`q_w = p^{f_w}`$ for some residue degree $`f_w \ge 1`$, with $`q_w`$ prime if and only if $`f_w = 1`$. For $`s > 1`$:

- the terms with $`m \ge 2`$ satisfy $`q_w^{-ms}/m \le p^{-m}`$, so their total sum is uniformly bounded by $`[K : \mathbb{Q}] \sum_p \sum_{m \ge 2} p^{-m} = [K : \mathbb{Q}] \sum_p \frac{p^{-2}}{1 - p^{-1}} < \infty`$;
- the terms with $`m = 1`$ and $`f_w \ge 2`$ satisfy $`q_w^{-s} = p^{-f_w s} \le p^{-2}`$, so their total sum is uniformly bounded by $`[K : \mathbb{Q}] \sum_p p^{-2} < \infty`$.

Since $`\zeta_K(s)`$ has a simple pole at $`s = 1`$, we have $`\log \zeta_K(s) = -\log(s - 1) + O(1)`$ as $`s \downarrow 1`$. Subtracting the two uniformly bounded sums gives
```math
\sum_{w:\,q_w\,\text{prime}} q_w^{-s} = -\log(s - 1) + O(1) \qquad (s \downarrow 1).
```
As $`s \downarrow 1`$, the right-hand side diverges to $`+\infty`$. If only finitely many finite places $`w`$ had prime norm $`q_w`$, the left-hand side would remain bounded as $`s \downarrow 1`$, a contradiction. Therefore infinitely many finite places of $`K`$ have prime absolute norm.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/EulerProduct.lean#L274-L275)

```lean
lemma frequently_prime_q : ∃ᶠ w : FinPlace K in cofinite, w.q.Prime :=
  ((hasPrimeDensity_const 1).re_le_re (hasPrimeDensity_const 0) <| ·.mp (by simp)).mt (by simp)
```
