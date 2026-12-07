---
type: definition
title: "Bounded sesquilinear form on the adelic reproducing space"
status: draft
depends_on: [grh_u1d4ae, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_adelic_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "104-104"
  statement_hash: "c7e59a7803f7"
  proof_hash: "ab5be4bce4c0"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](grh_weil_data.md). Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x_0`$ such that $`x_0^*J_{\mathbb A}x_0`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`*`$ is conjugate transpose.

Write $`W=\mathbb A_E^n`$. Let $`\beta_s`$ be the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, let $`e=\varphi^\circ_{\mathbb A}`$ be the [adelic vacuum function](grh_vacuum_fn.md), and let $`\mu=\mu_{\mathbb A}`$ be the [vacuum Haar measure](grh_vacuum_measure.md). The measure $`\mu`$ is the pushforward under the [orthogonal-sum coordinates](grh_adelic_sum.md) $`\Sigma_{\mathbf 1}`$ for the all-positive sign function $`\mathbf 1`$, of the product of Lebesgue measure on the complex coordinate space scaled by $`\pi^{-1}`$ per complex coordinate and finite adelic Haar measure giving the lattice of coordinatewise integral finite adeles mass one. The space $`\mathcal S(V)`$ consists of the $`\mu`$-integrable complex-valued functions $`c`$ on $`W`$ satisfying, at every $`x\in W`$,

```math
c(x)=\int_W c(y)\,\beta_s(y,x)\,e(x-y)\,d\mu(y).
```

It carries the $`L^1(\mu)`$ norm. We write $`\langle\cdot,\cdot\rangle_V`$ for the bounded sesquilinear form given by the continuous conjugate-linear map $`c\mapsto\langle c,\cdot\rangle_V`$ from $`\mathcal S(V)`$ to the space of continuous complex-linear functionals on $`\mathcal S(V)`$, equipped with the operator norm, where

```math
\langle c,c'\rangle_V=\int_W \overline{c(x)}\,c'(x)\,d\mu(x),\qquad c,c'\in\mathcal S(V).
```

The integral is absolutely convergent by the model's pointwise estimate $`|c'(x)|\leq\|c'\|_{L^1(\mu)}`$. In particular, $`|\langle c,c'\rangle_V|\leq\|c\|_{L^1(\mu)}\|c'\|_{L^1(\mu)}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L104-L104)

```lean
/-- The bounded sesquilinear form ⟨c, c′⟩ = ∫ c̄ c′ over 𝔸^n on 𝒮(V), conjugate-linear in the
first variable. -/
def dataInner : 𝒮 V →L⋆[ℂ] 𝒮 V →L[ℂ] ℂ := modelInner
```
