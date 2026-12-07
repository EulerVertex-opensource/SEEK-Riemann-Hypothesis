---
type: definition
title: "Classes of the small definite space at principal level the square of the conjugate generator"
status: draft
depends_on: [grh_parameters_2, grh_data_2, grh_row_index, grh_data_t, grh_pi_g_bar, grh_std_space_2, grh_space_gamma_f, grh_data_e]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.SmallClasses"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "43-44"
uses_definitions: [grh_principal_level, grh_std_classes]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) over $`P`$ with [field](grh_data_e.md) $`E`$, number of lifts $`m`$, row rank $`r`$, [row index set](grh_row_index.md) $`R`$ and [natural number](grh_data_t.md) $`t=5r`$. The small index set is
```math
S=R\sqcup\mathrm{Fin}\bigl(((t\mathbin{\dot{-}} 9m)\mathbin{\dot{-}} 1)\mathbin{\dot{-}} r\bigr),
```
with $`a\mathbin{\dot{-}} b=\max(a-b,0)`$; the standard definite space $`V^\circ=I_S`$ is the small definite space of $`D`$. Let $`\varpi`$ be the [conjugate generator](grh_pi_g_bar.md) of $`D`$.

Write $`G_f(S)=\{g\in\mathrm{GL}_S(\mathbb A_{E,f}):g^*g=1\}`$, $`K_0(S)=G_f(S)\cap\mathrm{GL}_S(\widehat{\mathcal O}_E)`$ and
```math
K_S(\varpi^2)=\{g\in K_0(S):\ (g-1)_{xy}\in\varpi^2\widehat{\mathcal O}_E\ \text{for all }x,y\in S\},
```
the principal level of $`\varpi^2`$. The set of small classes of $`D`$ is the double coset set
```math
\mathcal C=\Gamma_{I_S,f}\backslash G_f(S)/K_S(\varpi^2),
```
where $`\Gamma_{I_S,f}`$ is the [image of the rational points](grh_space_gamma_f.md) of the [standard definite space](grh_std_space_2.md) $`I_S`$ in $`G_f(S)`$. It is finite. For $`c\in\mathcal C`$ we write $`g_c\in G_f(S)`$ for the fixed representative of $`c`$ used throughout (the representative chosen by the quotient).

## Formalization

```lean
abbrev SmallClasses {P : Parameters} (D : Data P) :=
  StdClasses (principalLevel D.SmallIndex (D.piGBar ^ 2))
```
