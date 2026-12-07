---
type: lemma
title: "A quadric chart bound implies a uniform floor mass bound"
status: draft
source:
  kind: note
depends_on: [grh_measurable_set_is_near, grh_of_floor_group_mul, grh_measure_preserving_orbit_point, grh_measurable_set_vecs_of_size, grh_lintegral_floor_measure_mul_right, grh_ae_floor_measure_mem, grh_orbit_point_mem_vecs_of_size, grh_is_near_mul_iff]
uses_definitions: [grh_orbit_point, grh_floor_mass_le, grh_is_near, grh_place_2, grh_split_gram, grh_bessel_index, grh_level_2, grh_gauge, grh_floor_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.floorMassLe_of_chart"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "20-31"
  statement_hash: "346a45c41666"
  proof_hash: "0048d7d08064"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic pairs and finite middle index set $`\kappa\sqcup\{z\}`$. Let $`T`$ be a matrix over $`A`$ on the middle index set, and assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J=J_T`$ is Hermitian and invertible. Write $`I=I_{\mathrm{Bessel}}`$ for the full [basis index set](../definitions/grh_bessel_index.md), $`V=A^I`$ for the coordinate space, and $`G=\{g\in\mathrm{GL}_I(A):g^*Jg=J\}`$ for the unitary group, where $`g^*`$ is the conjugate transpose. Let $`\iota`$ be a finite index type, $`m\in\mathbb N`$, $`F\in\mathcal L(\iota,T,m)`$ a [level](../definitions/grh_level_2.md), and $`\Gamma`$ a [gauge](../definitions/grh_gauge.md) for $`F`$, with size sets $`B_i`$.

Fix $`b\in\{0,\ldots,\varrho\}`$. Write $`Q_j`$ for the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors, $`H_j`$ for the subgroup fixing the basis below floor $`j`$, and $`B_{\mathrm{box}}`$ for the box of $`F`$. For $`x\in G`$, say that $`x`$ is [near](../definitions/grh_is_near.md) at $`j`$ if $`\xi x\in B_{\mathrm{box}}`$ for some $`\xi\in Q_j`$. Let $`\theta_b`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`b`$ on $`G`$ and let $`\mathsf q_b`$ be the [floor quadric measure](grh_measure_preserving_orbit_point.md) of $`F`$ at $`b`$ on $`V`$, with skew parameter $`\delta\,(f_{b+1}^*Jf_{b+1})`$, where $`\delta`$ is the place’s skew unit. Put $`C=B_7^I=\{v\in V:v_i\in B_7\text{ for every }i\in I\}`$. Define $`p_b(\sigma)=\sigma^{-1}f_{b+1}`$, the [moved frame vector](../definitions/grh_orbit_point.md), where $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$ is the frame of coordinate vectors.

Let $`f:G\to[0,\infty]`$ be measurable and left invariant under $`Q_{b+1}`$, and let $`K\in[0,\infty]`$. Suppose that for every $`x\in B_{\mathrm{box}}`$ there exists a measurable function $`\Psi:V\to[0,\infty]`$ such that
```math
\int_C \Psi(v)\,d\mathsf q_b(v)\le K
\qquad\text{and}\qquad
f(\sigma x)\le\Psi(p_b(\sigma))\quad\text{for every }\sigma\in H_b.
```
Then for every $`g\in G`$,
```math
\int_{\{\sigma\in G:\,\sigma g\text{ is near at }b+1\}} f(\sigma g)\,d\theta_b(\sigma)\le K.
```
That is, $`f`$ has floor-$`b`$ [mass at most](../definitions/grh_floor_mass_le.md) $`K`$. All integrals are extended nonnegative Lebesgue integrals.

## Proof

Fix $`g\in G`$ and define $`u_g(y)`$ to be $`f(yg)`$ when $`yg`$ is near at $`b+1`$, and zero otherwise. By [measurability of the near set](grh_measurable_set_is_near.md), nearness at $`b+1`$ defines a measurable subset of $`G`$. Right multiplication by $`g`$ is measurable, so $`u_g`$ is measurable. The integral in the conclusion is $`\int_G u_g\,d\theta_b`$.

If $`g`$ fails to be near at $`b`$, then for each $`\sigma\in H_b`$, [removing a left floor-group factor from a near element](grh_of_floor_group_mul.md) with $`b\le b+1`$ shows that nearness of $`\sigma g`$ at $`b+1`$ would force nearness of $`g`$ at $`b`$. Thus $`u_g`$ vanishes on $`H_b`$. By [almost-everywhere membership in the floor subgroup](grh_ae_floor_measure_mem.md), almost every $`\sigma`$ for $`\theta_b`$ belongs to $`H_b`$. The integral is therefore zero, which is at most $`K`$.

Now suppose $`g`$ is near at $`b`$. Choose $`\xi\in Q_b`$ with $`x=\xi g\in B_{\mathrm{box}}`$, and take a chart majorant $`\Psi`$ for this $`x`$. For every $`\eta\in Q_{b+1}`$ and $`y\in G`$, since [nearness is invariant under left multiplication by the unitriangular subgroup](grh_is_near_mul_iff.md), $`\eta yg`$ is near at $`b+1`$ exactly when $`yg`$ is. Since $`f(\eta yg)=f(yg)`$, it follows that $`u_g(\eta y)=u_g(y)`$. Apply the [right-translation invariance of floor integrals for left-invariant functions](grh_lintegral_floor_measure_mul_right.md) at $`b`$ with subgroup $`S=G`$. Its subgroup inclusion holds since $`H_b\subseteq G`$, its translation element $`\xi`$ belongs to $`Q_b`$, and its invariance and measurability hypotheses hold for $`u_g`$. As $`u_g(\sigma\xi)=u_x(\sigma)`$, this gives
```math
\int_G u_g(\sigma)\,d\theta_b(\sigma)
=\int_G u_x(\sigma)\,d\theta_b(\sigma).
```

For $`\sigma\in H_b`$ with $`\sigma x`$ near at $`b+1`$, the gauge axioms give matrix size $`1`$ for $`x`$, and the [size bound for an orbit point under a near-box condition](grh_orbit_point_mem_vecs_of_size.md) gives $`p_b(\sigma)\in C`$ because $`1+6=7`$. On this set the chart hypothesis bounds $`u_x(\sigma)`$ by $`\Psi(p_b(\sigma))`$. If $`\sigma x`$ fails to be near at $`b+1`$, then $`u_x(\sigma)=0`$. Consequently, for every $`\sigma\in H_b`$,
```math
u_x(\sigma)\le (\mathbf 1_C\Psi)(p_b(\sigma)),
```
where $`\mathbf 1_C\Psi`$ denotes $`\Psi`$ on $`C`$ and zero outside it. Since $`H_b`$ has full $`\theta_b`$ measure in the almost-everywhere sense, monotonicity of the lower integral from an almost-everywhere predicate gives the corresponding integral inequality. The set $`C`$ is measurable by [measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md). Since [the orbit-point map sends the floor measure to the quadric measure](grh_measure_preserving_orbit_point.md), $`p_b`$ pushes $`\theta_b`$ forward to $`\mathsf q_b`$, so the pushforward formula for the measurable function $`\mathbf 1_C\Psi`$ yields
```math
\int_G u_x\,d\theta_b
\le \int_G (\mathbf 1_C\Psi)(p_b(\sigma))\,d\theta_b(\sigma)
=\int_C \Psi(v)\,d\mathsf q_b(v)
\le K.
```
This proves the bound for every $`g\in G`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L20-L31)

```lean
lemma Gauge.floorMassLe_of_chart {f K} (hi : (unitriGroup (b + 1)).FixesLeft f) (h : ∀ g ∈ F.boxSet,
  ∃ Ψ, ∫⁻ v in Γ.vecsOfSize 7, Ψ v ∂F.floorQuadric b ≤ K ∧ Measurable Ψ ∧ ∀ σ ∈ GT b, f (σ * g) ≤
  Ψ (orbitPoint b σ)) (hf : Measurable f := by fun_prop) : F.FloorMassLe b K f :=
  fun g ↦ have := measurable_mul_const g measurableSet_isNear
  lintegral_indicator this _ ▸ by
    obtain n | ⟨ξ, c, k⟩ := em' (F.IsNear b g)
    simp +contextual [mt (IsNear.of_floorGroup_mul · _ le_self_add) n]
    obtain ⟨φ, l, n, h⟩ := h _ k
    grw [← l, ← (measurePreserving_orbitPoint b).setLIntegral_comp_preimage measurableSet_vecsOfSize
      n, ← lintegral_indicator_le, ← lintegral_floorMeasure_mul_right le_top
      (by simp +contextual [indicator, hi]) ⟨c, ⟨⟩⟩, lintegral_le_of_ae_imp ae_floorMeasure_mem]
    grind [orbitPoint_mem_vecsOfSize, hasMatSize_box, indicator, zero_le]
```
