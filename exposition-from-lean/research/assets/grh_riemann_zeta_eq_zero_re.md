---
type: theorem
title: "Real parts of the nontrivial zeros of the Riemann zeta function"
status: draft
source:
  kind: note
depends_on: [grh_riemann_hypothesis]
uses_definitions: [grh_riemann_zeta_zeros_on_line]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "riemannZeta_eq_zero_re"
  module: "Main"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Main.lean"
  lines: "6-6"
  statement_hash: "71b4a042a7b3"
  proof_hash: "4410a17911e9"
---

## Statement

For every $`s\in\mathbb C`$, if $`\zeta(s)=0`$, there is no $`n\in\mathbb N=\{0,1,2,\ldots\}`$ for which $`s=-2(n+1)`$, and $`s\ne 1`$, then $`\mathrm{Re}(s)=\tfrac12`$. Here $`\zeta`$ denotes the Riemann zeta function, and $`n`$ is viewed as a complex number in the equality.

## Proof

The earlier theorem, [the Riemann hypothesis](grh_riemann_hypothesis.md), proves that the nontrivial zeros of $`\zeta`$ lie on the critical line, in the form of the statement that [the Riemann zeta zeros lie on the critical line](../definitions/grh_riemann_zeta_zeros_on_line.md). Unfolding this statement gives a universally quantified implication over $`s\in\mathbb C`$. Fix $`s`$ and assume the three hypotheses in the statement. Specialize the proof to $`s`$ and apply it successively to $`\zeta(s)=0`$, the exclusion of all $`-2(n+1)`$ with $`n\in\mathbb N`$, and $`s\ne 1`$. The result is $`\mathrm{Re}(s)=\tfrac12`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Main.lean#L6-L6)

```lean
theorem riemannZeta_eq_zero_re : RiemannZetaZerosOnLine := riemannHypothesis
```
