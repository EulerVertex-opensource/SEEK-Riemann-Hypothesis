---
type: lemma
title: "A bound on skew Haar measure from pairwise differences"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.skewMeasure_le_of_sub_mem"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "176-180"
  statement_hash: "8c874bb461c8"
  proof_hash: "4ddbc83a9af7"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto a^*`$, a topology, and a measure-space structure with volume measure $`\mathrm{vol}`$. Assume $`A`$ is equipped with a [place structure](../definitions/grh_place_2.md) $`P`$. Write $`A^-=\{a\in A\mid a^*=-a\}`$ for the additive subgroup of skew-adjoint elements, $`\mathrm{vol}_{A^-}`$ for its Haar measure supplied by $`P`$, $`\delta\in A^\times`$ for the distinguished skew unit, $`\tau\in A`$ for the distinguished element satisfying $`\tau+\tau^*=1`$, and $`\mathrm{mod}_A\colon A\to[0,\infty]`$ for the modulus supplied by $`P`$.

Fix $`u\in A^\times`$. Let $`S\subseteq A^-`$ and $`C\subseteq A`$ be arbitrary subsets, and let $`x\in[0,\infty]`$. Suppose that for every $`p\in S\times S`$ and every $`q\in S\times S`$,

```math
u\cdot\bigl(\tau\delta^{-1}(p_1-q_1)+(p_2-q_2)\bigr)\in C.
```

Here $`u`$ and the inverse unit $`\delta^{-1}`$ are viewed as elements of $`A`$, and the coordinate differences are included in $`A`$ from $`A^-`$. Suppose also that

```math
\mathrm{mod}_A(u)^{-1}\mathrm{vol}(C)\le x^2.
```

Then $`\mathrm{vol}_{A^-}(S)\le x`$. The measure values are outer-measure values on arbitrary subsets, and the numerical operations and inequalities are in the extended nonnegative reals.

## Proof

Put $`E=S\times S`$ and $`\zeta=\mathrm{vol}_{A^-}\otimes\mathrm{vol}_{A^-}`$. Define $`L\colon A^-\times A^-\to A`$ by $`L(a,b)=\tau\delta^{-1}a+b`$, and define $`M_u\colon A\to A`$ by $`M_u(t)=u\cdot t`$. By the splitting property required of the place structure, $`L`$ is measure preserving from $`\zeta`$ to $`\mathrm{vol}`$. The map $`M_u`$ is continuous by the topological ring structure and hence measurable for the Borel structure on $`A`$. Applying the matrix-scaling property of the place structure to the $`1\times 1`$ matrix $`(u)`$ (whose determinant is the unit $`u`$), under the canonical volume-preserving identification of $`A`$ with $`A^{\{0\}}`$, shows that the pushforward of $`\mathrm{vol}`$ under $`M_u`$ is $`\lambda=\mathrm{mod}_A(u)^{-1}\cdot\mathrm{vol}`$, where the scalar multiplies the measure. Thus the composite $`F=M_u\circ L`$ is measure preserving from $`\zeta`$ to $`\lambda`$.

Set $`D=F^{-1}(C)`$. The inequality between the measure of a preimage and the measure of an arbitrary set under a measure-preserving map gives

```math
\zeta(D)\le\lambda(C)=\mathrm{mod}_A(u)^{-1}\mathrm{vol}(C)\le x^2.
```

For the preimage inequality, take a measurable superset of $`C`$ having the same $`\lambda`$-measure. Its preimage contains $`D`$ and has $`\zeta`$-measure equal to the $`\lambda`$-measure of that superset.

Next we verify that $`\mathrm{vol}_{A^-}`$ is $`\sigma`$-finite. By the place structure, $`A`$ is a locally compact Polish topological ring with continuous involution and the Borel $`\sigma`$-algebra, and in particular is Hausdorff. The subgroup $`A^-=\{a\in A\mid a^*=-a\}`$ is the equalizer of the continuous maps $`a\mapsto a^*`$ and $`a\mapsto -a`$ (equivalently, the kernel of the continuous map $`a\mapsto a+a^*`$) into the Hausdorff space $`A`$, so $`A^-`$ is closed in $`A`$. As a closed subspace of a locally compact Polish space, $`A^-`$ is itself locally compact and Polish—hence Hausdorff and second countable—and its induced measurable structure is its Borel $`\sigma`$-algebra. By local compactness, every point of $`A^-`$ has a relatively compact open neighborhood; by second countability, countably many of these open sets cover $`A^-`$, so their compact (hence closed and Borel measurable) closures form a countable cover of $`A^-`$ by compact sets. Because $`\mathrm{vol}_{A^-}`$ is an additive Haar measure on $`A^-`$, each compact set has finite $`\mathrm{vol}_{A^-}`$-measure, so $`\mathrm{vol}_{A^-}`$ is $`\sigma`$-finite.

For every $`q\in E`$, the difference hypothesis gives $`E-q\subseteq D`$. For any $`q\in A^-\times A^-`$, coordinatewise translation $`T_q(p)=p-q`$ is a measurable automorphism of $`A^-\times A^-`$ (each coordinate translation is a homeomorphism of $`A^-`$, hence Borel measurable with Borel measurable inverse). Since translation preserves the Haar measure $`\mathrm{vol}_{A^-}`$ on each factor, the pushforward $`(T_q)_*\zeta`$ agrees with $`\zeta`$ on measurable rectangles. Because $`\mathrm{vol}_{A^-}`$ is $`\sigma`$-finite, $`A^-\times A^-`$ is covered by countably many measurable rectangles of finite $`\zeta`$-measure, and measurable rectangles form a $`\pi`$-system generating the product $`\sigma`$-algebra; hence $`(T_q)_*\zeta=\zeta`$ on the product measurable space. Since $`B'\mapsto T_q^{-1}(B')`$ maps the measurable supersets of $`E-q`$ bijectively onto the measurable supersets of $`E`$ while preserving $`\zeta`$-measure, taking infima gives equality of outer-measure values $`\zeta(E)=\zeta(E-q)`$. If $`E`$ is nonempty, choose $`q\in E`$ and use monotonicity to obtain $`\zeta(E)=\zeta(E-q)\le\zeta(D)`$. If $`E`$ is empty, the same inequality holds because $`\zeta(E)=0`$.

By the rectangle formula for the $`\sigma`$-finite product measure, valid for arbitrary sets,

```math
\mathrm{vol}_{A^-}(S)^2=\zeta(E)\le\zeta(D)\le x^2.
```

Squaring reflects order on $`[0,\infty]`$. Therefore $`\mathrm{vol}_{A^-}(S)\le x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L176-L180)

```lean
/-- Let S be a set of skew elements and u a unit with u(τδ⁻¹β + β') in C for all β, β' in S − S.
If vol(C)/md(u) ≤ x², then ν(S) ≤ x. -/
lemma skewMeasure_le_of_sub_mem {S C x} (h : ∀ p ∈ S ×ˢ S, ∀ q ∈ S ×ˢ S, u * (P.τ * skewUnit⁻¹.1 *
  (p - q).1.1 + (p - q).2.1) ∈ C) (e : (P.md u)⁻¹ * volume C ≤ x ^ 2) : skewMeasure S ≤ x := by
  grw [← ENNReal.pow_le_pow_left_iff, ← ((MeasurePreserving.comp ⟨by fun_prop, map_mul_volume u⟩
    measurePreserving_split).measure_preimage_le C).trans e, sq, ← prod_prod,
    measure_le_of_sub_mem] <;> tauto
```
