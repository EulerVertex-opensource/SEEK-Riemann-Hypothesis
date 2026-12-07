---
type: theorem
title: "Dirichlet $L$-function zeros in the critical strip lie on the critical line"
status: draft
source:
  kind: note
depends_on: [lib_grh_dirichlet_equivalent_forms, grh_new_grh, grh_zeros_on_line]
uses_definitions: [lib_riemann_hypothesis_grh_dirichlet, grh_dirichlet_l_zeros_on_line]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LFunction_eq_zero_re"
  module: "Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Main.lean"
  lines: "10-10"
  statement_hash: "876bb068b53f"
  proof_hash: "b156ccc5849a"
---

## Statement

For every positive integer $`N`$, every complex Dirichlet character $`\chi`$ modulo $`N`$, and every $`s\in\mathbb C`$, if $`0<\mathrm{Re}(s)<1`$ and $`L(\chi,s)=0`$, then $`\mathrm{Re}(s)=\tfrac12`$.

## Proof

[The generalized Riemann hypothesis for Dirichlet](grh_new_grh.md) $`L`$-functions in half-plane form establishes that for every positive integer $`N`$, every complex Dirichlet character $`\chi`$ modulo $`N`$, and every $`s\in\mathbb C`$, if $`\mathrm{Re}(s)>\tfrac12`$ and either $`\chi\ne 1`$ or $`s\ne 1`$, then $`L(\chi,s)\ne 0`$. Here $`1`$ in the character comparison denotes the principal character modulo $`N`$.

This universally quantified assertion is exactly the [nonvanishing of Dirichlet](../library/davenport_multiplicative_number_theory/definitions/lib_riemann_hypothesis_grh_dirichlet.md) $`L`$-functions to the right of the critical line, the hypothesis of [the implication from this nonvanishing to zeros on the critical line](../library/davenport_multiplicative_number_theory/assets/lib_grh_dirichlet_equivalent_forms.md). Applying that implication gives that [Dirichlet](../library/davenport_multiplicative_number_theory/definitions/lib_riemann_hypothesis_grh_dirichlet.md) $`L`$-function zeros in the critical strip lie on the critical line. Unfolding that conclusion and specializing it at arbitrary $`N`$, $`\chi`$, and $`s`$ gives $`\mathrm{Re}(s)=\tfrac12`$ whenever $`0<\mathrm{Re}(s)<1`$ and $`L(\chi,s)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean#L10-L10)

```lean
theorem LFunction_eq_zero_re : DirichletLZerosOnLine := New.zeros_on_line New.grh
```
