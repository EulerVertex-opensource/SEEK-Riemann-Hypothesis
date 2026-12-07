---
type: definition
title: "Remainder of the prime sums over the top places"
status: draft
depends_on: [grh_tops, grh_data_a, grh_data_prime_sum, grh_main_ask, grh_chowla_selberg_const]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.remainder"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "42-42"
  statement_hash: "276d19e2accc"
  proof_hash: "ecf4ef0a77c9"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record with natural numbers $`N_0`$ and $`d`$, and let $`D`$ be an admissible datum for $`P`$ with exponent $`s`$. Write $`N_1=N_1(s)`$ for the cyclotomic order at $`s`$. Let $`\Phi`$ be the finite group of infinite places of the field $`E`$ attached to $`D`$, identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$, and put $`f=|\Phi|`$. Let $`\mathrm{Tops}`$ be the [finite set of places](grh_tops.md) whose classes reduce to $`1`$ modulo $`N_0`$.

We write $`\mathrm{rem}`$ for the real-valued remainder

```math
\mathrm{rem}=\sum_{\tau\in \mathrm{Tops}}\bigl(\mathrm{Ask}_\tau(a)-\mathrm{Ask}_{\mathrm{main}}\bigr).
```

Here $`x=\exp(\log x)`$, $`b=\exp(\log b)`$, from the logarithms of the scales stored in $`D`$, and $`a`$ is the [natural number](grh_data_a.md)

```math
a=N_1\max\{0,\lceil xb/N_1\rceil\}.
```

Write $`x_1`$ for the auxiliary scale of $`D`$. For $`\sigma\in\Phi`$, the nominal weight $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ if $`\sigma\in \mathrm{Thick}`$ and $`a/x_1`$ otherwise, where $`\mathrm{Thick}`$ is the set of thick places of $`D`$. For $`j\in\mathbb Z`$, let $`\sigma_j`$ be the place corresponding to the class of $`j`$ modulo $`N_1`$ if $`j`$ is coprime to $`N_1`$, and the identity place otherwise. For $`y\in\mathbb R`$ and $`\sigma\in\Phi`$, the [weighted prime sum](grh_data_prime_sum.md) is

```math
\mathrm{Ask}_\sigma(y)=\sum_{\substack{\nu\in\mathbb N\\1\le\nu\le a}}\Lambda(\nu)\left(1-\left(\frac{\nu}{d}\right)\right)\max\left\{\frac{y}{\nu}-w^{\mathrm{nom}}\bigl(\sigma_{-\nu}\sigma\bigr),0\right\},
```

where $`\Lambda`$ is the von Mangoldt function, $`(\nu/d)`$ is the Legendre symbol, and $`\sigma_{-\nu}\sigma`$ is the group product of places. The [main term](grh_main_ask.md) is

```math
\mathrm{Ask}_{\mathrm{main}}=a\left(\log a-1-C_{\mathrm{CS}}(d)-\frac{\sum_{\sigma\in\Phi}\log w^{\mathrm{nom}}(\sigma)}{f}\right),
```

where $`C_{\mathrm{CS}}(d)`$ is the [Chowla–Selberg constant](grh_chowla_selberg_const.md). The constant $`C_{\mathrm{CS}}(d)`$ is Euler’s constant minus the real part of the logarithmic derivative at $`1`$ of the entire Dirichlet $`L`$-function for the quadratic character modulo $`d`$. Natural numbers are viewed as real numbers in the real-valued formulas, and field division by zero gives zero. The real logarithm satisfies $`\log 0=0`$ and $`\log(-t)=\log t`$ for $`t>0`$. Empty finite sums are zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L42-L42)

```lean
/-- The remainder rem: the sum over the tops τ of the differences Ask(a, τ) − `Data.mainAsk`, with
Ask =
`Data.primeSum`. -/
noncomputable def Data.remainder := ∑ τ ∈ D.tops, (D.primeSum D.a τ - D.mainAsk)
```
