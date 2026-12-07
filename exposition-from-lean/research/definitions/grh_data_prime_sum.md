---
type: definition
title: "Weighted prime sum at an infinite place"
status: draft
depends_on: [grh_data_a, grh_lambda_class, grh_nominal_weight, grh_data_place_of_int, grh_parameters_2, grh_data_2, grh_data_n1, grh_data_e, grh_data_phi, grh_place_mul_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.primeSum"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "138-139"
  statement_hash: "06e6f0d524da"
  proof_hash: "ee88018f83e5"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) with prime $`d`$, and let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$. Write $`s`$ for the exponent of $`D`$, $`N_1`$ for its [cyclotomic order](grh_data_n1.md), and $`E`$ for the [attached field](grh_data_e.md), the extension of $`\mathbb Q(\sqrt{-d})`$ obtained by adjoining a primitive $`N_1`$th root of unity. Let $`\Phi`$ be the [group of infinite places](grh_data_phi.md) of $`E`$, with the group law transported from $`\mathrm{Gal}(E/\mathbb Q(\sqrt{-d}))`$ by the identification in the data. For an integer $`j`$, write $`\sigma_j`$ for the [infinite place attached](grh_data_place_of_int.md) to $`j`$: the place corresponding to the residue class of $`j`$ under the [cyclotomic isomorphism](grh_place_mul_equiv.md) $`\mathrm{cyc}`$ when that class is a unit modulo $`N_1`$, and the identity place otherwise.

Set $`x=\exp(\log x)`$, $`x_1=\exp(\log x_1)`$, and $`b=\exp(\log b)`$. Let $`a`$ be the [least natural multiple](grh_data_a.md) of $`N_1`$ that is at least $`xb`$, and let $`\mathrm{Thick}`$ be the finite set of thick places of $`D`$. For $`\tau\in\Phi`$, the [nominal weight](grh_nominal_weight.md) is

```math
w^{\mathrm{nom}}(\tau)=\begin{cases}
a/x,&\tau\in \mathrm{Thick},\\
a/x_1,&\tau\notin \mathrm{Thick}.
\end{cases}
```

For every $`y\in\mathbb R`$ and $`\sigma\in\Phi`$, we write $`\mathrm{Ask}_\sigma(y)`$ for the weighted prime sum, the real number

```math
\mathrm{Ask}_\sigma(y)=
\sum_{\substack{\nu\in\mathbb N\\1\le\nu\le a}}
\Lambda(\nu)\left(1-\left(\frac{\nu}{d}\right)\right)
\max\!\left\{\frac{y}{\nu}-w^{\mathrm{nom}}\!\left(\sigma_{-\nu}\,\sigma\right),\,0\right\}.
```

Here $`-\nu`$ is formed in $`\mathbb Z`$, the product $`\sigma_{-\nu}\sigma`$ uses the group law on $`\Phi`$, and $`y/\nu`$ is real division. The function $`\Lambda`$ is the von Mangoldt function, with value $`\log p`$ on $`p^k`$ for primes $`p`$ and integers $`k\ge1`$, and zero elsewhere. The symbol $`\left(\frac{\nu}{d}\right)`$ is the Legendre symbol, with value zero when $`d\mid\nu`$. The weight $`\Lambda(\nu)(1-(\frac{\nu}{d}))`$ is the [residue-class von Mangoldt weight](grh_lambda_class.md) $`\lambda_{d,1}(\nu)`$ with modulus $`1`$, so every index satisfies its congruence condition. An empty sum has value zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L138-L139)

```lean
/-- For real y and a place σ, the sum over 1 ≤ ν ≤ a of Λ(ν)(1 − (ν/d))·max(y/ν − w(−ν·σ), 0), with
w = `Data.nominalWeight`. -/
def primeSum σ := ∑ ν ∈ .Icc 1 D.a,
  lambdaClass P.d 1 ν * (y / ν - D.nominalWeight (D.placeOfInt (-ν) * σ))⁺
```
