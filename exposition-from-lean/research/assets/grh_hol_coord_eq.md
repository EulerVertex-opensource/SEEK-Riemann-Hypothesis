---
type: lemma
title: "Coordinate formula for the holomorphic coordinate map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hol_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "holCoord_eq"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "40-41"
  statement_hash: "7727a928464d"
  proof_hash: "acfcd6e6d55d"
---

## Statement

Let $`\iota`$ be a finite index set. For every sign assignment $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and every vector $`x\colon\iota\to\mathbb C`$, the vector $`\zeta_\varepsilon(x)`$ [↗](../definitions/grh_hol_coord.md) is the function whose value at each $`i\in\iota`$ is

```math
\zeta_\varepsilon(x)_i
=\begin{cases}
\overline{x_i}, & \varepsilon(i)=1,\\
x_i, & \varepsilon(i)\ne 1.
\end{cases}
```

## Proof

This is the definition of $`\zeta_\varepsilon`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L40-L41)

```lean
lemma holCoord_eq : holCoord ε x = fun i ↦
  ite (ε i = 1) (star x i) (x i) := by aesop (add simp [holCoord, posProj])
```
