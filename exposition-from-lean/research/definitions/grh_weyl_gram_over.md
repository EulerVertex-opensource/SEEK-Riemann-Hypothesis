---
type: definition
title: "Weyl’s Gram Matrix over a Commutative Ring"
status: draft
depends_on: [grh_weyl_gram, grh_std_tableau, grh_is_std_tableau_set, grh_weyl_kernel, grh_nabla_combination]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylGramOver"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "218-218"
  statement_hash: "12e95756a0f4"
  proof_hash: "c7ea87ef9954"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ be a finite row set and $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ give the column multiplicities. Put $`r_\tau=|n_\tau|`$. Both the rows and the columns are indexed by the same set $`I=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n_\tau,r_\tau,\kappa_\tau)`$ of families of [chosen standard tableaux](grh_std_tableau.md). Each factor consists of the fillings that belong to the set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with those parameters.

Write $`G\in\mathrm{Mat}_{I\times I}(\mathbb Z)`$ for the [Weyl Gram matrix](grh_weyl_gram.md) $`G_{n,\kappa}`$ and let $`\iota_R\colon\mathbb Z\to R`$ be the canonical map. The definition is the entrywise map; we write the resulting matrix over $`R`$ again as $`G_{n,\kappa}\in\mathrm{Mat}_{I\times I}(R)`$:

```math
\bigl(G_{n,\kappa}\bigr)_{ij}=\iota_R(G_{ij})\qquad(i,j\in I).
```

In the definition of $`G`$, put $`S=(\coprod_{\tau\in\Phi}n_\tau)\times\mathbb N`$ and $`P=\mathbb Z[Y_s\mid s\in S]`$. Let $`K=f^+_\kappa(Y^{\mathsf T}X)\in P[X_s\mid s\in S]`$ be the [Weyl kernel](grh_weyl_kernel.md), with the formal variables $`Y_s`$ as its input array. For a coefficient ring $`A`$, write $`C_A`$ for the [linear combination of the indexed products of minors](grh_nabla_combination.md) over $`A`$, the map from $`I`$-indexed coordinates to the linear combination of the corresponding minor products. Let $`s_A`$ be a chosen section of $`C_A`$. The integer entry used above is

```math
G_{ij}=\Bigl[s_{\mathbb Z}\bigl((s_P(K))(i)\bigr)\Bigr](j).
```

Each section $`s_A`$ selects a preimage when one exists and uses an arbitrary value otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L218-L218)

```lean
/-- The integer Gram matrix `weylGram` of Weyl's lattice for the ranks n and column counts κ,
with its entries mapped to the ring R. -/
abbrev weylGramOver {κ} := (weylGram n κ).map (@Int.cast R _)
```
