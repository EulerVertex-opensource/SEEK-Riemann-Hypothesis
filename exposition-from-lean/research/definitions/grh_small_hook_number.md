---
type: definition
title: "Hook number of the untwisted minus weight in the small rank"
status: draft
source:
  kind: note
  location: "Appendix A, item A.444 of the paper"
depends_on: [grh_parameters_2, grh_data_2, grh_data_e, grh_row_index, grh_data_w, grh_tame_char_one, grh_aux_pair]
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "smallHookNumber"
  module: "New.Rows.ComparisonForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/ComparisonForms.lean"
  lines: "17-17"
---

## Statement

Let $`P`$ be a parameter record ([Definition A.363 on admissible parameters](grh_parameters_2.md)), let $`D`$ be admissible data for $`P`$ ([Definition A.373 on admissible data](grh_data_2.md)) with natural-number entries $`m_D,r_D\in\mathbb N`$, and let $`j\in\mathbb N`$ satisfy $`1\le j\le m_D`$. Let $`\Phi`$ be the set of infinite places of the CM field $`E=E_D`$ attached to $`D`$ ([Definition A.351 on the CM field attached to admissible data](grh_data_e.md)). Let $`I_{Y_0}=I_Y(D)`$ be the row index set of $`Y_0`$ attached to $`D`$ ([Definition A.311 on the row index set](grh_row_index.md)), and put $`t=5r_D`$. At each $`\tau\in\Phi`$ use the same rank

```math
N_\tau=\left|I_{Y_0}\sqcup\mathrm{Fin}\bigl(\max(t-9m_D-1-r_D,0)\bigr)\right|.
```

Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, and $`\mathrm{Fin}(0)`$ is empty. Let $`a\colon\Phi\times\mathbb N\to\mathbb Z`$, $`(\tau,k)\mapsto a_\tau(k)=l^{\mathrm{row}}(\tau,k)`$, be the integer row parameter of $`D`$, and let $`w\colon\mathbb N\times\Phi\to\mathbb N`$, $`(i,\tau)\mapsto w_i(\tau)=w^{\mathrm{stage}}(i,\tau)`$, be the natural-number stage weight of $`D`$ ([Definition A.360 on weights at infinite places](grh_data_w.md)). Write $`1=\mathbf 1_{\mathrm{tame}}`$ for the [trivial weight-zero tame character](grh_tame_char_one.md) of $`D`$ (Definition 6.4 of the paper). Its character on the norm-one adeles of $`E`$ is constant $`1`$, its twist set is $`Q=\varnothing`$, and at each finite place $`v`$ its residue character is $`1`$ on the units of the residue field and $`0`$ at zero. Put $`O_{1,j}=O_D(1,j)`$, the untwisted auxiliary pair of [Definition A.443 on the auxiliary pair attached to a tame character and an index](grh_aux_pair.md). For $`\tau\in\Phi`$ and $`h\in\mathbb N`$, set $`\kappa_\tau(h)=k^-_{O_{1,j}}(\tau,h)`$, the number of minus columns of height $`h`$ at $`\tau`$ in this pair. Its minus column-count formula, with $`w_j(\tau)`$ and $`\lfloor t/2\rfloor`$ coerced to $`\mathbb Z`$, gives

```math
\kappa_\tau(h)=\max\!\left(\min\!\left\{a_\tau\bigl((r_D\mathbin{\dot{-}}h)\mathbin{\dot{-}}1\bigr),-w_j(\tau)-\left\lfloor t/2\right\rfloor\right\}-a_\tau(r_D\mathbin{\dot{-}}h)-1,\;0\right),
```

where $`u\mathbin{\dot{-}}v=\max(u-v,0)`$ is natural-number subtraction, the arithmetic inside the outer maximum is in $`\mathbb Z`$, and the outer maximum implements conversion from $`\mathbb Z`$ to $`\mathbb N`$.

Take a matrix $`X`$ of independent indeterminates over $`\mathbb Z`$ with rows and columns indexed by $`\bigsqcup_{\tau\in\Phi}\mathrm{Fin}(N_\tau)`$. Let $`\Delta_{\tau,h}(X)`$ be the leading principal $`h\times h`$ minor of the block indexed by $`\tau`$, with $`\Delta_{\tau,0}=1`$. Form the polynomial

```math
f(X)=\prod_{\tau\in\Phi}\prod_{0\le h<N_\tau}\Delta_{\tau,h}(X)^{\kappa_\tau(h)},
```

where an empty product is $`1`$. The small hook number $`H^\circ(j)`$ at stage $`j`$ is the integer

```math
\left. f(\partial)f(X)\right|_{X=0}.
```

Here $`f(\partial)`$ is the differential operator obtained by replacing each matrix variable by the corresponding formal partial derivative.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/ComparisonForms.lean#L17-L17)

```lean
abbrev smallHookNumber := hookNumber (untwistedAuxPair j).colsMinus (rankAt D.SmallIndex)
```
