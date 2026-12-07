---
type: definition
title: "Directional cost of admissible data"
status: draft
depends_on: [grh_data_w, grh_jet_size, grh_data_prime_sum, grh_nominal_weight, grh_data_2, grh_data_phi, grh_big_omega, grh_g_prod, grh_lambda_class, grh_data_place_of_int]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.dirCost"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "151-151"
  statement_hash: "e43eb4ef611a"
  proof_hash: "2dcf74600529"
uses_definitions: []
---

## Statement

The directional cost of an admissible datum $`D`$ is the sum over $`\sigma\in\Phi`$ of the jet size at index $`w_0(\sigma)`$ minus the prime sum at $`\sigma`$ evaluated at the nominal weight of $`\sigma`$.

Scope and conventions: $`P`$ is fixed and $`D`$ is an [admissible datum](grh_data_2.md) over $`P`$. The logarithm $`\log`$ is the real logarithm with the conventions $`\log 0=0`$ and $`\log(-t)=\log t`$, and division by $`0`$ is $`0`$. In the prime sum, the real variable $`y`$ is instantiated by $`w^{\mathrm{nom}}(\sigma)`$. The index $`j`$ is instantiated by $`0`$ in $`w`$ and by $`w_0(\sigma)`$ in the jet size. So $`\mathrm{cost}_{\mathrm{dir}}`$ depends only on $`D`$. The sum is over the finite [set](grh_data_phi.md) $`\Phi`$ of infinite places of the field $`E`$ attached to $`D`$. The index $`w_0(\sigma)`$ is passed to the jet size as a natural number. We write $`\mathrm{cost}_{\mathrm{dir}}`$ for the directional cost

```math
\mathrm{cost}_{\mathrm{dir}}=\sum_{\sigma\in\Phi}\Big(\mathrm{jet}\big(w_0(\sigma)\big)-\mathrm{Ask}_\sigma\big(w^{\mathrm{nom}}(\sigma)\big)\Big)
```

where the [weight](grh_data_w.md) $`w`$, the [jet size](grh_jet_size.md) $`\mathrm{jet}`$, the [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}`$ and the [weighted prime sum](grh_data_prime_sum.md) $`\mathrm{Ask}_\sigma`$ are

```math
w_j(\sigma)=\begin{cases}b_1 & \sigma\in \mathrm{Thick}\\ b_2 & \text{otherwise}\end{cases}\;+\;j\,h+h_2,
```

```math
\mathrm{jet}(j)=\log(j!)-j\,\log\!\big(\Omega_{\mathrm{arch}}(P,s)/g\big),
```

```math
w^{\mathrm{nom}}(\sigma)=\frac{a}{x}\ \text{if}\ \sigma\in \mathrm{Thick},\ \text{else}\ \frac{a}{x_1},
```

```math
\mathrm{Ask}_\sigma(y)=\sum_{\nu=1}^{a}\lambda_{d,1}(\nu)\,\Big(\tfrac{y}{\nu}-w^{\mathrm{nom}}(\sigma_{-\nu}\cdot\sigma)\Big)^{+}.
```

Here $`\mathrm{Thick}`$ is the finite set of thick places of $`D`$, $`s`$ is the exponent of $`D`$, $`\Omega_{\mathrm{arch}}(P,s)`$ is the [archimedean constant](grh_big_omega.md), $`g`$ is the [product of the two level primes](grh_g_prod.md) of $`D`$, $`\lambda_{d,1}`$ is the [residue-class von Mangoldt weight](grh_lambda_class.md) for the prime $`d`$ of $`P`$ and modulus $`1`$, and $`\sigma_{-\nu}`$ is the [infinite place attached](grh_data_place_of_int.md) to $`-\nu`$. The notation $`t^{+}`$ is read as the positive part $`\max(t,0)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L151-L151)

```lean
def dirCost := ∑ σ, (D.jetSize (D.w 0 σ) - D.primeSum (D.nominalWeight σ) σ)
```
