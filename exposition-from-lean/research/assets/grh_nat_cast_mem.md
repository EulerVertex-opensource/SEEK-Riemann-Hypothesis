---
type: lemma
title: "The level belongs to every prime ideal in the split set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.natCast_mem"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "385-385"
  statement_hash: "ab8a82b8ac72"
  proof_hash: "f8779effda49"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Write $`\mathcal O_E`$ for its ring of integers, identify each finite place $`w`$ with its nonzero prime ideal $`\mathfrak p_w\subseteq\mathcal O_E`$, and write $`\bar w`$ for its conjugate under CM complex conjugation.

Let $`P`$ be a finite set of finite places and let $`N\in\mathbb N`$. Assume that $`(P,N)`$ is a [split level](../definitions/grh_is_split_level.md). This means that for every $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the absolute norm of $`\mathfrak p_w`$ is $`N`$, and the image of $`N`$ in the completion $`E_w`$ has multiplicative valuation $`\mathrm{exp}(-1)`$, where $`\mathrm{exp}`$ is the exponential notation for the multiplicative value group. It also means that for every finite place $`w`$,

```math
(N:\mathcal O_E)\in\mathfrak p_w\quad\Longleftrightarrow\quad w\in P\ \text{or}\ \bar w\in P.
```

Then for every finite place $`w`$ with $`w\in P`$, the image $`(N:\mathcal O_E)`$ of $`N`$ in $`\mathcal O_E`$ belongs to $`\mathfrak p_w`$.

## Proof

Fix a finite place $`w`$ and suppose $`w\in P`$. This gives the left disjunct of $`w\in P`$ or $`\bar w\in P`$. The reverse implication of the defining equivalence at $`w`$ therefore yields $`(N:\mathcal O_E)\in\mathfrak p_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L385-L385)

```lean
lemma natCast_mem : ∀ w ∈ P, ↑N ∈ w.1 := by simp_all [h.4]
```
