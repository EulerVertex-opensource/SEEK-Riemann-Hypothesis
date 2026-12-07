---
type: definition
title: "Main energy of a filling datum"
status: draft
depends_on: [grh_column_dim, grh_bessel_degree, grh_mass_2, grh_shape_r, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.mainEnergy"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "276-276"
  statement_hash: "9d11ee66c4c7"
  proof_hash: "3e08a03b5599"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`k=|\kappa|`$ and $`r=2\varrho+k+1`$ for the [rank of the whole space](grh_shape_r.md).

For the standard definite Hermitian space of rank $`t`$ over $`E`$, write $`G_{f,t}`$ for its finite adelic unitary group and $`\Gamma_t`$ for the image in $`G_{f,t}`$ of its group of $`E`$-linear isometries. Write $`K_c\le G_{f,k}`$ for the column level of $`S`$. At each infinite place $`v`$ of $`E`$, let $`I_v`$ and $`d_v\in\mathbb R_{>0}`$ be the coordinate index set and degree of the local Bessel system of $`S`$. The [column dimension](grh_column_dim.md) $`\dim_{\mathrm{col}}S\in\mathbb N`$ and the [Bessel degree](grh_bessel_degree.md) $`\deg S\in\mathbb R`$ are

```math
\dim_{\mathrm{col}}S=\bigl|\Gamma_k\backslash G_{f,k}/K_c\bigr|\,\left|\prod_{v\mid\infty}I_v\right|,
\qquad \deg S=\prod_{v\mid\infty}d_v.
```

Let $`K_{0,r}`$ be the stabilizer in $`G_{f,r}`$ of the standard integral adelic lattice. The [mass](grh_mass_2.md) $`\mathrm{mass}_E(r)\in\mathbb R`$ of the genus of $`\mathcal O_E^r`$ is the sum over $`c\in\Gamma_r\backslash G_{f,r}/K_{0,r}`$ of $`1/|\Gamma_r\cap g_cK_{0,r}g_c^{-1}|`$, where $`g_c`$ is a chosen representative of $`c`$. Each stabilizer cardinality is taken as a natural number, with value zero for an infinite stabilizer, and its reciprocal is taken in $`\mathbb Q`$ before the weight is viewed in $`\mathbb R`$. The reciprocal of zero is zero, and the sum is zero if the weights have infinite support.

We write $`d_{\mathrm{main}}`$ for the main energy of $`S`$, the real number

```math
d_{\mathrm{main}}=\frac{(\dim_{\mathrm{col}}S)^2}{\deg S\cdot\mathrm{mass}_E(r)},
```

where $`\dim_{\mathrm{col}}S`$ is viewed as a real number. The quotient is real division, with value zero when the denominator is zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L276-L276)

```lean
/-- The real number 𝖽 = columnDim² / (besselDegree · mass), mass that of rank r. -/
def mainEnergy := S.columnDim ^ 2 / (S.besselDegree * mass E 𝔰.r)
```
