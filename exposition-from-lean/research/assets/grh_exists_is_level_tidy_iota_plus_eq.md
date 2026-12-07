---
type: lemma
title: "A level-tidy expansion of the paired first-column descents"
status: draft
source:
  kind: note
depends_on: [grh_card_matrix_le_tuple_bound, grh_reduction_k0_surjective, grh_grid_char_det, grh_mod_datum_factor, grh_mod_datum_eq_sum, grh_leg_descents_congr, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound, grh_places_modulus_eq_union]
uses_definitions: [grh_grid_datum, grh_is_level_tidy, grh_leg_edges, grh_iota_plus, grh_leg_descents, grh_vertical_edge, grh_node_index, grh_inclusion_datum, grh_reduce_to_triangle, grh_node_level, grh_edge_char, grh_edge_char_prod, grh_tuple_action, grh_point_descent, grh_mod_descent, grh_descent_move, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_form, grh_grid_kernel, grh_triangle_order, grh_tuple_bound, grh_is_short_sum, grh_grid_tame_part, grh_grid_char, grh_form_lift, grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isLevelTidy_iotaPlus_eq"
  module: "New.Exchange.GridFirstColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridFirstColumns.lean"
  lines: "199-237"
  statement_hash: "2d428e27b9b8"
  proof_hash: "3101aa61bd4e"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md), let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist of $`D`$, where $`m`$ is the number of lifts of $`D`$. Thus $`\vartheta`$ is a twist whose tame character $`\psi_w`$ satisfies $`\psi_w^n\ne 1`$ for every natural number $`1\le n\le m`$ and every place $`w`$ in its support set. Write $`0,1`$ for the two Boolean grid labels and $`\mathbf 1`$ for the trivial twist. Let $`b\in\mathbb N`$ satisfy $`b\le m`$.

A node is a triple $`p=(z,a,i)\in\{0,1\}\times\mathbb N\times\mathbb N`$ with basis index set $`I_p=I_z(a,i)`$, the [index set](../definitions/grh_grid_index.md) of the node. Write $`F_{z,i}=\mathcal F_z(0,i)`$ for the complex [form space](../definitions/grh_grid_form.md) at $`(z,0,i)`$. Its elements are bounded automorphic forms fixed by right convolution with the specified [archimedean kernel](../definitions/grh_grid_kernel.md) $`e^-_z(0,i)`$ whenever that kernel is integrable. Let $`\mathfrak M`$ be the product of the chosen prime ideals and $`\mathfrak Q_\eta`$ the product of the prime ideals in the support set of a twist $`\eta`$. Set $`\mathfrak B=\mathfrak M^{b_1}`$. The grid residue ring for $`\eta`$ is $`R_\eta=\mathcal O_E/(\mathfrak B\mathfrak Q_\eta)`$, where $`E`$ is the CM field of $`D`$. Its two triangle residue rings are $`R_{\eta,0}=\mathcal O_E/(\mathfrak M\mathfrak Q_\eta)`$ and $`R_{\eta,1}=\mathcal O_E/\mathfrak B`$. Put $`\nu_{z,i}=|\mathrm{GL}_{I_{(z,0,i)}}(R_{\vartheta,z})|`$, the [order of the general linear group at the triangle node](../definitions/grh_triangle_order.md).

Let $`\mathcal T`$ be the set of tuples $`S`$ with one matrix $`S(p,q)\in\mathrm{Mat}_{I_q\times I_p}(R_\vartheta)`$ for every ordered pair of nodes. Write $`u_{z,i}=((z,0,i),(z,0,i+1))`$ and $`W_b=\{u_{z,i}:z\in\{0,1\},\ b\le i< m\}`$. Let $`\iota^+_{\eta,z,b}\colon F_{z,m}\to F_{z,b}`$ denote the [iterated point descent](../definitions/grh_iota_plus.md) with twist $`\eta`$, the composite of the successive point descents. Let $`\Theta^{S}_{z,0,b}\colon F_{z,m}\to F_{z,b}`$ denote the [composite of leg descents](../definitions/grh_leg_descents.md), the composite of the successive descents with single-matrix indicators at the matrices specified by $`S`$. Both maps are the identity at $`b=m`$.

There exists a complex-linear functional $`\Phi\colon(\mathcal T\to\mathbb C)\to\mathbb C`$ that is [level-tidy](../definitions/grh_is_level_tidy.md) of order $`2(m-b)`$ on $`W_b`$ and such that, for every complex-bilinear map $`B\colon F_{0,b}\times F_{1,b}\to\mathbb C`$, every $`\Xi\in F_{0,m}`$, and every $`\phi\in F_{1,m}`$,
```math
B(\iota^+_{\vartheta,0,b}\Xi,\iota^+_{\mathbf 1,1,b}\phi)
=\left(\prod_{b\le i< m}\nu_{0,i}\nu_{1,i}\right)
 \Phi\bigl(S\mapsto B(\Theta^{S}_{0,0,b}\Xi,\Theta^{S}_{1,0,b}\phi)\bigr).
```
The group orders in the product are viewed as complex scalars. The product at $`b=m`$ is $`1`$.

Here level-tidiness of order $`n`$ on $`W_b`$ means that $`\Phi`$ is an indexed sum of at most $`N_\vartheta^n`$ point evaluations, with each nonzero coefficient a root of unity and each corresponding tuple having a left inverse for its matrix on every grid-$`0`$ edge of $`W_b`$. These are precisely the $`\mu`$-edges in $`W_b`$. The [cardinality bound](../definitions/grh_tuple_bound.md) is $`N_\vartheta=|R_\vartheta|^{(2n_m)^2}`$, where $`n_m`$ is the [rank](../definitions/grh_data_n.md) of $`D`$ at stage $`m`$. Level-tidiness also requires, for every family $`g=(g_p)_p`$ with $`g_p\in\mathrm{GL}_{I_p}(R_\vartheta)`$ and with $`g_{(z,0,i)}`$ in the node level for every $`z`$ and $`0\le i\le m`$, and for every function $`f\colon\mathcal T\to\mathbb C`$,
```math
\Phi(f\circ A_g)=\left(\prod_{e=(p,q)\in W_b}\chi_e(\det g_q/\det g_p)\right)\Phi(f),
\qquad (A_gS)(p,q)=g_q^{-1}S(p,q)g_p.
```
The node level is the identity subgroup at $`(0,0,i)`$ and the kernel of reduction to $`R_{\vartheta,1}`$ at $`(1,0,i)`$. Here $`\chi_e`$ is the [edge character](../definitions/grh_edge_char.md) for $`\vartheta`$, evaluated on the indicated unit of $`R_\vartheta`$.

## Proof

Use descending induction from $`m`$. At $`b=m`$, take evaluation at the tuple whose matrices are all zero. This is a single evaluation with coefficient $`1`$, as required for order zero. The active edge set is empty, so the left-inverse condition is vacuous and the character product is $`1`$. The zero tuple is fixed by every $`A_g`$. Both descent composites are identities, which gives the bilinear identity.

Suppose $`b< m`$ and the required functional $`\Phi_{b+1}`$ exists. Put $`u_z=u_{z,b}=(p_z,q_z)`$ and let $`Y_z=\mathrm{Mat}_{I_{q_z}\times I_{p_z}}(R_\vartheta)`$. Write $`\pi_z\colon R_\vartheta\to R_{\vartheta,z}`$ for the [reduction to the triangle residue ring](../definitions/grh_reduce_to_triangle.md) and also use $`\pi_z`$ for entrywise reduction. The target index set of $`u_z`$ is obtained from its source index set by appending one block. Let $`J_z`$ be the matrix of the standard inclusion of the source coordinates into the target coordinates over $`R_\vartheta`$. Set $`\psi_z(y)=1`$ if $`\pi_z(y)=\pi_z(J_z)`$ and $`\psi_z(y)=0`$ otherwise. This is the [indicator of the inclusion matrix](../definitions/grh_inclusion_datum.md) $`\mathbf 1_{\binom{1}{0}}`$ pulled back by reduction, since the reduction of the inclusion matrix identifies $`\pi_z(J_z)`$ with the standard inclusion over the triangle residue ring.

For a functional $`\Lambda`$, define its extension along $`u_z`$ by
```math
\Lambda'(f)=\Lambda\left(S\mapsto\sum_{y\in Y_z}\psi_z(y)f(S[u_z\gets y])\right),
```
where the update changes only the matrix at $`u_z`$. This is the extension of a grid datum along an edge. We show that if $`\Lambda`$ is level-tidy of order $`n`$ on an edge set $`W`$ and $`u_z\notin W`$, then $`\Lambda'`$ is level-tidy of order $`n+1`$ on $`W\cup\{u_z\}`$.

The endpoints of $`u_z`$ have both natural coordinates bounded by $`m`$, since $`b+1\le m`$. Thus [the bound on the number of matrices on an edge](grh_card_matrix_le_tuple_bound.md) gives $`|Y_z|\le N_\vartheta`$. Expanding the indexed point evaluations of $`\Lambda`$ gives at most $`N_\vartheta^{n+1}`$ evaluations of the updated tuples. Every nonzero update weight is $`1`$, so the nonzero coefficients remain roots of unity. Left inverses on the old edges are preserved. The new edge is a $`\mu`$-edge exactly when $`z=0`$, because its first natural coordinate is unchanged. In that case, for every $`y`$ with nonzero update weight, the matrix $`J_0^{\mathsf T}y`$ reduces to the identity by the product of the transposed inclusion matrix with itself. Write $`\beta`$ for the logarithm of the datum's weight scale. The upper exponent of $`1`$ is $`0`$ by [the constant rule, part 3](grh_has_log_bound_rules.md), and the lower exponent of $`b_1`$ is $`\beta-2`$ by [the rounded-weight bound, part 19](grh_has_log_bound_scales.md). The datum has $`s\ge 22`$, $`s\le 32\log x`$, and $`\beta\ge 10^6\log x_1\ge 10^{12}\log x`$, so $`0<\beta-2`$. The [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$.

Put $`I=\mathfrak M\mathfrak Q_\vartheta`$ and $`K=\mathfrak M^{b_1}\mathfrak Q_\vartheta`$. Since $`1`$ and $`b_1`$ are positive, the [prime divisors of the level modulus](grh_places_modulus_eq_union.md) are the chosen places together with the support of $`\vartheta`$ for both $`I`$ and $`K`$. To see explicitly how $`\pi_0`$ reflects units, suppose a representative $`a\in\mathcal O_E`$ is a unit modulo $`I`$. It avoids every maximal ideal containing $`I`$, hence every maximal ideal containing $`I^{b_1}`$, so it is a unit modulo $`I^{b_1}`$. As $`I^{b_1}=\mathfrak M^{b_1}\mathfrak Q_\vartheta^{b_1}\subseteq K`$, its image modulo $`K`$ is a unit. Now $`\det(J_0^{\mathsf T}y)`$ reduces to $`1`$ modulo $`I`$, so it is a unit modulo $`K`$. The determinant criterion makes $`J_0^{\mathsf T}y`$ invertible over $`R_\vartheta`$. Consequently $`(J_0^{\mathsf T}y)^{-1}J_0^{\mathsf T}`$ is a left inverse of $`y`$. This verifies the support and coefficient conditions for the extension of a [short sum](../definitions/grh_is_short_sum.md).

For equivariance, fix an allowed family $`g`$. At both endpoints of $`u_z`$, the node-level condition implies $`\pi_z(g_p)=1`$. For $`z=0`$ the endpoint elements themselves are identities, so their determinants have $`\chi_{u_0}`$-value $`1`$. For $`z=1`$, let $`k`$ be either endpoint element and choose $`\widetilde k`$ in the integral finite adelic unitary group $`K_0`$ reducing to $`k`$ modulo the grid modulus. This is possible by [the surjectivity of the reduction](grh_reduction_k0_surjective.md). Since $`u_1`$ is a non-$`\mu`$-edge, its character uses the Boolean flag false and the index $`b`$ in the [tame part](../definitions/grh_grid_tame_part.md) $`\psi^{\mathrm{false}}_{\vartheta,b}`$. By [the determinant formula for grid characters](grh_grid_char_det.md), $`\chi_{u_1}(\det k)`$ equals the value of the corresponding untwisted adelic grid character on the determinant of $`(1,\widetilde k)`$, using the same singleton auxiliary index set in both character comparisons. The Boolean flag false makes the [grid character](../definitions/grh_grid_char.md) $`\mu^{\mathrm{false}}_{\vartheta,b,n}`$ independent of the twist. Apply the determinant formula again with twist $`\mathbf 1`$. The grid modulus of $`\mathbf 1`$ is the triangle modulus for $`z=1`$. By the factorization of reductions through a divisor, the reduction of $`\widetilde k`$ at this modulus is $`\pi_1(k)=1`$. The second character evaluation therefore gives $`1`$. By multiplicativity on units, the character factor for the new edge, evaluated at $`\det g_{q_z}/\det g_{p_z}`$, is $`1`$ in both grids.

The map $`T_g\colon y\mapsto g_{q_z}^{-1}yg_{p_z}`$ is a bijection on $`Y_z`$, with inverse $`y\mapsto g_{q_z}yg_{p_z}^{-1}`$. Reduction is unchanged under $`T_g`$ because the endpoint matrices reduce to identities. Thus $`\psi_z(T_g y)=\psi_z(y)`$. Entrywise in the tuple, $`A_g(S[u_z\gets y])=(A_gS)[u_z\gets T_g y]`$. If $`F_f(S)=\sum_{y\in Y_z}\psi_z(y)f(S[u_z\gets y])`$, reindexing this sum gives $`\Lambda'(f\circ A_g)=\Lambda(F_f\circ A_g)`$. The old equivariance multiplies $`\Lambda(F_f)=\Lambda'(f)`$ by the character product on $`W`$. Inserting $`u_z`$ multiplies that product by the new factor $`1`$, proving the claimed equivariance.

Extend $`\Phi_{b+1}`$ first on $`u_1`$ and then on $`u_0`$ to obtain $`\Phi_b`$. The two new edges are distinct and lie outside $`W_{b+1}`$, and $`W_b=W_{b+1}\cup\{u_0,u_1\}`$. Hence $`\Phi_b`$ is level-tidy of order $`2(m-(b+1))+2=2(m-b)`$. Its defining formula is
```math
\Phi_b(f)=\Phi_{b+1}\left(S\mapsto\sum_{y_0\in Y_0}\sum_{y_1\in Y_1}
 \psi_0(y_0)\psi_1(y_1)f(S[u_0\gets y_0,u_1\gets y_1])\right).
```

Write $`\delta_{\eta,z,b}`$ for the [point descent](../definitions/grh_point_descent.md) from $`F_{z,b+1}`$ to $`F_{z,b}`$ with twist $`\eta`$, and $`\theta^*_{z,0,b}(y)`$ for the [theta descent](../definitions/grh_descent_move.md) with twist $`\vartheta`$ and matrix $`y\in Y_z`$. In grid $`1`$ the point descent satisfies $`\delta_{\mathbf 1,1,b}=\delta_{\vartheta,1,b}`$. Indeed, its triangle modulus is independent of the twist, its character uses the flag false, and the remaining input to the descent is the same. For each grid, the point descent satisfies the linear-map identity
```math
\delta_{\vartheta,z,b}=\nu_{z,b}\sum_{y\in Y_z}\psi_z(y)\theta^*_{z,0,b}(y).
```
In the definition of $`\delta_{\vartheta,z,b}`$ the finite datum is the standard inclusion indicator over the triangle ring and the scalar is $`\nu_{z,b}`$. Applied in reverse, [the factorization of modular data through a quotient](grh_mod_datum_factor.md) replaces that datum by its pullback $`\psi_z`$ over the grid ring. Then [the expansion of a modular datum as a sum](grh_mod_datum_eq_sum.md) expands the resulting datum into the single-matrix indicators with coefficients $`\psi_z(y)`$. The real vector and theta kernel are common to the terms. Writing $`K_z`$ for that kernel, the [form lift](../definitions/grh_form_lift.md) $`\Theta^{\mathrm{form}}_{K_z}`$ is linear in the datum. This yields the displayed identity with the theta descents.

Fix $`B,\Xi,\phi`$ as in the statement. The recursion for $`\iota^+`$ expresses each composite at $`b`$ as the point descent at $`b`$ applied after the composite at $`b+1`$. Apply the induction identity to the bilinear map $`(x_0,x_1)\mapsto B(\delta_{\vartheta,0,b} x_0,\delta_{\vartheta,1,b} x_1)`$. With $`\nu_{>b}=\prod_{b+1\le i< m}\nu_{0,i}\nu_{1,i}`$, this writes the desired left-hand side as
```math
\nu_{>b}\,\Phi_{b+1}\bigl(S\mapsto B(\delta_{\vartheta,0,b} \Theta^{S}_{0,0,b+1}\Xi,\delta_{\vartheta,1,b} \Theta^{S}_{1,0,b+1}\phi)\bigr).
```
Expand both point descents using the linear-map identity. Bilinearity of $`B`$ gives a double sum with weights $`\psi_0(y_0)\psi_1(y_1)`$ and scalar $`\nu_{0,b}\nu_{1,b}`$, which can be taken outside $`\Phi_{b+1}`$ by linearity. For the updated tuple $`S'=S[u_0\gets y_0,u_1\gets y_1]`$, the maps $`\Theta^{S'}_{z,0,b+1}`$ equal $`\Theta^{S}_{z,0,b+1}`$ by [the congruence property of leg descents](grh_leg_descents_congr.md), since neither update changes a later edge. The recursion for the leg descents then gives $`\Theta^{S'}_{z,0,b}=\theta^*_{z,0,b}(y_z)\circ \Theta^{S}_{z,0,b+1}`$. The double sum is therefore exactly the one defining $`\Phi_b`$ on the function $`S'\mapsto B(\Theta^{S'}_{0,0,b}\Xi,\Theta^{S'}_{1,0,b}\phi)`$. Finally $`\nu_{0,b}\nu_{1,b}\nu_{>b}=\prod_{b\le i< m}\nu_{0,i}\nu_{1,i}`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridFirstColumns.lean#L199-L237)

```lean
/-- For b ≤ m some Φ satisfies `Data.IsLevelTidy` of order 2(m − b) on the edges (0, i) → (0, i+1),
b ≤ i < m, of both grids, and B(ιΞ, ιφ) = N·Φ(S ↦ B(d_SΞ, d_Sφ)) for bilinear B; ι =
`Data.iotaPlus` (untwisted on φ), d = `Data.legDescents`, N the product of `Data.triangleOrder` over
these i and both grids. -/
lemma exists_isLevelTidy_iotaPlus_eq {b} (hb : b ≤ D.m) : ∃ Φ :
    GridDatum ϑ, IsLevelTidy (2 * (D.m - b)) (D.legEdges false b ∪ D.legEdges true b) Φ ∧
  ∀ (B : _ →ₗ[ℂ] _ →ₗ[ℂ] ℂ) Ξ φ, B (iotaPlus ϑ false b Ξ) (D.iotaPlus 1 true b φ) =
  (∏ i ∈ Ico b D.m, triangleOrder false ϑ i * triangleOrder true ϑ i) * Φ fun S ↦ B
  (legDescents S _ b Ξ) (legDescents S _ b φ) := Nat.decreasingInduction (fun b h ⟨Φ, q, e⟩ ↦ by
  let u z := verticalEdge z 0 b
  let Ψ z (y : Matrix (NodeIndex (u z).2) (D.NodeIndex (u z).1) _) :=
    inclusionDatum _ (y.map (reduceToTriangle ϑ z))
  have s z {n w Λ} (v : u z ∉ w) : IsLevelTidy n w Λ →
    IsLevelTidy (n + 1) (insert (u z) w) (Λ.bind (fun _ ↦ Ψ z)
    (update · _)) := .imp (.bind (by simp [card_matrix_le_tupleBound, u, h, h.le]) fun S y e ↦ by
      cases z; have : HasLeftInv y := ⟨_ * (inclMatrix _ .inl)ᵀ, (Matrix.mul_assoc ..).trans
        (isUnit_of_mapMatrix (reduceToTriangle ..) (by simp; erw [Pi.support_single_subset e,
        transpose_map, map_inclMatrix, inclMatrix_transpose_mul_self .inl]; simp)).val_inv_mul⟩
      all_goals grind [IsOfFinOrder.one]) fun C g G f ↦ by
    have a i k (h : k ∈ nodeLevel ϑ (z, 0, i)) : k.map (reduceToTriangle ϑ z) = 1 ∧
      edgeChar ϑ (u z) k.1.det = 1 := by
      cases z <;> simp [nodeLevel] at h; simp [h]
      obtain ⟨k, rfl⟩ := reductionK₀_surjective k
      erw [← gridChar_det _ _ Unit 1, gridChar_det (ϑ := 1) false b Unit 1,
        (Units.ext Modulus.factor_reductionK₀).symm.trans h]; simp [h]
    erw [edgeCharProd, prod_insert v, mul_assoc, ← C g G]
    simp [h.le, u, *]
    congr with S; simp
    convert (injective_gl_inv_mul_mul (g (u z).2) (g (u z).1)).bijective_of_finite.sum_comp _
    simp [Ψ, u, h.le, *, -coe_units_inv, ← GeneralLinearGroup.val_map_apply]
    left; congr; set_option synthInstance.maxHeartbeats 200000 in
      grind [tupleAction, Matrix.mul_assoc]
  refine ⟨_, by convert s false ?_ (s true ?_ q) <;> first | lia | simp [legEdges,
    ← insert_Ico_add_one_left_eq_Ico h, u, insert_comm], fun B Ξ φ ↦ ?_⟩
  unfold legDescents iotaPlus
  simp_rw [h, ite_true, prod_eq_prod_Ico_succ_bot h]
  erw [e (B.compl₁₂ (pointDescent ..) (pointDescent ϑ ..))]
  simp [fun z ↦ (by erw [pointDescent, modDescent, ← modDatum_factor, modDatum_eq_sum]; simp; rfl :
    pointDescent ϑ z b = (triangleOrder z ϑ b : ℂ) • ∑ y, Ψ z y • descentMove y), fun z c S y ↦
    @legDescents_congr _ D ϑ (update S (u c) y) S z (b + 1) (by grind [legEdges]),
    u, LinearMap.pi, ← sum_fn, ← Pi.smul_def, -smul_eq_mul]
  simp [mul_sum]; ac_rfl) ⟨.proj 0, ⟨⟨_, {0}, 1, 0, by simp [legEdges]⟩, by
    delta tupleAction edgeCharProd legEdges; aesop⟩, by simp [iotaPlus, legDescents]⟩ hb
```
