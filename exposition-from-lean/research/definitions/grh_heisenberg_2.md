---
type: definition
title: "Heisenberg structure on an abelian group with a topology"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "300-306"
  statement_hash: "43438705ff4c"
  proof_hash: "af9575bd0db1"
---

## Statement

Let $`W`$ be an abelian group written additively and equipped with a topology. A Heisenberg structure $`H`$ on $`W`$ consists of a function $`\beta_H\colon W\times W\to\mathbb C`$, its bicharacter, with the following properties.

- For every $`x,x',y\in W`$, $`\beta_H(x+x',y)=\beta_H(x,y)\beta_H(x',y)`$.
- For every $`x,y,y'\in W`$, $`\beta_H(x,y+y')=\beta_H(x,y)\beta_H(x,y')`$.
- For every $`x\in W`$, $`\beta_H(x,x)=1`$.
- For every $`x,y\in W`$, $`|\beta_H(x,y)|=1`$.
- The map $`(x,y)\mapsto\beta_H(x,y)`$ is jointly continuous for the product topology on $`W\times W`$ and the usual topology on $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L300-L306)

```lean
/-- A continuous function β on W × W, W a topological abelian group, with values of modulus one,
multiplicative in each variable, and β(x,x) = 1. -/
structure Heisenberg where
  β : W → W → ℂ
  add_left x x' y : β (x + x') y = β x y * β x' y
  add_right x y y' : β x (y + y') = β x y * β x y'
  self_eq_one x : β x x = 1
  norm_eq_one x y : ‖β x y‖ = 1
  cont : Continuous fun p : W × W ↦ β p.1 p.2
```
