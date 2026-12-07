---
type: definition
title: "Small nonsplit natural numbers"
status: draft
depends_on: [grh_data_x1]
uses_definitions: [grh_chi_k_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsSmallNonsplit"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "32-32"
  statement_hash: "ce4106023187"
  proof_hash: "c5375f1ada90"
---

## Statement

Given parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and a natural number $`p`$, let $`d`$ be the prime stored in $`P`$ and let $`x_1=\exp(\log x_1)`$ be the real [scale](grh_data_x1.md) $`x_1`$ determined by the stored logarithm. We say that $`p`$ is small and nonsplit, written $`p< x_1\ \land\ \chi_K(p)\ne1`$, exactly when

```math
p< x_1\quad\text{and}\quad\chi_K(p\bmod d)\ne 1,
```

where $`p`$ is viewed as a real number in the first inequality, $`p\bmod d`$ denotes the residue class of $`p`$ in $`\mathbb Z/d\mathbb Z`$, and $`\chi_K`$ is the integer-valued Legendre-symbol character modulo $`d`$. Thus the character condition includes both the value $`-1`$ on nonzero quadratic nonresidues and the value $`0`$ on the zero residue class. The condition is defined for every natural number $`p`$, including composites and zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L32-L32)

```lean
/-- The natural number p satisfies p < x₁ and χ_K(p) ≠ 1; for prime p, this says that p is below
x₁ and inert or ramified in K. -/
abbrev IsSmallNonsplit := p < D.x₁ ∧ chiK P.d p ≠ 1
```
