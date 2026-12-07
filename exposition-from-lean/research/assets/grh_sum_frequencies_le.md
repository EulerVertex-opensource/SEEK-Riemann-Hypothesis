---
type: lemma
title: "A bound for the damped frequency sum over a finite set of T-integers"
status: draft
source:
  kind: note
depends_on: [grh_tsum_sublattice_disc_inv_le, grh_exists_preimage_lattice_eq_col_lattice, grh_denom_index_ne_zero, grh_sublattice_disc_mul_index_sq_le, grh_gen_index_algebra_map, grh_submodule_index_col_lattice_div, grh_root_discr_pos, grh_is_adelic_ohat, grh_is_valuation_pair_ohat, grh_exists_i_c0, grh_star_norm_neg_one_mul_self, grh_gen_index_eq_inv_prod_norm, lib_product_formula]
uses_definitions: [grh_weil_data, grh_damped_power, grh_gen_index_2, grh_denom_index, lib_unitary_group_hermitian_adelic, grh_shape_2, grh_filling_2, grh_sublattice_disc, grh_stably_unram, grh_is_adelic, grh_eval_places, grh_num_inf_places, grh_rat_integral_off, grh_star_stable, grh_formalization_conventions, grh_rat_to_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sum_frequencies_le"
  module: "New.Filling.GlobalSieve"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/GlobalSieve.lean"
  lines: "49-80"
  statement_hash: "00b67ec43b0b"
  proof_hash: "51941619dae9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_v`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md), let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) of shape $`\mathfrak s`$ over $`E`$, and let $`T`$ be a finite set of finite places of $`E`$. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ and assume that $`T`$ is stable under complex conjugation. Write $`b`$ for the scale of $`S`$, let $`f`$ be the number of infinite places of $`E`$, and write $`\mathrm{rd}(E)`$ for its root discriminant.

Let $`B\in\mathbb R`$, $`k\in\mathbb N`$, and $`X\subset E`$ be finite. Let $`c`$ and $`x`$ be functions on the infinite places with values in $`\mathbb C`$ and $`\mathbb R`$, respectively. Assume $`B\ge 1`$ and $`|c(v)|^{-1}\le |x(v)|\le B`$ for every infinite place $`v`$. Assume that every $`y\in X`$ is nonzero and integral at every finite place outside $`T`$.

Put $`A_T=\prod_{w\in T}E_w`$ and $`O_T=\prod_{w\in T}\mathcal O_w`$, where $`E_w`$ is the completion and $`\mathcal O_w`$ its ring of integers. For $`y\in E`$, let $`y_T=\iota_T(y)`$ be its diagonal image in $`A_T`$. Write $`\mathrm{ind}_{A_T}(z)`$ for the [generalised index](../definitions/grh_gen_index_2.md) on $`A_T`$, the reciprocal of the factor by which multiplication by a unit $`z`$ scales additive Haar measure, with value zero on nonunits. Set $`d_T(y)=[O_T:\{a\in O_T:ay_T\in O_T\}]`$, the [additive denominator index](../definitions/grh_denom_index.md), and set $`\ell_k(r)=r^k\min(1,r)^6`$ for $`r\in\mathbb R`$, the [damped power function](../definitions/grh_damped_power.md). Use the conventions $`0^{-1}=0`$ and $`r^0=1`$ also at $`r=0`$. Then, with both products over all infinite places of $`E`$,

```math
\sum_{y\in X}\left(\prod_v\ell_k\bigl(|c(v)\Phi_v(y)|^{-1}\bigr)\right)\frac{(\sqrt{\mathrm{ind}_{A_T}(y_T)})^k}{d_T(y)^6}
\le \left(\prod_v |x(v)|^k(bB^2)^3\right)(b\mathrm{rd}(E))^{3f}.
```

## Proof

Let $`A=\mathbb A_{E,f}`$ be the ring of finite adeles and $`R=\widehat{\mathcal O}_E`$ its subring of everywhere integral adeles. Identify elements of $`E`$ with their diagonal images in $`A`$ when working in $`A`$. Write $`\mathrm{ind}_A(z)`$ for the generalised index on $`A`$. For an $`E`$-subspace $`V\subseteq E^2`$, write $`\Delta(V)=\mathrm{disc}(L_I\cap V)`$ for the [discriminant of the adelic sublattice](../definitions/grh_sublattice_disc.md) with both matrices $`L`$ and $`H`$ equal to the identity $`I`$. Thus $`\Delta(V)`$ is the square root of the generalized index of the Gram determinant of the chosen adelic basis in that definition. The Weil data make $`E`$ [stably unramified](../definitions/grh_stably_unram.md), so this CM number field contains a primitive $`5040`$th root of unity. The [adelic subring theorem for integral finite adeles](grh_is_adelic_ohat.md) therefore gives the [adelic](../definitions/grh_is_adelic.md) hypothesis for the preimage-lattice lemma. Indeed, $`R`$ is compact and open in the restricted product, and conjugation carries each local integer ring to the one at the conjugate place. The [valuation-pair property](grh_is_valuation_pair_ohat.md) applies to the integral finite adeles of any number field: its idempotent selects, at each place, an input dividing the other over the local integer ring. The primitive root hypothesis supplies [integers](grh_exists_i_c0.md) $`i,\tau`$ whose diagonal images in $`R`$ satisfy $`i^*=-i`$, $`i^2=-1`$ and $`\tau+\tau^*=1`$. Under the same hypothesis the [norm identity for the chosen integral adelic unit](grh_star_norm_neg_one_mul_self.md) gives $`\varepsilon^*\varepsilon=-1`$.

Fix $`y\in X`$. Set $`m_y=(1,y)^{\mathsf T}`$ and $`V_y=E m_y`$. The latter has dimension one because the first coordinate of $`m_y`$ is $`1`$. Over $`A`$, the row $`(1,0)`$ is a left inverse of $`m_y`$. By the existence of [an invertible matrix whose columns span the preimage lattice](grh_exists_preimage_lattice_eq_col_lattice.md), in one column, there is a unit $`a_y\in A^\times`$ such that

```math
L_y:=\{z\in A:z\in R,\ zy\in R\}=a_yR
```

and $`m_ya_y`$ is primitive over $`R`$. In particular the entries of $`m_ya_y`$ are integral.

Let $`\rho\colon R\to O_T`$ be evaluation at the places in $`T`$. It is onto, since the image of the integral finite adeles under projection to finitely many places is $`O_T`$. For $`z\in R`$, the product $`zy`$ is integral outside $`T`$ by the hypothesis on $`y`$. By integrality of a finite adele on and off a finite set of places, the remaining condition $`zy\in R`$ is therefore equivalent to $`\rho(z)y_T\in O_T`$. Thus $`L_y`$ is the inverse image of $`J_y=\{a\in O_T:ay_T\in O_T\}`$, and surjectivity gives an additive isomorphism $`R/L_y\cong O_T/J_y`$. In particular $`[R:L_y]=d_T(y)\ge 1`$ by [nonvanishing of the denominator index](grh_denom_index_ne_zero.md). Since $`a_yR=L_y\subseteq R`$, the [determinant formula for the relative index of a column lattice](grh_submodule_index_col_lattice_div.md), for the one-by-one matrix with entry $`a_y`$, gives

```math
\mathrm{ind}_A(a_y)=\frac{[R:R\cap a_yR]}{[a_yR:R\cap a_yR]}=[R:L_y]=d_T(y).
```

For each infinite place put $`t_v=|\Phi_v(y)|>0`$, using $`y\ne0`$ and injectivity of the embedding. Write $`P_y=\prod_v(1+t_v^2)`$. The one-by-one Gram determinant of $`m_y`$ is $`1+\bar y y`$. Since complex embeddings preserve CM conjugation, its image under $`\Phi_v`$ is $`1+t_v^2`$. The [generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md) and the absolute field norm as a product of squared complex moduli consequently give $`\mathrm{ind}_A(1+\bar y y)=P_y^2`$. Apply the [discriminant and relative index bound for an integral adelic matrix](grh_sublattice_disc_mul_index_sq_le.md) with $`L=H=I_2`$, rational basis column $`m_y`$, and adelic change of basis $`a_y`$. For the auxiliary matrix take a zero row and for the auxiliary submodule take the whole target. The column membership condition is then automatic, and the auxiliary index is one because intersecting a module with the whole target leaves the module unchanged. The dimension and span conditions follow from $`V_y=E m_y`$, the integrality condition follows from primitivity, and the input Gram bound is the positive number $`P_y^2\mathrm{ind}_A(a_y)^2`$. That bound gives $`\Delta(V_y)>0`$ and

```math
\Delta(V_y)^2\le P_y^2\mathrm{ind}_A(a_y)^2,
\qquad \Delta(V_y)\le P_y d_T(y).
```

Put $`u_v=|c(v)|^{-1}`$ and $`r_v=|c(v)\Phi_v(y)|^{-1}=u_v/t_v`$. When $`c(v)=0`$, both sides are zero by item 1 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Since $`T`$ is finite, the [local product formula for the generalized index](grh_gen_index_eq_inv_prod_norm.md) gives $`\mathrm{ind}_{A_T}(y_T)=\prod_{w\in T}|y|_w^{-1}`$, with $`|\cdot|_w`$ normalized by the residue-field size. For $`w\notin T`$, integrality and $`y\ne0`$ give $`0<|y|_w\le1`$, so including the omitted inverse factors can only increase the product. By the [product formula](../library/neukirch_algebraic_number_theory/assets/lib_product_formula.md) for $`y\in E^\times`$, only finitely many factors differ from one, and the full product over finite places is $`\prod_v t_v^2`$ because every infinite place is complex. Taking square roots gives $`\sqrt{\mathrm{ind}_{A_T}(y_T)}\le\prod_v t_v`$. Since $`0\le u_v\le |x(v)|`$ and $`k`$ is a natural number, this yields

```math
(\sqrt{\mathrm{ind}_{A_T}(y_T)})^k\prod_v r_v^k
\le \left(\prod_v t_v\right)^k\prod_v (u_v/t_v)^k
\le \prod_v |x(v)|^k.
```

For the damping factors, $`u_v\le B`$ gives $`\min(1,r_v)^2\le\min(1,B/t_v)^2`$. If $`t_v\le B`$, then $`1+t_v^2\le 1+B^2\le 2B^2`$. If $`t_v\ge B`$, then $`t_v\ge1`$ and $`B^2/t_v^2\le 2B^2/(1+t_v^2)`$. In either case, cubing the resulting bound and using $`b\ge1000`$, a defining requirement of the filling datum, gives

```math
\min(1,r_v)^6\le \left(\frac{bB^2}{1+t_v^2}\right)^3.
```

Let $`C=\prod_v\bigl(|x(v)|^k(bB^2)^3\bigr)\ge0`$. Multiplying the estimates and using $`d_T(y)\ge1`$ and $`0<\Delta(V_y)\le P_y d_T(y)`$ bounds the summand at $`y`$ by

```math
\frac{C}{P_y^3d_T(y)^6}\le \frac{C}{(P_y d_T(y))^3}\le \frac{C}{\Delta(V_y)^3}.
```

The map $`y\mapsto V_y`$ is injective. If two such lines coincide, one generating column is a scalar multiple of the other, and their first coordinates force that scalar to be $`1`$. Apply the [inverse-discriminant sum bound for subspaces of fixed codimension](grh_tsum_sublattice_disc_inv_le.md) with the identity in the finite adelic unitary group on two coordinates and with parameter $`s=1`$. The sum is in the nonnegative extended reals. Its weight on $`V`$ is the image of $`\Delta(V)^{-3}`$ when $`\dim_E V+1=2`$, and is zero otherwise. The bound on that sum is $`(200(2f)\mathrm{rd}(E))^{3f}`$. All $`V_y`$ satisfy the dimension condition, so by injectivity, and since a finite sum of nonnegative terms is at most the full sum, the finite sum of $`\Delta(V_y)^{-3}`$ over $`X`$ is bounded by the same expression. The finite sum and its bound are nonnegative real numbers, and the embedding into the nonnegative extended reals preserves their order and finite sums.

Finally the defining requirements of the filling datum give $`f\le b/1000`$, hence $`200(2f)\le b`$. Since the root discriminant is positive, $`\mathrm{rd}(E)>0`$, and the finite sum is at most $`(b\mathrm{rd}(E))^{3f}`$. Multiplying by $`C`$ and summing the pointwise estimates proves the inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/GlobalSieve.lean#L49-L80)

```lean
/-- Assume B ≥ 1, |c_v|⁻¹ ≤ |x_v| ≤ B. Over any finite set of nonzero T-integers y, the sum of
[y]_T^(k/2) (den y)⁻⁶ ∏_v ℓ_k(1/|c_v y|_v), ℓ_k(r) = r^k min(1,r)⁶, is at most (b rd_E)^(3f) ∏_v
|x_v|^k (bB²)³. -/
lemma sum_frequencies_le [WeilData E] [T.StarStable]
    B k X (c : _ → ℂ) (x : _ → ℝ) (hB : 1 ≤ B) (hx : ∀ v, ‖c v‖⁻¹ ≤ |x v| ∧
  |x v| ≤ B) (h : ∀ y ∈ X, y ≠ 0 ∧ y ∈ ratIntegralOff T) : ∑ y ∈ X, (∏ v, dampedPower k ‖c v * Φ v
  y‖⁻¹) * (√(genIndex (ratToPlaces T y)) ^ k / denomIndex O (ratToPlaces T y) ^ 6) ≤
  (∏ v, |x v| ^ k * (S.b * B ^ 2) ^ 3) * (S.b * rootDiscr E) ^ (numInfPlaces E * 3) := by
  obtain ⟨Z, _, b⟩ := by simpa using tsum_sublatticeDisc_inv_le (1 : Gf E (Fin 2)) 1,
    rootDiscr_pos E, S.thousand_le_b
  simp_rw [dampedPower, norm_mul, mul_inv]; grw [← b, ← show 200 * (numInfPlaces E * 2) ≤ S.b by
    bound [S.f_le_b], ← ofReal_le_ofReal_iff, ENNReal.ofReal_mul, ← Z, ← ENNReal.sum_le_tsum
    (X.image (colSpan !![1; ·])), sum_image fun y _ u _ e ↦ (e.le ⟨1, rfl⟩).elim (by
    simp +contextual), mul_sum, ofReal_sum_of_nonneg, sum_le_sum fun y hy ↦ ?_]
  obtain ⟨⟨a, e, p, -⟩, u, w, f⟩ := exists_preimageLattice_eq_colLattice (m := finAdeleMat !![1; y])
    ⟨!![1, 0], by simp [vecMul]⟩, (denomIndex_ne_zero T _).pos, h y hy, show 1 = !![1; y].rank by
    simp [rank_eq_finrank_span_cols, finrank_span_eq_card]
  have : 0 < genIndex a.1.det := genIndex_pos a.det
  obtain ⟨D, _, -⟩ := sublatticeDisc_mul_index_sq_le (one_mul 1) _ !![,,] f le_rfl a (K := ⊤) (D :=
    ((∏ v, (1 + ‖Φ v y‖ ^ 2)) * genIndex a.1.det) ^ 2)
    (by erw [det_unique, genIndex_algebraMap]; simp [abs_norm_eq_prod_norm_sq,
    conj_mul', mul_pow, ← prod_pow]; norm_cast; simp) (by positivity) (.mul .one p) (by simp)
  simp [submoduleIndex, -det_unique] at D; grw [ite_eq_left (by tauto), le_of_sq_le_sq D,
    ← ENNReal.ofReal_mul, sqrt_genIndex_le_prod_norm T w,
    ← pow_le_pow_right₀ (mod_cast u) (by simp : 3 ≤ 6), ← (?_ : genIndex a.1.det ≤ denomIndex
    ..), fun v ↦ (?_ : min 1 (‖c v‖⁻¹ * _) ^ 6 ≤ (1000 * B ^ 2 / (1 + ‖Φ v y‖ ^ 2)) ^ 3), (hx _).1]
  any_goals intros; positivity
  · gcongr 1; simp [field, prod_pow, div_pow, mul_pow, *]
  · grw [pow_mul _ 2 3, (hx v).1, (hx v).2, min_def]; gcongr
    clear * - w hB; split <;> simp [*, field] at * <;> nlinarith [norm_nonneg (Φ v y)]
  grw [← submoduleIndex_colLattice_div, div_nat_le_self_of_nonnneg (by simp), ← e, Nat.cast_le]
  exact Nat.le_of_dvd u ((relIndex_dvd_of_le_left _ fun z ↦ by simp_all [preimageLattice, mem_Ô_iff
    T, -e]).trans (dvd_of_eq ((inf_relIndex_right ..).trans ((relIndex_comap _ (.mk' (evalPlaces
    T <| · 0) (by simp)) _).trans
    (congrArg _ (by ext; simp [locProd_O_eq_map_evalPlaces, Fin.exists_fin_succ_pi]))))))
```
