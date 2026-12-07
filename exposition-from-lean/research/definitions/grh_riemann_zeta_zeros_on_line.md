---
type: definition
title: Riemann zeta zeros on the critical line
status: draft
depends_on:
  - lib_riemann_hypothesis_grh_dirichlet
tags:
  - lean
  - lean-source-deps
  - grh-lean
  - grh-batch1
formal:
  system: lean4
  decl: RiemannZetaZerosOnLine
  module: Statements
  repo: 'https://github.com/lsernau/grh-lean'
  rev: 72fead102f663d5c7a407964a13dc0cf9d977207
  file: Statements.lean
  lines: 3-4
  statement_hash: e5ae2759677b
  proof_hash: bd30c5af612b
---

## Statement

The Riemann hypothesis is the proposition that every complex zero of the Riemann zeta function that is neither a negative even integer nor $`1`$ has real part $`1/2`$.

Its exact definition is
```math
\forall s\in\mathbb C,\quad
\zeta(s)=0\ \Longrightarrow\
\neg\bigl(\exists n\in\mathbb N,\ s=-2(n+1)\bigr)\ \Longrightarrow\
s\ne 1\ \Longrightarrow\
\mathrm{Re}(s)=\frac12.
```
Here $`\mathbb N=\{0,1,2,\ldots\}`$, natural numbers in the expression $`-2(n+1)`$ are viewed in $`\mathbb C`$, and $`1/2`$ is a real number. The function $`\zeta:\mathbb C\to\mathbb C`$ is the Riemann zeta function, defined as the even Hurwitz zeta function with parameter $`0`$.

## Relation to the standard definition

This proposition is equivalent to the Riemann hypothesis in item 1 of [The Riemann hypothesis and the generalized Riemann hypothesis for Dirichlet](../library/davenport_multiplicative_number_theory/definitions/lib_riemann_hypothesis_grh_dirichlet.md) $`L`$-functions, which restricts to zeros in the critical strip $`0<\mathrm{Re}s<1`$. The zeta function does not vanish for $`\mathrm{Re}s\ge1`$, and $`\zeta(0)=-1/2`$. For $`\mathrm{Re}s\le0`$ with $`s\ne0`$, set $`w=1-s`$. Then $`\mathrm{Re}w\ge1`$, so $`w`$ is distinct from every nonpositive integer, and $`s\ne0`$ gives $`w\ne1`$. The functional equation at $`w`$ gives
```math
\zeta(s)=2(2\pi)^{-w}\Gamma(w)\cos(\pi w/2)\zeta(w).
```
The complex power of the nonzero base $`2\pi`$ is nonzero, $`\Gamma(w)`$ is nonzero since $`w`$ is distinct from every nonpositive integer, and $`\zeta(w)`$ is nonzero since $`\mathrm{Re}w\ge1`$. Thus $`\zeta(s)=0`$ exactly when $`\cos(\pi w/2)=0`$, which in this range means $`w=3,5,7,\ldots`$. Consequently the zeros with $`\mathrm{Re}s\le0`$ are exactly $`-2,-4,-6,\ldots`$, so the two formulations quantify over the same zeros. The displayed proposition includes $`s\ne1`$ as an explicit hypothesis, as in the formal definition. Mathlib assigns the finite nonzero value $`\zeta(1)=(\gamma-\log(4\pi))/2`$, where $`\gamma`$ is the Euler–Mascheroni constant, so $`\zeta(s)=0`$ already implies $`s\ne1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Statements.lean#L3-L4)

```lean
def RiemannZetaZerosOnLine : Prop :=
  ∀ s : ℂ, riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * ((n : ℂ) + 1)) → s ≠ 1 → s.re = 1 / 2
```
