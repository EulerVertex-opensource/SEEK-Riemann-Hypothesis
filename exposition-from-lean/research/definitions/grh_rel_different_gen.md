---
type: definition
title: "Cyclotomic derivative defining the relative different generator"
status: draft
depends_on: [grh_parameters_n1, grh_zeta_int, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.relDifferentGen"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "317-317"
  statement_hash: "3af8ba7f4b37"
  proof_hash: "9c62710247bb"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, set $`N_1=N_0\,3^{\ell(s)+5}2^s`$, where $`\ell(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge 1`$ and $`\ell(0)=0`$. Let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, let $`E`$ be the cyclotomic extension of $`K`$ of order $`N_1`$, and write $`\zeta`$ for the [chosen primitive](grh_zeta_int.md) $`N_1`$-th root of unity in $`E`$ regarded as an element of its ring of integers $`\mathcal O_E`$. We write $`\delta_{E/K}\in\mathcal O_E`$ for the element

```math
\delta_{E/K}=\Phi_{N_1}'(\zeta),
```

where $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial over $`\mathcal O_E`$ and the prime denotes its formal derivative in $`\mathcal O_E[X]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L317-L317)

```lean
/-- The integer P'(ζ) of E, P the N₁-th cyclotomic polynomial and ζ the chosen root; it
generates the different of E/K. -/
abbrev relDifferentGen P s := (cyclotomic (N₁ P s) _).derivative.eval (P.zetaInt s)
```
