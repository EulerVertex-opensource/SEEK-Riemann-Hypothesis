---
type: lemma
title: "Block sum of standard adelic form matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdForm_sum"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "163-163"
  statement_hash: "8c10d891a940"
  proof_hash: "397f3bd36832"
---

## Statement

Let $`E`$ be a number field, let $`m`$ and $`n`$ be arbitrary index sets, and let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$. Put $`\mathbb A_E=(\prod_{v\in V_E^\infty}\mathbb C)\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$. For a map $`r:I\to\mathbb Z^\times`$, let $`J_{r,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the $`I\times I`$ diagonal matrix over $`\mathbb A_E`$ with diagonal entry $`((r(i))_v,1)`$ at $`i`$. Here $`(r(i))_v`$ is the constant family of complex values obtained from the integer unit $`r(i)`$, and $`1`$ is the unit of $`\mathbb A_{E,f}`$. On the disjoint union $`n\sqcup m`$, let $`s\sqcup t`$ restrict to $`s`$ on the left and $`t`$ on the right. Then, with rows and columns indexed by $`n\sqcup m`$ in that block order,
```math
\begin{pmatrix}
J_{s,\mathbb A} & 0 \\
0 & J_{t,\mathbb A}
\end{pmatrix}
=J_{s\sqcup t,\mathbb A}.
```

## Proof

Both sides are diagonal matrices over $`\mathbb A_E`$ with the same diagonal entries, $`((s(i))_v,1)`$ on the left summand and $`((t(j))_v,1)`$ on the right summand. The off-diagonal blocks vanish on both sides because the two injections are injective with disjoint images.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L163-L163)

```lean
lemma stdForm_sum : fromBlocks (stdForm E s) 0 0 (stdForm E t) = stdForm E (s ⊕ᵥ t) := by simp
```
