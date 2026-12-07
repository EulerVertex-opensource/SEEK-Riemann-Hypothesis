---
type: definition
title: "Fibre mass bound in floor coordinates"
status: draft
depends_on: [grh_gauge, grh_place_2, grh_shape_2, grh_middle_index, grh_level_2, grh_bessel_index, grh_floor_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.HasFibreBound"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "103-106"
  statement_hash: "871ed1ff3ccb"
  proof_hash: "8d88050e8b16"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](grh_place_2.md). Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a [shape](grh_shape_2.md) with $`\varrho`$ hyperbolic planes, and let $`T`$ be an $`A`$-valued square matrix indexed by the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}`$ of $`\mathfrak s`$ whose split Gram matrix $`J_T`$ is Hermitian and invertible. Fix $`m\in\mathbb N`$, a [level](grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, and a [gauge](grh_gauge.md) $`\Gamma`$ for $`F`$. Let $`b\in\{0,\ldots,\varrho\}`$, let $`q`$ be a measure on $`V=A^{I_{\mathrm{Bessel}}}`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$, let $`j\in\mathbb N`$, and let $`M\in[0,\infty]`$.

Write $`P=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}:b\le a\}`$ and $`I=\{0,1\}\sqcup(P\sqcup(\iota\sqcup P))`$, a disjoint union of four blocks: the head $`\{0,1\}`$, a first copy of $`P`$, the block $`\iota`$, and a second copy of $`P`$. Put $`X=A\times A^P`$, $`W=A^\iota`$, and $`U=A^I`$. For $`u\in U`$, write $`u_1`$ for its coordinate at $`1\in\{0,1\}`$, $`u'\in A^P`$ for its coordinates on the first copy of $`P`$, and $`u''\in A^\iota`$ for its coordinates on $`\iota`$. Write $`L_b:U\to V`$ for multiplication by the [floor-basis matrix](grh_floor_basis.md) $`B_{F,b}`$. Let $`\lambda_X`$ and $`\lambda_W`$ denote the volume measures on $`X`$ and $`W`$. Write $`B_i`$ ($`i\in\mathbb N`$) for the size sets of $`\Gamma`$.

We say that $`q`$ has a fibre bound $`M`$ at floor $`b`$ and size $`j`$ (for $`\Gamma`$) if there exist a measurable space $`Z`$, a measure $`\zeta`$ on $`Z`$, a measure $`\rho`$ on $`U`$, a map $`k:(X\times W)\times Z\to U`$, and a function $`\mu:X\to[0,\infty]`$ satisfying all of the following conditions.

1. The measure $`\zeta`$ is s-finite, meaning that it is a countable sum of finite measures.
2. The map $`k`$ is measurable and pushes $`(\lambda_X\otimes\lambda_W)\otimes\zeta`$ forward to $`\rho`$.
3. The pushforward of $`\rho`$ by $`L_b`$ is $`q`$.
4. For every $`r=((p,w),z)\in(X\times W)\times Z`$, the coordinate identity

   $`\displaystyle (p,w)=\bigl((k(r)_1,\,k(r)'),\,k(r)''\bigr)`$

   holds, where $`1`$ is the second element of the head $`\{0,1\}`$.
5. The function $`\mu`$ is measurable.
6. For every $`p\in X`$ and every $`w\in W`$,

   $`\displaystyle \zeta\bigl(\{z\in Z:\forall t\in I,\ k((p,w),z)_t\in B_{j+4}\}\bigr)\le\mu(p).`$

7. The extended nonnegative integral satisfies

   $`\displaystyle \int_X\mu(p)\,d\lambda_X(p)\le M.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L103-L106)

```lean
/-- In the basis of V_b, q is a product measure in (fixed, orthonormal, fibre) coordinates,
whose fibres give points of size j+4 mass at most μ(fixed coordinates), with ∫μ ≤ M. -/
def HasFibreBound (Γ : Gauge F) b q j M := ∃ (Z : Type) (_ : MeasurableSpace Z)
  (ζ : Measure Z), ∃ ρ k μ, SFinite ζ ∧ MeasurePreserving k ((volume.prod volume).prod ζ) ρ ∧ ρ.map
  (F.floorBasis b *ᵥ ·) = q ∧ (∀ r, r.1 = ((k r (inl 1), k r ∘ inr ∘ inl), k r ∘ inr ∘ inr ∘ inl))
  ∧ Measurable μ ∧ (∀ p w, ζ {z | k ((p, w), z) ∈ Γ.vecsOfSize (j + 4)} ≤ μ p) ∧ ∫⁻ p, μ p ≤ M
```
