---
type: lemma
title: "Uniqueness of primitive labels on $Y_0$"
status: draft
source:
  kind: note
depends_on: [grh_occurring_labels_subsingleton, grh_iota_at_level_injective, grh_exists_is_spherical_with_iota, grh_alg_form_rep_iota, grh_reduce_family_at_split, grh_omega_zpow_ne_one, grh_omega_zpow_mul_pow_eq_one, grh_block_number_eq_zero]
uses_definitions: [grh_data_2, grh_has_rigid_labels, grh_space_y, grh_m_fold_twist, grh_data_chosen, grh_parameters_2, grh_row_index, grh_signs_y, grh_principal_forms, grh_param_w, grh_hecke_operator, grh_principal_rep, grh_is_primitive_label, grh_iota_at_level, grh_last_res_level, grh_last_level_char, grh_columns_y, grh_last_entry, grh_block_number, grh_lift_tame, grh_has_parahoric_type, grh_is_chosen, grh_data_iota, grh_data_level_places, grh_data_y, grh_first_block, grh_hecke_poly_op, grh_inst_one_twist, grh_space_is_std, grh_tame_char_pow]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasRigidLabels_spaceY_zero"
  module: "New.Trace.LabelRigidity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/LabelRigidity.lean"
  lines: "42-53"
  statement_hash: "d34204b3c68d"
  proof_hash: "dc0f1bd60a18"
---

## Statement

Let $`P`$ be any parameter record and $`D`$ any admissible datum for $`P`$. Write $`E=E_D`$, $`R=I_{Y_0}`$, $`r=|R|`$, and $`Y_0=Y^{(D)}(0)`$ with its chosen adelic frame and signs $`\epsilon_{Y_{\bullet}}(0)`$. Let $`A=\mathcal F_D(Y_0)`$ be the complex space of forms of parameter $`l_W/2`$ fixed by the principal level at the chosen places above $`g_0,g_1`$.

For each function $`p:\Sigma_f(E)\times\mathbb N\to\mathbb C`$, let $`A_p`$ be the simultaneous eigenspace in $`A`$ on which the Hecke operator $`T_{u,j}`$ acts by $`p(u,j)`$ for every finite place $`u`$ and every $`j\in\mathbb N`$. This operator is zero unless $`u`$ is split and both $`u`$ and its conjugate lie outside the chosen places. For every chosen-place index $`x=(i,w)`$, where $`i\in\{0,1\}`$ and the prime ideal $`w`$ contains both $`g_i`$ and the image of $`\overline{\pi_G}`$, write $`k_w`$ for the residue field at $`w`$. For $`c\in k_w[T]`$, let $`E_{x,c}`$ be the action on $`A`$ of the label idempotent $`e_c`$ for the row index set $`R`$ and polynomial $`c`$, through the $`x`$-factor of $`\rho_D^{\mathrm{pr}}(Y_0)`$. Then the set

```math
\bigl\{c\in k_w[T]:\mathrm{is\,primitive\,label}(r,c)\ \text{and}\ \exists y\in A_p,\ E_{x,c}y\ne0\bigr\}
```

has at most one element.

## Proof

Fix $`p`$ and $`x=(i,w)`$. Put $`m=m_D`$, $`n=I_{Y,D}(m)`$, and $`V=Y_0`$. The chosen frame of $`V`$ gives the identity form at the finite places and the prescribed signs at the infinite places ([Definition A.429](../definitions/grh_space_y.md)). At stage $`m`$, the signs are all $`+1`$ and the adelic point is the identity, so the terminal space is standard definite ([Definition A.234](../definitions/grh_space_is_std.md)). Let $`v\colon R\hookrightarrow n`$ be the first-block embedding ([Embedding of the first block into an iterated disjoint union](../definitions/grh_first_block.md)). The index of the middle basis vector $`z`$ belongs to $`R=I_{Y,D}(0)`$ by [Definition A.311](../definitions/grh_row_index.md). Hence $`v(z)\in n`$, so $`n`$ is nonempty.

Take the [trivial twist](../definitions/grh_inst_one_twist.md) and write $`\mathbf 1`$ for its underlying tame character. Its modulus is $`Q=\varnothing`$, so the condition for an $`m`$-fold twist holds vacuously. Thus $`L=\iota^{\mathrm{lev}}(\mathbf 1)`$ is injective by [Injectivity of the theta-lift chain at principal level](grh_iota_at_level_injective.md). By [Definition A.338](../definitions/grh_iota_at_level.md), $`L`$ is complex linear on $`A`$ and has target weight $`(\kappa_Y,e_D^{\mathrm{det}}(m))=(c_Y,e_m)`$, the column multiplicities and determinant exponent of the terminal weight on $`n`$ ([Definition A.337](../definitions/grh_data_iota.md)). The level datum $`\mathsf P_{\mathbf 1}`$ has only chosen indices. The [final residue-level subgroup](../definitions/grh_last_res_level.md) is therefore $`J=L_{\mathbf 1}=\{1\}`$, and the last-level character is trivial because every diagonal block at its sole argument is an identity matrix. The lift target is the space of algebraic forms of this weight on which the inverse image of $`J`$ under reduction acts by the pullback of that character. This is the target required by the uniqueness criterion. Write $`f_y`$ for the underlying smooth function of $`L(y)`$, which is also the underlying function of $`\iota_{\mathbf 1}(y)`$.

The finite places dividing $`\overline{\pi_G}`$ are precisely the underlying places of the two indexed chosen families ([Projection from indexed chosen places to finite places](../definitions/grh_data_chosen.md)). Indeed, by the norm identity in [Definition A.373](../definitions/grh_data_2.md), a prime ideal containing $`\overline{\pi_G}`$ contains $`g_0g_1`$ and hence one of the $`g_i`$. Conversely, the definition of a chosen index requires its prime ideal to contain $`\overline{\pi_G}`$. Thus the off-level locus in [A common spherical Hecke family for the trivial-twist theta lift](grh_exists_is_spherical_with_iota.md) agrees with that in the uniqueness criterion. The principal-form Hecke operators are the same, so $`A_p`$ is the simultaneous eigenspace in the common spherical-family result. That result supplies one family $`F`$ for all $`y\in A_p`$. For every split $`u`$ with $`u`$ and $`\bar u`$ off the chosen level, $`f_y`$ is fixed by the part of the standard lattice stabilizer supported at $`\{u,\bar u\}`$. For each $`z\in\mathbb C`$, evaluating the [Hecke polynomial as an operator at a split finite place](../definitions/grh_hecke_poly_op.md) gives the eigenvalue identity

```math
\sum_{j=0}^{|n|}(-z)^j q_u^{\binom{j}{2}}T^{\mathrm{reg}}_{u,j}f_y
=F(u)(z)f_y,
```

where $`q_u=|k_u|`$ and $`T^{\mathrm{reg}}_{u,j}`$ is the split Hecke operator on the ambient right regular representation.

Use the numbering $`b=\mathrm{blk}_m`$ ([Block number in an iterated disjoint union](../definitions/grh_block_number.md)) of the iterated disjoint union of $`R`$ with $`m`$ copies of the index set of size $`t_{\mathrm{aux},D}`$ from [Definition A.313](../definitions/grh_data_y.md). By induction, block $`0`$ is $`v(R)`$. At stage zero, the first-block embedding is the identity and the numbering is constantly zero. At each successor stage, the left inclusion preserves the old block numbers and carries the old first-block image to the new one by the recursive definition of the first-block embedding. The new right summand has strictly positive block number. Take $`\psi`$ to be the trivial character of $`k_w^\times`$, extended by zero at $`0`$, and put $`\chi_\ell=\omega_w^{\ell+1}`$ for $`0\le\ell<m`$. Since the tame part of $`\mathbf 1`$ is trivial, the lift character at $`w`$ on block $`\ell+1`$ is exactly $`\chi_\ell`$ (Tame residue-field characters of the $`(j+1)`$st lift [↗](../definitions/grh_lift_tame.md)).

Now take $`y\in A`$ and $`k\in\mathrm{GL}_n(\mathcal O_w)`$ with block upper triangular reduction $`B`$. The diagonal blocks of $`B`$ are invertible because the product of their determinants is $`\det B\ne0`$. Let $`a\in\mathrm{GL}_R(k_w)`$ be its block $`0`$ in the coordinates of $`v`$. Write $`s_x(a)\in\mathsf G`$ for the tuple with entry $`a`$ at $`x`$ and identities elsewhere, and let $`\rho=\rho_D^{\mathrm{pr}}(Y_0)`$. The level-place family is injective and each of its places is distinct from the conjugate of every place in the family ([Level places attached to admissible data and a tame character](../definitions/grh_data_level_places.md)). In particular, $`w\ne\bar w`$. By [Reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md), the split insertion $`\iota_w^{\mathrm{spl}}(k)`$ is integral and reduces to $`B`$ at $`x`$ and to the identity at every other index. Each component is block upper triangular, and its first block is the corresponding component of $`s_x(a)`$. Thus Block upper triangular action on the lifted algebraic form $`\iota(y)`$ [↗](grh_alg_form_rep_iota.md) applies. Every determinant factor away from $`x`$ is evaluated at $`1`$, and at $`x`$ the factors evaluate the characters on the determinants of the diagonal blocks $`B_{\ell+1,\ell+1}`$. Since $`\psi(\det a)=1`$, the formula on the underlying functions is

```math
\rho_{\mathrm{reg}}\bigl(\iota_w^{\mathrm{spl}}(k)\bigr)f_y
=\left(\prod_{\ell=0}^{m-1}\chi_\ell\bigl(\det B_{\ell+1,\ell+1}\bigr)\right)
\psi(\det a)\,f_{\rho(s_x(a))y}.
```

This is the required parahoric identity.

Finally, put $`M=M_\omega(s_D)`$. The trivial character satisfies $`\psi^M=1`$. Applying [The modulus power of an integer twist at a finite place](grh_omega_zpow_mul_pow_eq_one.md) with trivial tame part and integer exponent $`\ell+1`$ gives $`\chi_\ell^M=1`$. If $`\chi_{\ell_1}=\chi_{\ell_2}`$, their quotient on $`k_w^\times`$ gives the character identity $`\omega_w^{\ell_1-\ell_2}=1`$. For distinct indices, $`0<|\ell_1-\ell_2|\le m-1\le 8m`$. Since $`w`$ is chosen, [Small nonzero powers of residue characters detect the chosen places](grh_omega_zpow_ne_one.md) gives a contradiction. Thus the block characters are pairwise distinct.

By [Uniqueness of the occurring primitive label at a chosen place](grh_occurring_labels_subsingleton.md), $`\mathrm{Lab}_x(Y_0,p)`$ has at most one element. This is the stated set, as in the description of occurring labels in [Definition A.454](../definitions/grh_has_rigid_labels.md). The eigenspace is $`A_p`$, the primitive predicate gives exactly the polynomial and root-order conditions, and the action through the $`x`$-factor is the linear extension of $`\rho\circ s_x`$ applied to $`e_c`$. Since $`p`$ and $`x`$ were arbitrary, the assertion follows.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/LabelRigidity.lean#L42-L53)

```lean
/-- Y₀ satisfies `Data.HasRigidLabels`: for each eigensystem p and chosen place above g, the
idempotent e_c kills the p-part for all but at most one primitive label c of degree r. -/
lemma Data.hasRigidLabels_spaceY_zero {P} (D : Data P) : D.HasRigidLabels (D.spaceY 0) :=
  fun p x ↦ by
  refine D.occurringLabels_subsingleton _ (D.iotaAtLevel_injective 1) (D.exists_isSphericalWith_iota
    p).choose_spec x _ 1 (fun y ↦ ⟨blockNumber_eq_zero _, fun k g h e ↦ congr($(D.algFormRep_iota _
    _ y _ _ (reduceFamily_atSplit (.inl x) k) (Sum.rec ?_ (by simp)) ?_).1).trans
    (by rw [Finset.prod_eq_single (.inl x)] <;> simp_all [-Finset.prod_mul_distrib,
    Matrix.toSquareBlock, Matrix.toSquareBlockProp, -Matrix.GeneralLinearGroup.val_det_apply];
        rfl)⟩) (fun a b h ↦ by_contra fun e ↦ ((D.omega_zpow_ne_one (a - b)) _).2 x.2.2.1 ?_)
    (by simp) fun _ ↦ D.omega_zpow_mul_pow_eq_one _ (one_pow _)
  iterate 2 exact (by cases eq_or_ne · x <;> aesop)
  simp_all [TameChar.pow, (1 : D.MFoldTwist).1.ψ_eq_one x.2.1 nofun, chosen, sub_eq_add_neg,
    zpow_add]
```
