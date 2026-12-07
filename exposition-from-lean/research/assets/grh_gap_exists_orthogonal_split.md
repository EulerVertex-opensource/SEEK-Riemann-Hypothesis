---
type: lemma
title: "Splitting integral lifts along a link-orthogonal decomposition"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_primitive_matrix_mul_from_blocks, grh_is_adelic_ohat, grh_gen_index_eq_card_2]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_stably_unram, grh_filling_classes, grh_filling_g_2, grh_link_metric, grh_has_integral_lifts, grh_link_disc_sq, grh_is_adelic, grh_gen_index_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.HasIntegralLifts.exists_orthogonal_split"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "151-162"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be [filling data](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with prime $`N`$. Assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Let $`c\in\mathcal C_S`$ be a [class](../definitions/grh_filling_classes.md), let $`\gamma\in G_S(E)`$ (the [unitary group of the filling form](../definitions/grh_filling_g_2.md)), let $`\tau`$ be a finite index set and $`s\in\mathbb N`$, and let $`m`$ and $`y`$ be matrices over $`E`$ with rows indexed by $`M\sqcup M`$, $`M=\kappa\sqcup\{z\}`$, and columns indexed by $`\tau`$ and by $`\{0,\ldots,s-1\}`$ respectively. Assume that

```math
m^{*}Q_1\,y=0,
```

where $`Q_1`$ is the [link metric](../definitions/grh_link_metric.md). Let $`f\in\mathrm{GL}_{\tau\sqcup\{0,\ldots,s-1\}}(\mathbb A_{E,f})`$, and suppose that $`\iota\bigl((m\mid y)\bigr)f`$ [has integral lifts](../definitions/grh_has_integral_lifts.md) for $`(c,\gamma)`$, where $`\iota`$ denotes the entrywise embedding into the finite adeles and $`(m\mid y)`$ is the matrix with column blocks $`m`$ and $`y`$. Then there are $`a\in\mathrm{GL}_\tau(\mathbb A_{E,f})`$, $`v\in\mathrm{GL}_s(\mathbb A_{E,f})`$ and $`b\in\mathrm{Mat}_{\tau\times s}(\mathbb A_{E,f})`$ such that $`\iota(m)a`$ and $`\iota(m)b+\iota(y)v`$ both have integral lifts for $`(c,\gamma)`$, and the [squared link discriminants](../definitions/grh_link_disc_sq.md) satisfy

```math
\mathrm{disc}_{Q_1}(ma)^2\,\mathrm{disc}_{Q_1}(yv)^2=\mathrm{disc}_{Q_1}\bigl((m\mid y)f\bigr)^2 .
```

## Proof

By hypothesis there are a finite index set $`\rho`$, a matrix $`t`$ over $`E`$ and an adelic matrix $`w`$ with $`(f_X\mid\gamma f_X)^*J_St=0`$, with $`B_c^{-1}\iota(t)w`$ integral, and with $`\iota(L_\gamma t)\,w=\iota\bigl((m\mid y)\bigr)f`$. Equip the commutative ring $`\mathbb A_{E,f}`$ with its restricted-product topology and the involution induced by CM conjugation. The hypothesis of stable unramifiedness gives a primitive $`5040`$th root of unity in the CM number field $`E`$, so the [adelicity theorem for integral finite adeles](grh_is_adelic_ohat.md) supplies all the [adelic subring axioms](../definitions/grh_is_adelic.md) for $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$, including an integral adele $`\varepsilon`$ with $`\varepsilon^*\varepsilon=-1`$. With this adelic subring, the two finite column blocks and the left inverse $`f`$ of $`f^{-1}`$ satisfy the hypotheses of [making a left-invertible matrix primitive by an upper block triangular change of columns](grh_exists_is_primitive_matrix_mul_from_blocks.md), which gives $`a\in\mathrm{GL}_\tau(\mathbb A_{E,f})`$, $`v\in\mathrm{GL}_s(\mathbb A_{E,f})`$ and $`z\in\mathrm{Mat}_{\tau\times s}(\mathbb A_{E,f})`$ such that

```math
X=f^{-1}\begin{pmatrix}a&z\\0&v\end{pmatrix}
```

is primitive relative to $`\widehat{\mathcal O}_E`$. The triple $`(\rho,t,wX)`$ witnesses that $`\iota\bigl((m\mid y)\bigr)fX=\bigl(\iota(m)a\mid\iota(m)z+\iota(y)v\bigr)`$ has integral lifts: $`B_c^{-1}\iota(t)wX`$ is a product of two integral matrices, and $`\iota(L_\gamma t)wX=\iota((m\mid y))fX`$. Keeping only the columns indexed by $`\tau`$, respectively by $`\{0,\ldots,s-1\}`$, gives integral lifts of $`\iota(m)a`$ and of $`\iota(m)z+\iota(y)v`$.

For the discriminants, $`Q_1`$ is Hermitian because it is a sum of a Hermitian block diagonal matrix and a Gram matrix, scaled by rational scalars fixed by CM conjugation. Thus $`m^*Q_1y=0`$ gives $`y^*Q_1m=0`$, so $`(m\mid y)^*Q_1(m\mid y)`$ is block diagonal with blocks $`m^*Q_1m`$ and $`y^*Q_1y`$. The determinant of this block diagonal Gram matrix is the product of the block determinants. Taking absolute field norms gives the product of the norm factors of the [squared link discriminants](../definitions/grh_link_disc_sq.md), since both the field norm and absolute value are multiplicative. For the index factors, $`\det f\cdot\det X=\det a\cdot\det v`$. Primitivity gives an integral left inverse to the square integral matrix $`X`$, so taking determinants shows that $`\det X`$ is a unit of $`\widehat{\mathcal O}_E`$. The finite adele ring is locally compact and Polish, and $`\widehat{\mathcal O}_E`$ is compact and open by adelicity. The [principal quotient formula for the generalized index](grh_gen_index_eq_card_2.md) therefore gives $`\mathrm{ind}(\det X)=1`$, since the ideal generated by this unit is the whole subring and the quotient has one element. By multiplicativity of the [generalized index](../definitions/grh_gen_index_2.md), $`\mathrm{ind}(\det a)\mathrm{ind}(\det v)=\mathrm{ind}(\det f)`$. Squaring this index equality and multiplying by the norm identity gives the claim.

## Formalization

```lean
lemma HasIntegralLifts.exists_orthogonal_split {s} {y : Matrix _ (Fin s) E} {f} (o :
  mᴴ * S.linkMetric * y = 0) : HasIntegralLifts c γ (finAdeleMat (fromCols
  m y) * f.1) → ∃ᵉ (a) (v) (z : Matrix τ _ (𝔸f E)), HasIntegralLifts c γ (finAdeleMat m * a.1) ∧
  HasIntegralLifts c γ (finAdeleMat m * z + finAdeleMat y * v.1) ∧ S.linkDiscSq m a * S.linkDiscSq y
  v = S.linkDiscSq (fromCols m y) f :=
```
