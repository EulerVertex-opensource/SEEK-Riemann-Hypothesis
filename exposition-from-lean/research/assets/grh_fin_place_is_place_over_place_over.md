---
type: lemma
title: "The chosen valuation subring of the algebraic closure lies over the given finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_is_place_over_2, grh_place_over]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "FinPlace.isPlaceOver_placeOver"
  module: "Lib.ClassField.Places.Places"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/Places.lean"
  lines: "90-93"
---

## Statement

Let $`K`$ be a number field equipped with an algebra structure over $`K`$ on the algebraic closure $`\Omega`$ of $`\mathbb{Q}`$, and let $`v`$ be a [finite place](../definitions/grh_fin_place.md) of $`K`$. Then the [chosen valuation subring](../definitions/grh_place_over.md) $`\mathrm{placeOver}(v)`$ of $`\Omega`$ [lies](../definitions/grh_is_place_over_2.md) over $`v`$.

## Proof

Since $`\mathrm{placeOver}(v)`$ is defined by Hilbert choice as a valuation subring of $`\Omega`$ lying over $`v`$, it suffices to show that such a valuation subring exists. Consider the valuation subring $`\mathcal{O}_{K,v} \subseteq K`$ associated to $`v`$ and the canonical ring homomorphism $`\mathcal{O}_{K,v} \to \Omega`$. By the standard existence theorem for extensions of valuation rings (Chevalley's extension theorem), there exists a valuation subring $`A \subseteq \Omega`$ dominating $`\mathcal{O}_{K,v}`$, meaning that $`\mathcal{O}_{K,v} \to A`$ is a local ring homomorphism. In particular, the prime ideal $`\mathfrak{p}_v`$ of $`\mathcal{O}_K`$ maps into the maximal ideal of $`\mathcal{O}_{K,v}`$ and hence into the maximal ideal of $`A`$, so $`\mathfrak{p}_v`$ is contained in the centre prime of $`A`$ on $`\mathcal{O}_K`$. Since $`\mathfrak{p}_v`$ is maximal in $`\mathcal{O}_K`$, equality holds and $`A`$ lies over $`v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/Places.lean#L90-L93)

```lean
lemma FinPlace.isPlaceOver_placeOver [Algebra K _root_.Ω] (v : FinPlace K) :
  IsPlaceOver (placeOver v) v := @epsilon_spec _
  (IsPlaceOver · _) ((exists_factor_valuationRing (algebraMap (v.valuationSubringAtPrime K) _)).imp
  fun _ ⟨_, ⟨h⟩⟩ ↦ .of_le_centrePrime fun _ ↦ (((maximalIdeal _).over_def _).le · <| h _ ·))
```
