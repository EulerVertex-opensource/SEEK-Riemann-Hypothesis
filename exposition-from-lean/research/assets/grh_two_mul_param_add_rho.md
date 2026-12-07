---
type: lemma
title: "Exact division by two in the rho shift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "two_mul_paramAddRho"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "120-121"
  statement_hash: "42a3ec0f018e"
  proof_hash: "fe6ae62bb926"
---

## Statement

Let $`I`$ be a finite index set, let $`\varepsilon\colon I\to\mathbb Z^\times=\{-1,1\}`$, let $`l\colon I\to\mathbb Z`$, and let $`h\in\mathbb R`$. Suppose $`l`$ is injective, $`l(j)+|I|-1`$ is even for every $`j\in I`$, and $`2h\le |l(j)-l(k)|`$ whenever $`j,k\in I`$ satisfy $`\varepsilon(j)\ne\varepsilon(k)`$, with the integer entries viewed as real numbers in this inequality. For $`i\in I`$, let $`2\rho_\top(i)`$ be the signed count for the relation $`\top`$ admitting every pair, and $`(\lambda+\rho)(i)`$ the rounded shift:

```math
2\rho_\top(i)=\#\{j\in I:l(j)< l(i)\}-\#\{j\in I:l(i)< l(j)\},\qquad
(\lambda+\rho)(i)=\left\lfloor\frac{l(i)+2\rho_\top(i)}{2}\right\rfloor.
```

Here the cardinality difference is taken in $`\mathbb Z`$. Then for every $`i\in I`$,

```math
2(\lambda+\rho)(i)=l(i)+2\rho_\top(i).
```

## Proof

By injectivity of $`l`$, the two sets in $`2\rho_\top(i)`$ have sizes $`a`$ and $`b`$ with $`a+b=|I|-1`$, so $`l(i)+2\rho_\top(i)=l(i)+a-b`$ has the parity of $`l(i)+|I|-1`$, which is even. The floor of half an even integer is its exact half.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L120-L121)

```lean
lemma two_mul_paramAddRho : 2 * paramAddRho l i =
  l i + twoRho l ⊤ i := by grind [paramAddRho, card_lt_add_card_gt_add_one _ i]
```
