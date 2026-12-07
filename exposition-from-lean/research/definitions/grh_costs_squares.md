---
type: definition
title: "Cost in squares of a complex-valued function on twists"
status: draft
depends_on: [grh_is_fit_family, grh_height_le, grh_data_t, grh_data_x_2, grh_data_2, grh_m_fold_twist]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.CostsSquares"
  module: "New.Exchange.CostOfSquares"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CostOfSquares.lean"
  lines: "17-18"
  statement_hash: "8ba8d8487c1d"
  proof_hash: "d6fb4215b6b0"
uses_definitions: []
---

## Statement

A function costs $`n`$ squares if its normalized inverse squared norms have the specified uniform height bound for every fit family of twists.

Fix parameters $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, $`n\in\mathbb N`$, and a function $`c:\mathrm{Twist}^{(m)}\to\mathbb C`$ on the $`m`$-fold [twists](grh_m_fold_twist.md) of $`D`$. Let $`t=5r`$ be the [natural number](grh_data_t.md) $`t`$ of $`D`$, with $`r`$ its row rank, and let $`x`$ be the [real parameter](grh_data_x_2.md) of $`D`$, the exponential of its stored logarithm $`\log x`$. Let
```math
I=\coprod_{\ell\ \text{prime}}\mathrm{Isom}(\mathbb C,\overline{\mathbb Q}_\ell),
```
the set of pairs of a prime $`\ell`$ and a ring isomorphism $`\mathbb C\cong\overline{\mathbb Q}_\ell`$. Write an element of $`I`$ as $`\iota=(\ell,\varphi)`$. For each $`\theta:I\to\mathrm{Twist}^{(m)}`$, define
```math
y_\theta(\iota)=\left(\left\|\frac{c(\theta(\iota))}{c(1)}\right\|^2\right)^{-1}\in\mathbb C,
```
where the real squared norm is embedded in $`\mathbb C`$ before inversion, and $`1`$ denotes the distinguished unit twist.

We say that $`c`$ costs $`n`$ squares if
```math
\forall\theta:I\to\mathrm{Twist}^{(m)},\quad
\theta\ \text{is a fit family}\ \Longrightarrow\
\exists H\in\mathbb C\;\exists\alpha\in\mathbb R\;\exists e:\mathbb N\to\mathbb R,
```
```math
H\ne0
\ \land\ 
\bigl(\forall\sigma\in\mathrm{Aut}(\mathbb C),\ \|\sigma(H)\|\le\exp(\alpha)\bigr)
\ \land\ 
\bigl(\forall\iota=(\ell,\varphi)\in I,\ \|\varphi(Hy_\theta(\iota))\|\le\exp(e(\ell))\bigr)
```
```math
\land\quad
\exists M_0\in\mathbb N\;\forall M\in\mathbb N,\quad
M\ge M_0\ \Longrightarrow\
\alpha+\sum_{\substack{0\le\ell< M\\\ell\ \mathrm{prime}}}e(\ell)
\le n(2t x^{999}).
```
Here a fit family is one in the sense of [fit families](grh_is_fit_family.md) of $`m`$-fold twists, $`\mathrm{Aut}(\mathbb C)`$ is the group of ring automorphisms of $`\mathbb C`$, and the norm after $`\varphi`$ is the norm on $`\overline{\mathbb Q}_\ell`$. The witnesses $`H,\alpha,e`$ may depend on $`\theta`$; neither $`\alpha`$ nor $`e`$ is required to be nonnegative. Division and inversion use the totalized field convention $`z/0=0`$ and $`0^{-1}=0`$. In particular, no nonvanishing assumption on $`c(1)`$ or $`c(\theta(\iota))`$ is imposed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CostOfSquares.lean#L17-L18)

```lean
def CostsSquares := ∀ θ, D.IsFitFamily θ → HeightLe (n * (2 * D.t * D.x ^ 999)) fun ι ↦
  (‖c (θ ι) / c 1‖ ^ 2 :)⁻¹
```
