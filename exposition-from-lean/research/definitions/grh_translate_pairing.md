---
type: definition
title: "Inner-product kernel for a left translate"
status: draft
depends_on: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "translatePairing"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "36-36"
  statement_hash: "4b7b7dee2307"
  proof_hash: "eb8564495439"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}`$ be a shape consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{\ast\}`$, let $`T`$ be an $`M\times M`$ matrix over $`A`$, and set $`B=[\varrho]\sqcup M\sqcup[\varrho]`$, where $`[\varrho]=\{i\in\mathbb N:i<\varrho\}`$. With the blocks in this order, the [split Gram matrix](grh_split_gram.md) and its unitary group are

```math
J_T=\begin{pmatrix}0&0&I_{\varrho}\\0&T&0\\I_{\varrho}&0&0\end{pmatrix},\qquad G=\{g\in\mathrm{GL}_{B}(A):g^{\mathrm H}J_Tg=J_T\},
```

where $`g^{\mathrm H}`$ denotes the transpose with the involution of $`A`$ applied entrywise. Let $`I`$ be a finite index set and let $`W,W'\colon G\to\mathbb C^I`$ be arbitrary functions, with $`\mathbb C^I`$ carrying its Euclidean inner product. For $`d\in G`$ we write $`\langle W,W'\rangle_d`$ for the complex-valued kernel on $`G\times G`$ given, for $`x,y\in G`$, by

```math
\langle W,W'\rangle_d(x,y)=\langle W(x),W'(dy)\rangle_{\mathbb C}=\sum_{i\in I}\overline{W(x)_i}\,W'(dy)_i.
```

Here $`dy`$ is multiplication in $`G`$ with $`d`$ on the left. The inner product is conjugate-linear in its first argument and linear in its second. If $`I`$ is empty, the sum is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LocalTheorem.lean#L36-L36)

```lean
/-- The kernel (x, y) ↦ ⟨W(x), W'(dy)⟩ pairing W with the left translate of W' by d. -/
@[simp] abbrev translatePairing d x y := ⟪W x, W' (d * y)⟫_ℂ
```
