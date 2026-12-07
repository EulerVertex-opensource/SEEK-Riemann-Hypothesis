---
type: definition
title: "Finite adeles integral away from a finite set of places"
status: draft
depends_on: [grh_loc_int_2, grh_fin_place, grh_af]
uses_definitions: [grh_loc_int_2, grh_af]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "integralOff"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "24-24"
  statement_hash: "8751708adc9c"
  proof_hash: "2c3b7ac1ec4d"
---

## Statement

Let $`\mathcal I_S`$ denote the subring of the finite adele ring of $`E`$ consisting of finite adeles that are integral at every finite place outside $`S`$.

**Scope and conventions.** $`E`$ is a number field, $`S`$ is a finite set of [finite places](./grh_fin_place.md) of $`E`$, and $`\mu\in\mathbb N`$ is a variable that does not occur in the definition. For a finite place $`w`$, $`E_w`$ is the completion of $`E`$ at $`w`$ and $`\mathcal O_w\subseteq E_w`$ is its [ring of integers](./grh_loc_int_2.md). The [finite adele ring](./grh_af.md) is $`\mathbb A_{E,f}`$. The map $`\mathrm{ev}_w:\mathbb A_{E,f}\to E_w`$ is the ring homomorphism that evaluates the $`w`$-th coordinate.

**Definition.**

```math
\mathcal I_S=\bigcap_{w\notin S}\mathrm{ev}_w^{-1}(\mathcal O_w)=\{x=(x_v)_v\in\mathbb A_{E,f}: x_w\in\mathcal O_w\text{ for all finite places }w\notin S\}
```

The infimum $`\bigwedge`$ in the complete lattice of subrings of $`\mathbb A_{E,f}`$ is this intersection. Each inverse image of $`\mathcal O_w`$ under $`\mathrm{ev}_w`$ is a subring. For $`S=\emptyset`$ the result is the ring of finite adeles that are integral at every finite place, namely $`\prod_w\mathcal O_w`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L24-L24)

```lean
noncomputable def integralOff := ⨅ w ∉ S, (LocInt w).1.comap (evalAt w)
```
