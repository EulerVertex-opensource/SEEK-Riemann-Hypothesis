---
type: definition
title: "Tame residue-field characters for the grid"
status: draft
depends_on: [grh_lift_tame_part, grh_data_omega, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridTamePart"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "88-88"
  statement_hash: "b7a391700b3c"
  proof_hash: "27d8b74ffd5c"
uses_definitions: []
---

## Statement

Fix parameters $`P`$ and admissible data $`D`$ for $`P`$, and let $`E`$ be the CM field of $`D`$. Let $`\vartheta`$ be an $`m`$-fold twist for $`D`$, let $`c`$ be a Boolean, and let $`\ell\in\mathbb N`$. Write $`\psi_w`$ for the tame residue character of $`\vartheta`$ at the finite place $`w`$ of $`E`$. The twist consists of a weight-zero automorphic character of the norm-one adeles of $`E`$ with tame part $`(\psi_w)_w`$, and a finite set $`Q`$ of finite places. The character $`\psi_w`$ is trivial outside $`Q`$, the conjugate of every place in $`Q`$ lies outside $`Q`$, and $`gN`$ is coprime to $`\prod_{w\in Q}|k_w|`$, where $`g`$ is the product of the two level primes and $`N`$ the chosen prime level of $`D`$. The $`m`$-fold condition requires $`\psi_w^j\ne 1`$ for every natural number $`1\le j\le m`$ and every $`w\in Q`$, where $`m`$ is the number of theta lifts of $`D`$, and in particular gives the underlying twist condition $`\psi_w\ne 1`$ on $`Q`$.

For each finite place $`w`$ (a nonzero prime ideal of $`\mathcal O_E`$), let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$. Let $`\omega_w`$ be the [residue character](grh_data_omega.md) of $`D`$ at $`w`$. If $`w`$ is a [chosen place](grh_is_chosen.md), then $`\omega_w`$ is the $`M`$th power of a chosen character of order $`M^2`$, where $`M=(N_0d)^{s+6}`$ with $`N_0,d`$ the parameters of $`P`$ and $`s`$ the tower exponent of $`D`$. At all other places $`\omega_w`$ is the trivial character.

We write $`\psi^{c}_{\vartheta,\ell}`$ for the grid tame part, which assigns to each finite place $`w`$ the complex-valued multiplicative character on $`k_w`$ given by

```math
\psi^{c}_{\vartheta,\ell,w}=
\begin{cases}
\omega_w^{\ell+1}\,\psi_w^{\ell+1}, & c=\mathrm{true},\\
\omega_w^{\ell+1}, & c=\mathrm{false}.
\end{cases}
```

Products and powers here are operations on multiplicative characters. The characters are extended by zero at $`0\in k_w`$, so the trivial character is $`1`$ on $`k_w^\times`$ and $`0`$ at zero. The formula applies to every $`\ell\in\mathbb N`$, including $`\ell=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L88-L88)

```lean
/-- The family ω_w^{l+1} ϑ_w^{l+1} of residue field characters if c is true, ω_w^{l+1}
otherwise: the tame part of μ_{l+1}⁰ϑ^{l+1}, respectively μ_{l+1}⁰. -/
abbrev gridTamePart := D.liftTamePart (bif c then ϑ.pow (l + 1) else .one) (l + 1)
```
