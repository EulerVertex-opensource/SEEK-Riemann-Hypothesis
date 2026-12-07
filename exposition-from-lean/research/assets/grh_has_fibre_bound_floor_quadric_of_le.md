---
type: lemma
title: "A cone mass bound implies a fibre bound for the floor quadric"
status: draft
source:
  kind: note
depends_on: [grh_measurable_set_vecs_of_size, grh_mem_of_size_mono, grh_sub_mem_of_size]
uses_definitions: [grh_quadric_measure, grh_floor_pairs, grh_has_fibre_bound, grh_place_2, grh_middle_index, grh_level_2, grh_vecs_of_size, grh_floor_basis, grh_split_gram, grh_bessel_frame, grh_flat_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.hasFibreBound_floorQuadric_of_le"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "123-131"
  statement_hash: "8b12b55fa72d"
  proof_hash: "266fe3ef669d"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic planes and $`n=\varrho+1`$. Fix $`M\in[0,\infty]`$, $`m,j\in\mathbb N`$, and a matrix $`T`$ over $`A`$ indexed by the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, with Hermitian and invertible split Gram matrix. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`\Gamma`$ be a gauge for $`F`$ with size sets $`B_r`$, and let $`b\in\{0,\ldots,\varrho\}`$. Set $`I=\{0,\ldots,m-1\}\sqcup\{i\in\{0,\ldots,\varrho-1\}:b\le i\}`$. For a finite index set $`D`$, write $`B_r^D=\{v\in A^D:v_d\in B_r\text{ for every }d\in D\}`$ for the [vectors of size](../definitions/grh_vecs_of_size.md) $`r`$.

Let $`H_0=J_{I,0}`$ be the hyperbolic Gram matrix with empty middle block, and let $`\delta_0=\delta_{H_0,0}`$ be its [quadric measure](../definitions/grh_quadric_measure.md) at parameter zero, on $`A^{D_0}`$, where $`D_0=\{0,1\}\sqcup I\sqcup\varnothing\sqcup I`$. If

```math
\delta_0\bigl(B_{j+5}^{D_0}\bigr)\le M,
```

then the floor quadric measure $`q=\mathsf q_b`$ of $`F`$ at $`b`$ has a [fibre bound](../definitions/grh_has_fibre_bound.md) $`M`$ at floor $`b`$ and size $`j`$ for $`\Gamma`$. Here $`\mathsf q_b`$ is the pushforward under $`v\mapsto B_{F,b}v`$ of the [quadric measure](../definitions/grh_quadric_measure.md) $`\delta_{J_{I,I_\iota},\,\delta(J_T)_{ff}}`$, where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md), $`J_{I,I_\iota}`$ is the hyperbolic Gram matrix with identity middle block $`I_\iota`$ on $`A^\iota`$, $`\delta`$ is the place’s skew unit, and $`f=f_{\mathfrak s}(b)`$ is the index at $`b`$ in the [Bessel frame](../definitions/grh_bessel_frame.md). Explicitly, put $`D=\{0,1\}\sqcup I\sqcup\iota\sqcup I`$ and $`P=A\times A^I`$. There exist a measurable space $`Z`$, an s-finite measure $`\zeta`$ on $`Z`$, a measure $`\rho`$ on $`A^D`$, a measure-preserving map $`k\colon (P\times A^\iota)\times Z\to A^D`$ from the product of volume on $`P`$, volume on $`A^\iota`$, and $`\zeta`$ to $`\rho`$, and a measurable function $`\mu\colon P\to[0,\infty]`$ with the following properties. The pushforward of $`\rho`$ by $`v\mapsto B_{F,b}v`$, with $`B_{F,b}`$ the [floor-basis matrix](../definitions/grh_floor_basis.md), is $`q`$. For every $`((p,w),z)`$ with $`p=(t,x)`$, the second distinguished coordinate, the first $`I`$-block, and the $`\iota`$-block of $`k((p,w),z)`$ are respectively $`t,x,w`$. Moreover,

```math
\forall p\in P\;\forall w\in A^\iota,\qquad
\zeta\bigl(\{z\in Z:k((p,w),z)\in B_{j+4}^D\}\bigr)\le\mu(p),
\qquad \int_P\mu\,d\mathrm{vol}_P\le M.
```

## Proof

Write $`A^-=\{a\in A:a^\star=-a\}`$ and let $`\mathrm{vol}_{A^-}`$ be the skew Haar measure of the place. Use $`Z=A^I\times A^-`$ with its product measurable structure and $`\zeta=\mathrm{vol}_{A^I}\otimes\mathrm{vol}_{A^-}`$. This measure is invariant under right translation in the additive group $`Z`$. It is sigma-finite, hence s-finite. Indeed, the additive Haar measure on the locally compact Polish ring $`A`$ is finite on compact sets, and $`A`$ is a countable union of compact sets. Finite coordinate products preserve sigma-finiteness, and the supplied skew Haar measure is sigma-finite as well.

Let $`H=J_{I,I_\iota}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md), let $`f=f_{\mathfrak s}(b)`$ be the $`b`$-th vector of the [Bessel frame](../definitions/grh_bessel_frame.md), and set $`\beta=\delta (J_T)_{ff}`$, where $`\delta`$ is the place's skew unit. The Hermitian hypothesis makes $`(J_T)_{ff}`$ self-adjoint, so $`\beta\in A^-`$. Take $`\rho=\delta_{H,\beta}`$ and define

```math
k(((t,x),w),(u,a))=\varphi_{H,\beta}((t,x\oplus w\oplus u),a),
```

where $`\varphi_{H,\beta}`$ is the [flat chart](../definitions/grh_flat_chart.md) and $`\oplus`$ denotes concatenation on disjoint index sets. By measure preservation under regrouping of coordinate blocks, regrouping the inputs as $`((t,x\oplus w\oplus u),a)`$ carries the product measure in the statement to volume times $`\mathrm{vol}_{A^-}`$ on the chart domain. The unit group $`A^\times`$ is Polish in its usual topology, since $`u\mapsto(u,u^{-1})`$ identifies it with the closed set $`\{(x,y)\in A^2:xy=1\}`$. Its inclusion in $`A`$ is continuous and injective, so it is a measurable embedding by the Lusin–Souslin theorem. The continuous map $`u\mapsto u^{-1}`$ from the units to $`A`$ therefore has a Borel extension by zero on the nonunits. In both the full chart and the cone chart this inverse is evaluated at $`t^\star`$. The involution, the ring operations with the fixed trace-one element $`\tau`$, and the finite sums in the Hermitian form are continuous. Thus the first chart coordinate is measurable, and the remaining coordinates are projections, so both charts are measurable on their entire domains. By definition of the quadric measure, the full chart pushes the regrouped measure forward to $`\rho`$. Thus $`k`$ is measure preserving. The definition of the floor quadric measure $`\mathsf q_b`$ gives the required pushforward of $`\rho`$ by the floor-basis matrix. The chart keeps its input $`t`$ in the second distinguished coordinate and copies its vector input into the remaining blocks, giving the coordinate identities everywhere.

Define the cone map $`N\colon P\times Z\to A^{D_0}`$ by

```math
N((t,x),(u,a))=\varphi_{H_0,0}((t,x\oplus *\oplus u),a),
```

where $`*`$ is the unique element of $`A^\varnothing`$. This map is measure preserving from $`\mathrm{vol}_P\otimes\zeta`$ to $`\delta_0`$. To see this, insert $`*`$ after $`(t,x)`$, using that volume on $`A^\varnothing`$ is the unit Dirac mass. Then regroup the coordinate blocks as before and apply the measurable cone chart whose pushforward defines $`\delta_0`$. Put $`L=N^{-1}(B_{j+5}^{D_0})`$, $`L_p=\{z:(p,z)\in L\}`$, and $`\mu(p)=\zeta(L_p)`$. The size set is measurable by [the measurability of vectors of a given gauge size](grh_measurable_set_vecs_of_size.md), so $`L`$ is measurable. Measurability of section measures gives measurability of $`\mu`$. The formula for the product measure of a set as the integral of its section measures now gives

```math
\int_P\mu(p)\,d\mathrm{vol}_P(p)
=(\mathrm{vol}_P\otimes\zeta)(L)
=\delta_0\bigl(B_{j+5}^{D_0}\bigr)\le M.
```

Fix $`p=(t,x)`$ and $`w`$, and let $`E=\{z:k((p,w),z)\in B_{j+4}^D\}`$. To estimate $`\zeta(E)`$, take any $`z_0=(u_0,a_0)\in E`$ and any $`z=(u,a)\in E`$. For a fixed $`t`$ and any fixed vector input, the first distinguished chart coordinate is a term independent of the skew variable, plus $`t`$ times that variable. The difference of the first distinguished coordinates at $`z`$ and $`z_0`$ is therefore a difference of the independent terms plus $`t(a-a_0)`$.

More explicitly, write $`c=\mathrm{inv}_A(t^\star)\tau`$, with the ring inverse $`\mathrm{inv}_A`$, which is zero on nonunits. Write $`h_I(x,u)=\sum_{i\in I}(x_i^\star u_i+u_i^\star x_i)`$ and $`h_\iota(w)=\sum_{i\in\iota}w_i^\star w_i`$. The first coordinate at $`z`$ is $`c(\delta^{-1}\beta-h_I(x,u)-h_\iota(w))+ta`$. Subtracting its value at $`z_0`$ cancels the level term and the $`w`$ term. Since $`h_I(x,u)-h_I(x,u_0)=h_I(x,u-u_0)`$, the difference is $`-c h_I(x,u-u_0)+t(a-a_0)`$, exactly the first coordinate of $`N(p,z-z_0)`$. Its last $`I`$-block is $`u-u_0`$, the difference of the corresponding blocks of the two full chart vectors. The second distinguished coordinate and first $`I`$-block are the common values $`t,x`$. These identities hold for every $`t`$ because no inverse is cancelled.

Both full chart vectors have all entries in $`B_{j+4}`$. Since [subtraction raises the size bound by one](grh_sub_mem_of_size.md), each coordinate obtained by subtraction lies in $`B_{j+5}`$. By [monotonicity of the size sets](grh_mem_of_size_mono.md), the unchanged coordinates $`t,x`$ lie there too. Hence $`z-z_0\in L_p`$ for every $`z\in E`$. By translation invariance of $`\zeta`$, this gives $`\zeta(E)\le\zeta(L_p)=\mu(p)`$. If $`E`$ is empty, the same bound holds because its mass is zero. This establishes the bound for every $`p,w`$ and completes all the conditions of the fibre bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L123-L131)

```lean
/-- If the cone measure δ₀ on the hyperbolic planes of the chart of V_b gives the vectors of
size j+5 mass at most M, then the quadric measure δ^(b) satisfies the fibre bound
`Gauge.HasFibreBound` at size j with constant M. -/
lemma hasFibreBound_floorQuadric_of_le (e : quadricMeasure (hyperbolicGram (FloorPairs b m) (0 :
  Matrix Empty ..)) 0 (Γ.vecsOfSize (j + 5)) ≤ M) : Γ.HasFibreBound b (F.floorQuadric b) j M :=
  have N := MeasurePreserving.comp ⟨by fun_prop, rfl⟩ (measurePreserving_shuffle_coords.comp (.prod
    ⟨measurable_prodMk_right, by rw [volume_pi_eq_dirac, prod_dirac]⟩ (.id _)))
  ⟨_, _, _, _, _, _, inferInstance, .comp ⟨by fun_prop, rfl⟩ measurePreserving_shuffle_coords,
    rfl, by tauto, measurable_measure_prodMk_left (N.1 measurableSet_vecsOfSize), fun p w ↦
    measure_le_of_sub_mem fun y k ↦ ⟨y, fun z h ↦ by simp [flatChart, star_sumElim] at *; grind
    [mem_ofSize_mono, Size.sub_mem_ofSize, sub_mem_ofSize h.1.1 k.1.1]⟩, ((N.measure_preimage_le
    _).trans e).trans_eq' (Measure.prod_apply (N.1 measurableSet_vecsOfSize))⟩
```
