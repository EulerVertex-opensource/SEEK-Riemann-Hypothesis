---
type: lemma
title: "Existence of a Galois row serving all tame twists of an auxiliary pair"
status: draft
source:
  kind: note
depends_on: [grh_is_central_proj_e0, grh_is_apt_aux_pair, grh_exists_row_for_all_twists, grh_card_row_index, grh_exists_is_hc_param_of_has_gap, grh_has_gap_grid_param, grh_to_alg_form_form_rep, grh_is_eigenform_of_has_hecke_poly_at, grh_max_compact_at_le_level_of, grh_spherical_compat_std, grh_is_labelled_column_of_has_product_label, grh_has_parahoric_type_has_product_label, grh_apply_lift_residue_eq, grh_reduce_family_at_split, grh_r_odd, grh_is_row_type_aux_pair, grh_diagram_weight_apply, grh_decr_position_param_w, grh_tendsto_charpoly_coeff, grh_coeff_hecke_poly, grh_eq_hc_parameter, grh_has_gap_signs_y_param_w, grh_is_primitive_root_zeta, grh_is_std_signed_space, grh_principal_forms_finite_dim, grh_gap_inst_weil_data_e, grh_q_eq_g, grh_is_chosen_star_iff, grh_tendsto_most_frobenii_at, grh_pi_tensor_elem_apply_eq_zero, grh_map_hecke_split, grh_mem_level_space]
uses_definitions: [grh_good_forms, grh_space_w, grh_lift_index, grh_has_row, grh_aux_pair, grh_to_hc_param, grh_row_index, grh_param_w, grh_chosen_level, grh_good_tuple_families, grh_data_e0, grh_rank_diff, grh_cm_sign, grh_signs_y, grh_data_h, grh_alg_form, grh_to_alg_form, grh_hecke_operator, grh_jumps, grh_data_basis_vec, grh_hc_parameter, grh_parameters_2, grh_data_2, grh_is_row_2, grh_data_tame_char, grh_form_v, grh_normalised_rep, grh_chi_one_inv, grh_inv_avatar, grh_principal_rep, grh_has_hecke_poly_at, grh_is_apt, grh_has_parahoric_type, grh_is_labelled_column, grh_most_frobenii_at, grh_row_parameter, grh_eigen_part, grh_pos_rank, grh_signs_w, grh_signed_space, grh_formalization_conventions, grh_parameters_n1, grh_hecke_split, grh_data_chosen, grh_attached, grh_data_k, grh_data_y, grh_hecke_gl, grh_inst_one_twist, grh_is_frob_2, grh_space_is_std, grh_stably_unram, grh_right_regular, grh_res_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_hasRow_auxPair"
  module: "New.Selmer.RowsExist"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RowsExist.lean"
  lines: "61-89"
  statement_hash: "952d6781e0fb"
  proof_hash: "1976f8fbe6e2"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record over $`P`$. Write $`E=E_D`$, $`m=m_D`$, $`r=r_D`$, $`t=t_{\mathrm{aux},D}`$, and $`I=I_{Y_0}`$ for the basis index set of the initial row Hermitian space $`Y_0`$ of $`D`$. Let $`\ell`$ be a prime and fix a ring isomorphism $`\iota\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$. Let $`p\colon\Sigma_f(E)\times\mathbb N\to\mathbb C`$. Suppose there is a nonzero form on $`W_m=W^{(D)}(m)`$ of doubled parameter $`l_W`$ and principal level at the chosen places that lies in the image of the good idempotent $`{e^{\mathrm{good}}}_0`$ and on which every $`T_{w,a}`$ acts by $`p(w,a)`$. The eigenvalue condition runs over every finite place $`w`$ and every $`a\in\mathbb N`$. The operator is zero when $`w`$ is outside the split off-level locus.

For each natural number $`j`$ with $`1\le j\le m`$, put $`O_j=O_D(\mathbf 1,j)`$, where $`\mathbf 1`$ is the trivial tame character with empty twist set. Then there exists a group homomorphism

```math
T\colon\mathrm{Gal}(\Omega/E)\longrightarrow \mathrm{GL}_I(\overline{\mathbb Q}_\ell)
```

satisfying $`\mathrm{has\,row}(O_j,(w,a)\mapsto p(w,a),T)`$ with respect to $`\iota`$. Here $`\Omega`$ is the fixed algebraic closure of $`\mathbb Q`$ containing the chosen image of $`E`$. Explicitly, there is a family $`J_T`$ of integer multisets indexed by complex embeddings of $`E`$ for which $`\mathrm{is\,row}(D,t,J_T,T)`$ holds. Moreover, for every $`\vartheta\in \mathrm{Tame}(D)`$, every auxiliary pair $`V`$ on the index types $`I`$ and $`I\sqcup\{0,\ldots,t-1\}`$ with $`\mu_V=\mu_{O_j}\,\vartheta_{\mathrm{aut}}`$ (where $`\mu_V`$ and $`\mu_{O_j}`$ are the characters of the respective auxiliary pairs and $`\vartheta_{\mathrm{aut}}`$ is the underlying automorphic character of $`\vartheta`$), every $`y\in \mathcal F_V`$ lifting $`(w,a)\mapsto p(w,a)`$, every polynomial system $`H\colon\Sigma_f(E)\to\mathbb C[X]`$ for which $`y`$ is an eigenform, and every representation $`S`$ on the larger index type attached to $`H`$ via the identity of $`\mathrm{Gal}(\Omega/E)`$, one has, for every $`g\in\mathrm{Gal}(\Omega/E)`$,

```math
\mathrm{tr}\bigl(S^{\mathrm{norm}}_V(g)\bigr)
=\psi_{\vartheta,\iota}(g)\mathrm{tr}(T(g))
+\sum_{e=0}^{\Delta_V-1}\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}(g)^e.
```

The normalization $`S^{\mathrm{norm}}_V`$ is the twist of $`S`$ by $`\chi_{V,\ell}^{-1}`$, $`\Delta_V`$ is the rank difference of $`V`$, $`\psi_{\vartheta,\iota}`$ is the $`\ell`$-adic avatar of the base change of $`\vartheta^{-1}`$, and $`\chi_{\ell,\overline{\mathbb Q}_\ell}^{-1}`$ is the inverse $`\ell`$-adic cyclotomic character. The same $`T`$ works for all the choices in this trace identity.

## Proof

Choose a nonzero $`p`$-eigenvector $`z`$ in the good subspace of the principal-level forms on $`W_m`$. Let $`K`$ be the principal level at the chosen places, so $`K`$ fixes $`z`$. Write $`G=\mathrm{Gal}(\Omega/E)`$. The initial basis index set $`I=I_{Y_0}`$ has cardinality $`r`$ by [Lemma A.312](grh_card_row_index.md), and its chosen numbering is $`\beta\colon I\to\{0,\ldots,r-1\}`$ ([Definitions A.313](../definitions/grh_data_y.md) and [A.314](../definitions/grh_param_w.md)). The rank $`r`$ is odd and hence positive by The parameter $`r`$ of admissible data is odd [↗](grh_r_odd.md).

Put $`k=\max\{r+1-m,0\}`$ and $`p_m=\max\{k+m-1,0\}`$ as in [Definitions A.353](../definitions/grh_data_k.md) and [A.430](../definitions/grh_space_w.md). Since $`k\ge r+1-m`$, we have $`p_m\ge r`$. Every $`\beta(i)`$ is below $`p_m`$, so all signs of $`W_m`$ are $`+1`$, and its Gram matrix and adelic frame are the identity. At each infinite place $`v`$, the decreasing position of $`l_W(v,i)=2l^{\mathrm{row}}(v,\beta(i))`$ is $`\beta(i)`$ by [Decreasing position of the doubled row parameter](grh_decr_position_param_w.md), so equal values have equal indices. The quantity $`l_W(v,i)+r-1`$ is even. The gap requirement for opposite signs is vacuous, and there are finitely many infinite places. Applying [Realization of integer vectors with a gap as doubled Harish–Chandra parameters](grh_exists_is_hc_param_of_has_gap.md) gives a weight $`(\kappa,e)`$ with doubled parameter $`l_W`$.

By [The chosen cyclotomic element is a primitive root of unity](grh_is_primitive_root_zeta.md), the chosen root of unity in $`E`$ has order $`N_1=N_0\,3^{\lfloor\log_3(s_D)\rfloor+5}2^{s_D}`$, where the exponent of $`3`$ is $`5`$ when $`s_D=0`$ ([Definition A.365](../definitions/grh_parameters_n1.md)). Since $`18480\mid N_0`$ by [Definition A.363](../definitions/grh_parameters_2.md) and $`3\cdot18480=11\cdot5040`$, we have $`5040\mid N_1`$. Raising the chosen root to the power $`N_1/5040`$ gives an element of order $`5040`$, so $`E`$ is stably unramified ([Definition A.111](../definitions/grh_stably_unram.md)). The positive signs and identity frame make $`W_m`$ standard by [Definition A.234](../definitions/grh_space_is_std.md). Let $`L`$ be the linear isomorphism to algebraic forms of weight $`(\kappa,e)`$ followed by inclusion into the ambient function space. The map $`L`$ is injective and intertwines finite adelic right translation by [The isomorphism to algebraic forms intertwines finite adelic right translation](grh_to_alg_form_form_rep.md). Thus $`f=Lz`$ is nonzero and fixed by $`K`$.

Write $`w_i`$ for the chosen places, $`k_i`$ for their residue fields, and $`G_i=\mathrm{GL}_I(k_i)`$. The map $`i\mapsto w_i`$ is injective within each level-prime family by [Projection from indexed chosen places to finite places](../definitions/grh_data_chosen.md). Across the two families the residue norms are the distinct primes $`g_0`$ and $`g_1`$, by [Absolute norm of a finite place above a designated prime](grh_q_eq_g.md) and [Definition A.373](../definitions/grh_data_2.md). A chosen place in the $`k`$th family lies above $`g_k`$, so its conjugate is unchosen by [Complex conjugation interchanges chosen and unchosen places above each distinguished prime](grh_is_chosen_star_iff.md). The conjugate also lies above $`g_k`$, hence belongs to neither chosen family. In particular, each $`w_i`$ is split.

Let $`\pi_i`$ be the residue action of the $`i`$th factor on principal-level forms, extended linearly to $`\mathbb C[G_i]`$. The good idempotent acts as the identity on its image by [Lemma A.403](grh_is_central_proj_e0.md). It is the sum of the tensor idempotents over the good families, so some good family $`c`$ has $`e^\otimes(c)z\ne0`$. The tensor factors as the tensor with $`e_{c_i}`$ in slot $`i`$ and identity elsewhere times the tensor with identity in slot $`i`$ and the original factors elsewhere. The two factors commute, so $`\pi_i(e_{c_i})z\ne0`$ for every $`i`$, as in [Lemma A.43](grh_pi_tensor_elem_apply_eq_zero.md).

For $`q_w=|k_w|`$, set

```math
Q_w(X)=\sum_{a=0}^{r}(-1)^a q_w^{\binom{a}{2}}p(w,a)X^{r-a}.
```

At each finite place $`w`$ with $`w,\bar w`$ outside the chosen places, the local integral subgroup supported at $`\{w,\bar w\}`$ is contained in $`K`$ by [Inclusion of the local integral subgroup away from the level places and their conjugates](grh_max_compact_at_le_level_of.md), so $`f`$ is spherical there. If $`w`$ is also split, the split Hecke sum restricts to $`T_{w,a}`$ on principal-level forms by [Hecke operator at a split place away from the level](../definitions/grh_hecke_operator.md). Equivariance gives $`T_{w,a}f=p(w,a)f`$ for $`0\le a\le r`$. The participating cosets correspond to lattices between $`\varpi_w\mathcal O_{E,w}^I`$ and $`\mathcal O_{E,w}^I`$ by [Local Hecke operator for the general linear group](../definitions/grh_hecke_gl.md), so the sum is finite and the colength of each lattice is at most $`r`$. For $`a>r`$ the sum is empty, and $`T_{w,a}z=p(w,a)z=0`$ forces $`p(w,a)=0`$. Thus $`f`$ has Hecke polynomial $`Q_w`$ at every split off-level place. By [Hecke polynomials at split places off the level imply the eigenform property](grh_is_eigenform_of_has_hecke_poly_at.md), $`f`$ is an eigenform for $`Q`$. Since $`I`$ is nonempty and $`E=E(P,s_D)`$ carries [Weil data](grh_gap_inst_weil_data_e.md), [Spherical local–global compatibility for Galois representations of definite unitary groups in every positive rank](grh_spherical_compat_std.md) supplies $`R\colon G\to\mathrm{GL}_I(\overline{\mathbb Q}_\ell)`$ attached to $`Q`$ via the identity.

Fix $`j`$ with $`1\le j\le m`$ and put $`O=O_j`$. Its chosen places are the $`w_i`$. The [trivial twist](../definitions/grh_inst_one_twist.md) has empty twist set, and the good family $`c`$ satisfies $`\mathrm{is\,apt}(O,c,\mathbf 1)`$ by [Lemma A.547](grh_is_apt_aux_pair.md). For $`x\in G_i`$, set $`F_i(x)=L(\pi_i(x)z)`$. If $`\gamma\in\mathrm{GL}_I(\mathcal O_{E,w_i})`$ reduces to $`x`$, its split adelic insertion reduces to $`x`$ at slot $`i`$ and to the identity at every other chosen slot by [Reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md). It therefore acts on $`z`$ just as the lift defining $`\pi_i(x)`$, by [A residue lift has the same action as any element with the same reduction](grh_apply_lift_residue_eq.md). By equivariance,

```math
\rho_{\mathrm{reg}}\bigl(\iota^{\mathrm{spl}}_{w_i}(\gamma)\bigr)f=F_i(x),
```

where $`\rho_{\mathrm{reg}}`$ is right translation and $`\iota^{\mathrm{spl}}_{w_i}`$ is the split-place embedding. This gives parahoric type for the identity embedding of $`I`$, block zero on all of $`I`$, the trivial character on that block, and no other blocks. We can apply [Parahoric type implies product label](grh_has_parahoric_type_has_product_label.md) because $`L`$ is injective and $`\pi_i(e_{c_i})z\ne0`$. The resulting polynomial is $`c_i`$ because the name of the trivial character is $`1`$. Apply [Labelled columns from eigenforms with product labels](grh_is_labelled_column_of_has_product_label.md) with $`c`$ as both the apt family and the product-label family, no extra blocks, and level $`\varnothing`$. The required sphericality away from the chosen places and their conjugates was established above. The output labels are $`c_i(X-1)^{r-r}=c_i`$, so $`R`$ is a labelled column for $`O`$ of parameter $`r`$, level $`\varnothing`$, and jumps $`J=J_{(\kappa,e),r}`$.

For a Frobenius datum $`x=(w_x,A,s_x)`$, the inverse $`s_x^{-1}`$ acts on the residue field at $`A`$ by $`q_{w_x}`$-power Frobenius ([Definition A.203](../definitions/grh_is_frob_2.md)). Write $`F=\mathcal F^{\mathrm{Frob}}(E)`$ for the filter of most Frobenius data and $`F_g`$ for its infimum with the pullback of the neighbourhood filter of $`g`$ along $`x\mapsto s_x`$. This is the filter $`\mathcal F^{\mathrm{loc}}(E,g)`$ of [Definition A.219](../definitions/grh_most_frobenii_at.md) and [Lemma A.550](grh_exists_row_for_all_twists.md). Define

```math
D(x)=\iota([X^{r-1}]Q_{w_x})-[X^{r-1}]\det(X\mathrm{Id}_I-R(s_x)).
```

For any $`\varepsilon>0`$, attachment via the identity with tolerance $`\varepsilon/2`$ gives $`\|D(x)\|_\ell\le\varepsilon/2`$ eventually in $`F`$ by [Definition A.220](../definitions/grh_attached.md). Hence $`D(x)\to0`$ along $`F_g`$. The function $`h\mapsto[X^{r-1}]\det(X\mathrm{Id}_I-R(h))`$ is continuous by continuity of $`R`$ and polynomial dependence on the matrix entries. By [Convergence of continuous functions along the Frobenius filter at a Galois element](grh_tendsto_most_frobenii_at.md), its value at $`s_x`$ tends along $`F_g`$ to its value at $`g`$. Adding the vanishing error gives convergence of $`\iota([X^{r-1}]Q_{w_x})`$ to the coefficient at $`g`$. Since $`r\ge1`$, the two coefficients before applying $`\iota`$ to the first are $`-p(w_x,1)`$ and $`-\mathrm{tr}R(g)`$, respectively. Thus for every $`g\in G`$,

```math
\iota(p(w_x,1))\longrightarrow\mathrm{tr}R(g)
\qquad\text{along }\mathcal F^{\mathrm{loc}}(E,g).
```

For an embedding $`\sigma`$ inducing the infinite place $`v`$, let $`\epsilon_\sigma=1`$ at the chosen embedding and $`-1`$ at its conjugate. For $`0\le q<r`$, put $`A_q=l^{\mathrm{row}}(v,q)`$ and $`\lambda_q=e(v)+\sum_{q<h<r}\kappa(v,h)`$. The realized values $`2\lambda_q+r-1-2q`$ strictly decrease with $`q`$, since the consecutive difference is $`2\kappa(v,q+1)+2>0`$. The basis index numbered $`q`$ has decreasing position $`q`$, so

```math
2A_q=2\lambda_q+r-1-2q.
```

Thus $`u_q=\lambda_q+r-1-q=A_q+(r-1)/2`$. By [Multiset of jumps attached to a weight and a complex embedding](../definitions/grh_jumps.md), the jump at index $`q`$ is $`r-1-u_q`$ at the chosen embedding and $`u_q`$ at its conjugate, or equivalently $`(r-1)/2-\epsilon_\sigma A_q`$. By [Definition A.443](../definitions/grh_aux_pair.md), the index types of $`O`$ have rank difference $`\Delta_O=t`$ and its weight is $`\mathrm{wt}_O(v)=-w^{\mathrm{stage}}(j,v)`$. Aptness gives that $`r`$ and $`t`$ are odd ([Definition A.545](../definitions/grh_is_apt.md)), so the shift uses $`\lfloor(r-t)/2\rfloor=(r-t)/2`$ in $`\mathbb Z`$. After subtracting $`(r-t)/2-\epsilon_\sigma\mathrm{wt}_O(v)`$, the entry becomes

```math
\left\lfloor\frac t2\right\rfloor-\epsilon_\sigma\bigl(A_q+w^{\mathrm{stage}}(j,v)\bigr).
```

Each $`q`$ contributes once, so the resulting multiset family $`J^\ast`$ is the one in [The auxiliary pair satisfies the row-type conditions](grh_is_row_type_aux_pair.md). In particular, $`\mathrm{is\,row\,type}(D,r,t,J^\ast)`$ holds.

Apply [Lemma A.550](grh_exists_row_for_all_twists.md) with source index set $`I`$, target index set $`I\sqcup\{0,\ldots,t-1\}`$, $`M=|I|=r`$, $`N=r+t`$, $`b=p`$, and the same $`D,E,\ell,\iota,O,c,J,R`$. The aptness, labelled column of empty level, trace limit at every $`g`$, and shifted row type have all been established. The lemma gives $`T\colon G\to\mathrm{GL}_I(\overline{\mathbb Q}_\ell)`$ with $`\mathrm{has\,row}(O,p,T)`$. The first conjunct of [Definition A.525](../definitions/grh_has_row.md) supplies the required row witness. The second conjunct supplies the stated trace identity for every choice of $`\vartheta,V,y,H,S`$ and $`g`$ with this same $`T`$, using $`\Delta_V=t`$. Since $`j`$ was arbitrary, this proves the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RowsExist.lean#L61-L89)

```lean
/-- If the system p of Hecke eigenvalues occurs in a nonzero good form on W_m, then for 1 ≤ j ≤ m
some T is a row for the untwisted j-th auxiliary pair and p, serving all twists (`HasRow`).

Galois representations of theta lifts: irreducible block plus string. -/
lemma exists_hasRow_auxPair {p} (H : D.goodForms (D.spaceW D.m) ⊓ D.eigenPart _ p ≠ ⊥) (j :
  D.LiftIndex) : ∃ T, HasRow (D.auxPair .one j) (p ⟨·, ·⟩) T := by
  obtain ⟨⟨z, ⟨hz, hp⟩, z0⟩, d, κ, hκ⟩ := (Submodule.ne_bot_iff _).1 H,
    exists_isHCParam_of_hasGap D.hasGap_signsY_paramW
  let L := (AlgForm ..).subtype ∘ₗ ((D.spaceW D.m).toAlgForm hκ).1
  have ρ g y : L _ = rightRegular ℂ _ _ g (L y) := congr($(toAlgForm_formRep hκ ..).1)
  obtain ⟨K : L z ∈ levelSpace (rightRegular ℂ ..) D.chosenLevel, hf : _ ∈ forms _ (d, κ), c : ∀ x,
    (ResField ((auxPair ..).chosenPlace x))[X], hc, hl⟩ := by simp [← ρ, mem_levelSpace.1 z.2],
    (toAlgForm _ hκ z.1).2, D.goodTupleFamilies.exists_ne_zero_of_sum_ne_zero
    (by simpa [e₀] using ((D.isCentralProj_e₀.1.map _).mem_range_iff.1 hz).trans_ne z0)
  have E := D.isEigenform_of_hasHeckePolyAt (by simpa [L]) fun w a ↦ ⟨levelSpace_anti
    (maxCompactAt_le_levelOf a.2) K, (p ⟨w, ·⟩), rfl, fun i ↦ map_heckeSplit _ i L ▸ by
    simp [by simpa [heckeOperator, a, Subtype.ext_iff] using (Submodule.mem_iInf _).1 hp (w, i)]⟩
  obtain ⟨a, R, h⟩ := isApt_auxPair D 1 j hc, (sphericalCompat_std ofNonempty hf E).1
  apply exists_row_for_all_twists ι a
  convert isLabelledColumn_of_hasProductLabel a hf E h (fun _ _ b ↦
    levelSpace_anti (maxCompactAt_le_levelOf b) K) fun i ↦ HasParahoricType.hasProductLabel (e :=
    .refl _) (b := 0) (s := 0) (ψ := 1) (L.domRestrict _) (fun _ ↦ by simp [L])
    (hl <| piTensorElem_apply_eq_zero i ·) ⟨by simp, fun k _ _ e ↦ by
    simpa [-GeneralLinearGroup.val_det_apply] using ρ .. ▸ congr(L $(apply_liftResidue_eq _ _
      ((reduceFamily_atSplit ..).trans (congrArg _ (Units.ext e))))).symm⟩ nofun nofun
  simp
  simpa [Nat.sub_sub_self D.r_odd.pos, trace_eq_neg_charpoly_coeff, ↓card_rowIndex] using
    (h.tendsto_charpoly_coeff · D.r.pred |>.neg)
  simp [↓card_rowIndex, auxPair, AuxPair.rankDiff, jumps]
  convert isRowType_auxPair j.2 using 3 with σ q i
  have := hκ.eq_hcParameter (.mk σ) (D.basisVec q)
  simp [cmSign, apply_ite, hcParameter, diagramWeight_apply, ↓card_rowIndex] at *; clear * - this
    i; grind [Data.basisVec, paramW, decrPosition_paramW]
```
