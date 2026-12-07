---
type: lemma
title: "The partial Hecke operator at zero equals the full Hecke operator"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_partial_hecke, grh_hecke_gl, grh_partial_cosets]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "partialHecke_zero_eq_heckeGL"
  module: "Lib.LocalGL.Iwahori.HeckeCounts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Iwahori/HeckeCounts.lean"
  lines: "94-95"
  statement_hash: "fe7e9431d7b1"
  proof_hash: "ac4f9403b3a4"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a finite place of $`E`$, and let $`E_w`$ be its completion at $`w`$. Let $`V`$ be a complex vector space. For every $`N,j\in\mathbb N`$ and every complex linear representation $`\rho`$ of $`G=\mathrm{GL}_N(E_w)`$ on $`V`$, fix any section $`s`$ of the quotient map $`G\to G/K_w`$, where $`K_w=\mathrm{GL}_N(\mathcal O_w)`$ and $`\mathcal O_w`$ is the valuation ring of $`E_w`$. Using $`s`$ for both sums, the [partial Hecke operator](../definitions/grh_partial_hecke.md) $`T^0_j`$ attached to $`\rho`$ and the [Hecke operator](../definitions/grh_hecke_gl.md) $`\rho(T_j)`$ are equal as complex linear endomorphisms of $`V`$:

```math
T^0_j=\rho(T_j).
```

## Proof

At $`r=0`$ no column index satisfies $`b<0`$, so the [partial Hecke locus](../definitions/grh_partial_cosets.md) $`P^0_j`$ has exactly the defining conditions of the basic Hecke locus $`D_j`$ for every $`j`$, including $`j>N`$. For each $`q\in G/K_w`$, both sums therefore have the same summand $`\mathbf 1_{D_j}(s(q))\,\rho(s(q))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Iwahori/HeckeCounts.lean#L94-L95)

```lean
/-- T⁰_j = T_j: with no condition on basis vectors (r = 0), the operator summing ρ over the
cosets of `partialCosets` is the j-th Hecke operator of GL_N(E_w). -/
lemma partialHecke_zero_eq_heckeGL : partialHecke ρ 0 j =
  heckeGL ρ j := by simp [partialHecke, partialCosets, heckeGL]
```
