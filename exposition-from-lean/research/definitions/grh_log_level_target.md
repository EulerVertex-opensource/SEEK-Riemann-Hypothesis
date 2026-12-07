---
type: definition
title: "Logarithmic level target"
status: draft
depends_on: [grh_g_prod, grh_nominal_weight, grh_data_f, grh_parameters_2, grh_data_2, grh_data_e]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.logLevelTarget"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "133-134"
  statement_hash: "665346d286ab"
  proof_hash: "224c49d8affe"
uses_definitions: []
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P`$ and every [admissible datum](grh_data_2.md) $`D`$ for $`P`$, we write $`\lambda_N`$ for the real number

```math
\lambda_N=m\left(\frac{\sum_{v\in\Phi_E}\log w^{\mathrm{nom}}(v)}{f}\right)+(m-1)\log\left(\frac{g\,\mathrm{rd}_E}{2\pi}\right)-\frac{15}{2}\log b.
```

Here $`m\in\mathbb N`$ is the number of theta lifts, $`\log b\in\mathbb R`$ is the stored logarithm of the scale $`b`$, and $`g=g_0g_1\in\mathbb N`$ is the [product of the two primes](grh_g_prod.md) in the datum. The field $`E`$ is the [cyclotomic extension](grh_data_e.md) of $`K=\mathbb Q(\sqrt{-d})`$ of order $`N_1`$. The set $`\Phi_E`$ consists of all infinite places of $`E`$, $`f=\#\Phi_E`$ is their [number](grh_data_f.md), and $`\mathrm{rd}_E=|\mathrm{disc}(E)|^{1/[E:\mathbb Q]}`$ is its root discriminant.

Let $`x`$ and $`x_1`$ be the scales with stored logarithms $`\log x`$ and $`\log x_1`$, and $`b=\exp(\log b)`$. The natural number $`a`$ is $`N_1\lceil xb/N_1\rceil_{\mathbb N}`$, where $`\lceil t\rceil_{\mathbb N}=\max(0,\lceil t\rceil)`$. The [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}(v)`$ is $`a/x`$ for $`v`$ in the set $`\mathrm{Thick}`$ of thick places and $`a/x_1`$ otherwise.

The quotients and the subtraction $`m-1`$ in the formula for $`\lambda_N`$ are real operations. Real division by zero has value $`0`$, and $`\log`$ is the natural logarithm with the conventions $`\log 0=0`$ and $`\log(-t)=\log t`$ for $`t>0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L133-L134)

```lean
/-- The real number λ = m·(mean over infinite places v of log w(v)) + (m − 1) log(g·rd_E/2π) −
(15/2) log b, with w = `Data.nominalWeight`, g = g₀g₁. -/
def logLevelTarget := D.m * ((∑ v, .log (D.nominalWeight v)) / D.f) + (D.m - 1) * .log
  (D.gProd * D.rootDisc / (2 * .pi)) - 15 / 2 * D.logB
```
