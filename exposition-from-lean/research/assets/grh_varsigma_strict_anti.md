---
type: lemma
title: "Strict decrease of the row parameter at every infinite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_row_parameter, grh_parameters_2, grh_data_2, grh_data_w]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.varsigma_strictAnti"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "46-47"
  statement_hash: "d62d53e06b3e"
  proof_hash: "21a975481b07"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and every infinite place $`\tau\in\Phi=V_E^\infty`$ of the field $`E`$ of $`D`$, the function $`i\mapsto l^{\mathrm{row}}_\tau(i)`$ from $`\mathbb N`$ to $`\mathbb Z`$ is strictly decreasing, where $`l^{\mathrm{row}}_\tau`$ is the [row parameter](../definitions/grh_row_parameter.md). Thus for every $`i,j\in\mathbb N`$ with $`i< j`$, one has $`l^{\mathrm{row}}_\tau(j)< l^{\mathrm{row}}_\tau(i)`$.

## Proof

Fix $`P`$, $`D`$, and $`\tau`$. Write $`a_i=l^{\mathrm{row}}_\tau(i)`$ and $`k=\max(r+1-m,0)`$, where $`r`$ and $`m`$ are the corresponding entries of $`D`$. Let $`B_\tau`$ be the natural number $`b_1`$ if $`\tau\in\mathrm{Thick}`$ and $`b_2`$ otherwise. The definition of the [weight](../definitions/grh_data_w.md) gives $`w_j(\tau)=B_\tau+jh+h_2`$, with $`h=2h_2`$. Since $`h_2=r^8`$ and the requirements on $`D`$ give $`r=3^{e+1}`$ for some $`e\in\mathbb N`$, we have $`r\ge 1`$ and $`h=2r^8\ge 2r>r`$. Also $`k\le r+1`$ by its definition.

Expanding the definition of $`l^{\mathrm{row}}_\tau`$ and cancelling $`h_2`$ in the second branch gives

```math
a_i=\begin{cases}
\lfloor k/2\rfloor-1-i,& i+1< k,\\
-B_\tau-(i+2-k)h,& i+1\ge k.
\end{cases}
```

The values are computed in $`\mathbb Z`$. The index $`i+2-k`$ in the second branch is a truncated natural-number subtraction, and $`i+1\ge k`$ ensures that it equals the ordinary difference.

Since a sequence on $`\mathbb N`$ that decreases at every step is strictly decreasing, it suffices to fix $`i\in\mathbb N`$ and prove $`a_{i+1}< a_i`$. If $`i+2< k`$, both indices use the first branch, so $`a_{i+1}=a_i-1`$. If $`i+1\ge k`$, both indices use the second branch. The weight index increases by one, so $`a_{i+1}=a_i-h< a_i`$. In the remaining case, $`i+1< k\le i+2`$, hence $`k=i+2`$. The first branch gives $`a_i=\lfloor k/2\rfloor+1-k\ge 1-k\ge-r`$. The second branch at $`i+1`$ has weight index $`(i+1)+2-k=1`$, so $`a_{i+1}=-B_\tau-h\le-h<-r\le a_i`$. This proves the strict inequality for every consecutive pair, which gives the claim.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L46-L47)

```lean
lemma Data.varsigma_strictAnti τ :
  StrictAnti (D.rowParameter τ) := by grind [strictAnti_nat_of_succ_lt, rowParameter]
```
