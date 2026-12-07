---
type: lemma
title: "Continuity of frame vectors and the Bessel size"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_s]
uses_definitions: [grh_shape_2, grh_shape_j1, grh_bessel_frame, grh_bessel_size, grh_frame_vector]
tags: [lean, grh-lean, instance-node]
formal:
  system: lean4
  decl: "continuous_frameVector"
  module: "New.RealPlace.FrameNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FrameNorm.lean"
  lines: "12-55"
---

## Statement

**Setting.** For a [shape](../definitions/grh_shape_2.md) $`(\varrho,\kappa,k_0)`$, let $`I`$ be the full matrix index set and $`G_1=U(J_1)`$ the group of the [complex split Gram matrix](../definitions/grh_shape_j1.md) with middle block $`\mathrm{diag}(I_\kappa,-1)`$. Let $`(f_0,\ldots,f_\varrho)=(e_1,\ldots,e_\varrho,z)`$ be its [coordinate frame](../definitions/grh_bessel_frame.md). Write $`\|g\|`$ for the Euclidean operator norm of the underlying matrix of $`g\in G_1`$. Let $`\mathsf S`$ be the [Bessel subgroup](grh_mem_bessel_s.md), the product of the Bessel unipotent subgroup and the middle unitary subgroup. The [Bessel size](../definitions/grh_bessel_size.md) is the real function
```math
B(y)=\inf_{s\in\mathsf S}\bigl(\|sy\|+1\bigr).
```

1. For each $`0\le a\le\varrho`$, the [frame-vector map](../definitions/grh_frame_vector.md) $`y\mapsto y^{-1}f_a`$ from $`G_1`$ to $`\ell^2(I;\mathbb C)`$ is continuous.

2. For all $`x,y'\in G_1`$,

   $`\displaystyle B(y')\le \|x^{-1}y'\|\,B(x).`$

3. $`B:G_1\to\mathbb R`$ is continuous.

## Proof

1. Inversion is continuous on $`G_1`$. Taking the underlying matrix and extracting its column at $`f_a`$ are continuous, and the finite coordinate product carries the Euclidean topology. Their composition is the claimed map.

2. Set $`q=\|x^{-1}y'\|`$. Every element of $`G_1`$ has operator norm at least one. Indeed, its inverse has the same norm (the inverse matrix is $`J_1g^*J_1`$, with $`J_1`$ unitary), and $`1=\|I\|\le\|g\|\|g^{-1}\|`$. For each $`s\in\mathsf S`$, submultiplicativity and $`q\ge1`$ give

   $`\displaystyle B(y')\le\|sy'\|+1\le\|sx\|q+1\le q(\|sx\|+1).`$

   The subgroup contains the identity, and all terms defining $`B(x)`$ are bounded below by one. Taking the infimum over $`s`$ and pulling the nonnegative factor $`q`$ outside gives part 2.

3. Apply part 2 with the two arguments in each order. For fixed $`y`$ the resulting bounds are

   $`\displaystyle \frac{B(y)}{\|(y')^{-1}y\|}\le B(y')\le\|y^{-1}y'\|B(y).`$

   The denominator is positive. As $`y'\to y`$, both norms tend to $`\|I\|=1`$ by continuity of the group operations and the matrix norm. Both bounds tend to $`B(y)`$, which proves continuity at $`y`$.

## Formalization

[Pinned Lean source, lines 12–13](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L12-L13)

```lean
@[fun_prop] lemma continuous_frameVector :
  Continuous (@frameVector 𝔰 · a) := by fun_prop [frameVector]
```

[Pinned Lean source, lines 47–55](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FrameNorm.lean#L47-L55)

```lean
lemma besselSize_le_norm_mul : besselSize y' ≤ ‖(x⁻¹ * y').1.1‖ * besselSize x :=
  (le_ciInf fun s ↦ by
    grw [besselSize_le s.2, mul_comm, add_mul, ← norm_mul_le, ← U.one_le_norm]
    simp [mul_assoc]).trans (Real.mul_iInf_of_nonneg (by simp) _).ge

@[fun_prop] lemma continuous_besselSize : Continuous (@besselSize 𝔰) := .of_at fun y ↦ by
    refine .squeeze ?_ ?_ ((div_le_iff₀' (Units.norm_pos _)).2 <|
      besselSize_le_norm_mul · y) (besselSize_le_norm_mul y) <;>
  apply (ContinuousAt.tendsto (by fun_prop (disch := simp))).trans <;> simp
```
