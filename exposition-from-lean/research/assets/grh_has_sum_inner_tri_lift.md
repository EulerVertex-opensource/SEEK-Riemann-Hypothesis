---
type: lemma
title: "Petersson inner-product formula and level detection for the first triangle lift"
status: draft
source:
  kind: note
depends_on: [grh_params_correspond_grid, grh_rallis_inner_product_euler, grh_card_grid_index, grh_tri_neg_equiv_form_rep, grh_is_sharp_mod_datum, grh_nonempty_modulus_places, grh_places_level_modulus, grh_level_y_le_chosen_level, grh_mem_principal_level_iff, grh_grid_modulus_one_ideal, grh_level_of_le_kf, grh_reduction_k0_surjective, grh_is_edge_family_of_params_correspond, grh_pair_weil_mod_datum_single, grh_form_rep_form_lift, grh_is_edge_joint_harmonic, grh_is_arrow_mod_datum, grh_inner_form_rep, grh_has_log_bound_rules, grh_has_log_bound_scales, grh_nat_le_of_has_log_bound]
uses_definitions: [grh_tri_base, grh_tri_lift, grh_tri_neg_equiv, grh_coset_term, grh_grid_index, grh_grid_char, grh_triangle_modulus, grh_triangle_order, grh_grid_space, grh_aux_pair, lib_unitary_group_hermitian_adelic, grh_data_t, grh_data_2, grh_tri_form, grh_grid_param, grh_grid_signs, grh_chosen_level, grh_grid_level_gen, grh_m_fold_twist, grh_local_level, grh_coset_rep, grh_vacuum_coeff, grh_grid_tame_part, grh_level_y, grh_mod_lift, grh_mod_datum, grh_pair_char, grh_incl_matrix, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasSum_inner_triLift"
  module: "New.Exchange.TriangleArrows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/TriangleArrows.lean"
  lines: "77-106"
  statement_hash: "d740678040be"
  proof_hash: "082140a14dc8"
---

## Statement

Let $`P`$ be a parameter object, let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, let $`z\in\{\mathrm{false},\mathrm{true}\}`$, and let $`i\in\mathbb N`$ satisfy $`i< m`$, where $`m`$ is the number of theta lifts of $`D`$. Write $`E`$ for the CM field of $`D`$, and let $`I_0=I_z(0,0)`$ and $`I_1=I_z(0,1)`$ be the [index sets of the grid nodes](../definitions/grh_grid_index.md). Let $`F_{j,n}=\mathcal F^{\triangle}_{z,j,n}`$ be the [space of forms at the triangle node](../definitions/grh_tri_form.md), the complex space of forms on the [grid space](../definitions/grh_grid_space.md) $`V^{(j)}_z(0,n)`$ of type given by the kernel of the [doubled parameter](../definitions/grh_grid_param.md) $`l^{j}_{z,0,n}`$ and the [signs](../definitions/grh_grid_signs.md) $`\epsilon^{j}_{z,0,n}`$. The inner products are Petersson inner products, conjugate-linear in the first argument. Let $`B=\mathcal B_z\subseteq F_{0,0}`$ be the [base subspace of the triangle](../definitions/grh_tri_base.md). This is the subspace fixed by $`K_{\mathrm{chosen}}`$, the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md), when $`z`$ is false and by the principal congruence subgroup of level $`\overline{\pi_G}^{\,b_1}`$, the [grid level generator](../definitions/grh_grid_level_gen.md), when $`z`$ is true.

There exists a complex constant $`C`$ such that, for every $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$ and every $`y\in B`$, the following two assertions hold. Define $`a\colon F_{0,0}\to F_{i,1}`$ by $`a(x)=\theta^{\triangle}_{z,i,0}\bigl(x^{(i)}\bigr)`$, where $`\theta^{\triangle}_{z,i,0}`$ is the [triangle theta lift](../definitions/grh_tri_lift.md) for $`\vartheta`$ and $`x\mapsto x^{(i)}`$ is the [isometric transport of triangle forms](../definitions/grh_tri_neg_equiv.md). Put $`\mathfrak m=\mathfrak m^{\triangle}_{z,\vartheta}`$, the [triangle modulus](../definitions/grh_triangle_modulus.md), $`\mathcal R=\mathcal O_E/\mathfrak m`$, $`A=(\mathrm{places}(\mathfrak m)\cup\overline{\mathrm{places}(\mathfrak m)})^c`$, where $`\mathrm{places}(\mathfrak m)`$ is the set of finite places dividing $`\mathfrak m`$, and $`b=\mu^{\neg z}_{\vartheta,i,I_1}`$, the [grid character](../definitions/grh_grid_char.md).

For every $`v\in F_{0,0}`$, if $`\langle v,x\rangle=\langle a(y),a(x)\rangle`$ for every $`x\in F_{0,0}`$, then $`v\in B`$ and $`v=0\implies y=0`$.

For every $`x\in F_{0,0}`$, the family indexed by $`\gamma\in G_f(E,I_0)/K_A`$ with terms

```math
C\,\frac{\langle x,y\rangle_\gamma}{|\mathrm{Mat}_{I_1\times I_0}(\mathcal R)|}
```

has sum $`|\mathrm{GL}_{I_0}(\mathcal R)|\,\langle a(x),a(y)\rangle`$. Here $`K_A`$ is the [local level subgroup](../definitions/grh_local_level.md), integral at every place in $`A`$. With $`r_\gamma`$ the [coset representative](../definitions/grh_coset_rep.md), obtained from the chosen representative of $`\gamma`$ by retaining its components on $`A\cup\overline A`$ and putting the identity elsewhere, the [vacuum-weighted Petersson term](../definitions/grh_coset_term.md) is $`\langle x,y\rangle_\gamma=c^{\mathrm{vac}}_{|I_1|,b}(r_\gamma)\,\langle x,\rho_0(r_\gamma)y\rangle`$, where $`c^{\mathrm{vac}}_{|I_1|,b}`$ is the [vacuum coefficient](../definitions/grh_vacuum_coeff.md) and $`\rho_0`$ is the finite-adelic right translation on $`F_{0,0}`$. The sum is the limit of the net of finite partial sums in $`\mathbb C`$.

## Proof

Apply the [parameter correspondence for a single step in either grid](grh_params_correspond_grid.md) in the forward direction with offset $`i`$ and source node $`(0,0)`$. The target node is $`(0,1)`$, the character flag is $`\neg z`$, and its index is $`i`$. The bounds for the target coordinates follow from $`i< m`$, and the target first coordinate is zero, as required by the offset condition. Since [the product of local joint harmonics gives an edge for the real Weil representation](grh_is_edge_joint_harmonic.md), the Fock vector of the resulting joint harmonic polynomial is an archimedean edge for the type kernels of $`F_{i,0}`$ and $`F_{i,1}`$. This is the polynomial in the definition of $`\theta^{\triangle}_{z,i,0}`$. To check the rank condition, let $`r`$ be the row rank of $`D`$ and let $`\epsilon\in\{0,1\}`$ be $`0`$ for false and $`1`$ for true. We have $`r\ge 3`$ by the requirements on admissible data, and the auxiliary rank parameter is $`t=5r`$. Thus the [cardinality of a grid node's index type](grh_card_grid_index.md) gives $`|I_0|=r+\epsilon`$ and $`|I_1|=r+\epsilon+(5r-\epsilon)=6r`$. In particular, $`2|I_0|<|I_1|`$. Apply the [stable-range Rallis inner product formula as a coset sum](grh_rallis_inner_product_euler.md) with source $`V^{(i)}_z(0,0)`$ and target $`V^{(i)}_z(0,1)`$. It supplies the constant $`C`$ at this point, before the two global characters or the finite datum are chosen.

Fix $`\vartheta`$ and $`y\in B`$. Use the grid characters of flag $`\neg z`$ and index $`i`$ on $`I_0`$ and $`I_1`$, respectively. Their archimedean weights are the ones in the parameter correspondence. Let $`J_\iota=\binom{1}{0}`$ be the standard inclusion matrix over $`\mathcal R`$, using the decomposition $`I_1=I_0\sqcup\mathrm{Fin}(t-\epsilon)`$. Let $`\Psi`$ be the indicator of $`J_\iota`$ on $`\mathrm{Mat}_{I_1\times I_0}(\mathcal R)`$. On its support $`J_\iota^{\mathsf T}X=1`$, since the transpose of an inclusion matrix is a left inverse, and $`\sum_X\overline{\Psi(X)}\Psi(X)=1`$ because exactly one summand is $`1`$. For $`z=\mathrm{false}`$ the modulus exponent is $`1`$. For $`z=\mathrm{true}`$ it is $`b_1`$. Write $`\xi,\xi_1,\beta`$ for the logarithms of the first scale, second scale, and weight scale of $`D`$, respectively. The natural number $`1`$ has upper exponent $`0`$ by [the bound for one, part 3](grh_has_log_bound_rules.md), and $`b_1`$ has lower exponent $`\beta-2`$ by [the rounded-weight bound, part 19](grh_has_log_bound_scales.md). The tower exponent $`s`$ is a positive multiple of $`22`$ with $`s\le 32\xi`$, so $`\beta\ge 10^6\xi_1\ge 10^{12}\xi\ge 10^{12}(22/32)>2`$. Thus $`0<\beta-2`$, and the [natural-number comparison](grh_nat_le_of_has_log_bound.md) gives $`1\le b_1`$. The exponent is therefore nonzero in both cases, so the [existence of a finite prime divisor of the level modulus](grh_nonempty_modulus_places.md) gives $`\mathrm{places}(\mathfrak m)\ne\varnothing`$.

The tame part of the target character is trivial off $`\mathrm{places}(\mathfrak m)`$. For $`z=\mathrm{false}`$ it is the tame part of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O`$ at index $`i+1`$ for the tame character $`\vartheta^{i+1}`$, by the definition of the [tame part of the grid character](../definitions/grh_grid_tame_part.md). Taking this power retains the designated set of twist places, so the [finite places of the level modulus](grh_places_level_modulus.md) identify the auxiliary pair's set of places with $`\mathrm{places}(\mathfrak m)`$. For $`z=\mathrm{true}`$ the grid character instead uses the trivial tame character, and the auxiliary pair for that character has precisely the places of the [triangle modulus](../definitions/grh_triangle_modulus.md) with exponent $`b_1`$. In both cases the required triviality follows because the tame component of an auxiliary pair is trivial outside its places. Hence [sharpness of modular Weil data at principal congruence level](grh_is_sharp_mod_datum.md) applies to $`\Psi`$ with left inverse $`J_\iota^{\mathsf T}`$. Let $`K_0(I)`$ denote the standard integral subgroup on the index set $`I`$, and let $`\mathrm{red}_{\mathfrak m}`$ denote reduction on it. The sharp datum has level $`J=\ker(\mathrm{red}_{\mathfrak m}\colon K_0(I_0)\to\mathrm{GL}_{I_0}(\mathcal R))`$, viewed as a subgroup of $`G_f(E,I_0)`$, and mass $`c=(1/q)/N`$, where $`q=|\mathrm{Mat}_{I_1\times I_0}(\mathcal R)|`$ and $`N=|\mathrm{GL}_{I_0}(\mathcal R)|`$. The matrix space contains the zero matrix and the group contains the identity, so both cardinalities are positive.

Write $`\eta(x)=x^{(i)}`$, $`L=\theta^{\triangle}_{z,i,0}`$, and $`K_B`$ for the subgroup defining $`B`$. We check that $`\eta y`$ has level $`J`$. When $`z`$ is false, the modulus is the first-power level modulus for the chosen places and the places of $`\vartheta`$. The equality of the kernels of modulus reduction and placewise reduction identifies $`J`$ with the [level subgroup](../definitions/grh_level_y.md) $`K^Y_{\vartheta,0}`$, which is contained in $`K_{\mathrm{chosen}}`$ because [the level](grh_level_y_le_chosen_level.md) for $`Y_j`$ is contained in the chosen level. When $`z`$ is true, the [triangle modulus](../definitions/grh_triangle_modulus.md) is the grid modulus for the trivial twist. Its ideal is generated by $`\overline{\pi_G}^{\,b_1}`$, by [the principal ideal of the grid modulus for the trivial twist](grh_grid_modulus_one_ideal.md). Therefore, since [principal level membership is equivalent to reduction to the identity](grh_mem_principal_level_iff.md), the kernel is identified with the principal congruence subgroup defining $`B`$. In either case $`y`$ is fixed by $`J`$ since $`J\subseteq K_B`$. The intertwining identity, that [triangle negation equivalences intertwine finite adelic right translation](grh_tri_neg_equiv_form_rep.md), shows that $`\eta y`$ is fixed by $`J`$ on $`F_{i,0}`$, which is exactly the required level condition.

The lift in the Rallis inner product formula for these data is $`L`$. Indeed, the [theta lift with polynomial and residue-ring data](../definitions/grh_mod_lift.md) uses the [modulus datum](../definitions/grh_mod_datum.md) with the joint harmonic Fock vector at infinity, the function $`\Psi`$ modulo $`\mathfrak m`$, and the vacuum off the modulus. The Rallis theorem therefore gives $`L(\eta y)=0\implies \eta y=0`$. For any $`x\in F_{0,0}`$ it also gives a family with terms $`(Cc)\,\langle\eta x,\eta y\rangle_\gamma`$ and sum $`\langle L\eta x,L\eta y\rangle`$, since the Petersson pairing is the inner product on the target forms. The coset index and vacuum coefficient are the same for the base and offset source spaces. If $`\rho_0`$ and $`\rho_{\mathrm{src}}`$ denote their respective right-translation actions, then, with $`g_\gamma=r_\gamma`$,

```math
\langle\eta x,\rho_{\mathrm{src}}(g_\gamma)\eta y\rangle
=\langle\eta x,\eta\rho_0(g_\gamma)y\rangle
=\langle x,\rho_0(g_\gamma)y\rangle.
```

The first equality uses intertwining and the second uses the linear isometry $`\eta`$. Thus we may use the coset terms with inputs $`x,y`$. Multiply the summation identity by $`N`$. Since $`Nc=1/q`$, its summands and its sum become exactly those in the statement.

Suppose now that $`v\in F_{0,0}`$ satisfies the asserted inner-product identity for all $`x`$. To prove $`v\in B`$, fix $`u\in K_B`$. Both descriptions of $`K_B`$ put $`u`$ in $`K_0(I_0)`$, by [the containment of the level subgroup attached to places](grh_level_of_le_kf.md) in $`K_0`$ in the chosen-level case and by the definition of principal level in the other case. By [surjectivity of reduction modulo a modulus on the integral adelic unitary group](grh_reduction_k0_surjective.md), choose $`k\in K_0(I_1)`$ with reduction $`\mathrm{diag}(\mathrm{red}_{\mathfrak m}(u),1)`$, where the identity acts on the added block. Multiplication by this block matrix gives

```math
\mathrm{red}_{\mathfrak m}(k)^{-1} J_\iota\mathrm{red}_{\mathfrak m}(u)=J_\iota.
```

By the [action of integral finite unitary elements on a single residue-class datum](grh_pair_weil_mod_datum_single.md), the pair of finite elements $`(u,k)`$ therefore acts on the datum for $`L`$ by the scalar $`\lambda`$ given by the [pair character](../definitions/grh_pair_char.md) of the two grid characters evaluated at the corresponding adelic elements with identity archimedean components. This scalar has absolute value one, since the pair character is the product of one unit-circle character value and the inverse of another. The forward arrow for this datum comes from the facts that [corresponding parameters give an edge family of cuspidal kernels](grh_is_edge_family_of_params_correspond.md) and the [forward and reverse theta lifts for a modulus datum along an edge](grh_is_arrow_mod_datum.md), using the same correspondence and the weights of the grid characters. Apply [the equivariance of form lifts of an arrow under right translation](grh_form_rep_form_lift.md) and then the intertwining identity for $`\eta`$. If $`\rho_{\mathrm{tar}}`$ is the target right-translation action, the resulting equation for every $`w\in F_{0,0}`$ is

```math
\rho_{\mathrm{tar}}(k)a(w)=\lambda\,a(\rho_0(u)w).
```

Right translation preserves Petersson inner products. Using the displayed equation in both slots cancels the scalar because $`\overline\lambda\lambda=1`$. Since $`\rho_0(u)y=y`$, we obtain for every $`x\in F_{0,0}`$

```math
\langle\rho_0(u)v,\rho_0(u)x\rangle
=\langle v,x\rangle
=\langle a(y),a(x)\rangle
=\langle a(y),a(\rho_0(u)x)\rangle
=\langle v,\rho_0(u)x\rangle.
```

The operator $`\rho_0(u)`$ is surjective, with inverse $`\rho_0(u^{-1})`$. Hence $`\rho_0(u)v-v`$ has zero inner product with every vector, and taking its inner product with itself gives $`\rho_0(u)v=v`$. This holds for every $`u\in K_B`$, so $`v\in B`$. Finally, if $`v=0`$, the assumed identity at $`x=y`$ gives $`\langle a(y),a(y)\rangle=0`$, so $`a(y)=0`$. The Rallis vanishing implication gives $`\eta y=0`$, and injectivity of $`\eta`$ gives $`y=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/TriangleArrows.lean#L77-L106)

```lean
/-- Inner product formula for the first lift a in row i < m: a is injective on `Data.triBase`, and
for y there N₀⟨ax, ay⟩ (N₀ = `triangleOrder` z ϑ 0) is the sum over γ of C·`cosetTerm` x y γ divided
by the number of matrices over the residue ring, with one constant C. -/
lemma hasSum_inner_triLift (h : i < D.m) : ∃ C,
  ∀ ϑ (y : D.triBase z), let a y := D.triLift z ϑ i 0 (D.triNegEquiv z i y)
  (∀ v, (∀ x, ⟪v, x⟫ = ⟪a y, a x⟫) → v ∈ D.triBase z ∧ (v = 0 → y = 0)) ∧ ∀ x, HasSum (fun γ ↦ C *
    (cosetTerm (card (D.GridIndex z 0 1)) (gridChar ϑ (!z) i (D.GridIndex z 0 1))
    (triangleModulus z ϑ).places.conjClosureᶜ x y γ / card (D.GridIndex z 0 1 × D.GridIndex z 0 0 →
    (triangleModulus z ϑ).ResRing))) (triangleOrder z ϑ 0 * ⟪a x, a y⟫) := by
  have e := D.paramsCorrespond_grid false z i 0 0 rfl
  obtain ⟨C, -, H⟩ := rallis_inner_product_euler (T :=
    gridSpace ..) e.isEdge_jointHarmonic (by simp [card_gridIndex]; grind [Bool])
  use C, fun ϑ y ↦ ?_
  have r u := by simpa [triNegEquiv_formRep] using congr(D.triNegEquiv z i $(y.2 u))
  specialize H (gridChar ϑ ..) (gridChar ϑ ..) (isSharp_modDatum (F := Pi.single
    (inclMatrix (triangleModulus z ϑ).ResRing .inl) 1) _ _ (.inr nonempty_modulus_places) _ (by
    simp; exact inclMatrix_transpose_mul_self .inl) (by cases z <;> exact ((auxPair ..).tame_eq_one
    · <| places_levelModulus.ge.mt ·)) (by simp)) _ fun k ⟨u, a, e⟩ g ↦ congr($(r ⟨k, e ▸ by
    cases z; exacts [D.levelY_le_chosenLevel ϑ 0 ⟨u, (LevelPlaces.ker_reductionK₀_eq _).le a, rfl⟩,
      (mem_principalLevel_iff gridModulus_one_ideal _).2 a]⟩).1 g)
  refine ⟨fun v p ↦ ⟨fun u ↦ ext_inner_right ℂ (((formRep ..).apply_bijective u).2.forall.2
    fun x ↦ ?_), fun o ↦ by simpa using H.1 (inner_self_eq_zero.1 (by erw [← p]; simp [o]))⟩,
    fun x ↦ ((H.2 _).mul_left _).congr_fun (by simp [cosetTerm, ← triNegEquiv_formRep, field,
      Bool.cond_false, -Bool.cond_eq_ite])⟩
  let o : Kf .. := ⟨u.1, by cases z; exacts [levelOf_le_Kf u.2, u.2.1]⟩
  choose k f using reductionK₀_surjective (blockGL ((triangleModulus z ϑ).reductionK₀ o,
    (1 : GL (Fin (D.t - z.toNat)) _)))
  erw [inner_formRep, one_smul, p, p, ← (gridSpace ..).inner_formRep k.1]
  repeat erw [(isEdgeFamily_of_paramsCorrespond (D.gridChar · _ _) _
    e).isArrow_modDatum.1.formRep_formLift_of_eq_smul (pairWeil_modDatum_single (y :=
    inclMatrix _ .inl) o k (by erw [f, ← map_inv]; simp [inclMatrix_inl]; rfl))]
  erw [inner_smul_left, inner_smul_right, ← mul_assoc, conj_mul', r, ← triNegEquiv_formRep,
    Circle.norm_coe, one_pow, one_mul]; rfl
```
