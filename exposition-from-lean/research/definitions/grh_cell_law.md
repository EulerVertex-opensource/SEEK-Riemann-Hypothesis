---
type: definition
title: "Weighted pushforward measure for a complex Bruhat cell"
status: draft
depends_on: [grh_cell_density, grh_cell_chart_2, grh_shape_2, grh_floor_weyl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cellLaw"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "97-97"
  statement_hash: "85ddb9ba6cd8"
  proof_hash: "4e71a3cc2015"
uses_definitions: []
---

## Statement

Let $`\mathfrak s`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`k=|\kappa|`$, and let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, the identity Gram matrix on the summand with basis $`(x_i)_{i\in\kappa}`$, and Gram entry $`-1`$ on the remaining line spanned by $`z`$. For every $`l\in\mathbb N`$, we write $`\omega^{\mathrm{cell}}_l`$ for the measure on $`G_1`$ given by

```math
\omega^{\mathrm{cell}}_l=(c\mapsto s^{\mathrm{cell}}_l(c)^{-1})_*\bigl(D^{\mathrm{cell}}_l(c)\,dc\bigr),
```

where $`dc`$ is Lebesgue measure on $`\mathbb C`$ and the [cell density](grh_cell_density.md) $`D^{\mathrm{cell}}_l\colon\mathbb C\to[0,\infty]`$ is

```math
D^{\mathrm{cell}}_l(c)=\begin{cases}
|c|^{2(k-1)+4(\varrho-l)}, & l<\varrho,\\
\dfrac{2\pi^k}{(k-1)!}\bigl(\max\{|c|^2-1,0\}\bigr)^{k-1}, & l\ge\varrho.
\end{cases}
```

The subtractions in the natural-number exponents are truncated at zero, and a zeroth power is $`1`$ even at zero. The second branch is a nonnegative real value viewed as an extended nonnegative real.

The [cell chart](grh_cell_chart_2.md) $`s^{\mathrm{cell}}_l(c)`$ is defined as follows. Put $`a=c/\min\{1,|c|\}`$, with complex division by zero defined to be zero. If $`l=\varrho`$ and $`|a|\ge1`$, then $`s^{\mathrm{cell}}_l(c)`$ fixes the other basis vectors and has matrix

```math
\begin{pmatrix}
\overline a & t\\
-t & -a
\end{pmatrix},\qquad t=\sqrt{|a|^2-1},
```

on the ordered pair $`(x_{k_0},z)`$. In every other case $`s^{\mathrm{cell}}_l(c)`$ is the [floor Weyl element](grh_floor_weyl.md) $`s_l(c)`$. For $`l<\varrho`$ and $`c\ne0`$, this element sends $`e_{l+1}`$ to $`ce^*_{l+1}`$ and $`e^*_{l+1}`$ to $`e_{l+1}/\overline c`$ in one-based numbering, fixing the other basis vectors. For $`l\ge\varrho`$ or $`c=0`$, the floor Weyl element is the identity.

The pushforward is taken as follows. When $`c\mapsto s^{\mathrm{cell}}_l(c)^{-1}`$ is almost everywhere measurable for $`D^{\mathrm{cell}}_l(c)\,dc`$, the measure of a measurable set $`Y\subseteq G_1`$ is the integral of $`D^{\mathrm{cell}}_l`$ over $`\{c\in\mathbb C:s^{\mathrm{cell}}_l(c)^{-1}\in Y\}`$ with respect to $`dc`$. If that almost-everywhere measurability condition fails, the pushforward is the zero measure.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L97-L97)

```lean
/-- The measure on G₁ that is the image of the density `cellDensity` of floor l times dc on ℂ
under c ↦ w_l(c)⁻¹ (`cellChart`). -/
abbrev cellLaw l := (volume.withDensity (cellDensity 𝔰 l)).map fun c ↦ (cellChart 𝔰 l c)⁻¹
```
