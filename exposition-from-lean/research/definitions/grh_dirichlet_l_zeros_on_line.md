---
type: definition
title: "Dirichlet L-function zeros in the critical strip lie on the critical line"
status: draft
source:
  kind: note
  location: "Appendix A, item A.729 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "DirichletLZerosOnLine"
  module: "Statements"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Statements.lean"
  lines: "10-12"
---

## Statement

This proposition asserts that every zero in the open critical strip of every complex Dirichlet character's L-function lies on the line with real part $`1/2`$.

Precisely, the proposition states that for every $`N\in\mathbb N\setminus\{0\}`$, every Dirichlet character $`\chi\in\mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N)`$, and every $`s\in\mathbb C`$ satisfying $`0<\mathrm{Re}(s)<1`$, if $`L(\chi,s)=0`$ then $`\mathrm{Re}(s)=\tfrac12`$.

Here $`\mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N)=\mathrm{mul\,char}(\mathbb Z/N\mathbb Z,\mathbb C)`$, and $`L(\chi,s)`$ denotes the Dirichlet $`L`$-function of $`\chi`$ evaluated at $`s`$, defined as the $`L`$-function of $`\chi`$ viewed as a multiplicative character on $`\mathbb Z/N\mathbb Z`$, evaluated at $`s`$. The modulus ranges over all nonzero natural numbers, including $`1`$. No primitivity or nontriviality condition is imposed on $`\chi`$. The inequalities are strict, so the boundary lines are excluded, and $`1/2`$ is a real number.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean#L10-L12)

```lean
def DirichletLZerosOnLine : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2
```
