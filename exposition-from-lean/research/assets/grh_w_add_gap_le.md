---
type: lemma
title: "Lower bound for the gap between weights at a fixed infinite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_w, grh_data_h, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.w_add_gap_le"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "108-109"
  statement_hash: "59a74797529d"
  proof_hash: "145978453865"
---

## Statement

For every [parameter tuple](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, every infinite place $`\tau\in\Phi`$ of the CM field $`E`$ of $`D`$, and all $`a,b\in\mathbb N`$ with $`a< b`$, one has
```math
w_a(\tau)+k h\le w_b(\tau),\qquad
k=\begin{cases}
2,&a+1< b,\\
1,&a+1=b,
\end{cases}
```
where $`w_j(\tau)`$ is the [weight](../definitions/grh_data_w.md) at $`\tau`$ and $`h`$ is the [gap](../definitions/grh_data_h.md) of $`D`$. The weights and the gap are natural numbers.

## Proof

Fix $`P`$, $`D`$, $`\tau`$, $`a`$, and $`b`$ as in the statement. Let $`c_\tau=b_1`$ if $`\tau\in\mathrm{Thick}`$, the set of thick places of $`D`$, and let $`c_\tau=b_2`$ otherwise. By the definition of the weight, for every $`j\in\mathbb N`$,
```math
w_j(\tau)=c_\tau+jh+h_2,
```
where $`h_2`$ is the half-gap of $`D`$. Since $`a< b`$ in $`\mathbb N`$, we have $`a+1\le b`$. If $`a+1< b`$, then $`a+2\le b`$ and $`k=2`$. If $`a+1=b`$, then $`a+k=b`$ because $`k=1`$. Thus $`a+k\le b`$ in both cases. Multiplication by the natural number $`h`$ preserves this inequality. Rearranging,
```math
w_a(\tau)+kh
=c_\tau+(a+k)h+h_2
\le c_\tau+bh+h_2
=w_b(\tau).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L108-L109)

```lean
lemma w_add_gap_le a b (h : a < b) : D.w a τ + ite (a + 1 < b) 2 1 * D.h ≤ D.w b τ := by
  induction h <;> grind [w]
```
