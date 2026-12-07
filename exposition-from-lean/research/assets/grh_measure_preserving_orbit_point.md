---
type: lemma
title: "The orbit-point map sends the floor measure to the quadric measure"
status: draft
source:
  kind: note
depends_on: [grh_is_disintegration_quadric_measure, grh_map_incl_matrix_eq_floor_volume, grh_card_succ_le_floor_of, grh_heisenberg_elem_inv, grh_heisenberg_elem_mul_vec, grh_split_gram_col, grh_gap_is_disintegration_floor_volume, grh_measurable_floor_weyl, grh_big_cell_measurable_and_conv_sfinite]
uses_definitions: [grh_orbit_point, grh_floor_measure, grh_e_star, grh_floor_of, grh_heisenberg_measure, grh_heisenberg_elem, grh_flat_chart, grh_floor_weyl, grh_weyl_on, grh_fi_level, grh_place_2, grh_split_gram, grh_level_2, grh_bessel_index, grh_floor_basis, grh_floor_volume, grh_is_disintegration, grh_weyl_law, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Level.measurePreserving_orbitPoint"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "95-112"
  statement_hash: "766322d4720b"
  proof_hash: "77fab4cd7efd"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite set, let $`\mathfrak s`$ be a shape of hyperbolic rank $`\varrho`$, let $`T`$ be a form of shape $`\mathfrak s`$ over $`A`$, and let $`m\in\mathbb N`$. Assume that the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and fix a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$. Write $`I=I_{\mathrm{Bessel}}`$ for the [Bessel index set](../definitions/grh_bessel_index.md), $`G=\mathrm U(J_T)`$, and $`(f_0,\ldots,f_{\varrho})=(e_1,\ldots,e_\varrho,z)`$ for the frame of coordinate vectors in $`A^I`$.

For every $`b\in\{0,\ldots,\varrho\}`$, the map $`p_b:G\to A^I`$, given by the [inverse image of the frame vector](../definitions/grh_orbit_point.md) $`\sigma\mapsto\sigma^{-1}f_b`$, is measurable and satisfies

```math
(p_b)_*\theta_b=\mathsf q_b,
```

where $`\theta_b`$ is the [floor measure](../definitions/grh_floor_measure.md) of $`F`$ and $`\mathsf q_b`$ is the floor quadric measure of $`F`$. The target measure is on the ambient coordinate space $`A^I`$. It is the flat-chart measure with parameter $`\delta h(f_b,f_b)`$, pushed forward by the [floor basis matrix](../definitions/grh_floor_basis.md) $`B_{F,b}`$ supplied by $`F`$, where $`h(x,y)=x^*J_Ty`$ and $`\delta`$ is the skew unit of $`P`$.

## Proof

For $`0\le b\le\varrho`$, [continuity of the orbit map, part 2](grh_big_cell_measurable_and_conv_sfinite.md) applies to the given place. The unitary group and the finite coordinate space have their Borel measurable structures under the place hypotheses, so the map is measurable. If $`b=\varrho`$, then $`f_b=z`$ and the definition of the floor measure gives $`\theta_\varrho=\theta`$, the measure of $`F`$. The pushforward equality is the second property required of $`\theta`$ in the definition of a level.

Suppose $`b=a<\varrho`$. Put $`e=e_{a+1}`$, $`e^*=e^*_{a+1}`$, and $`K=\{i\in I:a+1\leq\mathrm{fl}(i)\}`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). Write $`\widetilde u`$ for the extension by zero of $`u\in A^K`$, and let $`J_K`$ be the restriction of $`J_T`$ to $`K`$. The coordinate inclusion $`M:A\times A\times A^K\to A^I`$ sends $`(x,t,u)`$ to $`xe+te^*+\widetilde u`$. Its columns are distinct standard vectors, so coordinate restriction is a left inverse. By matrix compression along an index map and the [columns of the split Gram matrix at hyperbolic indices](grh_split_gram_col.md), the matrix $`M^*J_TM`$ has the hyperbolic plane on the first two coordinates and $`J_K`$ on the remaining coordinates, with zero off-diagonal blocks between them. Indeed, the columns of $`J_T`$ for $`e`$ and $`e^*`$ are the standard columns at their opposite indices. The image of the column index map is exactly the set of indices of floor at least $`a`$, so the [pushforward of product volume onto the coordinates of floor at least](grh_map_incl_matrix_eq_floor_volume.md) $`a`$ identifies the pushforward of coordinate volume under $`M`$ with the [volume](../definitions/grh_floor_volume.md) $`\mathrm{vol}_{\ge a}`$.

Since $`J_K`$ is Hermitian (as a principal submatrix of $`J_T`$), the [disintegration of volume along a Hermitian quadric with a hyperbolic plane](grh_is_disintegration_quadric_measure.md) yields a [disintegration](../definitions/grh_is_disintegration.md) $`(\delta_{J_K,\beta})_{\beta\in A^-}`$ of the product volume $`\lambda`$ on $`A\times A\times A^K`$ (identified with $`A^{\{0,1\}\sqcup K}`$) along $`q_{M^*J_TM}`$. Set $`\ell_\beta=M_*\delta_{J_K,\beta}`$ for $`\beta\in A^-`$; we verify that $`(\ell_\beta)_{\beta\in A^-}`$ disintegrates $`\mathrm{vol}_{\ge a}=M_*\lambda`$ along $`q_{J_T}`$. The inclusion $`M`$ and its coordinate-restriction left inverse $`L:A^I\to A\times A\times A^K`$ are continuous, hence Borel measurable. Because $`A`$ is Polish (hence Hausdorff), $`A^I`$ is Hausdorff, and the image of $`M`$ is closed in $`A^I`$ because it is cut out by the vanishing of the coordinates of floor strictly less than $`a`$ (equivalently, $`\mathrm{im}M=\{w\in A^I:M(Lw)=w\}`$); on $`\mathrm{im}M`$, the map $`L`$ restricts to a continuous inverse of $`M`$. Given a continuous compactly supported function $`f:A^I\to[0,\infty)`$ with closed support $`S=\mathrm{supp}f`$, the pullback $`f\circ M`$ is continuous, the intersection $`S\cap\mathrm{im}M`$ is a closed subset of the compact set $`S`$ and hence compact, and therefore $`M^{-1}(S)=L(S\cap\mathrm{im}M)`$ is compact. Since $`M^{-1}(S)`$ is closed and contains $`\{v:(f\circ M)(v)\ne 0\}`$, the closed support of $`f\circ M`$ is a closed subset of $`M^{-1}(S)`$ and is therefore compact. By the pushforward integral formula, $`\int_{A^I}f\,d\ell_\beta=\int(f\circ M)\,d\delta_{J_K,\beta}`$, so the continuity and finiteness condition for $`(\delta_{J_K,\beta})`$ applied to $`f\circ M`$ gives continuity and finiteness of $`\beta\mapsto\int_{A^I}f\,d\ell_\beta`$. For the integral identity, let $`\Psi:A\times A^I\to[0,\infty]`$ be measurable; then $`(y,v)\mapsto\Psi(y,Mv)`$ is measurable, and the Gram identity yields $`q_{M^*J_TM}(v)=v^*M^*J_TMv=(Mv)^*J_T(Mv)=q_{J_T}(Mv)`$. Using $`M_*\lambda=\mathrm{vol}_{\ge a}`$, the pushforward integral formula, and the integral identity for $`(\delta_{J_K,\beta})`$ tested with $`(y,v)\mapsto\Psi(y,Mv)`$, we obtain

```math
\int_{A^I}\Psi\bigl(q_{J_T}(x),x\bigr)\,d\mathrm{vol}_{\ge a}(x)
=\int\Psi\bigl(q_{M^*J_TM}(v),Mv\bigr)\,d\lambda(v)
=\int_{A^-}\int\Psi\bigl(\delta^{-1}\beta,Mv\bigr)\,d\delta_{J_K,\beta}(v)\,d\mathrm{vol}_{A^-}(\beta)
=\int_{A^-}\int_{A^I}\Psi\bigl(\delta^{-1}\beta,x\bigr)\,d\ell_\beta(x)\,d\mathrm{vol}_{A^-}(\beta).
```

Thus $`(\ell_\beta)_{\beta\in A^-}`$ is a disintegration of $`\mathrm{vol}_{\ge a}`$ along $`q_{J_T}`$. The family of floor quadric measures supplied by $`F`$ [disintegrates the same measure](grh_gap_is_disintegration_floor_volume.md) for $`J_T`$; write $`\ell'_\beta`$ for its fibre measure at $`\beta\in A^-`$. Fix a nonnegative continuous compactly supported function $`f`$ on $`A^I`$. By the continuity condition for both disintegrations, the functions $`\beta\mapsto\int f\,d\ell_\beta`$ and $`\beta\mapsto\int f\,d\ell'_\beta`$ are finite and continuous. For every Borel set $`B\subseteq A^-`$, use the test $`(y,x)\mapsto\mathbf 1_B(\delta y)f(x)`$ in both disintegration identities, viewing $`B`$ as a Borel subset of $`A`$ since $`A^-`$ is closed. The left sides agree, and at $`y=\delta^{-1}\beta`$ the indicator is $`\mathbf 1_B(\beta)`$. Thus the two functions have equal integrals over every $`B`$ and agree almost everywhere for the $`\sigma`$-finite skew Haar measure. By continuity their disagreement set is open, and every nonempty open set has positive Haar measure, so they agree everywhere. Each fibre measure is finite on compact sets, since for any compact set one can take a nonnegative continuous compactly supported function at least one on it and use finiteness of its fibre integral. Such tests determine Borel measures finite on compact sets on the locally compact second-countable Hausdorff space $`A^I`$. Hence $`\ell_0=\ell'_0`$, as required since $`\delta h(e,e)=0`$. Consequently $`\mathsf q_a`$ is the pushforward of $`dt\,du\,d\mathrm{vol}_{A^-}(\alpha)`$ under the following chart, where $`dt`$ and $`du`$ denote the coordinate volume measures and $`\mathrm{vol}_{A^-}`$ is the Haar measure of $`P`$ on $`A^-=\{\alpha\in A:\overline\alpha=-\alpha\}`$. For a unit $`t`$, this chart is

```math
C(t,u,\alpha)=te^*+\widetilde u+\left(t\alpha-\overline t^{-1}\tau h(\widetilde u,\widetilde u)\right)e,
```

where $`\tau+\overline\tau=1`$ is the trace-one element of the place. In the chart, the inverse of a nonunit is taken to be zero. Those $`t`$ form a null set for $`dt`$, as required by the definition of a place structure.

Let $`\Phi:A^I\to[0,\infty]`$ be measurable. Write $`N(v,\beta)=\nu_a(v,\beta)`$ for the [Heisenberg element](../definitions/grh_heisenberg_elem.md) at floor $`a`$ and $`d=|K|`$. The [count of Bessel basis indices of floor at least](grh_card_succ_le_floor_of.md) $`a+1`$ gives $`d=|\kappa|+1+2(\varrho-a-1)`$, the exponent in the [Weyl law](../definitions/grh_weyl_law.md) $`\omega_a`$. By the definitions of the floor measure, convolution, and the [Heisenberg measure](../definitions/grh_heisenberg_measure.md) $`\eta_a`$, and by the pushforward and product integral formulas, the integral of $`\Phi`$ against the orbit-point pushforward is

```math
\int_A \mathrm{mod}_A(t)^d\int_{A^K}\int_{A^-}
\Phi\bigl(N(v,\beta)^{-1}s_a(t)e\bigr)\,d\mathrm{vol}_{A^-}(\beta)\,dv\,dt,
```

where $`s_a(t)`$ is the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`a`$. The order of the factors follows from $`(s_a(t)^{-1}N(v,\beta))^{-1}=N(v,\beta)^{-1}s_a(t)`$. The maps used here are measurable by the [measurability of the floor Weyl map](grh_measurable_floor_weyl.md), [continuity of the Heisenberg map, part 5](grh_big_cell_measurable_and_conv_sfinite.md) for $`a<\varrho`$ and the Hermitian invertible $`J_T`$, the Borel group operations, and the measurability of the modulus $`\mathrm{mod}_A`$ required by the place structure. The coordinate and skew Haar measures are $`\sigma`$-finite, the Weyl law is the pushforward of weighted coordinate volume, and the Heisenberg measure is [s-finite by part 3](grh_big_cell_measurable_and_conv_sfinite.md). Tonelli's theorem therefore applies to the nonnegative integrands.

For $`dt`$-almost every $`t`$, the element $`t`$ is a unit and $`s_a(t)e=te^*`$. In the integral for such a $`t`$, substitute $`v\mapsto-v`$, using invariance of additive Haar measure under negation. The [inverse of a Heisenberg element](grh_heisenberg_elem_inv.md) then gives

```math
N(-v,\beta)^{-1}=N\bigl(v,q(v)-\beta\bigr),\qquad
q(v)=\tau h(\widetilde v,\widetilde v)-\overline{\tau h(\widetilde v,\widetilde v)}.
```

Here $`h(-\widetilde v,-\widetilde v)=h(\widetilde v,\widetilde v)`$, and $`q(v)`$ is the skew part $`x-\bar x`$ of $`x=\tau h(\widetilde v,\widetilde v)`$. For each fixed $`v`$, the substitution $`\alpha=q(v)-\beta`$ preserves $`\mathrm{vol}_{A^-}`$, since it is negation followed by translation by a skew element. The [action of a Heisenberg element on a vector](grh_heisenberg_elem_mul_vec.md) now yields

```math
N(v,\alpha)(te^*)=te^*+t\widetilde v+t\bigl(\alpha-\tau h(\widetilde v,\widetilde v)\bigr)e.
```

The pairing term in that formula vanishes because $`\widetilde v`$ is supported on $`K`$ and $`e^*`$ pairs only with $`e`$. With $`u=tv`$, one has $`h(\widetilde u,\widetilde u)=\overline t t\,h(\widetilde v,\widetilde v)`$. Thus the displayed vector equals $`C(t,tv,\alpha)`$.

Finally, the scaling property of the volume required by the place structure, applied to $`tI_K`$, whose determinant is $`t^d`$, shows that $`v\mapsto tv`$ pushes $`dv`$ forward to $`\mathrm{mod}_A(t)^{-d}\,du`$. For a unit $`t`$, $`\mathrm{mod}_A(t)`$ is positive and finite. The density $`\mathrm{mod}_A(t)^d`$ therefore cancels the scaling factor, even for nonnegative test integrals with value $`\infty`$. The orbit-point pushforward integral is now

```math
\int_A\int_{A^K}\int_{A^-}\Phi(C(t,u,\alpha))\,d\mathrm{vol}_{A^-}(\alpha)\,du\,dt,
```

which is the integral against $`\mathsf q_a`$ by the chart identification above. Equality of nonnegative integrals for all measurable $`\Phi`$, in particular indicators of measurable sets, gives equality of the measures.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/LevelGauge.lean#L95-L112)

```lean
/-- For b ≤ ϱ, the map σ ↦ σ⁻¹f_{b+1} is measurable and carries the floor measure θ_b to the
quadric measure δ^(b) on V_b. -/
lemma measurePreserving_orbitPoint : MeasurePreserving (orbitPoint b) (F.floorMeasure b)
  (F.floorQuadric b) := ⟨by fun_prop, b.lastCases
  (by simp [floorMeasure, theta_spec]) fun a ↦ ext_of_lintegral _ fun Φ _ ↦ by
  rw [← ((isDisintegration_quadricMeasure (IsHermitian.submatrix ‹IsHermUnit _›.1 (·.1))).map _
    ((gram_inclMatrix (![.inl a, eStar a] ⊕ᵥ @Subtype.val _ (a + 1 ≤ floorOf ·)) 1).trans _)).unique
    (F.isDisintegration_floorVolume _ (map_inclMatrix_eq_floorVolume _ _ _))]
  any_goals simp [gram_inclMatrix, ← ext_iff]; grind
  simp (disch := with_unfolding_all fun_prop) [floorMeasure, heisenbergMeasure, lintegral_map,
    mconv, lintegral_prod, lintegral_withDensity_eq_lintegral_mul, volume_eq_prod]
  rw [lintegral_congr_of_ae_imp ae_isUnit]; rintro _ ⟨t, rfl⟩
  rw [← lintegral_neg_eq_self, eq_comm, lintegral_eq_mul_lintegral_map (map_mulVec_volume _
    (t.1 • 1) _), lintegral_map] <;> first | fun_prop | simp [↓card_succ_le_floorOf, orbitPoint,
    heisenbergElem_inv, ← mulVec_mulVec, -mulVec_single]
  congr! 3; rw [lintegral_sub_left_eq_self (Φ <| heisenbergElem a ⟨_, ·⟩ |>.1.1 *ᵥ _)]
  congr!; simp [↓heisenbergElem_mulVec, flatChart, inclMatrix_val_mulVec, -inverse_star_unit,
    floorWeyl, weylOn, level, ← Pi.single_apply, col_apply', ↓splitGram_col, ← gram_inclMatrix]
  simp [funext_iff, inclMatrix, mulVec_apply_eq_sum, ← mulVec_smul, star_mulVec_dotProduct]
  grind [invOf_mul_self, Matrix.mul_assoc]⟩
```
