---
type: lemma
title: "Decomposition of the auxiliary datum into Weil translates of the level indicator"
status: draft
source:
  kind: note
depends_on: [grh_lift_fn_eq_residue_datum, grh_places_level_modulus, grh_pair_weil_mod_datum_kf, grh_mod_datum_vac_vector, grh_reduce_family_lift_residue, grh_modulus_residue_reduction, grh_splitting_char_u1_weights]
uses_definitions: [grh_aux_datum, grh_pair_theta_kernel, grh_mod_datum, grh_level_indicator, grh_vac_vector, lib_unitary_group_hermitian_adelic, grh_twist_lift, grh_res_det_datum, grh_vec_to_mat, grh_level_residue_at, grh_weil_data, grh_aux_pair_2, grh_name, grh_vacuum_datum, grh_pair_theta_ker, grh_pair_weil, grh_rank_twist, grh_kf, grh_reduce_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.upsilon_eq_sum"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "39-50"
  statement_hash: "94eb3207dc29"
  proof_hash: "257a8fb07457"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$ over $`E`$. Let $`n,n'`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`n`$ and $`n'`$. Write $`W`$ for the space of $`O`$, let $`V`$ be the standard definite Hermitian space on $`n'`$ with its standard adelic frame, and write $`u=u_O:n\hookrightarrow n'`$ for the injection of $`O`$. Let $`C`$ and $`T`$ be the chosen and twist index sets of $`O`$, with respective finite places $`w_c`$ and $`w_i`$. Write $`M=\prod_{c\in C}\mathfrak p_{w_c}`$ and $`Q=\prod_{i\in T}\mathfrak p_{w_i}`$, and let $`k_w`$ be the residue field at $`w`$.

Let $`\Upsilon_O`$ be the [auxiliary finite datum](../definitions/grh_aux_datum.md), viewed in $`\mathcal S(\mathrm{Hom}(W,V))`$. It is obtained by naming the vacuum at modulus $`M^2Q`$ with the following function of the residue matrices $`X_w`$: if $`X_{w_c}`$ is the inclusion matrix of $`u`$ for every $`c\in C`$, the value is $`\prod_{i\in T}\psi_{w_i}(\det X_{w_i}[u(n),n])`$, where the selected rows are indexed in the order given by $`u`$. In every other case the value is zero. Here $`\psi`$ is the tame character family of $`O`$.

Let $`\mathbf 1^{\mathrm{lev}}_O`$ be the [level indicator](../definitions/grh_level_indicator.md) on $`n'\times n`$ matrices over $`\mathcal O_E/(MQ)`$ of the following two conditions: the reduction at every $`w_c`$ is the inclusion matrix of $`u`$, and the square submatrix of the reduction at every $`w_i`$ obtained by selecting the rows via $`u`$ is the identity. Let $`v_0(x)=\exp(-\lVert x\rVert^2/2)`$ be the Gaussian vacuum in the real Fock model. For each $`A=(A_i)_{i\in T}\in\prod_{i\in T}\mathrm{GL}_{n}(k_{w_i})`$, let $`\widetilde s_A`$ be the [chosen integral lift of inverse twist matrices](../definitions/grh_twist_lift.md) in the standard finite lattice stabilizer for $`W`$. Its reductions are $`1`$ at the chosen places and $`A_i^{-1}`$ at the twist places. Let $`\omega_O`$ be the Weil representation of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$ of $`(W,V)`$ with the characters $`a,b`$ of $`O`$. Then the following identity holds in $`\mathcal S(\mathrm{Hom}(W,V))`$, with the three identity components understood through the adelic group coordinates:

```math
\Upsilon_O=
\sum_{A\in\prod_{i\in T}\mathrm{GL}_{n}(k_{w_i})}
\omega_O\bigl((1,\widetilde s_A),1\bigr)
\bigl(v_0\otimes\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ\bigr).
```

Here $`v_0\otimes\mathbf 1^{\mathrm{lev}}_O\otimes\varphi^\circ`$ is the [modulus datum](../definitions/grh_mod_datum.md) on $`\mathrm{Hom}(W,V)`$ with modulus $`MQ`$.

## Proof

Put $`H=\mathrm{Hom}(W,V)`$ and $`S=\{w_c:c\in C\}\cup\{w_i:i\in T\}`$. By the description of the [finite places of the level modulus](grh_places_level_modulus.md), the places dividing $`M^2Q`$ and $`MQ`$ are both exactly $`S`$. For a complex-valued function $`F`$ of a finite adelic $`n'\times n`$ matrix, set $`\mathcal V_S(F)=\mathcal N_S(F)\,\varphi^\circ_H`$, where $`\mathcal N_S`$ is the [naming map](../definitions/grh_name.md) and $`\varphi^\circ_H`$ the vacuum element of $`\mathcal S(H)`$, using the identification of such matrices with vectors indexed by $`n'\times n`$. The map $`\mathcal V_S`$ is complex-linear by linearity of $`\mathcal N_S`$ and of evaluation at the fixed vacuum. By the definitions of $`\Upsilon_O`$ and of the [vacuum datum](../definitions/grh_vacuum_datum.md), followed by [the modulus lift equals the local residue datum](grh_lift_fn_eq_residue_datum.md), the left side is $`\mathcal V_S(F_{\det})`$. Here $`F_{\det}`$ is zero on matrices with a nonintegral entry at a place of $`S`$, and on the other matrices it evaluates the determinant function in the statement, the [residue determinant function](../definitions/grh_res_det_datum.md) $`\Psi_O`$, on the family of residue matrices.

By the definition of the [theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md), $`\omega_O`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$. Apply the [action of integral finite adelic unitary elements on modulus data](grh_pair_weil_mod_datum_kf.md) with finite components $`\widetilde s_A`$ and the identity. If $`R_A`$ denotes the reduction of $`\widetilde s_A`$ modulo $`MQ`$, the resulting datum has the same Gaussian and has modular function $`Y\mapsto\mathbf 1^{\mathrm{lev}}_O(YR_A)`$, multiplied by $`b(\det_{\mathrm{fin}} \widetilde s_A)^{-1}`$. The factor $`a`$ evaluates to $`1`$ on the identity of the second group. The [rank twist](../definitions/grh_rank_twist.md) $`b=\mu\,\upsilon_{U(1)}^{\lfloor|n'|/2\rfloor}`$ of the character $`\mu`$ of $`O`$ has the same tame family $`\psi`$ as $`\mu`$ by [the rank-twist weight formula, part 5](grh_splitting_char_u1_weights.md), since $`O`$ supplies the weight of $`\mu`$ with tame part $`\psi`$ and $`n'`$ is finite. The combined family of chosen and twist places is injective because the places of $`O`$ are apart, and $`\psi`$ is trivial off its image; both are required of an auxiliary pair. Thus the tame character values on determinants of the standard lattice stabilizer express $`b(\det_{\mathrm{fin}} \widetilde s_A)`$ as the product of the residue character values on the determinants of the reductions of $`\widetilde s_A`$ at those places. By the [reduction of the chosen residue lift](grh_reduce_family_lift_residue.md), those reductions are $`1`$ at $`w_c`$ and $`A_i^{-1}`$ at $`w_i`$. Multiplicativity on units therefore gives

```math
b(\det_{\mathrm{fin}} \widetilde s_A)^{-1}=\prod_{i\in T}\psi_{w_i}(\det A_i).
```

Use the [modulus datum at the Gaussian vacuum](grh_mod_datum_vac_vector.md) to write the translated datum as this scalar times $`\mathcal V_S(F_A)`$, where $`F_A`$ is the adelic lift of $`Y\mapsto\mathbf 1^{\mathrm{lev}}_O(YR_A)`$. Each local residue map is a ring homomorphism and hence commutes with matrix multiplication. For each $`w\in S`$, the prime $`\mathfrak p_w`$ divides $`MQ`$, and every entry $`x`$ of $`\widetilde s_A`$ is an integral finite adele because the lift belongs to the standard lattice stabilizer. By [compatibility of modulus reduction with reduction at a finite place](grh_modulus_residue_reduction.md), the level residue map at $`w`$ sends $`x\bmod MQ`$ to the residue of the $`w`$-component of $`x`$. Applying this identity entrywise shows that the image of $`R_A`$ is the componentwise reduction of the chosen lift, hence is $`1`$ at $`w_c`$ and $`A_i^{-1}`$ at $`w_i`$. Consequently the modular function factors through the family of residue matrices and the identification of the modulus lift with the local residue datum gives its adelic lift explicitly. It is zero unless the matrix is integral entrywise at $`S`$. For an integral matrix, write $`X_w`$ for its residue at $`w`$ and $`B_i`$ for the square matrix with entries $`(B_i)_{pq}=(X_{w_i})_{u(p),q}`$ for $`p,q\in n`$. The chosen-place condition for $`F_A`$ is exactly that each $`X_{w_c}`$ be the inclusion matrix. At a twist place, selecting rows commutes with right multiplication, so the twist condition is $`B_iA_i^{-1}=1`$, or equivalently $`B_i=A_i`$.

By linearity of $`\mathcal V_S`$, it suffices to show the following equality of functions on finite adelic matrices:

```math
F_{\det}=\sum_A\left(\prod_{i\in T}\psi_{w_i}(\det A_i)\right)F_A.
```

At a matrix with a nonintegral entry at $`S`$, all the functions in this identity vanish. They also all vanish at an integral matrix that fails any chosen-place condition. Suppose the matrix is integral at $`S`$ and satisfies every chosen-place condition. If each $`B_i`$ is invertible, there is exactly one tuple $`A`$ with $`F_A=1`$, namely the tuple of the $`B_i`$ viewed as elements of their respective general linear groups. Its coefficient is the product defining $`F_{\det}`$. If some $`B_i`$ is singular, no tuple contributes to the sum. In that case $`\det B_i=0`$, and the corresponding multiplicative character has value zero at zero, so $`F_{\det}`$ also vanishes. The invertible case includes an empty twist family, for which there is one empty tuple with coefficient $`1`$. This proves the equality of functions and hence the identity of data.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L39-L50)

```lean
/-- The datum Υ of an auxiliary pair (W, V) is the sum, over A in ∏_{w∈Q} GL(k_w) of rank rk W,
of the datum `modDatum` of `AuxPair.levelIndicator` with Gaussian real part, moved by the point
`LevelPlaces.twistLift` A of U(W), a lift of A⁻¹. -/
lemma AuxPair.upsilon_eq_sum : ↑O.auxDatum = ∑ A,
  O.pairThetaKernel.ω ((1, (O.twistLift A).1), 1) (modDatum _ _ _ O.levelIndicator vacVector) := by
  simp_rw [← Prod.mk_one_one, ← (Kf ..).coe_one, auxDatum,
    liftFn_eq_residueDatum places_levelModulus, ← liftFn_eq_residueDatum
    (places_levelModulus (c := 1)), pairWeil_modDatum_Kf, modDatum_vacVector, places_levelModulus,
    ← _root_.smul_apply, ← _root_.sum_apply, ← map_smul, ← map_sum]; congr 3 with x
  simp [O.hasWeight.hasWeight_rankTwist.apply_det_eq_prod O.apart.1 O.tame_eq_one, levelIndicator,
    LevelPlaces.twistLift, resDetDatum, submatrix_mul (e₂ := id), ← inv_apply', (congrFun
    (reduceFamily_liftResidue ..) : ∀ _, Kf.reduceAt _ _ = _), mul_inv_eq_iff_eq_mul_of_invertible]
  by_cases z : ∀ i, IsUnit (((vecToMat x).map (levelResidueAt (.inr i))).submatrix O.incl id)
  choose A e using z; simp [← e, Units.val_inj, ← funext_iff, ite_and, inv_apply_eq_inv']
  grind [Finset.sum_eq_zero, prod_eq_zero_iff, apply_eq_zero_iff, isUnit_iff_isUnit_det]
```
