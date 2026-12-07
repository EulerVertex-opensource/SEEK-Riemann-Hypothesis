---
type: lemma
title: "Weil transformation law for the auxiliary datum"
status: draft
source:
  kind: note
depends_on: [grh_mod_datum_vac_vector, grh_pair_weil_mod_datum_kf, grh_upsilon_u1_det_of_mem_kf, grh_places_level_modulus]
uses_definitions: [grh_first_block_hom, grh_pair_theta_kernel, grh_aux_datum, grh_aux_level_char, grh_res_det_datum, grh_aux_pair_2, grh_aux_level, grh_level_modulus, grh_level_residue_at, grh_vacuum_datum, grh_mod_datum, grh_pair_theta_ker, grh_pair_weil, grh_rank_twist, grh_modulus_lift_fn, grh_name, grh_vec_to_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.pairWeil_upsilon"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "55-67"
  statement_hash: "dc7495e0e0bf"
  proof_hash: "0935b0aa441e"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with Weil data. Let $`n,n'`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`n`$ and $`n'`$. Write $`W`$ for the space of $`O`$, let $`V=I_{n'}`$ be the standard definite hermitian space, and write $`u=u_O\colon n\hookrightarrow n'`$ for the injection of $`O`$. Denote the chosen and twist place families by $`M`$ and $`Q`$, respectively. Their combined family is injective and contains no pair of conjugate places, including a place paired with itself. For a finite place $`w`$, write $`\kappa_w`$ for its residue field and $`\psi_w\colon\kappa_w\to\mathbb C`$ for the tame residue character of $`O`$, extended by zero at zero.

Let $`K_0(E,d)`$ denote the standard lattice stabilizer in the finite adelic unitary group on the index set $`d`$. Take $`k\in K_0(E,n)`$, $`k'\in K_0(E,n')`$, and $`j\in\bar K_O=\bar K_{S_O,u}`$, the [auxiliary residue level subgroup](../definitions/grh_aux_level.md) for the level places $`S_O`$ of $`O`$. Thus $`j`$ is a family of matrices in $`\mathrm{GL}_{n'}(\kappa_w)`$ indexed by the combined place family. At each chosen place $`j_w`$ fixes each coordinate vector in the image of $`u`$, and at each twist place $`j_w`$ preserves the span of the complementary coordinate vectors. Write $`j_{w,00}`$ for the submatrix of $`j_w`$ with both indices restricted along $`u`$. Suppose the residue reductions satisfy
```math
\overline{k'}_w=\begin{cases}
\mathrm{diag}_u(\overline{k}_w,1)\,j_w,& w\in M,\\
j_w,&w\in Q,
\end{cases}
```
where $`\mathrm{diag}_u`$ extends a matrix on $`n`$ by the identity on the complementary coordinates of $`n'`$. Let $`\Upsilon=\Upsilon_O`$ be the [auxiliary finite datum](../definitions/grh_aux_datum.md), viewed in the ambient Weil model $`\mathcal S(\mathrm{Hom}(W,V))`$, and let $`\omega_O`$ be the representation of the [theta kernel](../definitions/grh_pair_theta_kernel.md) $`\mathcal K_O`$. Then
```math
\omega_O\bigl((1,k),(1,k')\bigr)\Upsilon
=\left(\prod_{w\in M}\psi_w(\det\overline{k}_w)\right)^{-1}
\left(\prod_{w\in Q}\psi_w(\det j_{w,00})^{-1}\right)\Upsilon.
```
The two products run over the indices of the respective place families and are $`1`$ for empty families. The identities in $`(1,k)`$ and $`(1,k')`$ are the archimedean group identities.

## Proof

Set $`\mathfrak m=\mathfrak m_{S_O}(2)`$, the [level modulus](../definitions/grh_level_modulus.md), the product of the squared chosen prime ideals and the twist prime ideals. By the description of the [finite places of the level modulus](grh_places_level_modulus.md), the places dividing $`\mathfrak m`$ are those in the combined family. Write $`R=\mathcal O_E/\mathfrak m`$. For $`X\in\mathrm{Mat}_{n'\times n}(R)`$, let $`X_w`$ be its entrywise image in $`\kappa_w`$ under the [reduction from the level residue ring](../definitions/grh_level_residue_at.md) at $`w`$. Let $`C_w`$ be the $`n'\times n`$ inclusion matrix with column $`i`$ equal to the coordinate vector at $`u(i)`$, and write $`Y_w=X_w[u,\mathrm{id}_n]`$ for the matrix obtained by restricting the rows along $`u`$. The function on matrices over $`R`$ in the definition of $`\Upsilon_O`$ is
```math
\Psi(X)=\begin{cases}
\displaystyle\prod_{w\in Q}\psi_w(\det Y_w),& X_w=C_w\text{ for every }w\in M,\\
0,&\text{otherwise}.
\end{cases}
```
The definitions of $`\Upsilon_O`$ and of the [vacuum datum](../definitions/grh_vacuum_datum.md) $`\Psi\otimes\varphi^\circ`$, together with the [modulus datum at the Gaussian vacuum](grh_mod_datum_vac_vector.md), identify $`\Upsilon`$ with the [modulus datum](../definitions/grh_mod_datum.md) $`v_{\mathrm{vac}}\otimes\Psi\otimes\varphi^\circ`$ on $`\mathrm{Hom}(W,V)`$ with modulus $`\mathfrak m`$, for the archimedean Gaussian vacuum $`v_{\mathrm{vac}}`$.

The representation in the [theta kernel for a pair of adelic unitary groups](../definitions/grh_pair_theta_ker.md) is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) $`\omega_{a,b}`$. Its two characters here are $`a=\upsilon_{U(1)}^{r_-}`$, where $`r_-`$ counts the negative signs of $`W`$, and the [rank twist](../definitions/grh_rank_twist.md) $`b=\mu\,\upsilon_{U(1)}^{\lfloor |n'|/2\rfloor}`$ of the character $`\mu`$ of $`O`$. Let $`A`$ and $`B`$ be the reductions modulo $`\mathfrak m`$ of $`k'`$ and $`k`$, respectively. By the [action of integral finite adelic unitary elements on modulus data](grh_pair_weil_mod_datum_kf.md), the transformed vector is the modular datum with the same vacuum and defining function $`\Psi'(X)=\Psi(A^{-1}XB)`$, multiplied by $`a(\det(1,k'))b(\det(1,k))^{-1}`$. Here the determinants are adelic norm-one determinants. The first character value is $`1`$, since $`k'`$ is integral and $`\upsilon_{U(1)}`$ [is trivial on determinants of integral finite unitary elements](grh_upsilon_u1_det_of_mem_kf.md). The rank twist has the same tame part $`\psi`$ as $`\mu`$. Since the combined place family is injective and $`\psi`$ is trivial off that family, the tame character values on determinants of the standard lattice stabilizer evaluate the second character value. With $`B_w=\overline{k}_w`$, set
```math
P_M=\prod_{w\in M}\psi_w(\det B_w),\qquad
P_Q=\prod_{w\in Q}\psi_w(\det B_w).
```
The prefactor is $`(P_MP_Q)^{-1}`$. Each factor in these products is nonzero because $`B_w`$ is invertible and a multiplicative character takes units to units.

By the compatibility of modulus reduction with reduction at a finite place and preservation of multiplication and inverses under reduction, the residue matrix used in $`\Psi'(X)`$ at $`w`$ is $`A_w^{-1}X_wB_w`$, where $`A_w=\overline{k'}_w`$. At a chosen place the reduction hypothesis gives $`A_w=\mathrm{diag}_u(B_w,1)j_w`$. The stabilizer condition gives $`j_wC_w=C_w`$ by the description of the stabilizer of a matrix's indexed column family, and the extended matrix intertwines the coordinate inclusion, so $`\mathrm{diag}_u(B_w,1)C_w=C_wB_w`$. Consequently $`A_wC_w=C_wB_w`$. Multiplying the equality $`A_w^{-1}X_wB_w=C_w`$ on the left by $`A_w`$ and on the right by $`B_w^{-1}`$ therefore gives the equivalent condition $`X_w=C_w`$. Thus $`\Psi`$ and $`\Psi'`$ have the same chosen-place test, and both vanish whenever it fails.

At a twist place $`A_w=j_w`$. Put $`D_w=j_{w,00}`$. Both $`j_w`$ and its inverse preserve the complementary coordinate subspace, so $`D_w`$ is the invertible matrix induced by $`j_w`$ on the quotient by that subspace. The corresponding block of $`j_w^{-1}`$ is $`D_w^{-1}`$. The block multiplication identity for a submatrix of a product with a range-parabolic left factor, applied to $`j_w^{-1}`$ now gives
```math
(j_w^{-1}X_wB_w)[u,\mathrm{id}_n]=D_w^{-1}Y_wB_w.
```
Taking determinants and applying multiplicativity of $`\psi_w`$ gives
```math
\psi_w\bigl(\det(D_w^{-1}Y_wB_w)\bigr)
=\psi_w(\det D_w)^{-1}\,\psi_w(\det B_w)\,\psi_w(\det Y_w).
```
The inverse on the right is valid because $`\det D_w`$ is a unit. The identity also holds when $`Y_w`$ is singular, since then the determinant on the left is zero and both sides vanish. By the definition of the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$, its value at $`j`$ is $`\prod_{w\in Q}\psi_w(\det D_w)^{-1}`$. Multiplying the local identities and using the chosen-place test gives $`\Psi'=P_Q\,\bar\chi_O(j)\,\Psi`$ as functions on matrices over $`R`$.

For the fixed vacuum, the modular datum is complex-linear in its defining function. Indeed, [the modulus datum at the Gaussian vacuum](./grh_mod_datum_vac_vector.md) expresses it as the composition of the linear [inflation of residue functions](../definitions/grh_modulus_lift_fn.md) $`\mathrm{infl}_{\mathfrak m}`$, the linear [naming map](../definitions/grh_name.md) $`\mathcal N`$, and evaluation at the vacuum, with precomposition by the [matrix of a function on index pairs](../definitions/grh_vec_to_mat.md) $`\mathrm{vec}^{-1}`$ to pass from matrix to vector coordinates. The transformed vector therefore has total scalar $`(P_MP_Q)^{-1}P_Q\,\bar\chi_O(j)`$. Since $`P_Q\ne 0`$, cancellation gives $`P_M^{-1}\bar\chi_O(j)`$, as claimed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L55-L67)

```lean
/-- Let k, k' lie in K₀ for W, V, with k' reducing to diag(k, 1) at M, 1 at Q, times j in
`auxLevel` (first block 1 at M). Then (k, k') multiplies Υ by ∏_M ψ_w(det k)⁻¹ ∏_Q ψ_w(det
j₀₀)⁻¹. -/
lemma AuxPair.pairWeil_upsilon k k' j (h : reduceFamily _ k' = firstBlockHom _ O.incl
  (reduceFamily O.chosenPlace k) * j.1) : O.pairThetaKernel.ω (k, k') O.auxDatum.1 =
  ((∏ i, O.ψ _ (reduceFamily O.chosenPlace k i).1.det)⁻¹ * O.auxLevelChar j) • O.auxDatum := by
  simp_rw [auxDatum, ← modDatum_vacVector, pairWeil_modDatum_Kf, modDatum_vacVector, ← map_inv _ k',
    ← _root_.smul_apply, ← map_smul]
  erw [map_inv _ j⁻¹]; congr 3 with
  simp [inv_apply_eq_inv', submatrix_mul_of_mem_rangeParabolic _ (inv_mem (j.2 (.inr _) ⟨⟩)),
    resDetDatum, firstBlockHom, -coe_units_inv, ↓reductionK₀_map_modulusResidue,
    submatrix_mul (e₂ := id), ↓Matrix.map_mul, by simpa [reduceFamily, funext_iff] using h,
    auxLevelChar, O.hasWeight.hasWeight_rankTwist.apply_det_eq_prod O.apart.1 O.tame_eq_one]
  congr! 1; simp [inv_mul_eq_iff_eq_mul_of_invertible, mem_stabilizer_col_iff.1 (j.2 (.inl _) ⟨⟩)]
  congr! 1; erw [extendGL_mul_inclMatrix, Matrix.mul_left_inj_of_invertible]
  simp [field, prod_eq_zero_iff, apply_eq_zero_iff]; tauto
```
