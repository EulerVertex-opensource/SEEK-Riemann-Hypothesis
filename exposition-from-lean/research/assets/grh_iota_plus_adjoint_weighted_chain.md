---
type: lemma
title: "Bilinear adjointness and principal-level invariance for the weighted theta-lift chain"
status: draft
source:
  kind: note
depends_on: [grh_is_edge_family_grid, grh_pair_weil_mod_datum_kf, grh_mu0_has_weight, grh_places_level_modulus, grh_integral_lift_eq_integral_descent, grh_form_rep_form_lift, grh_is_arrow_mod_datum, grh_apply_det_eq_char_of_tame_part, grh_splitting_char_u1_weights, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_data_2, grh_weighted_chain, grh_triangle_order, grh_tri_lift, grh_iota_plus, grh_triangle_modulus, grh_grid_space, grh_grid_char, grh_grid_weight, grh_grid_tame_part, grh_lift_char, grh_data_w, grh_lift_tame_part, grh_aux_pair, grh_m_fold_twist, grh_tri_form, grh_grid_index, grh_space_quot_measure, grh_grid_form, grh_grid_param, grh_point_descent, grh_mod_descent, grh_grid_harmonic, grh_mod_datum, grh_form_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.iotaPlus_adjoint_weightedChain"
  module: "New.Exchange.RowsReached"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/RowsReached.lean"
  lines: "21-34"
  statement_hash: "cec513485e4a"
  proof_hash: "510289114bc5"
---

## Statement

Let $`P`$ be a parameter record, $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$ with CM field $`E`$, $`z\in\{\mathrm{false},\mathrm{true}\}`$, and $`\vartheta\in\mathrm{Twist}^{(m)}`$ an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md). Let $`i\in\mathbb N`$ satisfy $`i\le m`$, where $`m`$ is the number of theta lifts of $`D`$, and let $`y\in\mathcal F^{\triangle}_{z,0,0}`$, the space of [forms at the triangle node](../definitions/grh_tri_form.md) $`(0,0)`$.

For $`b\in\mathbb N`$, write $`I_b=I_z(0,b)`$ for the [index set of the grid node](../definitions/grh_grid_index.md) and $`V_b=V_z(0,b)`$ for the [Hermitian space at the grid node](../definitions/grh_grid_space.md). Let $`G_b`$ be the standard adelic unitary group attached to the signs at this node, and let $`\mu_b=\mu_{V_b}`$ be the [cutoff-weighted quotient measure](../definitions/grh_space_quot_measure.md) on $`G_b`$ that computes integrals over $`\Gamma_{V_b}\backslash G_b`$. Write $`A_b=\mathcal F^{\triangle}_{z,0,b}`$ and $`B_b=\mathcal F_z(0,b)`$ (the [forms of negative doubled parameter at the grid node](../definitions/grh_grid_form.md)) for the spaces of forms on $`V_b`$ of type given by the kernels of the [doubled parameter](../definitions/grh_grid_param.md) $`l^{0}_{z,0,b}`$ and its negative, respectively. These are bounded, continuous automorphic functions with some open finite level, fixed by right convolution with their type kernel whenever that kernel is integrable.

Put $`\mathfrak m=\mathfrak m^{\triangle}_{z,\vartheta}`$, the [triangle modulus](../definitions/grh_triangle_modulus.md), and let $`K_b^0=K_f(E,I_b)`$ be the stabilizer of the standard integral lattice in the finite adelic unitary group at node $`(0,b)`$. Write $`r_b`$ for reduction on $`K_b^0`$ modulo $`\mathfrak m`$. For $`u\in K_b^0`$ write $`R_b(u)F(g)=F(g(1,u))`$. Set $`q_b=|\mathrm{GL}_{I_b}(\mathcal O_{E}/\mathfrak m)|`$, viewed as a complex scalar when multiplying a form. Put $`U_0=y`$ and $`U_{b+1}=q_b\,\theta^{\triangle}_{z,0,b}(U_b)`$, where $`\theta^{\triangle}_{z,0,b}`$ is the [triangle theta lift](../definitions/grh_tri_lift.md) for $`\vartheta`$, and set $`U=U_i`$. Write $`\iota_b=\iota^+_{\vartheta,z,b}\colon B_m\to B_b`$ for the [iterated point descent](../definitions/grh_iota_plus.md), the composite of the weighted [point descents](../definitions/grh_point_descent.md) $`\delta_{\vartheta,z,b}`$ from $`(0,m)`$ to $`(0,b)`$ for $`b\le m`$, with the empty composite equal to the identity and with $`\iota_b=0`$ for $`b>m`$.

If $`i\ne0`$, then $`R_{i-1}(u)\iota_{i-1}\phi=\iota_{i-1}\phi`$ for every $`\phi\in B_m`$ and every $`u\in K_{i-1}^0`$ with $`r_{i-1}(u)=1`$, and $`R_i(u)U=U`$ for every $`u\in K_i^0`$ with $`r_i(u)=1`$. Here $`i-1`$ denotes natural-number subtraction, which agrees with ordinary subtraction when $`i\ne0`$. For this same $`i`$, including $`i=0`$, and every $`\phi\in B_m`$, one has

```math
\int_{G_i}(\iota_i\phi)(g)\,U(g)\,d\mu_i(g)
=\int_{G_0}(\iota_0\phi)(g)\,y(g)\,d\mu_0(g).
```

The products inside the integrals are complex bilinear, with no conjugation.

## Proof

For $`b+1\le m`$, let $`L_b=\theta^{\triangle}_{z,0,b}\colon A_b\to A_{b+1}`$ be the unweighted triangle theta lift at offset zero. Let $`C_b\colon B_{b+1}\to B_b`$ be the unweighted [theta descent with polynomial and modulus data](../definitions/grh_mod_descent.md) $`\Theta^{V_{b+1}\to V_b}_{P^{\mathrm{grid}},\Psi}`$ in the point descent. At this offset their definitions use the same pair of spaces $`(V_b,V_{b+1})`$, the [grid characters](../definitions/grh_grid_char.md) $`\mu^{\neg z}_{\vartheta,b,I_b}`$ and $`\mu^{\neg z}_{\vartheta,b,I_{b+1}}`$ at the two index types, the [grid polynomial](../definitions/grh_grid_harmonic.md) $`P^{\mathrm{grid}}=P^{\mathrm{grid}}_{0,\mathrm{false},\neg z,b}\bigl((z,0,b),(z,0,b+1)\bigr)`$, and the indicator $`\Psi`$ of the standard inclusion matrix over $`\mathcal O_{E}/\mathfrak m`$. Thus, writing $`K`$ for the associated pair theta kernel and $`f`$ for the corresponding [modulus datum](../definitions/grh_mod_datum.md), $`L_b`$ is the form lift with $`K,f`$ and $`C_b`$ is the form lift with $`K^{\mathrm{swap}},f`$.

Apply the fact that [each bounded grid step gives an edge family](grh_is_edge_family_grid.md) to the edge $`(0,b)\to(0,b+1)`$ with direction Boolean false and the identity family of twists. The indices in its defining equality are $`(\neg z,b,0,b+1)`$, and its two bounds are $`0\le m`$ and $`b+1\le m`$. At the family member $`\vartheta`$, the [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md) give the forward arrow with the false kernels and the swapped arrow with the true kernels. These are the types of $`L_b`$ and $`C_b`$, respectively. It follows from [the adjointness of the form lifts of an arrow and its swap](grh_integral_lift_eq_integral_descent.md) that for $`a\in A_b`$ and $`\eta\in B_{b+1}`$,

```math
\int_{G_{b+1}}\eta(g)(L_ba)(g)\,d\mu_{b+1}(g)
=\int_{G_b}a(g)(C_b\eta)(g)\,d\mu_b(g).
```

The definitions of the [weighted chain](../definitions/grh_weighted_chain.md) and of initial composites give $`U_{b+1}=q_b L_bU_b`$. Since $`b< m`$, the definitions of the iterated point descent and of the point descent give $`\iota_b\phi=q_b C_b(\iota_{b+1}\phi)`$. Multiply the preceding identity by $`q_b`$, use commutativity of complex multiplication, and move the scalar into the respective integrands. This gives

```math
\int_{G_{b+1}}(\iota_{b+1}\phi)(g)U_{b+1}(g)\,d\mu_{b+1}(g)
=\int_{G_b}(\iota_b\phi)(g)U_b(g)\,d\mu_b(g).
```

For $`i=0`$ the claimed integral identity is immediate from $`U_0=y`$. For $`i>0`$, applying the last equality successively for $`b=i-1,i-2,\ldots,0`$ gives the identity.

To prove the level assertions, fix an edge with $`j=b+1\le m`$ and take $`I=I_b`$ or $`I_{b+1}`$. At either index set the grid character is the [lift character](../definitions/grh_lift_char.md) times $`\eta^p`$, where $`\eta`$ is the restricted splitting character and $`p=\lfloor |I|/2\rfloor`$ for $`z=\mathrm{false}`$ and $`p=\lceil |I|/2\rceil`$ for $`z=\mathrm{true}`$. Let $`u`$ be a norm-one adele with integral finite part $`u_f`$. Then $`u_f`$ is an integral unit since its inverse is its CM conjugate. By parts 1 and 3 of the [splitting-character weight identities](grh_splitting_char_u1_weights.md), $`\eta^p(u)=\prod_{v\mid\infty}u_v^p`$. The [weight and tame-part formula](grh_mu0_has_weight.md) for $`\mu_j^0`$ gives weight $`-w_j(v)`$ and residue family $`(\omega_w^j)_w`$. For $`z=\mathrm{false}`$ the lift also contains $`\vartheta^j`$, whose weight-zero identity gives residue family $`(\psi_w^j)_w`$, where $`\psi_w`$ is the tame component of $`\vartheta`$. For $`z=\mathrm{true}`$ the twist is trivial. Multiplying these identities gives the grid character weight $`p-w_j(v)`$ and identifies its [tame part](../definitions/grh_grid_tame_part.md) at $`w`$ as $`\omega_w^j\psi_w^j`$ for $`z=\mathrm{false}`$ and $`\omega_w^j`$ for $`z=\mathrm{true}`$.

In each case this is the residue family of the [auxiliary pair](../definitions/grh_aux_pair.md) for the same lift character and index $`j`$, so it is trivial outside the chosen places and the places of the twist used in the lift. For $`z=\mathrm{false}`$ the power $`\vartheta^j`$ retains the place set of $`\vartheta`$, and the triangle modulus uses exponent $`1`$. For $`z=\mathrm{true}`$ the trivial twist has empty place set, and the modulus uses exponent $`b_1`$. Write $`\beta`$ for the logarithm of the weight scale of $`D`$. The upper exponent of $`1`$ is $`0`$ by [the bound for one, part 3](grh_has_log_bound_rules.md), and the lower exponent of $`b_1`$ is $`\beta-2`$ by [the rounded-weight bound, part 19](grh_has_log_bound_scales.md). The tower exponent $`s`$ is a positive multiple of $`22`$ and satisfies $`s\le32\log x`$. Hence the scale inequalities $`\beta\ge10^6\log x_1\ge10^{12}\log x`$ give $`\beta>2`$. Since $`0<\beta-2`$, [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$. Thus the [description of the finite places of the level modulus](grh_places_level_modulus.md) gives triviality outside $`\mathfrak m`$ in both cases.

On this edge write $`\chi_t=\mu^{\neg z}_{\vartheta,b,I_t}`$ for $`t=b,b+1`$. For $`k\in K_b^0`$ and $`k'\in K_{b+1}^0`$, the [action of integral finite adelic unitary elements on modulus data](grh_pair_weil_mod_datum_kf.md) replaces $`\Psi(X)`$ by $`\Psi(r_{b+1}(k')^{-1}Xr_b(k))`$ and multiplies the datum by $`\chi_b(\det_f k')\,\chi_{b+1}(\det_f k)^{-1}`$. Both characters have the weights computed above and tame parts supported on $`\mathfrak m`$. The [determinant formula](grh_apply_det_eq_char_of_tame_part.md) therefore evaluates $`\chi_b(\det_f k')`$ on $`\det r_{b+1}(k')`$ via the tame character of $`\chi_b`$, and $`\chi_{b+1}(\det_f k)`$ on $`\det r_b(k)`$ via the tame character of $`\chi_{b+1}`$. For $`(k,k')=(1,u)`$ with $`u\in\ker r_{b+1}`$ or $`(k,k')=(u,1)`$ with $`u\in\ker r_b`$, both reduced matrices are identities. Their determinants are $`1`$, so the scalar is $`1`$ and the argument of $`\Psi`$ remains $`X`$.

Consequently $`f`$ is fixed by acting on the target alone by any $`u\in\ker r_{b+1}`$ for the forward kernel. For the swapped kernel, acting on its target alone by any $`u\in\ker r_b`$ corresponds to acting on the original source alone, which also fixes $`f`$. Applying [the equivariance of form lifts of an arrow under right translation](grh_form_rep_form_lift.md) in each direction with scalar $`1`$, unchanged datum, and identity on the input group shows that all outputs of $`L_b`$ are fixed by $`\ker r_{b+1}`$ and all outputs of $`C_b`$ are fixed by $`\ker r_b`$. Right translation commutes with multiplication by $`q_b`$. For $`i>0`$ take $`b=i-1`$ and use the two recursions to obtain the stated invariance of $`U_i`$ and of $`\iota_{i-1}\phi`$ for every $`\phi\in B_m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/RowsReached.lean#L21-L34)

```lean
/-- For i ≤ m, let U be the lift of y from node (0, 0) to (0, i), each step weighted by
`Data.triangleOrder`, and ι_b = `Data.iotaPlus`. Then ∫ι_iφ·U = ∫ι₀φ·y for all φ; if i ≠ 0, U and
all ι_{i−1}φ have principal level `Data.triangleModulus`. -/
lemma Data.iotaPlus_adjoint_weightedChain {P} (D : Data P) z ϑ {i} (h : i ≤ D.m) y
    : let U := weightedChain (triangleOrder z) (D.triLift z) ϑ 0 i y; let ι := iotaPlus ϑ z
    (i ≠ 0 → (∀ φ u, (triangleModulus z ϑ).reductionK₀ u = 1 → formRep _ _ u.1 (ι (i - 1) φ) = ι _
      φ) ∧ ∀ u, (triangleModulus z ϑ).reductionK₀ u = 1 → formRep _ _ u.1 U = U) ∧ ∀ φ, ∫ g, ι i φ
      g * U g ∂(D.gridSpace ..).quotMeasure = ∫ g, ι 0 φ g * y g ∂(D.gridSpace ..).quotMeasure := by
   induction' i with i ih; tauto; have e := isEdgeFamily_grid id false (z := z) rfl bot_le
   simp only [(iotaPlus.eq_1 ..).trans (ite_eq_left h), i.succ_sub_one, ← ih (by omega)]
   refine ⟨fun _ ↦ ⟨fun _ u k ↦ ?_, fun u k ↦ ?_⟩, fun _ ↦ by erw [LinearMap.smul_apply, ← map_smul,
     e.isArrow_modDatum.1.integral_mul_formLift_swap e.isArrow_modDatum.2]; congr! 2; apply
     mul_right_comm⟩ <;> erw [LinearMap.map_smul]
     <;> [erw [e.isArrow_modDatum.2.formRep_formLift_of_eq_smul (pairWeil_modDatum_Kf _ _ _ _ _
     u 1 ..)]; erw [e.isArrow_modDatum.1.formRep_formLift_of_eq_smul (pairWeil_modDatum_Kf (k := 1)
     ..)]] <;> simp <;> erw [(gridChar_hasWeight ..).apply_det_eq_charOfTamePart _, k] <;> cases
     z <;> simp <;> first | rfl | use ((auxPair ..).tame_eq_one · <| places_levelModulus.ge.mt ·)
```
