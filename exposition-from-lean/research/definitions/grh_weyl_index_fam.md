---
type: definition
title: "Families of chosen standard tableaux"
status: draft
depends_on: [grh_std_tableau, grh_rank_at, grh_tableau, grh_is_std_tableau_set]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeylIndexFam"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "94-94"
  statement_hash: "e6b391d175a9"
  proof_hash: "615e6953462f"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a set, let $`n`$ assign a finite row set $`n_\tau`$ to each $`\tau\in\Phi`$, and let $`\kappa:\Phi\to(\mathbb N\to\mathbb N)`$. Write $`\mathrm{Fin}(q)=\{0,\ldots,q-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$.

For a row set $`A`$, a height bound $`N\in\mathbb N`$, and a column multiplicity function $`k:\mathbb N\to\mathbb N`$, the set of [tableaux](grh_tableau.md) is

```math
\mathcal T(A,N,k)=\prod_{h\in\mathrm{Fin}(N)}\bigl(\mathrm{Fin}(k(h))\to\mathrm{Fin}(h)\to A\bigr).
```

Thus $`T(h,j,a)`$ is the row label at position $`a`$ in column $`j`$ of height $`h`$, with unrestricted entries. Let $`S(A,N,k)`$ be the finite subset of $`\mathcal T(A,N,k)`$ chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) for $`(A,N,k)`$. This operator selects a finite subset satisfying the condition if one exists and gives an unspecified finite subset otherwise.

We write $`I_{n,\kappa}`$ for the set

```math
I_{n,\kappa}=\prod_{\tau\in\Phi}\left\{T\in\mathcal T\bigl(n_\tau,|n_\tau|,\kappa(\tau)\bigr)\ \middle|\ T\in S\bigl(n_\tau,|n_\tau|,\kappa(\tau)\bigr)\right\},
```

where $`|n_\tau|`$ is the [cardinality of the row set](grh_rank_at.md) at $`\tau`$. Each factor is the set $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa(\tau))`$ of [chosen standard tableaux](grh_std_tableau.md). An element assigns to each $`\tau`$ a filling that belongs to the corresponding chosen finite subset.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L94-L94)

```lean
/-- The type of families choosing, for each place τ, a filling in the chosen standard set with
rows n_τ, heights below |n_τ| and multiplicities κ_τ. -/
abbrev WeylIndexFam := ∀ τ, StdTableau (n τ) (rankAt n τ) (κ τ)
```
