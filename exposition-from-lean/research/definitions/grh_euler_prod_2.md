---
type: definition
title: "Euler product extended from the real interval $(1,\\infty)$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "eulerProd"
  module: "Lib.ClassField.HeckeL.EulerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/EulerProduct.lean"
  lines: "124-124"
  statement_hash: "99b90a8644db"
  proof_hash: "212c241a08ba"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`K`$ be a number field, let $`\Sigma_f`$ be its set of finite places, and let $`a\colon \Sigma_f\to\mathbb C`$ be any function. The finite places $`v`$ are the nonzero prime ideals of the ring of integers of $`K`$. Write $`q_v`$ for the absolute norm of $`v`$, equivalently the cardinality of its residue field. Define $`F_a\colon\mathbb R\to\mathbb C`$ by

```math
F_a(t)=\exp\!\left(-\sum_{v\in\Sigma_f}\log\!\left(1-a(v)q_v^{-t}\right)\right).
```

Here $`q_v`$ and $`-t`$ are viewed in $`\mathbb C`$ for complex exponentiation, $`\log`$ is the principal complex logarithm by item 4 of the [total-function conventions](grh_formalization_conventions.md), and the sum is the unconditional sum by item 17 of those conventions. We write $`L(a,s)`$ for the function of $`s`$ on all of $`\mathbb R`$ given by

```math
L(a,s)=
\begin{cases}
F_a(s), & \text{if } s>1 \text{ and } F_a \text{ is continuous at } s,\\
\lim_{t\downarrow 1} F_a(t), & \text{if } s=1 \text{ and this right-hand limit exists in }\mathbb C,
\end{cases}
```

and an unspecified complex value at every other $`s\in\mathbb R`$, chosen by item 21 of the [total-function conventions](grh_formalization_conventions.md). Specifically, at $`s>1`$ where $`F_a`$ is discontinuous and at $`s=1`$ when no finite right-hand limit exists, no limit witness exists in $`\mathbb C`$; for $`s<1`$, small neighborhoods of $`s`$ are disjoint from $`(1,\infty)`$, so the limit condition along $`(1,\infty)`$ is vacuous and determines no unique value. The definition imposes no summability, continuity, or limit-existence hypothesis on $`a`$; any application evaluating $`L(a,1)`$ as the right-hand limit must establish its existence.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/EulerProduct.lean#L124-L124)

```lean
/-- The Euler product exp(−∑_v log(1 − a_v q_v^{−s})) over the primes of K, a function of real s
> 1, extended to s = 1 by the limit from the right. -/
def eulerProd := extendFrom (.Ioi 1) fun s : ℝ ↦ (-∑' v, (1 + -(a v * v.q ^ (-s : ℂ))).log).exp
```
