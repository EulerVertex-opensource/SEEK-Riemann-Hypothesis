---
type: theorem
title: "Nonvanishing of Dirichlet L-functions to the right of the critical line"
status: draft
source:
  kind: note
depends_on: [grh_new_grh]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LFunction_ne_zero_of_half_lt_re"
  module: "Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Main.lean"
  lines: "8-8"
  statement_hash: "e291d912ff43"
  proof_hash: "019f006d546a"
---

## Statement

For every $`N\in\mathbb N`$ with $`N\ne 0`$, every complex Dirichlet character $`\chi`$ modulo $`N`$, and every $`s\in\mathbb C`$, if $`\mathrm{Re}(s)>\tfrac12`$ and $`\chi\ne 1`$ or $`s\ne 1`$ holds as a disjunction, then $`L(\chi,s)\ne 0`$. Here $`1`$ in the comparison $`\chi\ne 1`$ is the trivial character modulo $`N`$.

## Proof

[The generalized Riemann hypothesis for Dirichlet](grh_new_grh.md) $`L`$-functions in half-plane form establishes the [nonvanishing of Dirichlet](../library/davenport_multiplicative_number_theory/definitions/lib_riemann_hypothesis_grh_dirichlet.md) $`L`$-functions to the right of the critical line. Unfolding this statement, specialize it to $`N`$ with its nonzero hypothesis, then to $`\chi`$ and $`s`$. Apply the resulting implication first to $`\mathrm{Re}(s)>\tfrac12`$ and then to $`\chi\ne 1\lor s\ne 1`$. Its conclusion is $`L(\chi,s)\ne 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean#L8-L8)

```lean
theorem LFunction_ne_zero_of_half_lt_re : DirichletLNonvanishingRightOfHalf := New.grh
```
