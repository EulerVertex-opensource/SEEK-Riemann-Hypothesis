---
type: lemma
title: "Nonvanishing of the pole-removed Dirichlet L-function on the closed right half-plane"
status: draft
source:
  kind: note
depends_on: [lib_dirichlet_l_nonvanishing_re_ge_one]
uses_definitions: [grh_entire_l]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "entireL_ne_zero"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "55-56"
  statement_hash: "b52edd05897f"
  proof_hash: "8018da8ca681"
---

## Statement

Let $`N\in\mathbb N`$ with $`N\ne0`$, and let $`\chi`$ be a complex-valued Dirichlet character modulo $`N`$. Write $`1`$ for the principal character and $`L(\chi,s)`$ for the Dirichlet $`L`$-function of $`\chi`$. Recall that the [entire Dirichlet](../definitions/grh_entire_l.md) $`L`$-function is
```math
L^{\mathrm{ent}}(\chi,s)=
\begin{cases}
L(\chi,s),&\chi\ne1,\\
(s-1)L(1,s),&\chi=1\text{ and }s\ne1,\\
\displaystyle\prod_{p\mid N,\ p\text{ prime}}(1-p^{-1}),&\chi=1\text{ and }s=1.
\end{cases}
```
The product runs over the distinct prime divisors of $`N`$, with empty product equal to $`1`$. For every $`s\in\mathbb C`$, if $`\mathrm{Re}s\ge1`$, then
```math
L^{\mathrm{ent}}(\chi,s)\ne0.
```

## Proof

We use [nonvanishing of Dirichlet](../library/davenport_multiplicative_number_theory/assets/lib_dirichlet_l_nonvanishing_re_ge_one.md) $`L`$-functions on $`\mathrm{Re}s\ge1`$ with $`q=N`$. As there, $`L(\chi,s)`$ denotes the meromorphic continuation of the Dirichlet series. The only change of normalization is at the principal character: the [entire Dirichlet](../definitions/grh_entire_l.md) $`L`$-function removes the pole by the factor $`s-1`$ and takes the residue $`\prod_{p\mid N}(1-p^{-1})`$ as its value at $`s=1`$.

Fix $`s`$ with $`\mathrm{Re}s\ge1`$. If $`\chi\ne1`$, then $`L^{\mathrm{ent}}(\chi,s)=L(\chi,s)\ne0`$ by part 1 of the cited result. If $`\chi=1`$ and $`s\ne1`$, then $`s-1\ne0`$ and $`L(1,s)\ne0`$ by part 2, so $`L^{\mathrm{ent}}(1,s)=(s-1)L(1,s)\ne0`$. If $`\chi=1`$ and $`s=1`$, every factor $`1-p^{-1}`$ is positive because $`p\ge2`$, so the product is nonzero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L55-L56)

```lean
lemma entireL_ne_zero (hs : 1 ≤ s.re) : entireL χ s ≠ 0 := by
  rw [entireL]; grind [LFunction_ne_zero_of_one_le_re, LFunctionTrivChar₁_apply_one_ne_zero]
```
