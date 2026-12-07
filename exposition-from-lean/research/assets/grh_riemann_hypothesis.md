---
type: theorem
title: "The Riemann hypothesis"
status: draft
source:
  kind: note
depends_on: [grh_zeta_zeros_on_line, grh_new_grh]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet, grh_riemann_zeta_zeros_on_line]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "riemannHypothesis"
  module: "Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Main.lean"
  lines: "4-4"
  statement_hash: "bc93bf45cb31"
  proof_hash: "1512e9ff374e"
---

## Statement

For every $`s\in\mathbb C`$, if $`\zeta(s)=0`$ for the Riemann zeta function, there is no $`n\in\mathbb N=\{0,1,2,\ldots\}`$ with $`s=-2(n+1)`$, and $`s\ne 1`$, then $`\mathrm{Re}(s)=\tfrac12`$.

## Proof

[The generalized Riemann hypothesis for Dirichlet](grh_new_grh.md) $`L`$-functions in half-plane form establishes [nonvanishing of Dirichlet](../library/davenport_multiplicative_number_theory/definitions/lib_riemann_hypothesis_grh_dirichlet.md) $`L`$-functions to the right of the critical line. This says that for every nonzero natural number $`N`$, every complex Dirichlet character $`\chi`$ modulo $`N`$, and every $`w\in\mathbb C`$, if $`\mathrm{Re}(w)>\tfrac12`$ and either $`\chi`$ differs from the principal character or $`w\ne1`$, then $`L(\chi,w)\ne0`$.

[The implication from right-half-plane nonvanishing of Dirichlet](grh_zeta_zeros_on_line.md) $`L`$-functions to the Riemann hypothesis takes that nonvanishing statement and yields the statement that [the nontrivial zeros of the Riemann zeta function lie on the critical line](../definitions/grh_riemann_zeta_zeros_on_line.md). Apply it to the generalized Riemann hypothesis in half-plane form. By definition, the resulting statement applies to any $`s\in\mathbb C`$ given, in order, $`\zeta(s)=0`$, the exclusion of all points $`-2(n+1)`$ with $`n\in\mathbb N`$, and $`s\ne1`$. Its conclusion is $`\mathrm{Re}(s)=\tfrac12`$. This is, by definition, exactly the formula of the Riemann hypothesis stated above.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean#L4-L4)

```lean
theorem riemannHypothesis : RiemannHypothesis := New.zeta_zeros_on_line New.grh
```
