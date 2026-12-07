---
type: definition
title: "Infinite places of the cyclotomic extension"
status: draft
depends_on: [grh_parameters_e, grh_parameters_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.Φ"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "83-83"
  statement_hash: "498f6da5ab3e"
  proof_hash: "4ae359c86ccc"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md) of $`s`$. Let $`E=K(\zeta_{N_1})`$ be the [cyclotomic extension](grh_parameters_e.md) of $`K`$. We write $`\Phi=\Phi(P,s)`$ for the set of infinite places of $`E`$:

```math
\Phi(P,s)=V_E^\infty.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L83-L83)

```lean
/-- The infinite places of the field E = K(ζ) of exponent s; they carry the group structure of
Gal(E/K) (`Parameters.galOfPlace`). -/
protected abbrev Φ := InfinitePlace (P.E s)
```
