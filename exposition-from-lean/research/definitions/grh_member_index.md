---
type: definition
title: "Member choices: a matrix modulo the square of the chosen modulus and a line choice"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_row_index, grh_untwisted_modulus, grh_pi_g_bar, grh_std_space_2, grh_space_gamma_f, grh_reduced_half_gap, grh_data_phi, grh_data_e]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.MemberIndex"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "125-126"
uses_definitions: [grh_big_index]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md), let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$ with [field](grh_data_e.md) $`E`$, number of lifts $`m`$, row rank $`r`$ and [row index set](grh_row_index.md) $`R`$, and let $`j`$ be in the [lift index set](grh_lift_index.md), so $`1\le j\le m`$. Write $`\mathrm{Fin}(n)=\{0,\dots,n-1\}`$, $`\sqcup`$ for the ordered tagged disjoint union, $`\Phi`$ for the [set of infinite places](grh_data_phi.md) of $`E`$, and $`a\mathbin{\dot{-}} b=\max(a-b,0)`$.

*Index sets.* The carrier index set, the flat index set and the big index set are
```math
C=\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m),\qquad F=\mathrm{Fin}(6m+1),\qquad B_j=\bigl(R\sqcup(\mathrm{Fin}(j)\sqcup\mathrm{Fin}(2m+(m\mathbin{\dot{-}} j)))\bigr)\sqcup F .
```
The middle block $`\mathrm{Fin}(j)\sqcup\mathrm{Fin}(2m+(m\mathbin{\dot{-}} j))`$ is the padding index set.

*Residue ring.* Let $`\varpi`$ be the [conjugate generator](grh_pi_g_bar.md) of $`D`$ and $`\mathfrak m_{\mathrm{unt}}(2)`$ the [untwisted modulus](grh_untwisted_modulus.md) of exponent $`2`$; its ideal is $`M^2=(\varpi^2)`$, with $`M`$ the product of the chosen primes. Put $`R_0=\mathcal O_E/M^2`$.

*Principal levels and classes.* For a finite index set $`n`$ let $`G_f(n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, $`K_0(n)=G_f(n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, and for an integer $`a\in\mathcal O_E`$ let the principal level be
```math
K_n(a)=\{g\in K_0(n):\ (g-1)_{xy}\in a\,\widehat{\mathcal O}_E\ \text{for all }x,y\in n\}.
```
The standard classes at a level $`K\le G_f(n)`$ are the double cosets $`\Gamma_{I_n,f}\backslash G_f(n)/K`$, where $`\Gamma_{I_n,f}`$ is the [image of the rational points](grh_space_gamma_f.md) of the [standard definite space](grh_std_space_2.md) $`I_n`$.

*Line choices.* Let $`H=\max\{h_2-\lfloor(t+1)/2\rfloor,0\}`$ be the [reduced half-gap](grh_reduced_half_gap.md). A line choice is a pair $`(c,\lambda)`$ of a standard class $`c\in\Gamma_{I_F,f}\backslash G_f(F)/K_F(\varpi^2)`$ and a function
```math
\lambda:\Phi\to\mathrm{Fin}(H)\to\mathrm{Fin}(2m)\to F,
```
that is, at each infinite place $`H`$ ordered lists of $`2m`$ flat indices (repetitions allowed).

*Member choices.* The set $`\mathcal M_j`$ of member choices of $`D`$ at $`j`$ consists of the pairs $`i=(i_1,i_2)`$ with $`i_1\in\mathrm{Mat}_{C\times B_j}(R_0)`$ and $`i_2`$ a line choice:
```math
\mathcal M_j=\mathrm{Mat}_{C\times B_j}(R_0)\times\{\text{line choices}\}.
```
It is a finite set.

## Formalization

```lean
abbrev MemberIndex :=
  Matrix D.CarrierIndex (BigIndex j) (D.untwistedModulus 2).ResRing × D.LineChoice
```
