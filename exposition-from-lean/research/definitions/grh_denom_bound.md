---
type: definition
title: "Denominator bound attached to a pair"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_data_pair, grh_g_prod, grh_data_f]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.Pair.denomBound"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "235-236"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md), with prime $`d`$, and let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, with CM field $`E`$. Write $`g=g_0g_1`$ for the [product of the two primes](grh_g_prod.md) of $`D`$, $`\Phi`$ for the set of infinite places of $`E`$, and $`f=|\Phi|`$ for [their number](grh_data_f.md). Let $`p=(\nu,c,\psi,z)`$ be a [pair](grh_data_pair.md) of $`D`$. The denominator bound of $`p`$ is the natural number

```math
\mathrm{den}(p)=g^{\,2f\cdot(2z)}\,(g\,d)^{\deg(p)},\qquad \deg(p)=\sum_{\tau\in\Phi}\bigl(c(\tau)-z\bigr).
```

Each difference $`c(\tau)-z`$ is a subtraction in $`\mathbb N`$; it has its ordinary value because $`z\le c(\tau)`$ for a pair.
