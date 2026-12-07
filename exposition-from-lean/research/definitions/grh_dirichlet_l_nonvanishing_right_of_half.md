---
type: definition
title: "Dirichlet L-function nonvanishing to the right of the critical line"
status: draft
source:
  kind: note
  location: "Appendix A, item A.723 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "DirichletLNonvanishingRightOfHalf"
  module: "Statements"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Statements.lean"
  lines: "6-8"
---

## Statement

This proposition asserts nonvanishing of every complex Dirichlet L-function in the half-plane with real part greater than one half, except at the pair consisting of the principal character and the point $`1`$.

Precisely, the proposition states that for every $`N\in\mathbb N\setminus\{0\}`$, every Dirichlet character $`\chi\in\mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N)`$, and every $`s\in\mathbb C`$ with $`\mathrm{Re}(s)>\tfrac12`$, if $`\chi\ne 1`$ or $`s\ne 1`$, then $`L(\chi,s)\ne 0`$.
Here $`\mathrm{Char}_{\mathrm{Dir}}(\mathbb C,N)=\mathrm{mul\,char}(\mathbb Z/N\mathbb Z,\mathbb C)`$, $`1`$ in the character space denotes the principal character, and $`1`$ in $`s\ne1`$ denotes the complex number one. The function $`L(\chi,s)`$ is precisely the Dirichlet L-function of $`\chi`$ evaluated at $`s`$, defined as the L-function of the underlying periodic function $`\chi`$ evaluated at $`s`$. No primitivity hypothesis is imposed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean#L6-L8)

```lean
def DirichletLNonvanishingRightOfHalf : Prop :=
  ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
    1 / 2 < s.re → (χ ≠ 1 ∨ s ≠ 1) → DirichletCharacter.LFunction χ s ≠ 0
```
