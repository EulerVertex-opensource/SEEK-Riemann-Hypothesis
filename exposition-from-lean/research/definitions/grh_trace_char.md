---
type: definition
title: "Trace character of rectangular matrices modulo a CM modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_modulus_2, grh_modulus_res_ring, grh_prim_add_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "traceChar"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "28-29"
---

## Statement

Let $`E`$ be a CM field with a chosen [CM type](../definitions/grh_cm_type_2.md), given by one complex embedding inducing each infinite place of $`E`$. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) relative to this CM type. Let $`\mathfrak{m}`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$ with [residue ring](../definitions/grh_modulus_res_ring.md) $`R = \mathfrak{m}.\mathrm{ResRing} = \mathcal{O}_E / \mathfrak{m}`$. Write $`\psi = \mathfrak{m}.\mathrm{primAddChar}`$ for the [chosen primitive additive character](../definitions/grh_prim_add_char.md) of $`R`$ determined by the Weil data and $`\mathfrak{m}`$.

Let $`n`$ and $`n'`$ be finite index sets. For $`u \in M_{n \times n'}(R)`$, the trace character $`\mathrm{traceChar}(u) : M_{n' \times n}(R) \to \mathbb{C}`$ is defined for each $`y \in M_{n' \times n}(R)`$ by

```math
\mathrm{traceChar}(u)(y) = \psi\bigl(\mathrm{tr}(y u)\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L28-L29)

```lean
noncomputable def traceChar [WeilData E] {𝔪 : Modulus E} (u : Matrix n _ 𝔪.ResRing) (y :
  Matrix n' n 𝔪.ResRing) := 𝔪.primAddChar (y * u).trace
```
