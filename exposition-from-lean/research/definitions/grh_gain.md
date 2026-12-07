---
type: definition
title: "Divisibility gain of the chain of lifts"
status: draft
depends_on: [grh_tops, grh_data_a, grh_data_k, grh_local_ask, grh_forced_part, grh_data_2, grh_nominal_weight, grh_data_n1, grh_data_e, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gain"
  module: "New.Curve.LiveSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/LiveSum.lean"
  lines: "28-28"
  statement_hash: "ad82b0f7b6ce"
  proof_hash: "2fb1dd4745e2"
---

## Statement

Fix parameters $`P`$ and admissible data $`D\in\mathrm{Data}(P)`$. The gain $`\mathrm{gain}(p)`$ is a real number defined for every $`p\in\mathbb N`$. Write $`d`$ for the prime in the parameters, $`N_0`$ for their base cyclotomic parameter, and $`N_1=N_1(s)`$ for the [tower modulus](grh_data_n1.md), where $`s`$ is the exponent of $`D`$. Let $`\Phi`$ be the finite group of infinite places of the [field](grh_data_e.md) $`E`$ attached to $`D`$, identified with $`(\mathbb Z/N_1\mathbb Z)^\times`$. Let $`\mathrm{Tops}`$ be the set of [places whose class reduces](grh_tops.md) to $`1`$ modulo $`N_0`$. For $`\nu\in\mathbb Z`$, let $`\sigma_\nu`$ be the place corresponding to the residue class of $`\nu`$ modulo $`N_1`$ if $`\gcd(\nu,N_1)=1`$, and the identity place otherwise.

Let $`m`$ and $`r`$ be the natural numbers of $`D`$, and let $`k=\max\{r+1-m,0\}`$ be its [column rank](grh_data_k.md), using natural-number subtraction as in item 7 of the [total-function conventions](grh_formalization_conventions.md). With the data's scales $`x=\exp(\log x)`$ and $`b=\exp(\log b)`$, set $`a=N_1\max\{\lceil xb/N_1\rceil,0\}`$, the [rounded weight scale](grh_data_a.md). Write $`x_1`$ for the scale with stored logarithm $`\log x_1`$. Let $`\mathrm{Thick}\subseteq\Phi`$ be the finite subset of thick places stored in the [admissible datum](grh_data_2.md) $`D`$. For $`\sigma\in\Phi`$, the [nominal weight](grh_nominal_weight.md) $`w^{\mathrm{nom}}(\sigma)`$ is $`a/x`$ if $`\sigma\in\mathrm{Thick}`$ and $`a/x_1`$ otherwise.

For $`y\in\mathbb R`$ and $`\sigma\in\Phi`$, the [local ask](grh_local_ask.md) is

```math
\mathrm{ask}_{D,p}(y,\sigma)=\frac{1-\chi_K(p)}{2}\sum_{\substack{e\in\mathbb N,\ e>0\\ e\text{ odd or }p=d}}\left(\frac{y}{p^e}-w^{\mathrm{nom}}\bigl(\sigma_{-(p^e)}\cdot\sigma\bigr)\right)^+,
```

where $`\chi_K(p)`$ is the Legendre symbol of $`p`$ modulo $`d`$, $`u^+=\max\{u,0\}`$, and the product inside $`w^{\mathrm{nom}}`$ uses the group law on $`\Phi`$. The series uses zero terms at all other exponents. The sum and real division use items 17 and 2, respectively, of the [total-function conventions](grh_formalization_conventions.md).

The [forced part](grh_forced_part.md) is $`F_D(p)=\sum_{\sigma\in\Phi}\mathrm{ask}_{D,p}(w^{\mathrm{nom}}(\sigma),\sigma)`$. We write $`\mathrm{gain}(p)`$ for the divisibility gain of the chain of lifts:

```math
\mathrm{gain}(p)=m\left(\sum_{\tau\in \mathrm{Tops}}\mathrm{ask}_{D,p}(a,\tau)+kF_D(p)\right).
```

The natural numbers in real-valued expressions are viewed as real numbers, and the index $`-(p^e)`$ of $`\sigma`$ is taken in $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/LiveSum.lean#L28-L28)

```lean
/-- The divisibility asked of the chain of lifts at p: gain(p) = m(∑_τ ask_p(a, τ) + k·F(p)), τ
over the tops; see `Data.localAsk`, `Data.forcedPart`. -/
def gain := D.m * (∑ τ ∈ D.tops, D.localAsk p D.a τ + D.k * D.forcedPart p)
```
