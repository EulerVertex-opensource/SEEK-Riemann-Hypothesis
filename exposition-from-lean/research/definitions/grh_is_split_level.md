---
type: definition
title: "Split level at a finite set of places"
status: draft
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "25-29"
  statement_hash: "73ecb66524ee"
  proof_hash: "232d5397452a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Let $`P`$ be a finite set of finite places of $`E`$ and let $`N\in\mathbb N`$, with no primality assumption. Identify each finite place $`w`$ with its nonzero prime ideal $`\mathfrak p_w`$ in the ring of integers $`\mathcal O_E`$. Write $`\bar w`$ for the conjugate place, $`E_w`$ for the completion at $`w`$, $`v_w`$ for its multiplicatively written valuation, and $`q_w=|\mathcal O_E/\mathfrak p_w|`$ for its absolute norm.

We say that $`(P,N)`$ is a split level, or that $`P`$ is a split level of norm $`N`$, if the following four conditions hold.

- $`\bar w\notin P`$ for every $`w\in P`$.
- $`q_w=N`$ for every $`w\in P`$.
- $`v_w(N)=\mathrm{exp}(-1)`$ for every $`w\in P`$, with $`N`$ viewed in $`E_w`$. Here $`\mathrm{exp}(-1)`$ denotes the multiplicative value corresponding to additive exponent $`-1`$ in the value group of the valuation.
- For every finite place $`w`$ of $`E`$,

  $`\displaystyle N\in\mathfrak p_w \quad\Longleftrightarrow\quad w\in P\ \text{or}\ \bar w\in P,`$

  with $`N`$ viewed in $`\mathcal O_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L25-L29)

```lean
/-- P is disjoint from its conjugate, each w in P has norm N and uniformiser N, and the places
dividing N are exactly those of P ∪ P̄. -/
class IsSplitLevel (P : Finset (FinPlace E)) (N : outParam ℕ) where
  star_notMem : ∀ w ∈ P, star w ∉ P
  q_eq : ∀ w ∈ P, w.q = N
  protected v_natCast : ∀ w ∈ P, v (N : LocField w) = exp (-1)
  natCast_mem_iff w : ↑N ∈ w.1 ↔ w ∈ P ∨ star w ∈ P
```
