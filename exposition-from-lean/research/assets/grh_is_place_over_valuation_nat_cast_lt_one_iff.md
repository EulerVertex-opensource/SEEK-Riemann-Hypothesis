---
type: lemma
title: "Valuation below one for natural numbers in a field extension and membership in the prime ideal of the underlying finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_place_over_2, grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsPlaceOver.valuation_natCast_lt_one_iff"
  module: "Lib.ClassField.Places.Places"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/Places.lean"
  lines: "73-73"
---

## Statement

Let $`K`$ be a field and let $`\Omega`$ be a field with a $`K`$-algebra structure. Let $`v`$ be a [finite place](../definitions/grh_fin_place.md) of $`K`$ and let $`A`$ be a valuation subring of $`\Omega`$ that [lies](../definitions/grh_is_place_over_2.md) over $`v`$. Then for every natural number $`n \in \mathbb{N}`$,
```math
v_A(n_\Omega) < 1 \iff n_{\mathcal{O}_K} \in \mathfrak{p}_v,
```
where $`n_\Omega`$ and $`n_{\mathcal{O}_K}`$ are the images of $`n`$ in $`\Omega`$ and in the ring of integers $`\mathcal{O}_K`$ of $`K`$, respectively, $`v_A`$ is the valuation of $`A`$, and $`\mathfrak{p}_v`$ is the prime ideal underlying $`v`$.

## Proof

Specialize the hypothesis that $`A`$ [lies](../definitions/grh_is_place_over_2.md) over $`v`$ at $`n_{\mathcal{O}_K}`$. The ring maps $`\mathcal{O}_K \to K \to \Omega`$ preserve natural-number casts, so the image used in the valuation is $`n_\Omega`$ and the membership condition is $`n_{\mathcal{O}_K} \in \mathfrak{p}_v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/Places.lean#L73-L73)

```lean
lemma valuation_natCast_lt_one_iff {n : ℕ} : A n < 1 ↔ ↑n ∈ v.1 := mod_cast h n
```
