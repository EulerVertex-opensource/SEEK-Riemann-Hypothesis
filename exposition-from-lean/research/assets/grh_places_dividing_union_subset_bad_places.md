---
type: lemma
title: "Finite places above ℓ, g₀, or g₁ are bad places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_places_above_g, grh_bad_places, grh_g_prod, grh_parameters_2, grh_data_2, grh_places_dividing]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "placesDividing_union_subset_badPlaces"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "34-36"
  statement_hash: "f005c39ca952"
  proof_hash: "16156948c513"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\ell`$ be a prime natural number. Let $`E=E(P,s)`$ be the CM field of $`D`$ at its exponent $`s`$, write $`g_0,g_1`$ for the two level primes of $`D`$, and let $`N`$ be the chosen level of $`D`$. For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its corresponding nonzero prime ideal of the ring of integers $`\mathcal O_E`$. If the image of $`\ell`$ or of at least one $`g_i`$ in $`\mathcal O_E`$ lies in $`\mathfrak p_w`$, then $`w`$ belongs to $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$, the [finite set of places](../definitions/grh_bad_places.md) whose prime ideals contain the image of $`\ell((g_0g_1)N)`$.

## Proof

Write $`\iota:\mathbb N\to\mathcal O_E`$ for the natural-number cast. By the definitions of the set $`\{w\mid\ell\}`$ of places dividing $`\ell`$ and the set $`\mathcal P_{g_0g_1}`$ of [places above](../definitions/grh_places_above_g.md) $`g_0`$ or $`g_1`$, membership in their union means that at least one of $`\iota(\ell)`$, $`\iota(g_0)`$, and $`\iota(g_1)`$ lies in $`\mathfrak p_w`$, since the index set $`\{0,1\}`$ consists of $`0`$ and $`1`$.

By definition, $`\mathrm{Bad}`$ is the finite set of places provided by the finiteness of finite places containing a nonzero natural number, with the same membership condition. Thus $`w`$ belongs to $`\mathrm{Bad}`$ exactly when $`\iota(\ell((g_0g_1)N))`$ lies in $`\mathfrak p_w`$. Since the natural-number cast preserves multiplication, this element is $`\iota(\ell)((\iota(g_0)\iota(g_1))\iota(N))`$. For any two elements $`a,b`$ of $`\mathcal O_E`$, primality gives $`ab\in\mathfrak p_w`$ if and only if $`a\in\mathfrak p_w`$ or $`b\in\mathfrak p_w`$. Applying this equivalence successively to the three products shows that membership in $`\mathrm{Bad}`$ is equivalent to at least one of $`\iota(\ell)`$, $`\iota(g_0)`$, $`\iota(g_1)`$, and $`\iota(N)`$ lying in $`\mathfrak p_w`$. The hypothesis gives one of the first three alternatives.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L34-L36)

```lean
@[grind .] lemma placesDividing_union_subset_badPlaces w : w ∈ placesDividing _ ℓ ∪ placesAboveG D →
  w ∈ badPlaces D ℓ := by
  simp_all [badPlaces, placesAboveG, placesDividing, Data.gProd, w.2.mul_mem_iff_mem_or_mem, or_imp]
```
