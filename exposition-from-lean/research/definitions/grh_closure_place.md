---
type: definition
title: "Closure place: a valuation subring of the fixed algebraic closure of ℚ"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "ClosurePlace"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "21-21"
  statement_hash: "6d5a4889c363"
  proof_hash: "c0b93e85abfd"
---

## Statement

**Description.** A closure place is a valuation subring of the fixed algebraic closure $`\Omega`$ of $`\mathbb{Q}`$.

**Definition.** Let $`\Omega=\overline{\mathbb{Q}}`$ be the fixed algebraic closure of $`\mathbb{Q}`$. It is an algebraically closed field of characteristic $`0`$. We denote the space of closure places by $`\mathrm{Spv}(\Omega)`$. It consists of all subrings $`A\subseteq\Omega`$ containing $`1`$ and closed under addition, multiplication, and negation that satisfy
```math
\forall x\in\Omega,\quad x\in A\ \text{or}\ x^{-1}\in A.
```
In this condition, $`0^{-1}`$ is taken to be $`0`$.

The space of closure places consists of all valuation subrings of $`\Omega`$, including $`\Omega`$ itself, which represents the trivial valuation. This space is used to model the finite places of $`\Omega`$ together with the trivial place.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L21-L21)

```lean
abbrev ClosurePlace := ValuationSubring Ω
```
