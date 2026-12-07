---
type: definition
title: "Determinant exponent of the weight at an infinite place"
status: draft
depends_on: [grh_data_n, grh_data_w]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lastEntry"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "85-85"
  statement_hash: "b18aed43eb31"
  proof_hash: "635118d77cd3"
---

## Statement

Let $`P`$ be a parameter record and $`D\in\mathrm{Data}(P)`$ be admissible data. Let $`\Phi_D`$ be the set of infinite places of the cyclotomic field attached to $`D`$. For $`j\in\mathbb N`$ and $`\tau\in\Phi_D`$, we write $`e_j(\tau)`$ for the determinant exponent of the weight at $`\tau`$, the integer

```math
e_j(\tau)=
\begin{cases}
0 & \text{if } j=0,\\
\left\lfloor n_{j-1}/2\right\rfloor-w_j(\tau) & \text{if } j>0.
\end{cases}
```

For $`i\in\mathbb N`$, the [rank](grh_data_n.md) is $`n_i=k+i(t+1)`$, where $`k=\max\{r+1-m,0\}`$ and $`t=5r`$ for the natural numbers $`r`$ and $`m`$ of $`D`$. The [weight](grh_data_w.md) $`w_i(\tau)`$ is $`ih+h_2`$ plus $`b_1`$ if $`\tau`$ lies in the set $`\mathrm{Thick}`$ of thick places of $`D`$ and plus $`b_2`$ otherwise, where $`b_1,b_2`$ are the base weights of $`D`$, $`h_2=r^8`$, and $`h=2h_2`$. In the positive-stage branch, $`j-1`$ is the natural-number predecessor, division by $`2`$ rounds down, and the subtraction of the weight is in $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L85-L85)

```lean
/-- The determinant exponent of the weight at stage j and place τ: 0 for j = 0, else ⌊𝗇_{j−1}/2⌋
− w_j(τ). -/
def lastEntry j τ := ite (j = 0) 0 (D.n (j - 1) / 2 - D.w j τ : ℤ)
```
