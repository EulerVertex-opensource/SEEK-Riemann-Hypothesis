---
type: lemma
title: "Fibre bound for the floor quadric measure"
status: draft
source:
  kind: note
depends_on: [grh_has_fibre_bound_floor_quadric_of_le]
uses_definitions: [grh_has_fibre_bound, grh_shape_n, grh_place_2, grh_level_2, grh_floor_pairs, grh_floor_basis, grh_bessel_index, grh_quadric_measure, grh_vecs_of_size, grh_gauge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.hasFibreBound_floorQuadric"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "135-136"
  statement_hash: "2c2d8cc7144f"
  proof_hash: "79a12773ae5e"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) for these data. Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. Let $`m,j\in\mathbb N`$, and let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose split Gram matrix is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`\Gamma`$ be a gauge of $`F`$ with constant $`\Lambda\in[0,\infty]`$, and let $`b\in\{0,\ldots,\varrho\}`$.

Write $`\mathcal Q_{b,m}=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}:b\le a\}`$ for the [pair index set](../definitions/grh_floor_pairs.md), with zero-based indices. Let $`D_b=A^{\{0,1\}\sqcup(\mathcal Q_{b,m}\sqcup(\iota\sqcup\mathcal Q_{b,m}))}`$ be the chart coordinate space, and let $`L_b`$ be the linear map given by the [floor-basis matrix](../definitions/grh_floor_basis.md) $`B_{F,b}`$ into the ambient space $`A^{I_{\mathrm{Bessel}}}`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](../definitions/grh_bessel_index.md). Write $`\mathsf q_b`$ for the floor quadric measure of $`F`$ at $`b`$, the pushforward under $`L_b`$ of the place's [quadric measure](../definitions/grh_quadric_measure.md) for the hyperbolic Gram matrix $`J_{\mathcal Q_{b,m},I_\iota}`$ at the skew unit times the split Gram diagonal entry at the $`b`$-th frame index.

Then $`\mathsf q_b`$ satisfies the following [fibre bound](../definitions/grh_has_fibre_bound.md) with constant $`\Lambda^{99n(j+6)}`$ at floor $`b`$ and size $`j`$ for $`\Gamma`$. Put $`X=A\times A^{\mathcal Q_{b,m}}`$ and $`W=A^\iota`$, with their respective volume measures. There exist a measurable space $`Z`$, an s-finite measure $`\zeta`$ on $`Z`$, a measure $`\rho`$ on $`D_b`$, a map $`k:(X\times W)\times Z\to D_b`$, and a measurable function $`\mu:X\to[0,\infty]`$. The map $`k`$ is measure preserving from $`(\mathrm{vol}_X\otimes\mathrm{vol}_W)\otimes\zeta`$ to $`\rho`$, and $`(L_b)_*\rho=\mathsf q_b`$. For every $`((p,w),z)`$, the coordinate of $`k((p,w),z)`$ at the index $`1`$ of the initial block $`\{0,1\}`$, together with its coordinates in the first $`\mathcal Q_{b,m}`$ block, gives $`p`$, and its $`\iota`$ block gives $`w`$. For every $`p\in X`$ and $`w\in W`$,
```math
\zeta\bigl(\{z\in Z:k((p,w),z)\in B_{j+4}^{D}\}\bigr)\le\mu(p),
```
where $`D`$ is the index set of $`D_b`$ and membership in the set $`B_r^D`$ of [vectors of size](../definitions/grh_vecs_of_size.md) $`r`$ means that every coordinate lies in the gauge's size set $`B_r`$. Moreover,
```math
\int_X\mu(p)\,d\mathrm{vol}_X(p)\le\Lambda^{99n(j+6)}.
```

## Proof

Let $`\delta^0_b=\delta_{J_{\mathcal Q_{b,m},0},0}`$ be the quadric measure of the hyperbolic Gram matrix with empty zero middle block, at skew parameter zero. The reduction lemma [a cone mass bound implies a fibre bound for the floor quadric](grh_has_fibre_bound_floor_quadric_of_le.md) gives the stated fibre bound with constant $`M`$ whenever $`\delta^0_b(B_{j+5}^{D'})\le M`$, with the size set taken in the coordinate space $`A^{D'}`$ of $`\delta^0_b`$.

By definition, the pair index set $`\mathcal Q_{b,m}`$ is a disjoint union of a set of cardinality $`m`$ and a subset of $`\{0,\ldots,\varrho-1\}`$. Thus
```math
|\mathcal Q_{b,m}|=m+\bigl|\{a\in\{0,\ldots,\varrho-1\}:b\le a\}\bigr|,
\qquad m\le |\mathcal Q_{b,m}|\le m+\varrho.
```
The lower bound follows from nonnegativity of the second cardinality, and the upper bound follows from the inclusion of that subset in $`\{0,\ldots,\varrho-1\}`$. If $`b=\varrho`$, the second summand is empty and the same bounds hold.

These are the two cardinality hypotheses of the quadric-measure condition of the [gauge](../definitions/grh_gauge.md). Apply it to $`\mathcal Q_{b,m}`$ at size $`j+5`$ to obtain
```math
\delta^0_b\bigl(B_{j+5}^{D'}\bigr)
\le\Lambda^{99n((j+5)+1)}
=\Lambda^{99n(j+6)}.
```
Taking $`M=\Lambda^{99n(j+6)}`$ in the reduction lemma gives the required fibre bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L135-L136)

```lean
/-- In a gauge, the quadric measure δ^(b) on V_b satisfies the fibre bound `Gauge.HasFibreBound`
at size j with constant Λ^{99(ϱ+1)(j+6)}. -/
lemma hasFibreBound_floorQuadric : Γ.HasFibreBound b (F.floorQuadric b) j (Γ.Λ ^ (99 * 𝔰.n *
  (j + 6))) := hasFibreBound_floorQuadric_of_le (by apply fib <;> simp [card_finset_fin_le])
```
