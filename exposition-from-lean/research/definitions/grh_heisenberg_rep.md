---
type: definition
title: "Heisenberg representation on a complex normed space"
status: draft
depends_on: [grh_heisenberg_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.Rep"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "314-318"
  statement_hash: "08f78a973fd0"
  proof_hash: "ed523288217f"
uses_definitions: []
---

## Statement

Let $`W`$ be an additive abelian group equipped with a topology. Fix a [Heisenberg structure](grh_heisenberg_2.md) $`H`$ on $`W`$, whose function $`\beta_H\colon W\times W\to\mathbb C`$ is jointly continuous, multiplicative in each variable with respect to addition in $`W`$, and satisfies $`\beta_H(x,x)=1`$ and $`|\beta_H(x,y)|=1`$ for all $`x,y\in W`$. Let $`X`$ be a complex normed vector space.

A representation $`\varrho`$ of $`H`$ on $`X`$ consists of a family assigning to each $`x\in W`$ a continuous complex-linear map $`\varrho(x)\colon X\to X`$, such that the following three properties hold.

For all $`x,y\in W`$ and $`v\in X`$, multiplication satisfies

```math
\varrho(x)\bigl(\varrho(y)v\bigr)=\beta_H(x,y)\,\varrho(x+y)v,
```

where the factor $`\beta_H(x,y)`$ acts by complex scalar multiplication on $`X`$. For all $`x\in W`$ and $`v\in X`$, the map preserves the norm,

```math
\|\varrho(x)v\|_X=\|v\|_X.
```

The evaluation map $`(x,v)\mapsto\varrho(x)v`$ from $`W\times X`$ with the product topology to $`X`$ with its norm topology is continuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L314-L318)

```lean
/-- A family of linear isometries ρ(x), x in W, of a complex normed space, strongly continuous,
with ρ(0) = 1 and ρ(x)ρ(y) = β(x,y)ρ(x+y). -/
structure Rep X [NormedAddCommGroup X] [NormedSpace ℂ X] where
  ρ : W → X →L[ℂ] X
  mul x y v : ρ x (ρ y v) = β H x y • ρ (x + y) v
  norm_map x v : ‖ρ x v‖ = ‖v‖
  cont : Continuous fun p : W × X ↦ ρ p.1 p.2
```
