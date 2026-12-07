---
type: definition
title: "Hecke value product for a lift index and a twist"
status: draft
source:
  kind: note
  location: "Appendix A, item A.420 of the paper"
depends_on: [grh_parameters_2, grh_data_2, grh_lift_index, grh_data_twist, grh_data_e, grh_pi_g_bar, grh_data_t]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "Data.heckeValueProd"
  module: "New.Rows.Separation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/Separation.lean"
  lines: "63-65"
---

## Statement

For [admissible parameters](grh_parameters_2.md) $`P'`$, [admissible data](grh_data_2.md) $`D`$ for $`P'`$, a [lift index](grh_lift_index.md) $`j`$ (namely a natural number with $`1\le j\le m_D`$, where $`m_D`$ is the number of theta lifts of $`D`$), and a [twist](grh_data_twist.md) $`\vartheta`$ for $`D`$, this definition assigns the complex product of the three twisted Hecke value factors attached to the three line pairs of $`D`$ at $`j`$.

Let $`K`$ be the quadratic field of $`P'`$, let $`E=E_D`$ be the [CM field attached to the datum](grh_data_e.md) $`D`$, let $`\vartheta_{\mathrm{aut}}\in\widehat{[U(1)]}(E)`$ be the continuous circle-valued character of the norm-one adeles $`U(1)(\mathbb A_E)`$ underlying $`\vartheta`$ (trivial on the diagonally embedded norm-one elements of $`E^\times`$), and let $`Q_\vartheta`$ be the finite set of finite places of $`E`$ supporting the tame part of $`\vartheta`$. Let $`S_D`$ be the set of chosen finite places of $`E`$, namely those finite places $`w\in\Sigma_f(E)`$ (identified with nonzero prime ideals $`\mathfrak p_w\subset\mathcal O_E`$) for which $`\mathfrak p_w`$ contains the complex conjugate $`\overline{\iota(\pi_G)}`$ (denoted $`\overline{\pi_G}`$ in the [definition of the conjugate of the image of π_G](grh_pi_g_bar.md)) of the image of the element $`\pi_G\in\mathcal O_K`$ of $`D`$ under the canonical map $`\iota\colon\mathcal O_K\to\mathcal O_E`$. Set

```math
T=S_D\cup Q_\vartheta,
\qquad I=\{\varnothing,+1,-1\}.
```

The index set $`I`$ labels the three line pairs $`p_i=(\nu_i,c_i,\psi_i,z_i)`$ of $`D`$ at $`j`$, identifying $`\varnothing`$ with the absent-sign (unsigned) case, $`+1`$ with the positive-sign case, and $`-1`$ with the negative-sign case. For each $`i\in I`$, $`\nu_i\in\widehat{[U(1)]}(E)`$ is the norm-one adelic character and $`z_i\in\mathbb N`$ is the natural-number cutoff of $`p_i`$, satisfying $`1\le z_i\le t_{\mathrm{aux},D}=5r_D`$ (where $`r_D`$ is the row rank of $`D`$, as in the [definition of the auxiliary cutoff](grh_data_t.md)). Set

```math
\epsilon_{\varnothing}=\epsilon_{+1}=1,
\qquad \epsilon_{-1}=-1.
```

Then the Hecke value product $`\Gamma_D^{\mathrm{Hecke}}(j,\vartheta)\in\mathbb C`$ (also written $`\Gamma_j(\vartheta)`$) is defined by

```math
\Gamma_D^{\mathrm{Hecke}}(j,\vartheta)
=\prod_{i\in I}
\mathcal L^{\mathrm{Hecke}}\bigl(T,(\nu_i\vartheta_{\mathrm{aut}}^{\epsilon_i})^{-1},z_i\bigr),
```

where $`\mathcal L^{\mathrm{Hecke}}`$ is the norm-weighted product of squared partial Hecke $`L`$-values, embedded in $`\mathbb C`$ via the inclusion $`\mathbb R\hookrightarrow\mathbb C`$. Here $`(\nu_i\vartheta_{\mathrm{aut}}^{\epsilon_i})^{-1}`$ denotes the inverse character in $`\widehat{[U(1)]}(E)`$ under pointwise multiplication, not the reciprocal of an $`L`$-value.

Explicitly, for any subset $`S\subseteq\Sigma_f(E)`$ of finite places of $`E`$, any character $`\eta\in\widehat{[U(1)]}(E)`$, and any $`e\in\mathbb N`$,

```math
\mathcal L^{\mathrm{Hecke}}(S,\eta,e)
=P(S)^{e^2}
\prod_{a=1}^{e}\lvert L^S(\eta,a)\rvert^2,
\qquad
P(S)=\begin{cases}
\displaystyle\prod_{w\in S}q_w, & S\text{ finite},\\
1, & S\text{ infinite},
\end{cases}
```

where $`q_w=\#(\mathcal O_E/\mathfrak p_w)`$ is the residue-field cardinality (absolute norm) of $`w`$. The norm factor $`P(S)`$ is formed in $`\mathbb N`$ and viewed in $`\mathbb R`$; it follows the finite-support product convention, multiplying the factors different from $`1`$ when the multiplicative support is finite (with empty product $`1`$) and returning $`1`$ when the multiplicative support is infinite, which occurs whenever $`S`$ is infinite because $`q_w>1`$ for every finite place $`w`$. The product over $`1\le a\le e`$ is $`1`$ when $`e=0`$, with each $`a`$ viewed as a real argument. The function $`L^S(\eta,\cdot)\colon\mathbb R\to\mathbb C`$ is the partial Euler product attached to the base-change idele character $`\chi(x)=\eta(x/\bar x)`$ of $`E`$ and the conjugate-closed set $`S\cup\overline S`$ (where $`\overline S=\{\bar w\mid w\in S\}`$ is the set of complex-conjugate places of $`S`$): for each finite place $`w`$ of $`E`$, set $`a_w=0`$ if $`w\in S\cup\overline S`$, and set $`a_w=\chi_w(\varpi_w)=\eta(x_w/\overline{x_w})`$ if $`w\notin S\cup\overline S`$, where $`\varpi_w`$ is the chosen uniformizer of $`E_w`$ and $`x_w\in\mathbb A_E^\times`$ is the idele with component $`\varpi_w`$ at $`w`$ and $`1`$ at every other place (finite or infinite). For real $`s>1`$, $`L^S(\eta,s)`$ equals the absolutely convergent Euler product $`\prod_{w\notin S\cup\overline S}(1-a_w q_w^{-s})^{-1}=\exp\bigl(-\sum_w\log(1-a_w q_w^{-s})\bigr)`$ (using the principal complex logarithm); at $`s=1`$ it takes the right-hand limit $`\lim_{t\downarrow 1}L^S(\eta,t)`$ when this finite limit exists, and an unspecified complex value at $`s=1`$ otherwise and for all $`s<1`$, with no additional convergence or nonvanishing hypothesis imposed. When $`\chi`$ is unramified at every finite place $`w\notin S\cup\overline S`$ (that is, $`\chi_w`$ is trivial on $`\mathcal O_{E_w}^\times`$), the value $`\chi_w(\varpi_w)`$ is independent of the choice of uniformizer and the Euler product for $`s>1`$ (and its right-hand limit at $`s=1`$, when finite) coincides with the standard partial Hecke $`L`$-function of $`\chi`$ with the Euler factors at $`S\cup\overline S`$ omitted. At a ramified place $`w\notin S\cup\overline S`$, however, $`L^S(\eta,\cdot)`$ retains the uniformizer-dependent factor $`(1-\chi_w(\varpi_w)q_w^{-s})^{-1}`$, whereas the usual local Hecke factor is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/Separation.lean#L63-L65)

```lean
noncomputable def Data.heckeValueProd {P} {D : Data P} (j : D.LiftIndex) (ϑ : D.Twist) := ∏ i,
    (lValueProd ({w | D.IsChosen w} ∪ ϑ.Q) ((linePair j i).ν * ϑ.toAutChar ^ (i.getD 1).1)⁻¹
  (linePair j i).z : ℂ)
```
