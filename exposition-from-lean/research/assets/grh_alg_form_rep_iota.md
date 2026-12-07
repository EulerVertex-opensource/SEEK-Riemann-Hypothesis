---
type: lemma
title: "Block upper triangular action on the lifted algebraic form ι(y)"
status: draft
source:
  kind: note
depends_on: [grh_to_alg_form_form_rep, grh_is_hc_param_y, grh_is_arrow_datum_y, grh_apply_lift_residue_eq, grh_reduce_family_lift_residue, grh_pair_weil_integrated_fin, grh_theta_kernel_y_omega_upsilon_y, grh_form_rep_form_lift]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_level_places, grh_block_number, grh_first_block, grh_lift_tame, grh_principal_rep, grh_parameters_2, grh_data_2, grh_data_tame_char, grh_data_g, grh_row_index, grh_principal_forms, grh_place_at, grh_data_y, grh_columns_y, grh_last_entry, grh_data_iota, grh_space_y, grh_lift_chain_y, grh_to_alg_form, grh_lift_residue, grh_level_rep, grh_data_lift_y, grh_form_lift, grh_theta_kernel_y, grh_datum_y, grh_integrated, grh_upsilon_y, grh_incl_y]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.algFormRep_iota"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "111-131"
  statement_hash: "6db4e269181d"
  proof_hash: "224095eed321"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md), $`D`$ [admissible data](../definitions/grh_data_2.md) over $`P`$ with number of theta lifts $`m`$, and $`\vartheta`$ a [tame character](../definitions/grh_data_tame_char.md) of $`D`$. Let $`s=(s_x)_x`$ be an element of the [product of general linear groups at the chosen places](../definitions/grh_data_g.md) $`\mathsf G=\prod_{x\text{ chosen}}\mathrm{GL}_{I_Y}(k_{w_x})`$, where $`I_Y`$ is the set of [row indices](../definitions/grh_row_index.md), and let $`y\in\mathcal F_D`$ be a [principal-level form](../definitions/grh_principal_forms.md) on $`Y_0`$. Let $`\mathsf P_\vartheta`$ be the [level places](../definitions/grh_data_level_places.md), with index set $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ of chosen and twist indices and [combined family](../definitions/grh_place_at.md) $`\mathbf w=(w_x)_{x\in I}`$. Let $`k\in K_0(E,I_{Y_m})`$, the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) for the [basis index set](../definitions/grh_data_y.md) $`I_{Y_m}`$ of $`Y_m`$, and let $`g=(g_x)_{x\in I}`$ with $`g_x\in\mathrm{GL}_{I_{Y_m}}(k_{w_x})`$ and $`\mathrm{red}_{\mathbf w}(k)=g`$, where $`\mathrm{red}_{\mathbf w}`$ is the simultaneous reduction. Assume

1. each $`g_x`$ is block upper triangular for the [block number](../definitions/grh_block_number.md) $`\mathrm{blk}_m`$, and
2. for each chosen index $`x`$, the submatrix of $`g_x`$ on the first block $`u(I_Y)`$ equals $`s_x`$, where $`u\colon I_Y\hookrightarrow I_{Y_m}`$ is the [first-block embedding](../definitions/grh_first_block.md).

Then
```math
R_{c_Y,e_m}(k)\bigl(\iota_\vartheta(y)\bigr)=\Bigl(\prod_{x\in I}\prod_{l=0}^{m-1}\psi^Y_{\vartheta,l,w_x}\bigl(\det g_x^{(l+1)}\bigr)\Bigr)\,\iota_\vartheta\bigl(\rho_{D,Y_0}(s)\,y\bigr).
```
Here $`g_x^{(l+1)}`$ is the $`(l+1)`$-th diagonal block of $`g_x`$, $`R_{c_Y,e_m}`$ is the right translation on algebraic forms of weight given by the [column multiplicities](../definitions/grh_columns_y.md) $`c_Y`$ and the [determinant exponent](../definitions/grh_last_entry.md) $`e_m`$, $`\iota_\vartheta`$ is the [chain of lifts followed by the algebraic-form identification](../definitions/grh_data_iota.md), $`\psi^Y_{\vartheta,l}`$ are the [tame residue-field characters](../definitions/grh_lift_tame.md) of the $`(l+1)`$st lift, and $`\rho_{D,Y_0}`$ is the [residue-group representation on principal-level forms](../definitions/grh_principal_rep.md) of the [chosen space](../definitions/grh_space_y.md) $`Y_0`$. The inner product is empty (equal to $`1`$) when $`m=0`$.

## Proof

Write $`R_j`$ for the finite-adelic right translation on the space $`\mathcal F(Y_j)`$ of forms on $`Y_j`$, and $`\Theta^Y_{\vartheta,j}`$ for the [composite of the first](../definitions/grh_lift_chain_y.md) $`j`$ lifts. Since $`\iota_\vartheta(f)=\phi_{\Theta^Y_{\vartheta,m}(f)}`$, where $`F\mapsto\phi_F`$ is the [isomorphism to algebraic forms](../definitions/grh_to_alg_form.md), and this isomorphism is $`\mathbb C`$-linear and [intertwines the two right translations](grh_to_alg_form_form_rep.md) (using [the doubled Harish–Chandra parameter](grh_is_hc_param_y.md) on $`Y_m`$), it suffices to prove the identity of forms on $`Y_m`$:
```math
R_m(k)\bigl(\Theta^Y_{\vartheta,m}(y)\bigr)=\Bigl(\prod_{x}\prod_{l< m}c_{l,x}\Bigr)\,\Theta^Y_{\vartheta,m}\bigl(\rho_{D,Y_0}(s)\,y\bigr),\qquad c_{l,x}=\psi^Y_{\vartheta,l,w_x}\bigl(\det g_x^{(l+1)}\bigr).
```
We prove by induction on $`j`$ with $`0\le j\le m`$ the corresponding identity for every $`k\in K_0(E,I_{Y_j})`$ whose reduction $`g`$ is block upper triangular for $`\mathrm{blk}_j`$ with first-block submatrix $`s`$ at chosen places. The arrow property of the lifting datum, [forward and reverse theta lifts for consecutive spaces](grh_is_arrow_datum_y.md) in the $`Y`$-chain, is available only for $`j< m`$, which is exactly what the step $`j\to j+1`$ with $`j+1\le m`$ needs.

Base $`j=0`$. We have $`\Theta^Y_{\vartheta,0}(y)=y`$, and the product over $`l`$ is empty. Put $`\mathbf w_{\mathrm{ch}}=\mathbf w|_{I_{\mathrm{ch}}}`$. Since the first block is all of $`I_Y`$ at $`j=0`$, the first-block hypothesis gives $`g_x=s_x`$ for every chosen index $`x`$. Restricting $`\mathrm{red}_{\mathbf w}(k)=g`$ to these indices therefore gives $`\mathrm{red}_{\mathbf w_{\mathrm{ch}}}(k)=g|_{I_{\mathrm{ch}}}=s`$. The chosen family is finite and injective, and $`\overline{w_x}\ne w_z`$ for all $`x,z\in I_{\mathrm{ch}}`$. With $`H=\{1\}`$ and its trivial character, the level condition holds because $`y`$ is fixed by $`\mathrm{red}_{\mathbf w_{\mathrm{ch}}}^{-1}(H)`$. Thus [a residue lift has the same action as any element with the same reduction](grh_apply_lift_residue_eq.md) gives $`R_0(k)y=R_0(\widetilde s_{\mathbf w_{\mathrm{ch}}})y`$. This [chosen lift](../definitions/grh_lift_residue.md) defines $`\rho_{D,Y_0}(s)`$ through the [representation on a level space](../definitions/grh_level_rep.md) with $`\phi=\mathrm{id}`$, so the right-hand side is $`\rho_{D,Y_0}(s)\,y`$.

Step $`j\to j+1`$ ($`j< m`$). Let $`k'\in K_0(E,I_{Y_{j+1}})`$ with triangular reduction $`g'`$. Let $`g`$ be the upper-left block of $`g'`$ on $`I_{Y_j}`$. It is block triangular for $`\mathrm{blk}_j`$, and by the reindexing of square blocks, block $`l`$ of $`g`$ equals block $`l`$ of $`g'`$ for every $`l\le j`$; the first-block submatrix of $`g`$ is still $`s`$ at chosen places. Triangularity gives $`\det g'=\det g\cdot\det g'^{(j+1)}`$, using the determinant of a block triangular matrix for $`g'`$ and $`g`$. As $`g'`$ is invertible, $`\det g_x`$ and $`\det g'^{(j+1)}_x`$ are nonzero (units), so each character value $`\psi^Y_{\vartheta,j,w_x}(\det g_x)`$ is nonzero. Put $`k_j=\widetilde g_{\mathbf w}\in K_0(E,I_{Y_j})`$; the [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md) gives $`\mathrm{red}_{\mathbf w}(k_j)=g`$.

By definition $`\Theta^Y_{\vartheta,j+1}=\theta^Y_{\vartheta,j}\circ\Theta^Y_{\vartheta,j}`$, and the $`j`$th [lift](../definitions/grh_data_lift_y.md) is $`\theta^Y_{\vartheta,j}=[K_{0,j}:\mathcal J_j]\,\Theta^{\mathrm{form}}_{\mathcal K}(\varphi,\cdot)`$, the [form lift](../definitions/grh_form_lift.md) for the [theta kernel](../definitions/grh_theta_kernel_y.md) $`\mathcal K=\mathcal K^Y_{\vartheta,j}`$ and the [adelic datum](../definitions/grh_datum_y.md) $`\varphi=\varphi^Y_{\vartheta,j}`$. The index is a scalar. Write $`\Omega`$ for the representation of $`\mathcal K`$. Since $`j< m`$, the [equivariance of the theta lift under finite-adelic right translation](grh_form_rep_form_lift.md), applied with the pair $`((1,k_j),(1,k'))`$, gives the following identity for every form $`z\in\mathcal F(Y_j)`$
```math
R_{j+1}(k')\,\Theta^{\mathrm{form}}_{\mathcal K}(\varphi,z)=\Theta^{\mathrm{form}}_{\mathcal K}\bigl(\Omega((1,k_j),(1,k'))\varphi,\ R_j(k_j)z\bigr),
```
where $`\varphi=I_H(v)\Upsilon^Y_{\vartheta,j}`$ is the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) on $`H=\mathrm{Hom}(Y_j,Y_{j+1})`$ of the joint harmonic vector $`v`$ at infinity applied to the [vacuum datum](../definitions/grh_upsilon_y.md) $`\Upsilon^Y_{\vartheta,j}`$. Since [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), $`\Omega`$ acts on $`\varphi`$ through its action on $`\Upsilon^Y_{\vartheta,j}`$. The column-inclusion relation $`g'_xP_{u_j}=P_{u_j}g_x`$, where $`P_{u_j}`$ is the matrix of the [first-summand inclusion](../definitions/grh_incl_y.md) $`u_j\colon I_{Y_j}\hookrightarrow I_{Y_{j+1}}`$, follows from block upper triangularity by the characterization of row support by an inclusion matrix. So the [determinant-character action on the block-inclusion datum](grh_theta_kernel_y_omega_upsilon_y.md) gives
```math
\Omega((1,k_j),(1,k'))\,\Upsilon^Y_{\vartheta,j}=\Bigl(\prod_x\frac{\psi^Y_{\vartheta,j,w_x}(\det g'_x)}{\psi^Y_{\vartheta,j,w_x}(\det g_x)}\Bigr)\Upsilon^Y_{\vartheta,j}.
```
Multiplicativity of $`\psi^Y_{\vartheta,j,w_x}`$ and $`\det g'=\det g\cdot\det g'^{(j+1)}`$ turn the ratio into $`\prod_x\psi^Y_{\vartheta,j,w_x}(\det g'^{(j+1)}_x)`$, which is the $`l=j`$ factor. By the induction hypothesis applied to $`k_j`$,
```math
R_j(k_j)\bigl(\Theta^Y_{\vartheta,j}(y)\bigr)=\Bigl(\prod_x\prod_{l< j}c_{l,x}\Bigr)\,\Theta^Y_{\vartheta,j}\bigl(\rho_{D,Y_0}(s)\,y\bigr),
```
where $`c_{l,x}`$ for $`g`$ equals that for $`g'`$ since the blocks $`l+1\le j`$ agree. Bilinearity of the form lift and linearity of $`\theta^Y_{\vartheta,j}`$ assemble the result, splitting the product over $`l\in\{0,\ldots,j\}`$ into the first $`j`$ factors and the new one. Taking $`j=m`$ and applying the isomorphism to algebraic forms completes the proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L111-L131)

```lean
/-- If k ∈ K₀ on Y_m is block upper triangular at all chosen places, with block 0 equal to s ∈ 𝖦
above g, then k·ι_μ y = ∏_w ∏_{l≥1} μ_{l,w}(det k_{ll}) · ι_μ(s·y). -/
lemma Data.algFormRep_iota y k g (e : reduceFamily (D.levelPlaces ϑ).placeAt k = g) (h : ∀ x, (g
  x).1.BlockTriangular (blockNumber _)) (h' : ∀ x, (g (.inl x)).1.submatrix (BlockIndex.firstBlock
  _) (BlockIndex.firstBlock _) = (s x).1) : algFormRep _ _ k.1 (ι ϑ y) = (∏ x, ∏ l : Fin _, liftTame
  ϑ l _ ((g x).1.toSquareBlock (blockNumber _) l.succ).det) • ι ϑ (D.principalRep _ s y) := by
  erw [← Space.toAlgForm_formRep D.isHCParam_Y, ← map_smul]; apply congrArg
  have a := @isArrow_datumY _ D ϑ; generalize D.m = j at *
  induction' j with j ih
  simpa [prod_univ_zero] using! (apply_liftResidue_eq y k (funext (Units.ext <| (e ▸ h') ·))).symm
  have b x l : ((g x).1.toBlocks₁₁.toSquareBlock (blockNumber j) l).det = _ :=
    (det_submatrix_equiv_self · ((g x).1.toSquareBlock (blockNumber _) l.castSucc)) (.trans
    (.ofInjective _ (Sum.inl_injective.comp (by simp))) (.subtypeEquivRight (by simp! [eq_comm])))
  have t x : (g x).1.toBlocks₁₁.BlockTriangular (blockNumber j) := by tauto
  have d x := by simpa [prod_univ_castSucc, ← b, ← by simpa using (t x).det_fintype] using (h
      x).det_fintype
  have u x := left_ne_zero_of_mul (d x ▸ (g _).det_ne_zero)
  have e' := reduceFamily_liftResidue (.mkOfDetNeZero _ <| u ·)
  erw [LinearMap.map_smul, (a .refl).1.formRep_formLift, pairWeil_integrated_fin,
    thetaKernelY_omega_upsilonY _ _ e' e fun x ↦ (eq_inclMatrix_mul_iff .inl).2
    (·.rec (by simp) fun _ _ _ ↦ h _ (castSucc_lt_last _)),
    ih _ _ e' t h' (a <| Nat.lt_succ_of_lt ·)]
  simp [prod_univ_castSucc, *, MulChar.apply_eq_zero_iff, smul_comm (Nat.cast _), mul_smul]; rfl
```
