---
type: definition
title: "Finite places dividing the level and distinguished primes"
status: draft
depends_on: [grh_data_e, grh_g_prod, grh_data_n_2, grh_the_prime]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "badPlaces"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "32-32"
  statement_hash: "b249b33e10f8"
  proof_hash: "9a73a76d87bf"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters, $`D`$ admissible data for $`P`$, and $`\ell`$ a natural prime, [the fixed prime](grh_the_prime.md). We write $`\mathrm{Bad}=\mathrm{Bad}(D,\ell)`$ for the finite set of finite places of the [CM field](grh_data_e.md) $`E`$ of $`D`$ whose prime ideals contain the natural number $`\ell gN`$, viewed in the ring of integers of $`E`$, where $`g=g_0g_1`$ is the [product of the two primes](grh_g_prod.md) of $`D`$ and $`N`$ is the [chosen prime level](grh_data_n_2.md).
```math
\mathrm{Bad}(D,\ell)
:=\bigl\{v\in\Sigma_f(E):
\bigl(\ell\,(g_0g_1N)\bigr)\,1_{\mathcal O_E}\in\mathfrak p_v\bigr\}.
```
Here $`E`$ is the field attached to $`P`$ at the tower exponent of $`D`$, and $`N`$ is the natural number selected in the definition of the [chosen prime level](./grh_data_n_2.md). The set $`\Sigma_f(E)`$ of finite places is the set of nonzero prime ideals of $`\mathcal O_E`$, and $`\mathfrak p_v`$ denotes the ideal underlying $`v`$. The set is finite by the finiteness of the finite places containing a nonzero natural number; as a finite set it has exactly the displayed membership condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L32-L32)

```lean
noncomputable def badPlaces := (finite_natCast_mem (K := D.E) (ℓ * (D.gProd * D.N))).toFinset
```
