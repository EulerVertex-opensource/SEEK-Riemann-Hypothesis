---
type: lemma
title: "A uniform floor-mass bound from a fibre bound at size seven"
status: draft
source:
  kind: note
depends_on: [grh_floor_mass_le_of_chart, grh_set_l_integral_orthonormal_part_le]
uses_definitions: [grh_has_fibre_bound, grh_floor_mass_le, grh_vecs_of_size, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_floor_measure, grh_weyl_law, grh_heisenberg_measure, grh_orthonormal_part, grh_bessel_index, grh_orbit_point, grh_is_near]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.floorMassLe_one"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "49-52"
  statement_hash: "105c905988f8"
  proof_hash: "148b70104622"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure with volume measure $`\lambda`$, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape of hyperbolic rank $`\varrho`$, and put $`n=\varrho+1`$. Let $`m\in\mathbb N`$ and let $`T`$ be a matrix over $`A`$ indexed by the middle index set of $`\mathfrak s`$. Assume that the full [split Gram matrix](../definitions/grh_split_gram.md) $`J=J_T`$ is Hermitian and invertible. Write $`G=U(J)`$ for its unitary group. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with box $`B_{\mathrm{box}}`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$. Write $`B_j`$ for the size sets of $`\Gamma`$ and let $`\mathsf q_b`$ be the floor quadric measure of $`F`$, the flat-chart quadric measure pushed forward by the floor basis of $`F`$.

Fix $`b\in\{0,\ldots,n-1\}`$ and $`M\in[0,\infty]`$. Assume that $`\Gamma`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) for $`\mathsf q_b`$ at floor $`b`$, size $`7`$, with constant $`M`$; this uses the size-$`11`$ cutoff on the chart vectors. Then, for every $`g\in G`$,

```math
\theta_b\bigl(\{\sigma\in G:\exists\xi\in Q_{b+1},\ \xi\sigma g\in B_{\mathrm{box}}\}\bigr)
\le M\,\lambda(B_{11})^{|\iota|}.
```

Here $`Q_{b+1}`$ is the subgroup of $`G`$ unitriangular on the first $`b+1`$ frame vectors and $`\theta_b`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`b`$. In this range of $`b`$, the floor measure is the convolution of the [Weyl law](../definitions/grh_weyl_law.md) with the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) for $`b<\varrho`$, and is the measure $`\theta`$ of $`F`$ for $`b=\varrho`$. The bound is in the extended nonnegative reals, with the zeroth power equal to $`1`$ when $`\iota`$ is empty.

## Proof

For each finite index set $`I`$, write $`B_j^I=\{v\in A^I:v_i\in B_j\text{ for all }i\in I\}`$ for the [vectors of size](../definitions/grh_vecs_of_size.md) $`j`$. Set $`K_0=\lambda(B_{11})^{|\iota|}`$. Integration of the constant $`1`$ against a restricted measure gives the measure of the restricting set. The formula for the product volume of a box therefore gives

```math
\int_{B_{11}^\iota}1\,d\lambda^\iota
=\lambda^\iota\left(\prod_{i\in\iota} B_{11}\right)
=\prod_{i\in\iota}\lambda(B_{11})
=K_0.
```

Apply the [integral bound for the orthonormal coordinates under a fibre bound](grh_set_l_integral_orthonormal_part_le.md) with the given fibre bound, $`j=7`$, and the measurable function $`\phi\equiv1`$ on $`A^\iota`$. The preceding equality supplies its integral bound at size $`7+4=11`$. If $`\mathsf O`$ is the [orthonormal part](../definitions/grh_orthonormal_part.md) of $`F`$ and $`I=I_{\mathrm{Bessel}}`$ is the [basis index set](../definitions/grh_bessel_index.md), the result yields

```math
\int_{B_7^I}\phi(\mathsf O^*Jv)\,d\mathsf q_b(v)\le M K_0.
```

Since $`\phi`$ is constant, this bounds the integral of $`1`$ over the size-$`7`$ vectors against $`\mathsf q_b`$.

Now apply the result that [a quadric chart bound implies a uniform floor mass bound](grh_floor_mass_le_of_chart.md) to the measurable function $`f\equiv1`$ on $`G`$ with bound $`M K_0`$. This function is left invariant under $`Q_{b+1}`$ because both $`f(\xi g)`$ and $`f(g)`$ equal $`1`$. For every $`g\in B_{\mathrm{box}}`$, choose the measurable chart majorant $`\Psi\equiv1`$ on $`A^I`$. Its integral satisfies the bound just proved, and for every $`\sigma`$ in the floor subgroup $`H_b`$, $`f(\sigma g)=\Psi(\sigma^{-1}f_b)=1`$, where $`\sigma^{-1}f_b`$ is the [moved frame vector](../definitions/grh_orbit_point.md). The chart result thus bounds the integral of $`1`$ against $`\theta_b`$ restricted to the set where $`\sigma g`$ is near at $`b+1`$, for every $`g\in G`$; that is, the constant $`1`$ has floor-$`b`$ [mass at most](../definitions/grh_floor_mass_le.md) $`MK_0`$. By the definition of [nearness](../definitions/grh_is_near.md), that set is the one in the statement, and the integral is its $`\theta_b`$-measure.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L49-L52)

```lean
/-- If δ^(b) satisfies the fibre bound `Gauge.HasFibreBound` at size 7 with constant M, then floor
b has mass at most M·vol(size 11)^{|ι|}: this bounds θ_b{σ : σg near at b+1} for all g. -/
lemma Gauge.floorMassLe_one b {M} (e : Γ.HasFibreBound b (F.floorQuadric b) 7 M) :
  F.FloorMassLe b (M * ℙ (Γ.ofSize 11) ^ card ι) 1 := Γ.floorMassLe_of_chart (by simp) fun _ _ ↦
  ⟨1, by simpa [vecsOfSize, measurable_one, ← mem_univ_pi, volume_pi_pi, -mem_pi] using
  (setLIntegral_orthonormalPart_le e le_rfl measurable_one)⟩
```
