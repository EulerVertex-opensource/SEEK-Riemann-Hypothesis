---
type: lemma
title: "Uniform floor-mass bound for the quotient of consecutive floor weights"
status: draft
source:
  kind: note
depends_on: [grh_floor_mass_le_of_chart, grh_floor_weight_mul_left, grh_has_fibre_bound_floor_quadric, grh_floor_weight_succ, grh_unitri_group_mul_vec_dual, grh_mem_unitri_group_of_mem_floor_group, grh_orbit_point_eq_iff, grh_set_l_integral_orthonormal_part_le, grh_floor_weight_ne_zero_and_ne_top]
uses_definitions: [grh_floor_mass_le, grh_shape_n, grh_floor_weight, grh_orthonormal_part, grh_place_2, grh_split_gram, grh_level_2, grh_gauge, grh_floor_measure, grh_floor_values, grh_volume_exponent, grh_orbit_point, grh_close_pairs, grh_vecs_of_size]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.floorMassLe_floorWeight_div"
  module: "New.RealPlace.WeightPlancherel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/WeightPlancherel.lean"
  lines: "35-45"
  statement_hash: "ee83eba14115"
  proof_hash: "d67d178236eb"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs, and $`T`$ a form of shape $`\mathfrak s`$ over $`A`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J=J_T`$ is Hermitian and invertible. Put $`G=\mathrm U(J)`$ and $`n=\varrho+1`$. Let $`m\in\mathbb N`$, let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with constant $`\Lambda`$. Fix $`x\in G`$ and $`a\in\{0,\ldots,\varrho-1\}`$, and assume $`x\in C_{\mathrm{pos}}`$. Then for every $`g\in G`$,

```math
\int_{\{\sigma\in G:\ \sigma g\text{ is near at floor }a+1\}}^{-}
\frac{\wp_a(\sigma g,\sigma gx)}{\wp_{a+1}(\sigma g,\sigma gx)}\,d\theta_a(\sigma)
\le \Lambda^{10^4n}.
```

Here $`\theta_a`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ at $`a`$, $`\wp_j`$ is the [floor weight](../definitions/grh_floor_weight.md), and $`h\in G`$ is near at floor $`j`$ if $`Q_jh`$ meets $`B_{\mathrm{box}}`$, where $`Q_j`$ is the subgroup of $`G`$ unitriangular on the first $`j`$ frame vectors. The integral is the nonnegative integral against the restriction of $`\theta_a`$ to the displayed set. The weights take values in $`[0,\infty]`$, and the quotient uses extended nonnegative real division. In fact, both weights are positive and finite. The weight $`\wp_j(h,hx)`$ at floor $`j`$ is the product, over $`0\le i<\varrho`$ with $`i< j`$, of $`\mathrm{vol}(\mathfrak g_i(h,hx))^{s_F}`$, where $`\mathfrak g_i(h,hx)`$ is the set of [floor values](../definitions/grh_floor_values.md), $`s_F=\max\{|\iota|-(3n+1+m),0\}`$ is the [volume exponent](../definitions/grh_volume_exponent.md), and the empty product is $`1`$.

## Proof

Write $`p_j(h)=\wp_j(h,hx)`$ and $`f(h)=p_a(h)/p_{a+1}(h)`$. For each $`i<\varrho`$, consider the triples $`(h,t,c)`$ with $`h,t\in G`$ and $`c\in\mathfrak g_i(h,ht)`$. At any such triple, choose a witness $`w`$ and let $`w(c')`$ be obtained by replacing its $`e_{i+1}^*`$ coordinate by $`c'`$. This preserves the earlier zero coordinates. The pairs $`((h')^{-1}w(c'),(h't')^{-1}w(c'))`$ vary continuously with $`(h',t',c')`$, since inversion on $`G`$ is given by $`k^{-1}=J^{-1}k^*J`$. The close-pair condition is open, since it requires the first vector and the scaled difference to lie in the open level ball. It therefore holds on a neighborhood of $`(h,t,c)`$, where $`w(c')`$ witnesses $`c'\in\mathfrak g_i(h',h't')`$. The set of triples is thus open. Tonelli's theorem applied to its indicator shows that the Haar volume of its $`c`$-section is measurable in $`(h,t)`$. Taking the natural powers and finite products defining the weights, then fixing $`t=x`$, gives measurable functions $`p_a`$ and $`p_{a+1}`$, so their quotient $`f`$ is measurable.

Each section contains $`0`$, witnessed by $`w=0`$, and is open, so its Haar volume is positive. If $`\mathcal B`$ denotes the level ball, every witness satisfies $`h^{-1}w\in\mathcal B`$. The section therefore lies in the $`e_{i+1}^*`$ coordinate projection of $`h\overline{\mathcal B}`$, a compact set of finite Haar volume. The defining matrix-entry constraints for $`Q_{a+1}`$ include those for $`Q_a`$, hence $`Q_{a+1}\subseteq Q_a`$. By the [invariance of the floor weight under left multiplication by the floor unitriangular subgroup](grh_floor_weight_mul_left.md), both weights, and therefore $`f`$, are left invariant under $`Q_{a+1}`$. The [positivity and finiteness of floor weights](grh_floor_weight_ne_zero_and_ne_top.md) apply to this level $`F`$, the group elements $`h,x`$, and both indices $`a,a+1`$. In particular, $`0< p_a(h)<\infty`$, so we can cancel the common factor $`p_a(h)`$ in the quotient using [the floor weight at a successor index](grh_floor_weight_succ.md). This gives

```math
f(h)=\bigl(\mathrm{vol}(\mathfrak g_a(h,hx))^{-1}\bigr)^{s_F}.
```

Let $`b=a`$, viewed as an index in $`\{0,\ldots,n-1\}`$. We apply the result that [a quadric chart bound implies a uniform floor mass bound](grh_floor_mass_le_of_chart.md). For each $`y\in B_{\mathrm{box}}`$ this result requires a measurable function $`\Psi`$ on the ambient vector space with integral at most $`\Lambda^{10^4n}`$ over the vectors of gauge size $`7`$ against the floor quadric measure $`\mathsf q_b`$, and with $`f(\sigma y)\le\Psi(\sigma^{-1}f_b)`$ for every $`\sigma`$ in the floor subgroup $`H_a`$, where $`\sigma^{-1}f_b`$ is the [moved frame vector](../definitions/grh_orbit_point.md).

Fix such a $`y`$. Let $`\mathsf O`$ be the [orthonormal part](../definitions/grh_orthonormal_part.md) of $`F`$, the matrix of the orthonormal part of the middle basis, and apply the close-pair axiom of the gauge with $`y`$ as the box element, $`x`$ as the position, and the zero matrix as its linear constraint. The resulting set and measurable majorant $`\phi\colon A^\iota\to[0,\infty]`$ satisfy

```math
W=\{w\in A^\iota:(y^{-1}\mathsf Ow,(yx)^{-1}\mathsf Ow)\in\mathcal B^{(2)}\},
\qquad
\mathrm{vol}(\{u^*w:w\in W\})^{-1}\le\phi(u)\quad(u\in A^\iota),
```

where $`\mathcal B^{(2)}`$ is the set of [close pairs](../definitions/grh_close_pairs.md). Write $`B_r^N`$ for the [vectors](../definitions/grh_vecs_of_size.md) in $`A^N`$ all of whose entries have gauge size at most $`r`$. The integral estimate in that axiom at size $`11`$ is

```math
\int_{B_{11}^\iota}^{-}\phi(u)^{s_F}\,du\le\Lambda^{99n(11+1)},
```

where $`du`$ is product volume on $`A^\iota`$. Define $`\Psi(v)=\phi(\mathsf O^*Jv)^{s_F}`$. This is measurable since the matrix-vector map is continuous in the finite product topology, the measurable structures are the product Borel structures, and the natural power on $`[0,\infty]`$ is measurable. By the [fibre bound for the floor quadric measure](grh_has_fibre_bound_floor_quadric.md) at size $`7`$, the floor quadric measure has fibre bound $`\Lambda^{99n(7+6)}`$. Applying the [integral bound for the orthonormal coordinates under a fibre bound](grh_set_l_integral_orthonormal_part_le.md) to $`u\mapsto\phi(u)^{s_F}`$ uses the estimate at size $`7+4=11`$ and gives

```math
\int_{B_7^I}^{-}\Psi(v)\,d\mathsf q_b(v)
\le \Lambda^{99n(7+6)}\Lambda^{99n(11+1)}
=\Lambda^{2475n}\le\Lambda^{10^4n},
```

where $`I`$ is the ambient index set. The last inequality follows from $`\Lambda\ge1`$ and $`2475n\le10^4n`$.

To prove the pointwise estimate, take $`\sigma\in H_a`$ and put $`v=\sigma^{-1}f_b=\sigma^{-1}e_{a+1}`$ and $`u=\mathsf O^*Jv`$. For each $`w\in W`$ put $`z=\sigma\mathsf Ow`$. Then

```math
((\sigma y)^{-1}z,(\sigma yx)^{-1}z)=(y^{-1}\mathsf Ow,(yx)^{-1}\mathsf Ow)\in\mathcal B^{(2)}.
```

Since $`\mathsf O`$ is supported on the middle block, $`\mathsf Ow`$ has zero coordinates at every $`e_{i+1}^*`$, the basis index of the hyperbolic partner of $`e_{i+1}`$. Since [the floor group](grh_mem_unitri_group_of_mem_floor_group.md) $`H_a`$ is contained in $`Q_a`$, $`\sigma\in Q_a`$. For each $`0\le i< a`$, the fact that [unitriangular action preserves a dual coordinate when earlier dual coordinates vanish](grh_unitri_group_mul_vec_dual.md) applies to $`\mathsf Ow`$ at index $`i`$ because all its earlier dual coordinates vanish. Thus the $`e_{i+1}^*`$ coordinate of $`z`$ is also zero. This verifies the remaining condition on the vectors used to define $`\mathfrak g_a(\sigma y,\sigma yx)`$.

The coordinate of $`z`$ at the index of the hyperbolic partner of $`e_{a+1}`$ equals $`e_{a+1}^*Jz`$, where the star in the matrix product denotes conjugate transpose of the column $`e_{a+1}`$. This coordinate identity follows from the split Gram matrix pairing the two hyperbolic blocks by the identity. Using $`J^*=J`$, preservation of $`J`$ by $`\sigma`$, and $`\sigma v=e_{a+1}`$, that scalar is

```math
e_{a+1}^*Jz=(\sigma v)^*J(\sigma\mathsf Ow)=v^*J\mathsf Ow=(\mathsf O^*Jv)^*w=u^*w.
```

Consequently $`\{u^*w:w\in W\}\subseteq\mathfrak g_a(\sigma y,\sigma yx)`$. Volume is monotone and inversion reverses order on $`[0,\infty]`$, with $`0^{-1}=\infty`$ and $`\infty^{-1}=0`$. The majorant inequality therefore gives

```math
\mathrm{vol}(\mathfrak g_a(\sigma y,\sigma yx))^{-1}
\le \mathrm{vol}(\{u^*w:w\in W\})^{-1}\le\phi(u).
```

Taking the natural power $`s_F`$ preserves the inequality, including when $`s_F=0`$, so $`f(\sigma y)\le\Psi(v)`$. This proves the required pointwise estimate for each box element $`y`$. The chart result now shows that $`f`$ has floor-$`a`$ [mass at most](../definitions/grh_floor_mass_le.md) $`\Lambda^{10^4n}`$, whose defining inequality is the stated bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/WeightPlancherel.lean#L35-L45)

```lean
/-- In a gauge of exponent s, for a position x, a < ϱ and any g, the θ_a-integral of
vol(𝔤_{a+1}(σg, σgx))^{−s} over the σ with σg near at a+1 is at most Λ^{10⁴(ϱ+1)}. -/
lemma Gauge.floorMassLe_floorWeight_div (hx : x ∈ F.positions) :
  F.FloorMassLe a (Γ.Λ ^ (10 ^ 4 * 𝔰.n)) fun g ↦ F.floorWeight a g x / F.floorWeight
  (a + 1) g x := Γ.floorMassLe_of_chart (b := a.castSucc) (by grind [floorWeight_mul_left])
  (Γ.com · · x hx 0 |>.elim fun φ ⟨_, k, e⟩ ↦ ⟨_, (setLIntegral_orthonormalPart_le
  hasFibreBound_floorQuadric (e _)).trans (by rw [← pow_add]; bound), by fun_prop, fun σ l ↦ by
  simp [floorWeight_succ, division_def, ENNReal.mul_inv, ENNReal.mul_inv_cancel_left,
    ENNReal.inv_pow]
  grw [← (k _).1, image_subset_iff.2 fun w h ↦ ?_]
  use σ *ᵥ F.orthonormalPart *ᵥ w, by simpa +contextual [↓mem_ofPred, ↓unitriGroup_mulVec_dual
                                        (mem_unitriGroup_of_mem_floorGroup l)] using h.2
  simp [← mulVec_mulVec, ← form_mulVec_mulVec σ, orbitPoint_eq_iff.1 rfl]⟩)
```
