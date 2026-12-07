---
type: definition
title: "The Siegel constant $c_*$"
status: draft
depends_on: [grh_shape_k, grh_volud4, grh_filling_2]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.siegelConst"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "161-162"
  statement_hash: "fcacb56a6649"
  proof_hash: "40bd7262c700"
---

## Statement

Let $`E`$ be a CM number field with a CM type, $`\mathfrak s`$ a shape, and $`S`$ a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`k=|\kappa|`$ for the [number of indices](grh_shape_k.md) of $`\mathfrak s`$ (the cardinality of its index set $`\kappa`$), $`N`$ for the prime natural-number component of $`S`$ (viewed in $`\mathbb R`$, where it is positive), $`f=\#\mathrm{Inf}(E)`$ for the [number of infinite places](grh_num_inf_places.md) of $`E`$, $`D=\mathrm{disc}E`$ for the integer discriminant, and

```math
\mathrm{vol}_{\widehat{\mathcal O}}(E)=\frac{2^{r_2}}{\sqrt{|D|}}
```

for the [constant attached](grh_volud4.md) to $`E`$, where $`r_2`$ is the number of complex places, used as a natural-number exponent. We write $`c_*`$ for the real number

```math
c_*=\left(\frac{\pi^k}{(k-1)!\,N^k}\right)^f\cdot\sqrt{\sqrt{|D|}}\cdot\mathrm{vol}_{\widehat{\mathcal O}}(E)^k.
```

Here $`(k-1)!`$ is the factorial of the natural-number predecessor of $`k`$, $`\pi`$ is the real number $`\pi`$, and the first power $`f`$ is a natural-number power of a real number.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L161-L162)

```lean
/-- The constant c_* = ((2π)^k rd_E^(1/2−k) / ((k−1)! N^k))^f, with k = |κ|, rd_E the root
discriminant and f the number of infinite places. -/
def siegelConst :=
  (π ^ 𝔰.k / (𝔰.k - 1).factorial / S.N ^ 𝔰.k) ^ numInfPlaces E * √√|discr E| * volÔ E ^ 𝔰.k
```
