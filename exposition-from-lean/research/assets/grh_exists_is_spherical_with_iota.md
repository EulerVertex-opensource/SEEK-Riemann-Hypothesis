---
type: lemma
title: "A common spherical Hecke family for the trivial-twist theta lift"
status: draft
source:
  kind: note
depends_on: [grh_is_spherical_with_to_alg_form_iff, grh_is_spherical_with_of_mem_eigen_part, grh_is_spherical_with_form_lift, grh_proj_on_integrated, grh_proj_on_name_vac_elem, grh_is_arrow_datum_y, grh_char_unramified_at, grh_places_level_modulus, grh_is_hc_param_y, grh_mu0_has_weight, grh_gap_inst_weil_data_e, grh_splitting_char_u1_weights, grh_principal_forms_finite_dim]
uses_definitions: [grh_is_split_off_level, grh_is_spherical_with, grh_data_iota, grh_aux_pair, grh_data_level_places, grh_space_y, grh_data_y, grh_param_w, grh_hecke_operator, grh_columns_y, grh_last_entry, grh_weyl_index, grh_lift_chain_y, grh_hecke_poly_eval, grh_chain_char, grh_rank_twist, grh_theta_kernel_y, grh_frob_value, grh_datum_y, grh_integrated, grh_upsilon_y, grh_name, grh_proj_on, grh_trivial_hecke, grh_data_lift_y, grh_eigen_part, grh_right_regular]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_isSphericalWith_iota"
  module: "New.Exchange.CharacterLiftNorm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CharacterLiftNorm.lean"
  lines: "91-101"
  statement_hash: "850b9f7b9a33"
  proof_hash: "82936d2176d1"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data over $`P`$. Write $`E`$ for the CM field of $`D`$, $`m`$ for its number of theta lifts, and $`Y_j`$ for the [chosen space](../definitions/grh_space_y.md), with basis index set $`I_j=I_{Y_j}`$, the [block index set](../definitions/grh_data_y.md). Let $`C`$ be the set of chosen finite places of $`E`$ above $`g_0`$ and $`g_1`$. These are the nonzero prime ideals of $`\mathcal O_E`$ containing both $`\overline{\pi_G}`$ and at least one of $`g_0,g_1`$, with these elements viewed in $`\mathcal O_E`$.

For every function $`p:\Sigma_f\times\mathbb N\to\mathbb C`$ on the finite places $`\Sigma_f`$ of $`E`$, there exists a family $`F:\Sigma_f\to(\mathbb C\to\mathbb C)`$ with the following property. For every principal-level form $`y`$ on $`Y_0`$ in the simultaneous Hecke eigenspace $`\mathcal F_D^{\mathrm{eig}}(p)`$, and every finite place $`w`$ with $`w\ne\bar w`$ and $`w,\bar w\notin C`$, the underlying function of the algebraic form $`\iota_{\mathbf 1}(y)`$ is [spherical](../definitions/grh_is_spherical_with.md) at $`w`$ with Hecke data $`F(w)`$. Here the principal-level forms are the forms of type given by the [doubled row parameter](../definitions/grh_param_w.md) $`l_W`$ and the signs of $`Y_0`$, fixed by the subgroup of the standard finite lattice stabilizer reducing to the identity at all places in $`C`$. Membership in $`\mathcal F_D^{\mathrm{eig}}(p)`$ means that the [Hecke operator](../definitions/grh_hecke_operator.md) $`T_{v,i}`$ at each $`(v,i)\in\Sigma_f\times\mathbb N`$ acts on $`y`$ by $`p(v,i)`$. This operator is zero when $`v=\bar v`$ or when $`v`$ or $`\bar v`$ belongs to $`C`$.

The map $`\iota_{\mathbf 1}`$ is the [chain of theta lifts into algebraic forms](../definitions/grh_data_iota.md): the chain of $`m`$ theta lifts for the trivial tame twist, followed by passage to algebraic forms of weight $`(c_Y,e_m)`$, where $`c_Y`$ are the [column multiplicities](../definitions/grh_columns_y.md) and $`e_m`$ is the [determinant exponent](../definitions/grh_last_entry.md) at stage $`m`$. Sphericity is taken in the right regular representation $`\rho_{\mathrm{reg}}`$ of $`G_f(E,I_m)`$ on functions with values in $`\mathbb C^{I_{I_m,c_Y}}`$, where $`I_{I_m,c_Y}`$ is the [Weyl index set](../definitions/grh_weyl_index.md). Explicitly, the underlying function is fixed by the part of the standard lattice stabilizer supported at $`w`$ and $`\bar w`$, and the Hecke polynomial operator at $`w`$, evaluated at each $`X\in\mathbb C`$, acts on this function by $`F(w)(X)`$. The assertion includes zero forms and zero lifts.

## Proof

Fix $`D`$ and $`p`$. Write $`r_j=|I_j|`$, $`t=5r`$, and $`q_w=|k_w|`$, where $`k_w`$ is the residue field at $`w`$. Let $`y_j`$ be the image of a principal-level form $`y`$ under the first $`j`$ lifts of the trivial-twist chain. By the definitions of the [chain lift](../definitions/grh_lift_chain_y.md) $`\Theta^Y_{\mathbf 1,j}`$ and of the initial composite, $`y_0`$ is the underlying form of $`y`$. If $`y\in\mathcal F_D^{\mathrm{eig}}(p)`$, then the [spherical Hecke polynomial action on principal-level eigenforms](grh_is_spherical_with_of_mem_eigen_part.md) gives sphericity of $`y_0`$ at every split place off level in the right-translation representation on forms on $`Y_0`$, with Hecke data

```math
F_{0,w}(X)=\sum_{i=0}^{r_0}(-X)^i q_w^{\binom{i}{2}}p(w,i).
```

This is the [Hecke polynomial evaluation](../definitions/grh_hecke_poly_eval.md) $`\mathcal H_w[p(w,\cdot)](X)`$. Use the same formula to define $`F_{0,w}`$ at every finite place.

For $`j< m`$, let $`\nu_j=\mu^0_{j+1}\mathbf 1^{j+1}`$ be the [chain character](../definitions/grh_chain_char.md) for the trivial twist, and let $`a_j=\nu_j\,\upsilon_{U(1)}^{\lfloor r_j/2\rfloor}`$ and $`b_j=\nu_j\,\upsilon_{U(1)}^{\lfloor r_{j+1}/2\rfloor}`$ be its [rank twists](../definitions/grh_rank_twist.md) for $`I_j`$ and $`I_{j+1}`$. These are the two characters of the [theta kernel](../definitions/grh_theta_kernel_y.md) $`\mathcal K^Y_{\mathbf 1,j}`$ at this step. Set $`A_j(w)=q_w^{r_j/2}\chi_{a_j,r_j}(\varpi_w)`$ and $`B_j(w)=q_w^{r_{j+1}/2}\chi_{b_j,r_{j+1}}(\varpi_w)`$, the [Frobenius values](../definitions/grh_frob_value.md). Define the next family at every finite place by

```math
F_{j+1,w}(X)=\left(\prod_{\ell=0}^{t-1}(1-q_w^\ell A_j(w)X)\right) F_{j,w}\!\left(\frac{q_w^t A_j(w)}{B_j(w)}X\right).
```

The denominator is nonzero because a Frobenius value is a circle-valued character evaluated at the chosen uniformizer times a power of $`\sqrt{q_w}`$, and $`q_w>0`$. Every family in this recursion is defined independently of $`y`$.

Suppose that at stage $`j`$ the form $`y_j`$ is spherical with data $`F_{j,w}`$ for every split place $`w`$ off level. Fix such a place. The next basis index set is the disjoint sum of $`I_j`$ and $`\{0,\ldots,t-1\}`$, so $`r_{j+1}=r_j+t`$. By the definition of the chain character, $`\nu_j`$ is the lift character of the [auxiliary pair](../definitions/grh_aux_pair.md) $`O`$ formed with the $`(j+1)`$st power of the trivial tame character at index $`j+1`$. This power still has empty twist-place set, so the level places of the auxiliary pair are exactly $`C`$. By the [weight formula](grh_mu0_has_weight.md) for $`\mu^0_{j+1}`$, multiplying by the trivial character $`\mathbf 1^{j+1}`$ gives $`\nu_j`$ weight $`\tau\mapsto-w_{j+1}(\tau)`$ and tame part $`\psi=\omega^{j+1}`$. For a norm-one adele $`u`$ with integral finite part, $`u_f^{-1}=\bar u_f`$ is also integral, so every finite component is a unit. For the [Weil datum](grh_gap_inst_weil_data_e.md) on $`E`$, the splitting-character formula therefore gives $`\upsilon_{U(1)}(u)=\prod_{\tau\mid\infty}u_\tau`$, since $`|u_\tau|=1`$. By [the rank-twist weight formula, part 5](grh_splitting_char_u1_weights.md), applied to $`\nu_j`$ with the finite index sets $`I_j`$ and $`I_{j+1}`$, the weights of $`a_j`$ and $`b_j`$ at $`\tau`$ are respectively $`\lfloor r_j/2\rfloor-w_{j+1}(\tau)`$ and $`\lfloor r_{j+1}/2\rfloor-w_{j+1}(\tau)`$. Both twists have the same tame part $`\psi`$, since the splitting-character powers contribute only archimedean factors. As $`w,\bar w\notin C`$, the condition on $`O`$ gives $`\psi_w=\psi_{\bar w}=1`$. Applying the [unramifiedness of base change when both conjugate residue characters are trivial](grh_char_unramified_at.md) to each shows that both finite base-change characters are unramified at $`w`$.

Put $`V_j=\mathrm{Hom}(Y_j,Y_{j+1})`$ and let $`f_j=\varphi^Y_{\mathbf 1,j}`$ be the [adelic datum](../definitions/grh_datum_y.md) for the next lift. By its definition, $`f_j`$ is obtained by applying the [integrated Heisenberg representation](../definitions/grh_integrated.md) $`I_{V_j}(v_j)`$ to the [finite vector](../definitions/grh_upsilon_y.md) $`\Upsilon^Y_{\mathbf 1,j}`$, where $`v_j`$ is the chosen archimedean Fock vector. The finite vector is $`\mathcal N_S(\Psi_j)`$, the [naming map](../definitions/grh_name.md), applied to the vacuum, where $`S`$ is the set of prime divisors of the modulus $`\mathfrak m_{\mathsf P_{\mathbf 1}}(1)`$ and $`\Psi_j`$ is the finite adelic lift of the indicator of the block inclusion modulo that modulus. The modulus has exponent one and no twist places, so the [description of the finite places of the level modulus](grh_places_level_modulus.md) gives $`S=C`$. The conjugation closure of $`S`$ is disjoint from $`\{w\}`$ because both $`w`$ and $`\bar w`$ lie outside $`C`$. Thus the fact that [projections away from the conjugation closure fix named vacuum vectors](grh_proj_on_name_vac_elem.md) shows that the [averaging operator](../definitions/grh_proj_on.md) $`P^{\{w\}}_{V_j}`$ fixes the finite vector. Since [finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md), this projection commutes with the application of $`I_{V_j}(v_j)`$ to that vector. Hence $`P^{\{w\}}_{V_j}f_j=f_j`$.

The forward component of the [forward and reverse theta lifts for consecutive spaces](grh_is_arrow_datum_y.md) in the $`Y`$-chain gives the arrow condition for $`f_j`$ since $`j< m`$. With this condition, the rank difference, the two unramifiedness conditions, the splitness of $`w`$, the projection identity, and the induction hypothesis, the [spherical Hecke eigenvalue transfer under the theta lift](grh_is_spherical_with_form_lift.md) gives sphericity of the form lift with the displayed data $`F_{j+1,w}`$. In that theorem the factor is the [trivial Hecke polynomial](../definitions/grh_trivial_hecke.md), the product over $`0\le\ell< t`$ displayed above. By the definition of the $`j`$th [lift](../definitions/grh_data_lift_y.md) $`\theta^Y_{\mathbf 1,j}`$, $`y_{j+1}`$ is this form lift multiplied by the standard level index for the source. The spherical fixed-vector condition and the Hecke identities are preserved under any scalar multiple. This proves the induction step at every split place off level.

Take $`F(w)=F_{m,w}`$. The induction gives the required sphericity for the terminal form $`y_m`$ in the representation on forms on $`Y_m`$. The space $`Y_m`$ is standard by [standardness of the terminal spaces, part 1](grh_principal_forms_finite_dim.md), and its Harish-Chandra parameter matches the algebraic weight by [the doubled Harish–Chandra parameter](grh_is_hc_param_y.md) on $`Y_m`$. Thus [sphericity under the algebraic-form correspondence](grh_is_spherical_with_to_alg_form_iff.md) carries sphericity with the same $`F(w)`$ to the underlying function of its algebraic image. By the definition of $`\iota_{\mathbf 1}`$, that image is $`\iota_{\mathbf 1}(y)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CharacterLiftNorm.lean#L91-L101)

```lean
/-- For each eigensystem p there is a family F such that, for every form y on Y₀ of eigensystem
p and every split w with w, w̄ not among the chosen places over g, the lift ιy for the
trivial twist has eigensystem F_w at w. -/
lemma Data.exists_isSphericalWith_iota p : ∃ F : _ → _, ∀ y ∈ D.eigenPart _ p,
  ∀ w (h : D.IsSplitOffLevel w), IsSphericalWith (rightRegular ..) h.1 (F w) (D.ι .one y).1 := by
  simp [ι, isSphericalWith_toAlgForm_iff, -Subtype.forall]
  rw [← val_last D.m]
  induction' last _ using
    induction with i ih; exact ⟨_, fun _ h _ ↦ D.isSphericalWith_of_mem_eigenPart _ h⟩
  refine ⟨_, fun y a w h ↦
    (isSphericalWith_formLift card_sum ?_ ?_ h.1 ((projOn_integrated ..).trans (congrArg _
    (projOn_name_vacElem _ ?_))) (D.isArrow_datumY _ i.2).1 (ih.choose_spec y a w h)).smul⟩
  any_goals apply HasWeight.charUnramifiedAt <;> apply (auxPair ..).tame_eq_one
  all_goals simp_all [places_levelModulus, IsSplitOffLevel, auxPair, levelPlaces]; tauto
```
