---
type: lemma
title: "The residue field at a chosen place has order equal to the level prime"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.card_resField_eq_levelPrime"
  module: "New.Filling.LatticeChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LatticeChart.lean"
  lines: "77-78"
  statement_hash: "0a1e2ae37166"
  proof_hash: "23391a9ccf41"
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md) and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, with chosen sets of places $`\mathcal P_i`$ and level primes $`g_i`$. For every $`i\in\{0,1\}`$ and every finite place $`w\in \mathcal P_i`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$. Then

```math
\#k_w=g_i.
```

Here $`\#k_w`$ denotes the number of elements of $`k_w`$, with the convention that it is zero if $`k_w`$ is infinite.

## Proof

Fix $`i`$ and $`w`$ as in the statement. Let $`q(w)`$ be the absolute norm of the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w`$. Since $`E`$ is a number field, the cardinality of the residue field at a finite place gives $`\#k_w=q(w)`$. Since $`w\in\mathcal P_i`$, the defining requirements of the filling datum give $`q(w)=g_i`$. Combining the equalities proves the claim. The right-hand side $`g_i`$ is prime by the defining requirements of the filling datum, so it is nonzero and $`k_w`$ is finite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LatticeChart.lean#L77-L78)

```lean
lemma card_resField_eq_levelPrime i (w : S.chosenPlaces i) : .card (ResField w.1) =
  S.levelPrime i := by grind [card_ResField, chosenPlaces_q]
```
