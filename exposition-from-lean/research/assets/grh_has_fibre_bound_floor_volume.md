---
type: lemma
title: "A uniform fibre bound for floor volume"
status: draft
source:
  kind: note
depends_on: [grh_measurable_set_vecs_of_size, grh_map_floor_basis_volume]
uses_definitions: [grh_has_fibre_bound, grh_floor_volume, grh_shape_n, grh_place_2, grh_level_2, grh_floor_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.hasFibreBound_floorVolume"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "141-148"
  statement_hash: "7f252e52cd14"
  proof_hash: "f19dbccb57b8"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ finite, and $`k_0\in\kappa`$. Let $`m,j\in\mathbb N`$ and let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$, with Hermitian and invertible split Gram matrix. Take a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, a gauge $`\Gamma`$ on $`F`$ with constant $`\Lambda`$, and $`b\in\{0,\ldots,\varrho\}`$. Set $`n=\varrho+1`$ and put

```math
P=\{0,\ldots,m-1\}\sqcup\{a\in\{0,\ldots,\varrho-1\}:b\le a\},\qquad I_b=\{0,1\}\sqcup P\sqcup\iota\sqcup P.
```

Write $`\lambda`$ for the volume measure on $`A`$, $`\lambda^J`$ for its coordinate product on $`A^J`$, and $`S=B_{j+4}`$ for the size set of $`\Gamma`$ at $`j+4`$. The [floor volume](../definitions/grh_floor_volume.md) $`q=\mathrm{vol}_{\ge b}`$ is the pushforward of coordinate volume on the ambient basis indices of floor at least $`b`$ under the coordinate inclusion. The two outer indices of the $`(a+1)`$st hyperbolic pair have floor $`a`$, the index of $`z`$ has floor $`\varrho`$, and the indices of $`X_0`$ have floor $`n`$.

There exist a measurable space $`Z`$ with an s-finite measure $`\zeta`$, a measure $`\rho`$ on $`A^{I_b}`$, a measure-preserving map $`k`$ from $`((A\times A^P)\times A^\iota)\times Z`$ with measure $`((\lambda\otimes\lambda^P)\otimes\lambda^\iota)\otimes\zeta`$ to $`(A^{I_b},\rho)`$, and a measurable function $`\mu:A\times A^P\to[0,\infty]`$. The pushforward of $`\rho`$ under $`v\mapsto B_{F,b}v`$, with $`B_{F,b}`$ the [floor-basis matrix](../definitions/grh_floor_basis.md), is $`q`$. For every input $`((p,w),z)`$, the coordinate $`1`$ in the first block, the coordinates in the first $`P`$ block, and the coordinates in the $`\iota`$ block of $`k((p,w),z)`$ are respectively the two components of $`p`$ and the vector $`w`$. Moreover, for every $`p\in A\times A^P`$ and every $`w\in A^\iota`$,

```math
\zeta\bigl(\{z\in Z:k((p,w),z)\in S^{I_b}\}\bigr)\le\mu(p),
\qquad
\int_{A\times A^P}\mu\,d(\lambda\otimes\lambda^P)\le\Lambda^{99n(j+6)},
```

where the integral is the nonnegative Lebesgue integral.

## Proof

Take $`Z=A^P\times A`$ with $`\zeta=\lambda^P\otimes\lambda`$, and take $`\rho=\lambda^{I_b}`$. These coordinate product measures use the empty product convention when an index set is empty. The additive Haar measure $`\lambda`$ is finite on compact sets. Local compactness and the countable base of the Polish topology give a countable cover of $`A`$ by relatively compact open sets, so $`\lambda`$ is sigma-finite. Finite products preserve sigma-finiteness, which gives the required s-finiteness of $`\zeta`$.

Write the input as $`(((t,x),w),(y,u))`$. Define $`k`$ to put $`(u,t)`$ in the $`\{0,1\}`$ block and then $`x,w,y`$ in the three subsequent blocks of $`I_b`$. Measure preservation under regrouping of coordinate blocks concatenates $`x,w,y`$ into a single vector on $`P\sqcup\iota\sqcup P`$. The measure-preserving product swap then puts $`u`$ first, and adjoining two coordinates preserves product measure, which puts $`u,t`$ at indices $`0,1`$ and the concatenated vector on the remaining indices. Composition gives the required measure-preserving map. Its specified coordinates are $`(t,x)`$ and $`w`$ by construction. The identity pushing $`\rho`$ forward to $`q`$ is [the pushforward of coordinate volume by the floor basis](grh_map_floor_basis_volume.md) applied to the hyperbolic basis of $`F`$ at $`b`$.

Define $`K=(S\times S^P)\times(S^P\times S)`$ and $`\mu(p)=\zeta(\{z:(p,z)\in K\})`$. The scalar set $`S`$ is compact by the compactness condition of the gauge and hence Borel in the Polish topology. The coordinate boxes are measurable by [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md), so $`K`$ is measurable in the product space. Measurability of section measures gives measurability of $`\mu`$. If every coordinate of $`k((p,w),z)`$ belongs to $`S`$, then $`t,u\in S`$ and $`x,y\in S^P`$, giving $`(p,z)\in K`$. Monotonicity of $`\zeta`$ therefore gives the fibre bound for each $`p,w`$.

Finally, the formula for the product measure of a set as the integral of its section measures identifies the integral of $`\mu`$ with the product measure of $`K`$. With $`d=|P|`$, the product formula for coordinate boxes gives

```math
\int\mu\,d(\lambda\otimes\lambda^P)
=(\lambda(S)\lambda^P(S^P))(\lambda^P(S^P)\lambda(S))
=\lambda(S)^{2+2d}.
```

By the volume condition of the gauge at $`j+4`$, $`\lambda(S)\le\Lambda^{j+5}`$. The subset of outer indices in $`P`$ has cardinality at most $`\varrho`$, so $`d\le m+\varrho`$. The gauge gives $`m\le9n`$ and $`\Lambda\ge2`$. Since $`\varrho=n-1`$, we have $`2+2d\le20n`$. Monotonicity of powers in the base, followed by monotonicity in the exponent for $`\Lambda\ge1`$, yields

```math
\lambda(S)^{2+2d}
\le\Lambda^{(j+5)(2+2d)}
\le\Lambda^{20n(j+5)}
\le\Lambda^{99n(j+6)}.
```

This verifies the integral bound and completes the construction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L141-L148)

```lean
/-- For a gauge with constant Λ, every b ≤ ϱ and every j, the volume measure of V_b satisfies
the fibre bound `Gauge.HasFibreBound` for coordinates of size j+4, with total bound
Λ^(99n(j+6)), n = ϱ + 1. -/
lemma hasFibreBound_floorVolume : Γ.HasFibreBound b (floorVolume b) j (Γ.Λ ^ (99 * 𝔰.n *
  (j + 6))) := have K := ((Γ.isCompact_ofSize _).measurableSet.prod measurableSet_vecsOfSize).prod
                 (measurableSet_vecsOfSize.prod (Γ.isCompact_ofSize _).measurableSet)
  ⟨_, _, _, _, _, _, inferInstance, measurePreserving_pair_sumElim.comp
    (measurePreserving_swap.comp measurePreserving_shuffle_coords), map_floorBasis_volume ..,
    by tauto, measurable_measure_prodMk_left K, fun p w ↦ measure_mono fun _ ↦ by simp; tauto, by
    simp [↓← Measure.prod_apply K, volume, ← mem_univ_pi, -Set.mem_pi]
    grw [volume_le, card_finset_fin_le, Γ.two_le_and_pairs_le.2] <;> ring_nf <;> bound⟩
```
