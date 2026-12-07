---
type: lemma
title: "The second component of a trivialised cocycle is a continuous 1-cocycle"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_z1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteModule.trivialisedCocycles.snd_mem_Z1"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "181-182"
  statement_hash: "36f897ff04e9"
  proof_hash: "0c4eda2cdf06"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group equipped with a topology, and let $`X`$ be a nonempty set with a left $`G`$-action. Let $`I\subseteq G`$, and let $`C`$ be a discrete $`R`$-module with a continuous $`R`$-linear action of $`G`$ given by the representation $`\rho`$. For any pair of functions $`f\colon X\to C`$ and $`z\colon G\to C`$, suppose that $`z`$ is continuous, that
```math
\rho(g)f(x)=f(g\cdot x)+z(g)\qquad(g\in G,\ x\in X),
```
and that $`z(g)=0`$ for every $`g\in I`$. Then $`z\in Z^1(\rho)`$, the submodule of [continuous](../definitions/grh_z1.md) $`1`$-cocycles. In other words, $`z`$ is continuous and satisfies
```math
z(gh)=z(g)+\rho(g)z(h)\qquad(g,h\in G).
```

## Proof

Fix $`x_0\in X`$. Applying the hypothesis at $`(h,x_0)`$ and then at $`(g,h\cdot x_0)`$ gives $`\rho(gh)f(x_0)=f(gh\cdot x_0)+z(g)+\rho(g)z(h)`$, while applying it at $`(gh,x_0)`$ gives $`\rho(gh)f(x_0)=f(gh\cdot x_0)+z(gh)`$. Comparing the two yields the cocycle identity, and continuity of $`z`$ is assumed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L181-L182)

```lean
lemma trivialisedCocycles.snd_mem_Z1 [Nonempty X] {p} : p ∈ C.trivialisedCocycles X I → p.2 ∈ Z1
  C.ρ := .imp_right fun a g k ↦ by grind [a.1 (g * k) ofNonempty, mul_smul, Module.End.mul_apply]
```
