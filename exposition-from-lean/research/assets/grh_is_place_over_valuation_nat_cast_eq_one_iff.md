---
type: lemma
title: "Valuation of a natural number equals $1$ at a place over $v$ iff it avoids $v$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_is_place_over_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsPlaceOver.valuation_natCast_eq_one_iff"
  module: "Lib.ClassField.Places.Places"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/Places.lean"
  lines: "75-75"
---

## Statement

Let $`K \subset \Omega`$ be a field extension, $`v`$ a [finite place](../definitions/grh_fin_place.md) of $`K`$, and $`A`$ a valuation subring of $`\Omega`$ that [lies](../definitions/grh_is_place_over_2.md) over $`v`$. Write $`A.\mathrm{valuation}`$ for the valuation $`\nu_A`$ of $`A`$, and evaluate it at natural numbers via the canonical map $`\mathbb{N}\to\Omega`$. Write $`A.\mathrm{valuation}`$ for the valuation $`\nu_A`$ of $`A`$, and evaluate it at natural numbers via the canonical map $`\mathbb{N}\to\Omega`$. Then for every $`n \in \mathbb{N}`$,

```math
A.\mathrm{valuation}(n) = 1 \iff (n : \mathcal{O}_K) \notin v.
```

## Proof

Since $`n \in \mathbb{N}`$ lies in the valuation subring $`A`$, we always have $`A.\mathrm{valuation}(n) \le 1`$. Thus $`A.\mathrm{valuation}(n) = 1`$ holds if and only if $`\neg (A.\mathrm{valuation}(n) < 1)`$, which by the definition of $`A`$ [lying](../definitions/grh_is_place_over_2.md) over $`v`$ is equivalent to $`(n : \mathcal{O}_K) \notin v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/Places.lean#L75-L75)

```lean
lemma valuation_natCast_eq_one_iff {n : ℕ} : A n = 1 ↔ ↑n ∉ v.1 := by simp [← h n, le_antisymm_iff]
```
