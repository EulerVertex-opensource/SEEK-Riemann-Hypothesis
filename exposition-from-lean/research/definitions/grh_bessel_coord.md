---
type: definition
title: "Bessel coordinate tuples at the infinite places"
status: draft
depends_on: [grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.BesselCoord"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "95-95"
  statement_hash: "517c42fe0f1d"
  proof_hash: "0aeac1848771"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`v`$, with a chosen complex embedding inducing $`v`$. Fix a shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$ is the number of hyperbolic planes, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) for $`E`$ and $`\mathfrak{s}`$.

Write $`V_E^\infty`$ for the set of infinite places of $`E`$. For each $`v\in V_E^\infty`$, let $`I_v`$ be the finite nonempty coordinate index set of the local Bessel system $`S_v`$. We write

```math
I_S=\prod_{v\in V_E^\infty} I_v.
```

An element is a family $`(i_v)_{v\in V_E^\infty}`$ with $`i_v\in I_v`$ for every infinite place $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L95-L95)

```lean
/-- The set of tuples choosing, for each infinite place v, one coordinate index of the Bessel
system at v. -/
abbrev BesselCoord := ∀ v, (S.besselSys v).I
```
