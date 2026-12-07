---
type: lemma
title: "Nonvanishing of the descending convolution of level measures"
status: draft
source:
  kind: note
depends_on: [grh_measure_preserving_orbit_point, grh_big_cell_measurable_and_conv_sfinite, grh_level_gauge_measure_sfinite_and_right_invariant, grh_measurable_floor_weyl]
uses_definitions: [grh_stack_measure, grh_desc_conv, grh_floor_measure, grh_heisenberg_measure, grh_place_2, grh_split_gram, grh_level_2, grh_quadric_measure, grh_floor_basis, grh_orbit_point, grh_flat_chart, grh_weyl_law]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.stackMeasure_ne_zero"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "200-204"
  statement_hash: "b0fe3087b1e2"
  proof_hash: "5999a5d45033"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ for these data. Let $`\iota`$ be a finite index type, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index type, and $`k_0\in\kappa`$. Let $`T`$ be a matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, obtained by adjoining $`\varrho`$ hyperbolic pairs to $`T`$, is Hermitian and invertible. Write $`G=U(J_T)`$ for the unitary group of this matrix.

For every $`l,i\in\mathbb N`$ and every [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$, the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{l,i}`$ of $`F`$ on $`G`$ is nonzero. More explicitly, if $`\eta_a`$ is the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) at $`a`$ and $`\theta_a`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`a`$, this is the convolution of the $`i`$ factors $`\eta_a*\theta_a`$ in descending order of $`a`$ from $`l+i-1`$ to $`l`$ when $`i>0`$. For $`i=0`$ it is the Dirac measure $`\delta_1`$ at the identity. The exact recursion is

```math
\mathsf m_{l,0}=\delta_1,\qquad \mathsf m_{l,i+1}=\mathsf m_{l+1,i}*(\eta_l*\theta_l).
```

## Proof

A measure is nonzero exactly when its total mass is positive. A measurable pushforward preserves total mass, since the preimage of the whole target is the whole source. This gives the nonvanishing criterion for pushforwards.

Write $`A^-=\{u\in A:\bar u=-u\}`$, and write $`\mathrm{vol}_{A^-}`$ for the Haar measure on $`A^-`$ given by $`P`$. The additive Haar measures on $`A`$ and $`A^-`$ give positive mass to every nonempty open set, hence positive mass to their whole spaces, which both contain zero. These Haar measures are $`\sigma`$-finite. Indeed, $`A`$ is locally compact and second countable, and $`A^-`$ is a closed subgroup because the involution and negation are continuous and $`A`$ is Hausdorff. Each space therefore has a countable cover by relatively compact open sets, whose closures have finite Haar measure. It follows from the product-measure rectangle formula that the coordinate volume on $`A^D`$, for any finite index set $`D`$, has positive total mass, and so does its product with $`\mathrm{vol}_{A^-}`$. For the empty index set the coordinate volume is unit mass on a singleton.

If $`a<\varrho`$, the measure $`\eta_a`$ is the pushforward of the product of coordinate volume on the finite coordinate module $`V_{a+1}`$ and $`\mathrm{vol}_{A^-}`$ under the Heisenberg parametrization. Part 5 of the [Bruhat map lemmas](grh_big_cell_measurable_and_conv_sfinite.md) gives continuity in this case, since $`A`$ has a place structure and $`J_T`$ is Hermitian and invertible. The parametrization is therefore Borel measurable, so the positive total mass of the product is preserved. If $`a\ge\varrho`$, the definition gives $`\eta_a=\delta_1`$. Thus $`\eta_a\ne0`$ for every $`a`$.

Set $`n=\varrho+1`$. For $`a< n`$, take $`b=a`$, viewed as an index in $`\{0,\ldots,n-1\}`$. The [quadric measure](../definitions/grh_quadric_measure.md) used in the floor quadric measure $`\mathsf q_b`$ of $`F`$ is the pushforward of product volume on $`(A\times A^D)\times A^-`$ under the flat chart, for the finite coordinate index set $`D`$ of that chart. This product has positive total mass. Give the unit group the topology from its graph $`\{(t,u)\in A\times A:tu=1\}`$ of pairs of a unit and its inverse. The graph is closed by continuity of multiplication and is therefore Polish. The first projection is continuous and injective, so Lusin–Souslin makes it a measurable embedding with Borel image, the unit locus. The inverse coordinate is continuous on the graph, so it is Borel on the unit locus via this embedding. Its extension by zero to all of $`A`$ is Borel. The [flat chart](../definitions/grh_flat_chart.md) is therefore Borel for each fixed skew parameter because its coordinates use only this inverse applied to $`\bar t`$, continuous ring operations, and coordinate projections. The default skew parameter is the place's skew unit times the frame vector's self-pairing. This product is skew because the self-pairing is fixed by the involution. The floor quadric measure $`\mathsf q_b`$ is the further pushforward of the chart measure under multiplication by the fixed [floor basis matrix](../definitions/grh_floor_basis.md) $`B_{F,b}`$. This map is continuous and measurable because its coordinates are finite sums of products by fixed matrix entries. Both pushforwards preserve total mass, so $`\mathsf q_b\ne0`$. The lemma [the orbit-point map sends the floor measure to the quadric measure](grh_measure_preserving_orbit_point.md) applies to this level and $`b< n`$. The [map](../definitions/grh_orbit_point.md) $`g\mapsto g^{-1}f_b`$ is measurable and pushes $`\theta_a`$ forward to $`\mathsf q_b`$. Here $`f_b`$ is the $`b`$th vector of the frame $`(e_1,\ldots,e_\varrho,z)`$ indexed from zero. If $`\theta_a`$ were zero, its pushforward would be zero, contradicting $`\mathsf q_b\ne0`$. If $`a=n`$, the floor measure is the measure $`\mu_H`$ of the level, which is nonzero as required in the definition of a level. If $`a>n`$, the floor measure is $`\delta_1`$. Thus $`\theta_a\ne0`$ for every $`a`$.

The topology of $`G`$ is induced by the entries of a matrix and its inverse. The identity $`g^{-1}=J_T^{-1}g^*J_T`$ makes each inverse entry a continuous function of the matrix entries, so the Borel structure is generated by the matrix entries alone. Multiplication is measurable because the entries of a product are finite sums of products of entries. For $`s`$-finite measures $`\mu,\lambda`$ on $`G`$, the nonnegative section integral formula for convolution on the whole group gives

```math
(\mu*\lambda)(G)=\int_G \mu(G)\,d\lambda=\mu(G)\lambda(G).
```

The integrand is constant because $`xy\in G`$ for every $`x,y\in G`$. The product is positive whenever both total masses are positive, including when either is infinite. Part 3 of the [Bruhat measure lemmas](grh_big_cell_measurable_and_conv_sfinite.md) applies to the given place and Hermitian invertible $`J_T`$. For $`a<\varrho`$ the Heisenberg measure is $`s`$-finite as the measurable image of the product of the $`\sigma`$-finite volumes on $`V_{a+1}`$ and $`A^-`$. For $`a\ge\varrho`$ it is Dirac.

Part 1 of [s-finiteness of the floor measures](grh_level_gauge_measure_sfinite_and_right_invariant.md) applies to the given level and form. For $`a<\varrho`$ the floor measure is the convolution of the [Weyl law](../definitions/grh_weyl_law.md) with $`\eta_a`$. The Weyl density is measurable because it is a natural-number power of the measurable modulus. Partition $`A`$ into countably many measurable pieces of finite Haar volume. On each piece, further restrict the weighted measure to the density layers $`[k,k+1)`$ for $`k\in\mathbb N`$. Each restriction has mass at most $`k+1`$ times the Haar volume of the piece. On the set where the density is infinite, the contribution from each piece is the sum of countably many copies of Haar measure restricted to its intersection with that set. Thus the weighted measure is a countable sum of finite measures. The Weyl map is measurable for this place and $`J_T`$ by [measurability of the floor Weyl map](grh_measurable_floor_weyl.md), and inversion in $`G`$ is continuous by the matrix identity above. Its composition with the Weyl map pushes the weighted measure forward to an $`s`$-finite Weyl law. The convolution with $`\eta_a`$ is the measurable image of the product of these two $`s`$-finite measures, so it is $`s`$-finite. For $`a=\varrho`$ and $`a=n`$ the two measures are $`s`$-finite by the level axioms, and for $`a>n`$ the measure is Dirac.

Thus each convolution $`\eta_a*\theta_a`$ is $`s`$-finite and nonzero. Part 6 of the [Bruhat convolution lemmas](grh_big_cell_measurable_and_conv_sfinite.md) then gives $`s`$-finiteness of the descending convolution of these factors. Induct on $`i`$ with the assertion quantified over all starting indices $`l`$. For $`i=0`$, $`\mathsf m_{l,0}=\delta_1`$ has total mass one. At the successor step, the induction hypothesis gives positive total mass for $`\mathsf m_{l+1,i}`$, and the factor $`\eta_l*\theta_l`$ has positive total mass. The recursion and the convolution formula give positive total mass for $`\mathsf m_{l,i+1}`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L200-L204)

```lean
/-- For all l and i, the convolution (η_{l+i−1}∗θ_{l+i−1}) ∗ ⋯ ∗ (η_l∗θ_l) is not the zero
measure. -/
lemma stackMeasure_ne_zero : F.stackMeasure l i ≠ 0 := measure_univ_pos.1 (by
  induction i generalizing l <;> simp [descConv, mconv_apply_eq_lintegral, *]
  grind [floorMeasure, mconv_zero, heisenbergMeasure, dirac_ne_zero, F.neZero_measureH.1,
    fun e ↦ by simpa (disch := fun_prop) [NeZero.ne]
    using congr($((F.measurePreserving_orbitPoint ⟨l, e⟩).2) = 0)])
```
