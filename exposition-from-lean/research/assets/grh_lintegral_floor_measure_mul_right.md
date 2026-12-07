---
type: lemma
title: "Right-translation invariance of floor integrals for left-invariant functions"
status: draft
source:
  kind: note
depends_on: [grh_exists_floor_group_mul_unipotent_below, grh_lintegral_floor_measure_congr, grh_unipotent_below_le_unitri_group, grh_conj_mem_unipotent_below, grh_exists_factor_orbit_point, grh_measure_preserving_orbit_point, grh_measure_preserving_mul_vec_orbit_point, grh_floor_group_eq_bot]
uses_definitions: [grh_floor_measure, grh_shape_n, grh_orbit_point, grh_place_2, grh_shape_2, grh_middle_index, grh_split_gram, grh_level_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.lintegral_floorMeasure_mul_right"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "159-171"
  statement_hash: "aa95d93281fb"
  proof_hash: "d74c506f8b0a"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite set, let $`\mathfrak{s}`$ be a [shape](../definitions/grh_shape_2.md), and let $`T`$ be a matrix over $`A`$ indexed by the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}`$. Assume that the full [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible. Write $`G=U(J_T)`$ for the unitary group of $`J_T`$. For an index $`j`$, write $`H_j`$ for the subgroup of $`G`$ fixing the basis vectors of floor below $`j`$, and $`Q_j`$ for the subgroup unitriangular on the first $`j`$ frame vectors.

Let $`m,l\in\mathbb N`$, $`s\in G`$, $`S\le G`$, $`\varphi\colon G\to[0,\infty]`$, and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md). Let $`\theta_l`$ be the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at floor $`l`$, a measure on $`G`$. Suppose $`H_l\subseteq S`$, and suppose that $`\varphi(ux)=\varphi(x)`$ for every $`u\in Q_{l+1}\cap S`$ and every $`x\in G`$. If $`s\in Q_l\cap S`$ and $`\varphi`$ is measurable, then

```math
\int_G \varphi(xs)\,d\theta_l(x)=\int_G \varphi(x)\,d\theta_l(x).
```

Both integrals are extended nonnegative integrals.

## Proof

Write $`\mathcal N_{< l}`$ for the block-unipotent subgroup below floor $`l`$, and put $`n=\varrho+1`$, the [number of frame vectors](../definitions/grh_shape_n.md). By the [factorization into a floor subgroup and a unipotent subgroup](grh_exists_floor_group_mul_unipotent_below.md), the membership $`s\in Q_l`$ gives a factorization $`s=\gamma\nu`$ with $`\gamma\in H_l`$ and $`\nu\in \mathcal N_{< l}`$. Since $`H_l\subseteq S`$, we have $`\gamma\in S`$ and therefore $`\nu=\gamma^{-1}s\in S`$. For every $`x\in H_l`$, the element $`x\gamma`$ belongs to $`H_l`$. By [conjugation by the floor stabilizer preserving the unitriangular subgroup](grh_conj_mem_unipotent_below.md), the conjugate $`u=(x\gamma)\nu(x\gamma)^{-1}`$ of $`\nu`$ belongs to $`\mathcal N_{< l}`$, which is contained in $`Q_{l+1}`$ by the [inclusion of the floor-truncated unipotent subgroup in the frame unitriangular subgroups](grh_unipotent_below_le_unitri_group.md). Also $`u\in S`$, since $`x\gamma,\nu\in S`$. The identity $`xs=u(x\gamma)`$ and left invariance give $`\varphi(xs)=\varphi(x\gamma)`$ for every $`x\in H_l`$. Applying the [equality of integrals from agreement on the floor subgroup](grh_lintegral_floor_measure_congr.md) to this equality reduces the claim to invariance under right translation by $`\gamma`$.

If $`l< n`$, put $`b=l\in\{0,\ldots,n-1\}`$, and let $`p_b(x)=x^{-1}f_b`$ be the [inverse image of the frame vector](../definitions/grh_orbit_point.md) $`f_b`$, the vector with index $`b`$ of the frame $`(e_1,\ldots,e_{\varrho},z)`$. Because $`H_l\subseteq S`$, the left invariance hypothesis restricts to $`Q_{l+1}\cap H_l`$. By the [measurable factorization through an orbit point](grh_exists_factor_orbit_point.md), there is a measurable function $`a\colon A^{I_{\mathrm{Bessel}}}\to[0,\infty]`$ with $`\varphi(y)=a(p_b(y))`$ for every $`y\in H_l`$. For $`x\in H_l`$, also $`x\gamma\in H_l`$, and

```math
p_b(x\gamma)=(x\gamma)^{-1}f_b=\gamma^{-1}p_b(x).
```

Thus the equality of integrals from agreement on the floor subgroup identifies the integrals of $`\varphi(x)`$ and $`\varphi(x\gamma)`$ with the integrals of $`a(p_b(x))`$ and $`a(\gamma^{-1}p_b(x))`$, respectively, with respect to $`\theta_l`$. The map $`p_b`$ is measure preserving from $`\theta_l`$ to the floor quadric measure $`\mathsf q_b`$ of $`F`$, by [the orbit-point map sending the floor measure to the quadric measure](grh_measure_preserving_orbit_point.md). The map $`x\mapsto\gamma^{-1}p_b(x)`$ is measure preserving between the same measures by the [measure preservation of the translated floor orbit map](grh_measure_preserving_mul_vec_orbit_point.md), since $`\gamma^{-1}\in H_l`$. The change-of-variables formula for measure-preserving maps, applied to the measurable function $`a`$, gives the same value $`\int a\,d\mathsf q_b`$ for both integrals.

If $`l=n`$, then $`\theta_l=\mu_H`$, the measure of $`F`$, by definition of the floor measure, and $`H_l`$ is the Bessel middle subgroup $`\mathsf H`$ by definition. Since $`\gamma\in H_l`$, the property required of $`\mu_H`$ in the definition of a level gives $`\theta_l*\delta_\gamma=\theta_l`$, where $`*`$ denotes multiplicative convolution on $`G`$. The measure $`\mu_H`$ is s-finite by the definition of a level, so integration against right convolution by a Dirac measure identifies $`\int_G \varphi(x\gamma)\,d\theta_l(x)`$ with the integral of $`\varphi`$ against $`\theta_l*\delta_\gamma`$. The convolution identity gives the desired equality.

If $`l>n`$, then $`l\ge\varrho+2`$, so [the triviality of the floor subgroup at levels at least](grh_floor_group_eq_bot.md) $`\varrho+2`$ gives $`H_l=\{1\}`$. Hence $`\gamma=1`$ and $`\varphi(x\gamma)=\varphi(x)`$ for every $`x\in G`$. This completes the proof in all cases.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L159-L171)

```lean
/-- Let the subgroup S contain H_l, and let f ≥ 0 be measurable and left invariant under Q_{l+1}
∩ S. Then ∫ f(xs) dθ_l(x) = ∫ f dθ_l for every s in Q_l ∩ S. -/
lemma lintegral_floorMeasure_mul_right (hS : GT l ≤ S) (hi : (unitriGroup (l + 1) ⊓ S).FixesLeft f)
  (hs : s ∈ unitriGroup l ⊓ S) (hf : Measurable f := by fun_prop) : ∫⁻ x,
  f (x * s) ∂F.floorMeasure l = ∫⁻ x, f x ∂F.floorMeasure l := by
  obtain ⟨γ, a, ν, n, rfl⟩ := exists_floorGroup_mul_unipotentBelow hs.1
  rw [lintegral_floorMeasure_congr rfl fun x k ↦
    .trans (by group) (hi _ ⟨unipotentBelow_le_unitriGroup (conj_mem_unipotentBelow (mul_mem k a)
    n), by simp_all [mul_assoc x γ, mul_mem, hS k, hS a]⟩ (x * γ))]
  obtain h | _ | _ := lt_or_ge l 𝔰.n
  have ⟨A, m, e⟩ := exists_factor_orbitPoint ⟨l, h⟩ hf (hi · ∘ by gcongr)
  simpa +contextual [mul_mem, orbitPoint, *, -mulVec_single,
    ← (measurePreserving_orbitPoint ..).lintegral_comp] using
    (measurePreserving_mulVec_orbitPoint ⟨l, h⟩ (inv_mem a)).lintegral_comp m
  repeat simp_all [← lintegral_mconv_dirac, measureH_spec, floorGroup_eq_bot]
```
