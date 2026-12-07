---
type: lemma
title: "Counting row indices in a half-open interval of basis numbers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_basis_number, grh_row_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_filter_basisNumber"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "42-44"
  statement_hash: "f671bd56bf8b"
  proof_hash: "6c5c280bf92b"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`I_Y`$ for its finite [row index set](../definitions/grh_row_index.md), $`r\in\mathbb N`$ for its row rank, and $`\beta`$ for the [chosen bijection](../definitions/grh_basis_number.md) from $`I_Y`$ to $`\{0,\dots,r-1\}`$. Let $`q`$ be a predicate on $`I_Y`$ and let $`a,b\in\mathbb N`$. Assume that for every $`x\in I_Y`$, $`q(x)`$ holds if and only if $`\beta(x)`$ lies in $`[a,b)`$, and assume $`b\le r`$. Then
```math
\bigl|\{x\in I_Y:q(x)\}\bigr|=\max\{b-a,0\},
```
where the right-hand side is natural-number subtraction truncated at zero.

## Proof

Let $`S=\{x\in I_Y:q(x)\}`$ and $`I=\{n\in\mathbb N:a\le n< b\}`$. Sending $`x\in S`$ to $`\beta(x)`$ gives a map into $`I`$ by the hypothesis on $`q`$. This map is injective because $`\beta`$ is injective. For any $`n\in I`$, we have $`n< b\le r`$, so $`n\in\{0,\dots,r-1\}`$. Its inverse image under $`\beta`$ belongs to $`S`$ by the reverse implication in the hypothesis on $`q`$. Thus the map is surjective as well, and $`|S|=|I|`$.

If $`b\le a`$, then $`I`$ is empty and the truncated difference is zero. If $`a< b`$, addition of $`a`$ gives a bijection from $`\{k\in\mathbb N:k< b-a\}`$ to $`I`$, with inverse $`n\mapsto n-a`$, since $`n\ge a`$ for every $`n\in I`$. Hence $`|I|=b-a`$ in this case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L42-L44)

```lean
lemma Data.card_filter_basisNumber {q} [DecidablePred q] a b (hq : ∀ x, q x ↔
  ↑(D.basisNumber x) ∈ Ico a b) (h : b ≤ D.r) :
  #{x | q x} = b - a := by rw [← Nat.card_Ico, card_equiv D.basisNumber _, card_attachFin] <;> grind
```
