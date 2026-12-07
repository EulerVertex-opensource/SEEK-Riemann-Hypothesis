---
type: definition
title: "Grid modulus of an m-fold twist"
status: draft
depends_on: [grh_data_u1d52a, grh_data_b1, grh_data_2, grh_m_fold_twist, grh_data_chosen, grh_round_up]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridModulus"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "124-124"
  statement_hash: "9cfcf52403b4"
  proof_hash: "86351af45fa4"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, and let $`\vartheta`$ be an $`m`$-fold [twist](grh_m_fold_twist.md) of $`D`$. Write $`E`$ for the CM field of $`D`$, the cyclotomic extension of the quadratic field $`K`$ of $`P`$ of order $`N_1=N_1(s)`$, where $`s`$ is the exponent of $`D`$. The twist $`\vartheta`$ has a finite set $`Q_\vartheta`$ of tame places and satisfies $`\psi_\vartheta(w)^k\ne 1`$ for every natural number $`k`$ with $`1\le k\le m`$ and every $`w\in Q_\vartheta`$, where $`m`$ is the number of theta lifts of $`D`$.

For a finite place $`w`$ of $`E`$, let $`\mathfrak p_w`$ be its nonzero prime ideal in $`\mathcal O_E`$, and let $`\bar w`$ denote its complex conjugate. Let $`(w_i)_{i\in I_D}`$ be the family of [chosen places](grh_data_chosen.md) of $`D`$ above its two level primes $`g(0)`$ and $`g(1)`$, with $`I_D`$ its index set. For real $`y`$, write $`N_1\lceil y/N_1\rceil`$ for the [rounding up](grh_round_up.md) $`N_1\max\{0,\lceil y/N_1\rceil\}`$, using real division with $`y/0=0`$. With $`x`$ and $`b`$ the real scales of $`D`$, where $`x`$ is the exponential of the stored logarithm $`\log x`$, put $`a=N_1\lceil xb/N_1\rceil`$ and $`b_1=N_1\lceil (a/x)/N_1\rceil`$, viewing $`a`$ as real in the quotient.

We write $`\mathfrak m_\vartheta`$ for the grid modulus, the modulus of $`E`$ whose ideal is

```math
\mathfrak m_\vartheta=\left(\prod_{i\in I_D}\mathfrak p_{w_i}\right)^{b_1}\prod_{w\in Q_\vartheta}\mathfrak p_w.
```

This is the [level modulus attached to the data](grh_data_u1d52a.md) and $`\vartheta`$ with exponent $`b_1`$, with the tame-place factor included. An empty product and a zeroth ideal power both give the unit ideal. It is required that $`\mathfrak m_\vartheta\ne(0)`$ and, for every finite place $`w`$ of $`E`$, that $`\mathfrak m_\vartheta\subseteq\mathfrak p_w\implies\mathfrak m_\vartheta\not\subseteq\mathfrak p_{\bar w}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L124-L124)

```lean
/-- The modulus 𝔪 = 𝔟Q of the twist ϑ: the product of the chosen places above g to the power b₁,
times Q(ϑ). -/
noncomputable abbrev gridModulus := D.𝔪 ϑ D.b₁
```
