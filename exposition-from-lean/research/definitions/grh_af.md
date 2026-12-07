---
type: definition
title: "Finite adele ring of a number field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "𝔸f"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "35-35"
  statement_hash: "aeb23022a4ac"
  proof_hash: "19e90e3f7c84"
---

## Statement

For a number field $`E`$, $`\mathbb{A}_f(E)`$ denotes the finite adele ring of $`E`$ relative to its ring of integers $`\mathcal{O}_E`$.

For each finite place $`w`$ of $`E`$ (a nonzero prime ideal of $`\mathcal O_E`$), let $`E_w`$ be the completion of $`E`$ at $`w`$ and $`\mathcal O_w`$ its valuation ring. The finite adele ring is the restricted product

```math
\mathbb A_f(E)=\prod\nolimits'_w(E_w,\mathcal O_w).
```

Its elements are tuples $`(a_w)_w`$ with $`a_w\in E_w`$ for every $`w`$ and $`a_w\in\mathcal O_w`$ for all but finitely many $`w`$. Addition and multiplication are componentwise. A basis for the restricted-product topology consists of the sets

```math
\prod_{w\in S}U_w \times \prod_{w\notin S}\mathcal O_w,
```

where $`S`$ is a finite set of finite places and each $`U_w`$ is open in $`E_w`$. The diagonal map sends $`a\in E`$ to the tuple of its images in the completions $`E_w`$.

An adele is a unit exactly when $`a_w\ne 0`$ for every $`w`$ and $`a_w\in\mathcal O_w^\times`$ for all but finitely many $`w`$. The unit group carries the restricted-product topology of $`\prod'_w(E_w^\times,\mathcal O_w^\times)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L35-L35)

```lean
abbrev 𝔸f (E : Type*) [Field E] [NumberField E] := FiniteAdeleRing (𝓞 E) E
```
