---
type: definition
title: "Root-string condition for P(dX) with cofactor dividing e"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HasRootString"
  module: "Lib.LocalGL.Tadic.ChainLemma"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Tadic/ChainLemma.lean"
  lines: "65-66"
  statement_hash: "f11dbd1275da"
  proof_hash: "7d2ea96ffa7e"
---

## Statement

**Description.** For polynomials $`P, e`$ over $`\mathbb{C}`$, scalars $`q, d \in \mathbb{C}`$ and $`t \in \mathbb{N}`$, we say that $`P`$ has the root string $`(q,d,t)`$ with cofactor dividing $`e`$ if $`P(dX)`$ is divisible by the string $`\prod_{i< t}(X-q^i)`$, with a cofactor that divides $`e`$.

**Types and conventions.** $`P, e \in \mathbb{C}[X]`$, $`d \in \mathbb{C}`$, $`q \in \mathbb{C}`$, and $`t \in \mathbb{N}`$. Here $`P(dX)`$ is the composition of $`P`$ with the linear polynomial $`dX`$, $`q^i`$ is the natural-number power, $`i`$ ranges over $`\{0,\dots,t-1\}`$, and $`\mid`$ is divisibility in $`\mathbb{C}[X]`$.

**Definition.** $`P`$ has the root string $`(q,d,t)`$ with cofactor dividing $`e`$ exactly when

```math
\exists\, S \in \mathbb{C}[X],\ \ P(dX)=\Big(\prod_{i=0}^{t-1}\big(X-q^{i}\big)\Big)\cdot S \ \wedge\ S \mid e .
```

The quantifier order is: $`S`$ is existential, and $`P, e, q, d, t`$ are fixed parameters. For $`t=0`$ the product is $`1`$, so the condition reads $`P(dX)\mid e`$. If $`e=0`$, the condition $`S\mid e`$ always holds.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Tadic/ChainLemma.lean#L65-L66)

```lean
def HasRootString (P e : ℂ[X]) q d t := ∃ S, P.comp (C d * X) =
  (∏ i ∈ range t, (X - C (q ^ i))) * S ∧ S ∣ e
```
