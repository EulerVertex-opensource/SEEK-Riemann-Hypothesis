---
type: definition
title: "The finite idele given by the diagonal image of the level element g"
status: draft
depends_on: [grh_filling_g, grh_cm_type_2, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.gIdele"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "387-387"
  statement_hash: "d822b970db15"
  proof_hash: "ab6fa241bb25"
uses_definitions: [grh_af]
---

## Statement

The finite idele $`g`$ of a filling datum is the unit of the finite adele ring of $`E`$ obtained by embedding the nonzero element $`g`$ of $`E`$ diagonally.

**Scope and conventions.** $`E`$ is a number field equipped with a [CM type](grh_cm_type_2.md), $`\mathfrak{s}`$ is a [shape](grh_shape_2.md), and $`S`$ is a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. $`\mathbb{A}_{E,f}`$ is the finite adele ring of $`E`$. $`g=g_0g_1`$ is the [product of the two level primes](grh_filling_g.md) of $`S`$, viewed as an element of $`E`$. It is nonzero, so it is a unit of $`E`$.

**Definition.** Let $`\iota:E\to\mathbb{A}_{E,f}`$ be the canonical ring homomorphism, and let $`\iota^\times:E^\times\to\mathbb{A}_{E,f}^\times`$ be the induced homomorphism of unit groups. The finite idele in question is

```math
\iota^{\times}(g)\in \mathbb{A}_{E,f}^{\times},
```

where $`g`$ is viewed as an element of $`E^\times`$. Its underlying finite adele is $`\iota(g)`$, the principal (diagonal) finite adele of $`g`$. Since the structure map is not written, we denote this finite idele again by $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L387-L387)

```lean
def gIdele : (𝔸f E)ˣ := .map (algebraMap E _).1 (.mk0 S.g (by simp))
```
