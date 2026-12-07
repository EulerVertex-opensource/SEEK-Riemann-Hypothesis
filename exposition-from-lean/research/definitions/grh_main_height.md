---
type: definition
title: "Main term of the height"
status: draft
depends_on: [grh_data_k, grh_dir_cost, grh_parameters_2, grh_data_2, grh_data_w, grh_nominal_weight, grh_jet_size, grh_big_omega, grh_g_prod, grh_data_prime_sum, grh_lambda_class, grh_data_place_of_int]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mainHeight"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "32-32"
  statement_hash: "f6f2aadc00c1"
  proof_hash: "d8ba286b89ce"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P`$ and each [admissible datum](grh_data_2.md) $`D`$ over $`P`$, we write $`h_{\mathrm{main}}`$ for the real-valued main term of the height,

```math
h_{\mathrm{main}}=m k\,\mathrm{cost}_{\mathrm{dir}},\qquad k=\max\{r+1-m,0\},
```

where $`m`$ is the number of theta lifts and $`r`$ the row rank of $`D`$. These are natural numbers. The [rank](grh_data_k.md) $`k`$ is computed by subtracting $`m`$ from $`r+1`$ in $`\mathbb N`$, with truncation at zero. The height formula views $`m`$ and $`k`$ as real numbers.

Let $`\Phi`$ be the set of infinite places of the field $`E=E(P,s)`$ attached to $`D`$, where $`s`$ is the natural-number exponent of $`D`$. The [directional cost](grh_dir_cost.md) is the finite sum over all these places,

```math
\mathrm{cost}_{\mathrm{dir}}=\sum_{\sigma\in\Phi}\left[\mathrm{jet}\bigl(w_0(\sigma)\bigr)-\mathrm{Ask}_\sigma\bigl(w^{\mathrm{nom}}(\sigma)\bigr)\right].
```

The finite set $`\mathrm{Thick}`$ specifies the thick places. The natural-number [weight](grh_data_w.md) $`w_0(\sigma)`$ is $`b_1+h_2`$ on thick places and $`b_2+h_2`$ elsewhere. The real [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ on thick places and $`a/x_1`$ elsewhere, with $`a`$ the common numerator and $`x,x_1`$ the respective scales.

For $`j\in\mathbb N`$, the [jet size](grh_jet_size.md) is

```math
\mathrm{jet}(j)=\log(j!)-j\log\!\left(\frac{\Omega_{\mathrm{arch}}(P,s)}{g}\right),
```

where $`j!`$ and $`j`$ are viewed as real numbers, $`\Omega_{\mathrm{arch}}(P,s)`$ is the [archimedean constant](grh_big_omega.md), and the denominator $`g`$ is the [product of the two primes](grh_g_prod.md) of $`D`$. For $`y\in\mathbb R`$ and $`\sigma\in\Phi`$, the [weighted prime sum](grh_data_prime_sum.md) is

```math
\mathrm{Ask}_\sigma(y)=\sum_{\nu=1}^{a}\lambda_{d,1}(\nu)\max\!\left\{\frac{y}{\nu}-w^{\mathrm{nom}}\bigl(\sigma_{-\nu}\cdot\sigma\bigr),0\right\}.
```

The sum runs over the natural numbers $`\nu`$ with $`1\le\nu\le a`$. The coefficient is the [weighted von Mangoldt function](grh_lambda_class.md) for the natural-number prime $`d`$ of $`P`$ and modulus $`1`$, $`\sigma_{-\nu}`$ is the [infinite place attached](grh_data_place_of_int.md) to $`-\nu`$, and the product with $`\sigma`$ is multiplication in the group of infinite places. Real division is totalized by $`x/0=0`$. The real logarithm has $`\log(0)=0`$ and $`\log(x)=\log(|x|)`$ for $`x<0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L32-L32)

```lean
/-- The main term h_main = m·k·𝖴 of the height, with 𝖴 = `Data.dirCost` the cost of one
direction. -/
noncomputable def Data.mainHeight := D.m * D.k * D.dirCost
```
