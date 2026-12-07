---
type: lemma
title: "Measure preservation of the translated floor orbit map"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_floor_block_mul_vec, grh_incl_matrix_mul_vec_floor_block, grh_measure_preserving_orbit_point, grh_gap_is_disintegration_floor_volume]
uses_definitions: [grh_orbit_point, grh_floor_measure, grh_place_2, grh_bessel_index, grh_split_gram, grh_level_2, grh_floor_basis, grh_floor_of, grh_floor_volume, grh_is_disintegration]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.measurePreserving_mulVec_orbitPoint"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "116-120"
  statement_hash: "15f959bcc62f"
  proof_hash: "1a7a8c4fda4a"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, let $`\mathfrak s`$ be a shape, let $`T`$ be an $`A`$-valued matrix indexed by the middle index set of $`\mathfrak s`$, and let $`m\in\mathbb N`$. Write $`I=I_{\mathrm{Bessel}}`$ for the [Bessel index set](../definitions/grh_bessel_index.md), $`V=A^I`$, and $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md). Assume that $`J_T`$ is Hermitian and invertible. Let $`s\in G=\{g\in\mathrm{GL}_I(A):g^*J_Tg=J_T\}`$, let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), and let $`b\in\{0,\ldots,\varrho\}`$, where $`\varrho`$ is the number of hyperbolic pairs of $`\mathfrak s`$. Suppose $`s\in H_b`$, the subgroup fixing every standard basis vector whose floor index is less than $`b`$.

Write $`(f_0,\ldots,f_{\varrho})=(e_1,\ldots,e_{\varrho},z)`$ for the Bessel frame. Let $`\theta_b`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ on $`G`$ and $`\mathsf q_b`$ the floor quadric measure of $`F`$ on $`V`$. For $`b<\varrho`$, $`\theta_b`$ is the convolution of the floor Weyl measure with the floor Heisenberg measure, and for $`b=\varrho`$ it is the measure $`\theta`$ of $`F`$. The measure $`\mathsf q_b`$ is the flat-chart quadric measure carried into $`V`$ by the [floor basis matrix](../definitions/grh_floor_basis.md) $`B_{F,b}`$, at the skew parameter $`\delta\,(f_b^*J_Tf_b)`$, where $`\delta`$ is the skew unit of $`P`$.

Then the map $`G\to V`$, $`\sigma\mapsto s\sigma^{-1}f_b`$, built from the [inverse image of the frame vector](../definitions/grh_orbit_point.md) $`\sigma^{-1}f_b`$, is measurable and its pushforward of $`\theta_b`$ equals $`\mathsf q_b`$.

## Proof

Put $`I_b=\{j\in I:b\leq\mathrm{fl}(j)\}`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). Let $`E_b:A^{I_b}\to V`$ be extension by zero, let $`\lambda_b`$ be the coordinate volume on $`A^{I_b}`$, and write $`\mathrm{vol}_{\ge b}=(E_b)_*\lambda_b`$ for the [volume on the coordinates of floor at least](../definitions/grh_floor_volume.md) $`b`$. Let $`S:V\to V`$ be multiplication by $`s`$, and let $`R:A^{I_b}\to A^{I_b}`$ be multiplication by the square block of $`s`$ on $`I_b`$. These maps are measurable because each output coordinate is a finite linear combination of input coordinates and $`P`$ supplies the topological ring and Borel structures. By the [volume preservation by the principal block on indices of floor at least](grh_measure_preserving_floor_block_mul_vec.md) $`b`$ and $`s\in H_b`$, we have $`R_*\lambda_b=\lambda_b`$. Since $`b\leq\varrho`$, [extension by zero intertwining the floor block with the full matrix](grh_incl_matrix_mul_vec_floor_block.md) gives $`E_b\circ R=S\circ E_b`$. Thus functoriality of pushforward yields
```math
S_*\mathrm{vol}_{\ge b}=(S\circ E_b)_*\lambda_b=(E_b\circ R)_*\lambda_b=(E_b)_*(R_*\lambda_b)=\mathrm{vol}_{\ge b}.
```

For each skew element $`\beta\in A`$, write $`q_\beta`$ for the floor quadric measure of $`F`$ at floor $`b`$ with skew parameter $`\beta`$, using the hyperbolic basis underlying $`F`$. By [the disintegration property of floor quadric measures](grh_gap_is_disintegration_floor_volume.md), this family is a [disintegration](../definitions/grh_is_disintegration.md) of $`\mathrm{vol}_{\ge b}`$ along the quadratic map of $`J_T`$. Put $`Q(v)=v^*J_Tv`$. Since $`s^*J_Ts=J_T`$, we have $`Q(Sv)=Q(v)`$. For every nonnegative continuous compactly supported $`h`$ on $`V`$, the function $`h\circ S`$ has the same properties because $`S`$ is a linear homeomorphism with inverse given by $`s^{-1}`$. Thus $`\int h\,d(S_*q_\beta)=\int h\circ S\,dq_\beta`$ is finite and continuous in $`\beta`$. For a nonnegative measurable test $`\Phi`$ on $`A\times V`$, apply the disintegration identity to $`(t,v)\mapsto\Phi(t,Sv)`$. Using $`Q(Sv)=Q(v)`$ on the volume side and pushing forward each fibre on the other side gives the identity for $`(S_*q_\beta)_\beta`$ and $`S_*\mathrm{vol}_{\ge b}=\mathrm{vol}_{\ge b}`$.

To compare the two families at a fixed parameter, fix such an $`h`$ and let $`E`$ be any relatively compact Borel subset of the skew elements $`A^-`$. The set $`A^-`$ is closed in $`A`$, so $`E`$ is also Borel in $`A`$. Test both disintegration identities with $`\Phi(t,v)=\mathbf 1_E(\delta t)h(v)`$. At $`t=\delta^{-1}\beta`$ the indicator is $`\mathbf 1_E(\beta)`$, so the two fibre integrals of $`h`$ have equal integrals over $`E`$ for the skew Haar measure. These finite continuous functions agree at every $`\beta`$, since a strict inequality at one point would persist with a positive gap on a relatively compact open neighbourhood, which has positive finite Haar measure. Each fibre measure is finite on compact sets, since on the locally compact Polish space $`V`$ each compact set admits a continuous compactly supported majorant of its indicator. Nonnegative continuous compactly supported tests determine such Borel measures, so $`S_*q_\beta=q_\beta`$ for every skew parameter $`\beta`$. In particular, at the default parameter $`\beta=\delta\,(f_b^*J_Tf_b)`$, it gives $`S_*\mathsf q_b=\mathsf q_b`$.

By [the orbit-point map sending the floor measure to the quadric measure](grh_measure_preserving_orbit_point.md), the map $`O_b:G\to V`$ given by $`O_b(\sigma)=\sigma^{-1}f_b`$ is measurable and $`(O_b)_*\theta_b=\mathsf q_b`$. Therefore $`S\circ O_b`$ is measurable and $`(S\circ O_b)_*\theta_b=S_*\mathsf q_b=\mathsf q_b`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L116-L120)

```lean
/-- For b ≤ ϱ and s in H_b, the map σ ↦ sσ⁻¹f_{b+1} is measurable and carries the floor measure
θ_b to the quadric measure δ^(b). -/
lemma measurePreserving_mulVec_orbitPoint (hs : s ∈ GT b) : MeasurePreserving (s *ᵥ orbitPoint b ·)
  (F.floorMeasure b) (F.floorQuadric b) := .comp ⟨by fun_prop,
  ((F.isDisintegration_floorVolume b rfl).map s.2 s.1.4).unique (F.isDisintegration_floorVolume b
  ((measurePreserving_floor_block_mulVec hs).of_semiconj (hfm := ⟨by fun_prop, rfl⟩)
  (inclMatrix_mulVec_floor_block b.is_le hs) (by fun_prop)).2)⟩ (measurePreserving_orbitPoint b)
```
