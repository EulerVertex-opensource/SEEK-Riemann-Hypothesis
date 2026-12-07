---
type: definition
title: "The chosen primitive root of unity in the cyclotomic extension"
status: draft
depends_on: [grh_parameters_n1, grh_parameters_k, grh_parameters_e, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.ζ"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "142-142"
  statement_hash: "04336549e091"
  proof_hash: "286d2f997b2d"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, set

```math
N_1(s)=N_0\,3^{\lfloor\log_3 s\rfloor+5}\,2^s,
```

where $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is read as $`0`$ for $`s=0`$ by item 10 of the [total-function conventions](grh_formalization_conventions.md). The divisibility $`N_0\mid 2(d+1)`$ forces $`N_0>0`$, so $`N_1(s)>0`$ for every $`s`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=E(P,s)`$ be the [splitting field](grh_parameters_e.md) of the $`N_1(s)`$-th cyclotomic polynomial over $`K`$. Since $`N_1(s)>0`$ and $`E`$ is the $`N_1(s)`$-th cyclotomic extension of $`K`$, $`E`$ contains a root of unity of exact multiplicative order $`N_1(s)`$. For each $`(P,s)`$, choose one such root once and denote it by $`\zeta(P,s)`$. Then $`E=K(\zeta(P,s))`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L142-L142)

```lean
/-- A chosen primitive N₁-th root of unity ζ in E. -/
def ζ := zeta (P.N₁ s) P.K (P.E s)
```
