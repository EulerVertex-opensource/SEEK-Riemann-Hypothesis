---
type: definition
title: "Primitive Dirichlet L-function zeros in the critical strip"
status: draft
source:
  kind: note
  location: "Appendix A, item A.732 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "PrimitiveDirichletLZerosOnLine"
  module: "Statements"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Statements.lean"
  lines: "14-16"
---

## Statement

This proposition asserts that every zero in the open critical strip of the L-function of a primitive complex Dirichlet character lies on the critical line.

Precisely, the proposition states that for every $`N\in\mathbb N\setminus\{0\}`$, every Dirichlet character $`\chi\in\mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N)`$ with $`\mathrm{conductor}(\chi)=N`$, and every $`s\in\mathbb C`$ satisfying $`0<\mathrm{Re}s<1`$, if $`L(\chi,s)=0`$ then $`\mathrm{Re}s=\tfrac12`$.
Here a Dirichlet character modulo $`N`$ has type $`\mathrm{mul\,char}(\mathbb Z/N\mathbb Z,\mathbb C)`$, primitivity means exactly that its conductor equals $`N`$, and $`L(\chi,s)`$ denotes the Dirichlet $`L`$-function of $`\chi`$ at $`s`$, defined as the value at $`s`$ of the $`L`$-function attached to the underlying function $`\chi`$ on $`\mathbb Z/N\mathbb Z`$. The fraction $`1/2`$ is a real number. The modulus $`N=1`$ is included.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean#L14-L16)

```lean
def PrimitiveDirichletLZerosOnLine : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N), χ.IsPrimitive →
    ∀ s : ℂ, 0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2
```
