---
type: lemma
title: "The idempotent of a finite set of places fixes the residue adele"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_residue_over_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idem_mul_residueOverN"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "41-41"
  statement_hash: "11facf34edcb"
  proof_hash: "0c8e983b0220"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of a complex embedding inducing each infinite place. Let $`P`$ be a finite set of finite places of $`E`$, and let $`N`$ be a prime natural number. For every function $`y\colon P\to\mathbb Z/N\mathbb Z`$, let $`a(y)`$ be the [finite adele](../definitions/grh_residue_over_n.md) whose $`w`$-component is $`\widetilde y_w/N`$ in the completion $`E_w`$ for $`w\in P`$ and $`0`$ for $`w\notin P`$. Here $`\widetilde y_w`$ is the least nonnegative representative of $`y(w)`$, and the division takes place in $`E_w`$ after mapping the numerator and denominator into that field. Let $`e_P`$ be the finite adele with component $`1`$ at every place of $`P`$ and $`0`$ elsewhere. Then in the finite adele ring $`\mathbb A_{E,f}`$,
```math
e_P\,a(y)=a(y).
```

## Proof

Multiplication in the finite adele ring is coordinatewise, and finite adeles are equal if their components agree at every finite place. Fix a finite place $`w`$. If $`w\in P`$, then $`(e_P)_w=1`$ by definition, so $`(e_P\,a(y))_w=1\cdot a(y)_w=a(y)_w`$. If $`w\notin P`$, then $`(e_P)_w=0`$ by definition, and $`a(y)_w=0`$ because $`a(y)`$ is constructed using the extension by zero $`s_P`$. Thus $`(e_P\,a(y))_w=0\cdot 0=0=a(y)_w`$. The components agree at every finite place, proving the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L41-L41)

```lean
lemma idem_mul_residueOverN : idem P * residueOverN y = residueOverN y := by aesop
```
