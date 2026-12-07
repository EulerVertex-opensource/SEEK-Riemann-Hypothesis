---
type: definition
title: "Floor of a Bessel basis index"
status: draft
depends_on: [grh_bessel_index, grh_shape_n, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorOf"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "17-17"
  statement_hash: "54f7b7b9f163"
  proof_hash: "54f7b7b9f163"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Its [Bessel index set](grh_bessel_index.md) is $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\dots,\varrho-1\})`$. The first and last blocks index $`e_{a+1}`$ and $`e^*_{a+1}`$, respectively, for $`0\le a<\varrho`$. The $`\kappa`$ summand indexes the basis of $`X_0`$, and the singleton indexes $`z`$. We write $`\mathrm{fl}(i)`$ for the floor of a Bessel basis index $`i\in I_{\mathrm{Bessel}}`$, the natural number

```math
\mathrm{fl}(i)=
\begin{cases}
a & \text{if }i\text{ indexes }e_{a+1}\text{ or }e^*_{a+1},\\
\varrho+1 & \text{if }i\text{ is a }\kappa\text{-index for }X_0,\\
\varrho & \text{if }i\text{ is the singleton index for }z.
\end{cases}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L17-L17)

```lean
/-- The floor of a basis index: a for e_{a+1} and e*_{a+1}, ϱ for z, and ϱ+1 for the basis
vectors of X₀. -/
def floorOf : 𝔰.BesselIndex → ℕ | inl a | eStar a => a | inr (inl (inl _)) => 𝔰.n | _ => 𝔰.ϱ
```
