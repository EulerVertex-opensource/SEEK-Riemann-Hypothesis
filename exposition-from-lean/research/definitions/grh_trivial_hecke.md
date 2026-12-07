---
type: definition
title: "Trivial Hecke polynomial: finite product of (1 - q^l X) for l from 0 to m-1"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "trivialHecke"
  module: "Lib.Adelic.Adeles.IdeleHilbert90"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/IdeleHilbert90.lean"
  lines: "28-28"
  statement_hash: "d78669fbcfab"
  proof_hash: "4f4bb2e0bac7"
---

## Statement

For natural numbers $`q`$ and $`m`$ and a complex number $`X`$, the trivial Hecke polynomial is the complex number $`\prod_{l=0}^{m-1}(1-q^{l}X)`$, the product over $`l\in\{0,1,\dots,m-1\}`$ of $`1-q^lX`$, where the natural-number power $`q^l`$ is viewed as a complex number. It is a function $`\mathbb N\times\mathbb N\times\mathbb C\to\mathbb C`$ of $`(q,m,X)`$. When $`m=0`$ the product is empty and the value is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/IdeleHilbert90.lean#L28-L28)

```lean
/-- For natural numbers q, m and a complex number X, the product of 1 − q^l·X over 0 ≤ l < m. -/
@[simp] noncomputable abbrev trivialHecke (q m : ℕ) (X : ℂ) := ∏ l ∈ range m, (1 - q ^ l * X)
```
