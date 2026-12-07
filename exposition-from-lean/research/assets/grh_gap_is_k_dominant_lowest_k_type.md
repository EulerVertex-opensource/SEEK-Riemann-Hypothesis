---
type: lemma
title: "The lowest K-type of a parameter with a gap is K-dominant"
status: draft
source:
  kind: note
depends_on: [grh_two_mul_lowest_k_type]
uses_definitions: [grh_hc_param_2, grh_hc_param_has_gap, grh_lowest_k_type]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.HasGap.isKDominant_lowestKType"
  module: "Lib.DiscreteSeries.FlenstedJensen.FlenstedJensenInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/FlenstedJensenInvariance.lean"
  lines: "57-62"
---

## Statement

Let $`n`$ be a finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`h\in\mathbb R`$, and let $`l`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$. Then its [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda`$ is $`K`$-dominant for the order $`-l`$ relative to $`\varepsilon`$: for all $`i,j\in n`$ with $`\varepsilon(i)=\varepsilon(j)`$ and $`l(j)< l(i)`$, one has $`\Lambda(j)\le\Lambda(i)`$.

## Proof

Let $`i,j\in n`$ with $`\varepsilon(i)=\varepsilon(j)`$ and $`l(j)< l(i)`$. By [twice the lowest](grh_two_mul_lowest_k_type.md) $`K`$-type, $`2\Lambda(k)=l(k)+2\rho_{\ne}(k)-2\rho_{=}(k)`$ for every $`k`$, where $`2\rho_{=}`$ and $`2\rho_{\ne}`$ are the signed counts over indices of equal and of different sign. Since $`\varepsilon(i)=\varepsilon(j)`$, both counts at $`i`$ and at $`j`$ run over the same indices, and $`l`$ is injective, so comparing contributions index by index gives

```math
2\rho_{=}(i)-2\rho_{=}(j)=2+2a,\qquad 2\rho_{\ne}(i)-2\rho_{\ne}(j)=2b\ge0,
```

where $`a`$ and $`b`$ are the numbers of indices $`k`$ with $`l(j)< l(k)< l(i)`$ and with $`\varepsilon(k)=\varepsilon(i)`$, respectively $`\varepsilon(k)\ne\varepsilon(i)`$. (The indices $`i`$ and $`j`$ contribute $`1`$ each to the first difference, indices strictly between contribute $`2`$, and all others contribute $`0`$.) Hence

```math
2\bigl(\Lambda(i)-\Lambda(j)\bigr)=l(i)-l(j)-2-2a+2b\ge l(i)-l(j)-2-2a.
```

By the parity condition all values of $`l`$ are congruent modulo $`2`$, and they are distinct, so at most $`(l(i)-l(j))/2-1`$ of them lie strictly between $`l(j)`$ and $`l(i)`$. Thus $`2a\le l(i)-l(j)-2`$, and $`\Lambda(j)\le\Lambda(i)`$. The gap condition itself is not needed.

## Formalization

```lean
lemma HCParam.HasGap.isKDominant_lowestKType : IsKDominant ε (-l) l.lowestKType :=
```
