---
type: definition
title: "Main endgame quantity from nominal weights"
status: draft
depends_on: [grh_data_a, grh_chowla_selberg_const, grh_nominal_weight, grh_data_f, grh_parameters_2, grh_tower_deg, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mainAsk"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "36-37"
  statement_hash: "7472e60a4ff7"
  proof_hash: "6cfd34786ae8"
uses_definitions: []
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, let $`s`$ be its exponent. Its cyclotomic order $`N_1=N_0\,3^{\lfloor\log_3 s\rfloor+5}2^s`$ is $`N_0`$ times the [tower degree](grh_tower_deg.md) at $`s`$, with $`\lfloor\log_3 0\rfloor`$ read as $`0`$. Let $`K=\mathbb Q(i\sqrt d)`$ and let $`E=K(\zeta)`$, where $`\zeta`$ is a primitive $`N_1`$-th root of unity. Write $`\Phi`$ for the set of infinite places of $`E`$ and $`f=\#\Phi`$ for [their number](grh_data_f.md).

Set $`x=\exp(\log x)`$, $`x_1=\exp(\log x_1)`$, and $`b=\exp(\log b)`$, from the logarithms of the scales stored in $`D`$. The [natural number](grh_data_a.md) $`a`$ is given by

```math
a=N_1\max\left\{0,\left\lceil\frac{xb}{N_1}\right\rceil\right\}.
```

For each $`\tau\in\Phi`$, the [nominal weight](grh_nominal_weight.md) is

```math
w^{\mathrm{nom}}(\tau)=\begin{cases}
a/x & \text{if }\tau\in \mathrm{Thick},\\
a/x_1 & \text{if }\tau\notin \mathrm{Thick},
\end{cases}
```

where $`\mathrm{Thick}`$ is the finite set of thick places recorded in $`D`$. Let $`\chi_d`$ be the complex Dirichlet character given by the Legendre symbol modulo $`d`$. Define $`F_d(z)`$ to be $`L(\chi_d,z)`$ for a nonprincipal character and the entire continuation of $`(z-1)L(\chi_d,z)`$ for a principal character. With $`\gamma`$ the Euler–Mascheroni constant, the [Chowla–Selberg constant](grh_chowla_selberg_const.md) used here is

```math
C_{\mathrm{CS}}(d)=\gamma-\mathrm{Re}\!\left(\frac{F_d'(1)}{F_d(1)}\right).
```

We write $`\mathrm{Ask}_{\mathrm{main}}`$ for the real number

```math
\mathrm{Ask}_{\mathrm{main}}=a\left(\log a-1-C_{\mathrm{CS}}(d)-\frac{\displaystyle\sum_{\tau\in\Phi}\log w^{\mathrm{nom}}(\tau)}{f}\right).
```

The logarithm is extended to all of $`\mathbb R`$ by $`\log 0=0`$ and $`\log(-t)=\log t`$ for $`t>0`$. Real and complex division give zero when the denominator is zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L36-L37)

```lean
/-- The number a(log a − 1 − ℓ − w̄), ℓ = `chowlaSelbergConst` d, w̄ the mean of log w(τ) over the
infinite places τ and w = `Data.nominalWeight`. -/
noncomputable def Data.mainAsk :=
  D.a * (log D.a - 1 - chowlaSelbergConst P.d - (∑ τ, (D.nominalWeight τ).log) / D.f)
```
