---
type: definition
title: "The constant 2^{r₂} / √|d_E| attached to a number field E"
status: draft
depends_on: [lib_self_dual_haar_measure_adeles]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "volÔ"
  module: "Lib.Adelic.Adeles.AdditiveCharDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdditiveCharDefs.lean"
  lines: "21-21"
  statement_hash: "17f4912a8c62"
  proof_hash: "6f9a25a0fd88"
---

## Statement

For a number field $`E`$, we write $`\mathrm{vol}_{\widehat{\mathcal O}}(E)`$ for the nonnegative real number $`2^{r_2}/\sqrt{|d_E|}`$, where $`r_2`$ is the number of complex places of $`E`$ and $`d_E`$ is the discriminant of $`E`$.

**Scope and conventions.** $`E`$ is a number field.

**Definition.** Let $`r_2 := \#\{w\in V_E^\infty : w \text{ is complex}\}\in\mathbb N`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and let $`d_E\in\mathbb Z`$ be the discriminant of $`E`$, which is the discriminant of a $`\mathbb Z`$-basis of the ring of integers $`\mathcal O_E`$. Then

```math
\mathrm{vol}_{\widehat{\mathcal O}}(E) \;:=\; \frac{2^{r_2}}{\sqrt{|d_E|}}\ \in\ \mathbb R_{\ge 0},
```

where $`|d_E|\in\mathbb R_{\ge0}`$ is the absolute value of the integer $`d_E`$. The square root is the square root on $`\mathbb R_{\ge0}`$. The exponent $`r_2`$ is a natural number. The division is in $`\mathbb R_{\ge0}`$.

The value lies in $`\mathbb R_{\ge0}`$. Since $`d_E\neq 0`$ for a number field, the denominator is positive.

## Relation to the standard definition

This number is the volume of $`\widehat{\mathcal O}_E`$ under the [Self-dual Haar measure on the adele ring](../library/tate_fourier_analysis/definitions/lib_self_dual_haar_measure_adeles.md) of $`E`$ when Lebesgue measure $`dx\,dy`$, instead of the self-dual $`2\,dx\,dy`$, is used at each complex place. With the self-dual measure at every place, $`\widehat{\mathcal O}_E`$ has volume $`\lvert d_E\rvert^{-1/2}`$ instead.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdditiveCharDefs.lean#L21-L21)

```lean
def volÔ := 2 ^ InfinitePlace.nrComplexPlaces E / ‖discr E‖₊.sqrt
```
