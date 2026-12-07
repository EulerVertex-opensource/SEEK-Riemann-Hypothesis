---
type: definition
title: "Fourier operator at split prime level"
status: draft
depends_on: [grh_diag_n_inv, grh_is_split_level_psi_n, grh_lift_gl, grh_weil_data, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.fourierOp"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "106-107"
  statement_hash: "944ca3a4bbc2"
  proof_hash: "742f4aea9bda"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`P`$ be a finite set of finite places of $`E`$ and let $`N`$ be a prime natural number. Assume that $`(P,N)`$ is a [split level](grh_is_split_level.md). Thus $`P`$ is disjoint from its conjugate, each $`w\in P`$ has residue field of cardinality $`N`$ and uniformizer $`N`$, and a finite place $`w`$ divides $`N`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

Let $`n`$ be a finite index set and put $`I=n\sqcup\{*\}`$, with $`*`$ the distinguished last index. Set $`E_P=\prod_{w\in P}E_w`$, $`\mathcal O_P=\prod_{w\in P}\mathcal O_{E_w}`$, and $`R=(\mathbb Z/N\mathbb Z)^P`$. Let $`\pi`$ be a complex representation of $`\mathrm{GL}_I(E_P)`$ on $`V`$, with action $`\rho_\pi`$. Let $`u_0\in\mathrm{GL}_I(E_P)`$ be the [inverse diagonal matrix](grh_diag_n_inv.md), with entry $`1`$ at every index in $`n`$ and entry $`N^{-1}`$ at $`*`$ in every local component.

For $`c\in R`$, let $`a(c)`$ be the finite adele whose component at $`w\in P`$ is $`\widetilde c_w/N`$, where $`\widetilde c_w\in\{0,\ldots,N-1\}`$ represents $`c(w)`$, and whose component outside $`P`$ is zero. Define the [additive character at level](grh_is_split_level_psi_n.md) $`N`$ $`\psi_N(c)=\psi_f(-j\alpha\bar\alpha\,a(c))`$, viewed as a complex scalar, where $`\psi_f`$ is the finite-adele additive character and $`j`$ and $`\alpha`$ are the elements given by the Weil data.

Use the matrix-valued function $`k\colon R^I\to\mathrm{GL}_I(R)`$ chosen by the existence of an invertible matrix with a prescribed last column and last row. For each $`y\in R^I`$ with $`y_*\in R^\times`$, both the last row and the last column of $`k(y)`$ equal $`y`$. Let $`\kappa_y=\widetilde{k(y)}\in\mathrm{GL}_I(\mathcal O_P)`$ be the [chosen lift](grh_lift_gl.md) of $`k(y)`$, where $`\widetilde{(\cdot)}`$ is the fixed set-theoretic section of componentwise residue reduction $`\mathrm{GL}_I(\mathcal O_P)\to\mathrm{GL}_I(R)`$. Write $`\iota\colon\mathrm{GL}_I(\mathcal O_P)\to\mathrm{GL}_I(E_P)`$ for the inclusion.

We write $`\mathsf F_\pi`$ for the Fourier operator, the complex-linear endomorphism of $`V`$ defined by

```math
\mathsf F_\pi=\rho_\pi(u_0)\circ\left(\sum_{\substack{y\in R^I\\y_*\in R^\times}}\psi_N(y_*)\,\rho_\pi(\iota(\kappa_y))\right).
```

The unit condition means that $`y_*(w)`$ is nonzero for every $`w\in P`$. For empty $`P`$ this condition is vacuous, and the sum has one term.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L106-L107)

```lean
/-- The operator π(u₀) ∑_y `IsSplitLevel.psiN`(y_last) π(κ_y), over y mod N with unit last entry,
κ_y a chosen integral invertible matrix with last row and last column ≡ y. -/
def fourierOp := π.ρ diagNInv * ∑ y with IsUnit (y (.inr ())),
  psiN (y (.inr ())) • π.ρ (inclGL (liftGL (exists_GL_last_col_and_row.choose y)))
```
