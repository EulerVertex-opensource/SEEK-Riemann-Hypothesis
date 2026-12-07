---
type: lemma
title: "Equality of Hecke traces on good forms for two unitary spaces"
status: draft
source:
  kind: note
depends_on: [grh_exists_label_idem_eq_off_irreducible, grh_card_row_index, grh_dvd_card_res_field_sub_one, grh_is_central_proj_e0, grh_principal_rep_mem_eigen_part, grh_exists_trace_eq, grh_nat_le_of_has_log_bound, grh_le_of_has_log_bound, grh_is_cusp_kernel_param_w, grh_reduce_family_lift_residue, grh_commute_hecke_algebra_principal_rep, grh_card_infinite_place_e, grh_exists_hecke_proj_eigen_part, grh_finite_eigen_part, grh_finrank_eq_two_mul_card_infinite_place, grh_i_sup_eigen_part, grh_mem_kf_iff, grh_reduce_at_eq_of_at_place, grh_principal_forms_finite_dim, grh_finite_level_space, grh_is_open_level_of, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_q_eq_g, grh_is_chosen_star_iff, grh_is_primitive_root_zeta, grh_inner_eq_petersson, grh_pi_tensor_elem_apply_eq_zero, grh_as_algebra_hom_eq_sum_support, grh_mem_trivial_on]
uses_definitions: [grh_hecke_on_good, grh_principal_forms, grh_principal_rep, grh_data_e0, grh_good_tuple_families, grh_row_index, grh_good_forms, grh_data_h2, grh_tower_deg, grh_data_e, grh_lift_residue, grh_occurring_labels, grh_data_h, grh_data_chosen, grh_space_2, grh_param_w, grh_chosen_place, grh_type_kernel, grh_hecke_operator, grh_data_hecke_algebra, grh_level_rep, grh_stably_unram, grh_level_of_2, grh_eigen_part, grh_gf_at_place, grh_tuple_idem, grh_data_2, grh_parameters_c, grh_formalization_conventions, grh_pi_tensor_elem, grh_data_b, grh_data_x_2, grh_form_rep, grh_parameters_2, grh_parameters_e, grh_parameters_n1, grh_pi_g_bar, grh_label_idem, grh_reduce_family]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.trace_heckeOnGood_eq"
  module: "New.Trace.GoodFormTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodFormTransfer.lean"
  lines: "56-89"
  statement_hash: "b99dcc6d2426"
  proof_hash: "0e622750f0b5"
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`E=E_D`$, $`I=I_{Y_0}`$, $`r=|I|=r_D`$, and $`h=h_D=2r^8`$. Let $`s,s'\colon I\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ and $`V'`$ be spaces over $`E`$ indexed by $`I`$ with signs $`s`$ and $`s'`$, respectively. A space of signs $`\sigma`$ here consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*Jx`$ is $`\mathrm{diag}(\sigma)`$ at every infinite place and the identity at the finite places, with $`J`$ viewed adelically. For each $`\sigma\in\{s,s'\}`$ and each infinite place $`v`$ of $`E`$, assume that the doubled parameter $`\ell_v=l_W(v)\colon I\to\mathbb Z`$ is injective, that $`\ell_v(i)+r-1`$ is even for every $`i\in I`$, and that $`2h\le |\ell_v(i)-\ell_v(j)|`$ whenever $`\sigma(i)\ne\sigma(j)`$.

Index the chosen places by $`J_D=\{(a,w):a\in\{0,1\},\ w\in \mathcal P^{D}(a)\}`$, and write $`w_j=\mathop{w_D^{\mathrm{ch}}}(j)`$ and $`k_j`$ for its residue field. Let $`G_{\mathrm{res}}=\prod_{j\in J_D}\mathrm{GL}_I(k_j)`$ and let $`K_{\mathrm{pr}}`$ be the subgroup of the integral finite adelic unitary group whose reduction in $`G_{\mathrm{res}}`$ is the identity. For a pointed space $`W`$ of signs $`\sigma`$, write $`A(W)`$ for the $`K_{\mathrm{pr}}`$-fixed forms of type $`e^{\mathrm{type}}(l_W,\sigma)`$ and $`\rho_W`$ for the reduction representation of $`G_{\mathrm{res}}`$ on $`A(W)`$, extended linearly to its complex group algebra. Write $`e_{j,c}`$ for the local idempotent given by [Definition A.180](../definitions/grh_label_idem.md) for a polynomial $`c\in k_j[X]`$. A primitive label is a monic, squarefree, irreducible polynomial of degree $`r`$ with nonzero constant term and a root of order $`|k_j|^r-1`$ in an algebraic closure of $`k_j`$.

Assume that each of $`V,V'`$ has rigid labels in the following sense. For every function $`q\colon\Sigma_f(E)\times\mathbb N\to\mathbb C`$ and every $`j\in J_D`$, at most one primitive label $`c`$ has a local idempotent $`e_{j,c}`$ acting nontrivially on the simultaneous eigenspace in $`A(W)`$ where the indexed Hecke operator $`T_{v_f,n}`$ acts by $`q(v_f,n)`$ for every $`(v_f,n)\in\Sigma_f(E)\times\mathbb N`$, with $`T_{v_f,n}=0`$ unless $`v_f`$ is split and neither it nor its conjugate is a chosen place. The local action uses the inclusion of the $`j`$-th factor in $`G_{\mathrm{res}}`$.

Let $`p\in \mathcal{H}_D`$. Thus $`p`$ is a family of endomorphisms $`p_W`$ of $`A(W)`$, indexed by all sign functions and all pointed spaces of those signs, realized by a single element of the complex group algebra of the finite adelic unitary elements whose components at every $`w_j`$ are the identity. Let $`A^+(W)=\mathrm{im}\rho_W(e_0)`$ be the good forms, where $`e_0`$ is the sum of the tensors $`\bigotimes_j e_{j,c_j}`$ over $`\mathcal T^{\mathrm{good}}`$. In these families every $`c_j`$ is monic and squarefree of degree $`r`$ with nonzero constant term and has no root $`x\in k_j`$ with $`x^{M_\omega(s_D)}=1`$, where $`M_\omega(s_D)`$ is the residue-character order parameter for $`P`$ at the tower exponent $`s_D`$. Each of the two families indexed by $`a=0,1`$ contains a primitive label. Then the induced actions on the good forms have equal complex traces.

```math
\mathrm{tr}_{\mathbb C}\bigl(p_V|_{A^+(V)}\bigr)
=\mathrm{tr}_{\mathbb C}\bigl(p_{V'}|_{A^+(V')}\bigr).
```

## Proof

The level primes $`g_0`$ and $`g_1`$ are nonzero and distinct by [Definition A.373](../definitions/grh_data_2.md). Each $`\mathcal P^D(a)`$ is contained in the finite set of primes above $`g_a`$, which correspond to the prime ideals of the finite ring $`\mathcal O_E/g_a\mathcal O_E`$. The two families are disjoint because a prime ideal containing both $`g_0`$ and $`g_1`$ would contain $`1`$. Hence $`J_D`$ is finite and the projection $`j\mapsto w_j`$ is injective ([Projection from indexed chosen places to finite places](../definitions/grh_data_chosen.md)). Since conjugation fixes the rational primes, the conjugate of a chosen place above $`g_a`$ could be chosen only in the same family.

Put $`K=\mathbb Q(\sqrt{-d})`$ and let $`c_K`$ and $`c_E`$ denote complex conjugation on $`K`$ and $`E`$, respectively. The conditions $`16\mid18480\mid N_0`$ and $`N_0\mid2(d+1)`$ from [Definition A.363](../definitions/grh_parameters_2.md) give $`d\equiv3\pmod4`$. Since $`d`$ is prime, $`K`$ has discriminant $`-d`$. Each $`g_a\equiv1\pmod d`$ by [Definition A.373](../definitions/grh_data_2.md), so $`g_a`$ is unramified in $`K`$. Suppose that $`w`$ and its conjugate $`\bar w`$ are both chosen above $`g_a`$. The prime $`\mathfrak p_w`$ contains the image of $`c_K(\pi_G)`$, since $`w`$ is chosen and the inclusion $`K\hookrightarrow E`$ commutes with conjugation ([Definitions A.302](../definitions/grh_pi_g_bar.md) and [A.434](../definitions/grh_principal_rep.md)). The prime $`\mathfrak p_{\bar w}=c_E(\mathfrak p_w)`$ also contains the image of $`c_K(\pi_G)`$. Conjugating this inclusion puts the image of $`\pi_G`$ in $`\mathfrak p_w`$. Thus $`\mathfrak q=\mathfrak p_w\cap\mathcal O_K`$ contains both $`\pi_G`$ and $`c_K(\pi_G)`$, so the normalized valuation satisfies $`v_{\mathfrak q}(\pi_G c_K(\pi_G))\ge2`$. Admissibility gives $`\pi_G c_K(\pi_G)=g_0g_1`$. Unramifiedness gives $`v_{\mathfrak q}(g_a)=1`$, and coprimality gives $`v_{\mathfrak q}(g_{1-a})=0`$. The valuation of $`\pi_G c_K(\pi_G)`$ is therefore $`1`$, a contradiction that also applies when $`w=\bar w`$. Hence the chosen family is conjugate-apart.

For $`W\in\{V,V'\}`$, write $`R_W`$ for finite adelic right translation on the ambient forms of the prescribed type ([Definition A.158](../definitions/grh_form_rep.md)) and $`A_q(W)`$ for the simultaneous eigenspace indexed by $`q`$ ([Definition A.554](../definitions/grh_eigen_part.md)). The doubled parameter $`l_W`$ is determined by $`D`$ and is common to both spaces by [Definition A.314](../definitions/grh_param_w.md). For either sign function, the gap hypotheses make the type kernel a cusp kernel of order $`r^8`$ by [Lemma A.402](grh_is_cusp_kernel_param_w.md). The principal level is the congruence subgroup for the trivial residue subgroup at the finitely many chosen places, so it is open by [Lemma A.148](grh_is_open_level_of.md). Fixed-level finiteness ([finite-dimensionality of fixed-level forms of cusp-kernel type](grh_finite_level_space.md)) then gives $`\dim_{\mathbb C}A(W)<\infty`$.

Let $`F`$ be the union of the two sets of indices with nonzero eigenspace. It is finite by [Lemma A.557](grh_finite_eigen_part.md), and the $`A_q(W)`$ with $`q\in F`$ span $`A(W)`$ by [Lemma A.558](grh_i_sup_eigen_part.md). For each $`q\in F`$, [Lemma A.555](grh_exists_hecke_proj_eigen_part.md) gives a common projector $`\pi_q\in\mathcal H_D`$ whose component is the identity on $`A_q(W)`$ and zero on $`A_\eta(W)`$ for $`\eta\in F\setminus\{q\}`$. Put $`H_q=p\pi_q`$. By [Definition A.553](../definitions/grh_data_hecke_algebra.md), choose one $`b_q\in\mathbb C[U]`$ realizing $`H_q`$ on both principal form spaces, where $`U`$ is the finite adelic unitary subgroup trivial at every chosen place.

For $`q\in F`$ and $`j\in J_D`$, let $`S_{q,j}`$ and $`S'_{q,j}`$ be the sets of primitive labels occurring at $`j`$ on $`A_q(V)`$ and $`A_q(V')`$, respectively ([Primitive labels occurring in the common Hecke eigenspace at a chosen place](../definitions/grh_occurring_labels.md)). Each set contains at most one element by rigidity. We have $`|I|=r=r_D`$ by [Lemma A.312](grh_card_row_index.md), and this is a power of $`3`$ with positive exponent by [Definition A.373](../definitions/grh_data_2.md). Also $`9\mid(|k_j|-1)`$ by [Lemma A.507](grh_dvd_card_res_field_sub_one.md). Thus [Lemma A.424](grh_exists_label_idem_eq_off_irreducible.md) gives a replacement polynomial $`Q_{q,j}(c)`$ for each $`c\in k_j[X]`$. If $`c`$ is primitive, $`Q_{q,j}(c)`$ is primitive and lies outside $`S_{q,j}\cup S'_{q,j}`$. At every matrix with reducible characteristic polynomial, $`e_{j,c}`$ and $`e_{j,Q_{q,j}(c)}`$ have equal coefficients. Define

```math
a_q=e_0-\sum_{c\in\mathcal T^{\mathrm{good}}}
\bigotimes_{j\in J_D} e_{j,Q_{q,j}(c_j)}.
```

For each good family $`c`$, choose an index $`j`$ over $`a=0`$ where $`c_j`$ is primitive, as in [Definition A.322](../definitions/grh_good_tuple_families.md). The local factor $`e_{j,Q_{q,j}(c_j)}`$ acts by zero on $`A_q(W)`$. By multiplicativity of the tensor map ([Definition A.41](../definitions/grh_pi_tensor_elem.md)), the replacement tensor factors as the tensor with its $`j`$-th factor set to $`1`$ times the embedded local factor on the right. Hence it acts by zero on $`A_q(W)`$ by [Lemma A.43](grh_pi_tensor_elem_apply_eq_zero.md), so $`\rho_W(a_q)`$ agrees with $`\rho_W(e_0)`$ there. Every $`\rho_W(a_q)`$ preserves each $`A_\eta(W)`$ by [Lemma A.556](grh_principal_rep_mem_eigen_part.md). On $`A_\eta(W)`$, the operator $`H_{q,W}\rho_W(a_q)`$ vanishes for $`q\ne\eta`$ and acts by $`p_W\rho_W(e_0)`$ for $`q=\eta`$. Since the eigenspaces span $`A(W)`$, we have

```math
p_W\rho_W(e_0)=\sum_{q\in F}H_{q,W}\rho_W(a_q).
```

The operator $`\rho_W(e_0)`$ is idempotent by [Lemma A.403](grh_is_central_proj_e0.md), and $`p_W`$ commutes with it by commutation of the two actions ([Hecke operators away from the chosen places commute with the principal-level representation](grh_commute_hecke_algebra_principal_rep.md)). In particular $`p_W`$ preserves $`A^+(W)`$. In the decomposition of $`A(W)`$ into the image and kernel of $`\rho_W(e_0)`$, the operator $`p_W\rho_W(e_0)`$ acts by $`p_W|_{A^+(W)}`$ on the image and by zero on the kernel. Both subspaces are finite-dimensional, so taking traces gives

```math
\mathrm{tr}_{\mathbb C}\bigl(p_W|_{A^+(W)}\bigr)
=\sum_{q\in F}\mathrm{tr}_{A(W)}\bigl(H_{q,W}\rho_W(a_q)\bigr).
```

If $`g=(g_j)_j`$ lies in the support of $`a_q`$, some $`g_j`$ has irreducible characteristic polynomial over $`k_j`$. Indeed, if every characteristic polynomial were reducible, the original and replacement factors would have equal coefficients at each $`g_j`$ by [Lemma A.424](grh_exists_label_idem_eq_off_irreducible.md). The coefficient of a tensor at $`g`$ is the product of its local coefficients by [Definition A.41](../definitions/grh_pi_tensor_elem.md). Each term would then cancel its replacement at $`g`$, giving coefficient zero for $`a_q`$.

Let $`L(g)=\widetilde{\cdot}(g)`$ be the chosen lift in the integral subgroup $`K_f`$ ([Definition A.293](../definitions/grh_lift_residue.md)). The chosen family is finite and conjugate-apart, so the lift exists and reduces to $`g`$ by [Lemma A.294](grh_reduce_family_lift_residue.md). On $`A(W)`$ the action $`\rho_W(g)`$ is the restriction of $`R_W(L(g))`$ by [Definition A.434](../definitions/grh_principal_rep.md) ([Representation on a congruence-level character space](../definitions/grh_level_rep.md)). Let $`\mathcal B_W`$ be a finite orthonormal basis of $`A(W)`$ for the restricted Petersson inner product ([The inner product on forms of a fixed type is the Petersson product](grh_inner_eq_petersson.md)). Expanding both group-algebra actions by [Lemma A.199](grh_as_algebra_hom_eq_sum_support.md) and summing the diagonal coefficients gives

```math
\mathrm{tr}_{A(W)}\bigl(H_{q,W}\rho_W(a_q)\bigr)
=\sum_{g\in\mathrm{supp}(a_q)}
 \sum_{u\in\mathrm{supp}(b_q)}
 (a_q)_g(b_q)_u
 \sum_{y\in\mathcal B_W}\langle y,R_W(uL(g))y\rangle_{\mathrm{Pet}}.
```

The product of right-translation operators is $`R_W(u)R_W(L(g))=R_W(uL(g))`$ by [Definition A.158](../definitions/grh_form_rep.md). The group-algebra sum for $`b_q`$ realizes $`H_{q,W}`$ on principal-level vectors, and the individual matrix coefficients are taken in the ambient form space.

Fix a pair $`u,g`$ in these supports and an index $`j`$ for which $`g_j`$ has irreducible characteristic polynomial. For any $`b\in K_{\mathrm{pr}}`$, the product $`L(g)b`$ belongs to $`K_f`$ and has reduction $`g`$ at the chosen places by [Definition A.145](../definitions/grh_reduce_family.md), since $`b`$ reduces to the identity. By [Lemmas A.133](grh_mem_kf_iff.md) and [A.144](grh_reduce_at_eq_of_at_place.md), its component at $`w_j`$ comes from a matrix $`t\in\mathrm{GL}_I(\mathcal O_{\bullet}(w_j))`$ whose reduction is $`g_j`$. The characteristic polynomial of $`t`$ is monic and reduces to that of $`g_j`$. If it factored over $`E_{w_j}`$ into monic factors of positive degree, Gauss's lemma over the local discrete valuation ring would put both factors in $`\mathcal O_{\bullet}(w_j)[X]`$. Their reductions would remain monic of positive degree, contradicting irreducibility. The $`w_j`$-component of $`u`$ is the identity by [Lemma A.119](grh_mem_trivial_on.md), so the $`w_j`$-component of $`uL(g)b`$ has the same irreducible characteristic polynomial. This gives the local irreducibility condition of [Lemma A.160](grh_exists_trace_eq.md) for every element of $`uL(g)K_{\mathrm{pr}}`$.

For the trace theorem take $`B=h_2(D)=r^8`$ by [Definition A.355](../definitions/grh_data_h2.md) and take $`H=h=2r^8`$ ([Gap of the admissible data](../definitions/grh_data_h.md)). Put $`f=|\Phi_E|`$, $`X=\log x^{(D)}`$, $`\lambda=\log(\log b_D)`$ with the logarithm taken on absolute values and assigned the value zero at zero, and $`C=c(P)`$. [Definition A.373](../definitions/grh_data_2.md) gives $`s_D=22(e+1)`$ for some $`e\in\mathbb N`$, so $`s_D\ge22`$. The infinite-place count is $`3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}\varphi(N_0)`$ by [Lemma A.368](grh_card_infinite_place_e.md), so $`f`$ is even. Since $`E`$ is totally complex, $`[E:\mathbb Q]=2f`$ by [Lemma A.36](grh_finrank_eq_two_mul_card_infinite_place.md). The [logarithmic bounds for the scales of an admissible datum](grh_has_log_bound_scales.md) give the upper exponent for $`f`$. Together with the data inequalities in [Definition A.373](../definitions/grh_data_2.md), this yields

```math
f\le e^{11X+\lambda/5+C},\qquad
\lambda\le X/100,\qquad C\le\lambda/10^{12}.
```

[Definitions A.347](../definitions/grh_data_x_2.md) and [A.350](../definitions/grh_data_b.md) give $`X=L_X`$ and $`\log b_D=L_B`$. The parameter constant satisfies $`C\ge N_0\ge1`$ ([The parameter constant from the jet-conjugate generator theorem](../definitions/grh_parameters_c.md)). Thus $`X\ge10^{14}C\ge100`$ and $`\lambda/5+C\le(1/500+10^{-14})X`$. The rank bounds give $`e^{5X}\le r\le e^{5X+3}`$, hence $`r+1\le e^{5X+4}`$ and $`e^{40X}\le B\le H`$. By the [arithmetic rules and constants for logarithmic bounds](grh_has_log_bound_rules.md), the product $`16(2f)(r+1)^3`$ has upper exponent

```math
16+2+(11X+\lambda/5+C)+3(5X+4)
=26X+\lambda/5+C+30<40X.
```

The sum $`500r^3+10r^5`$ has upper exponent

```math
\max\{500+3(5X+3),\,10+5(5X+3)\}+1
=\max\{15X+509,\,25X+25\}+1<40X.
```

Both strict inequalities follow from $`X\ge100`$ and the bound on $`\lambda/5+C`$. Comparison with $`e^{40X}`$ gives $`16[E:\mathbb Q](r+1)^3\le B`$ and $`500r^3+10r^5\le H`$ by [Lemmas A.345](grh_nat_le_of_has_log_bound.md) and [A.343](grh_le_of_has_log_bound.md), respectively.

The index set $`I`$ is nonempty because $`r`$ is a positive power of $`3`$. Since $`18480\mid N_0`$ and $`3\cdot18480=11\cdot5040`$, we have $`5040\mid3N_0`$. The tower formula $`N_1(s_D)=N_0\,3^{\lfloor\log_3 s_D\rfloor+5}2^{s_D}`$ in [Definition A.365](../definitions/grh_parameters_n1.md) gives $`3N_0\mid N_1(s_D)`$. By [Definitions A.351](../definitions/grh_data_e.md) and [A.367](../definitions/grh_parameters_e.md), the defining cyclotomic extension contains a primitive root of order $`N_1(s_D)`$, whose $`N_1(s_D)/5040`$-th power has order $`5040`$. Thus $`E`$ is stably unramified by [Definition A.111](../definitions/grh_stably_unram.md). Also $`K_{\mathrm{pr}}`$ is open and contained in $`K_f`$, and the cusp kernels and gap conditions for the two sign functions are those established above. For each fixed pair $`u,g`$, apply [Lemma A.160](grh_exists_trace_eq.md) with translating element $`uL(g)`$, level $`K_{\mathrm{pr}}`$, and common doubled parameter $`l_W`$. It gives one value for the two sums of Petersson diagonal coefficients. The coefficients $`(a_q)_g(b_q)_u`$ and their support indices are the same for both spaces. Substituting these equalities into the finite sums proves the asserted trace equality, including when the sums are empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodFormTransfer.lean#L56-L89)

```lean
/-- For spaces V, V' satisfying `Data.HasRigidLabels`, with finite-dimensional spaces of forms of
principal level g (by `HasGap`), each p in `Data.heckeAlgebra` has the same trace on the good forms
of V and of V'.

Good forms on different unitary groups have equal traces. -/
lemma trace_heckeOnGood_eq p : trace ℂ _ (D.heckeOnGood V p) = trace ℂ _ (D.heckeOnGood V' p) := by
  let F := ((D.finite_eigenPart V ⊤).union (D.finite_eigenPart V' ⊤)).toFinset
  choose π hb using (D.exists_hecke_proj_eigenPart · F)
  choose b e using (p * π · |>.2)
  choose Q l c using fun q w ↦ (exists_labelIdem_eq_off_irreducible (D.card_rowIndex.trans
    D.r_pow.choose_spec) (D.dvd_card_resField_sub_one w).1 · (o q w) (o' q w))
  have E {s} W [Module.Finite ℂ (@D.principalForms _ s W)] (m : D.occurringLabels W ≤
    D.occurringLabels V ⊔ D.occurringLabels V' ∧ ∀ d ∉ F,
    D.eigenPart W d = ⊥ := by simp +contextual [F, top_inf_eq]) : trace ℂ _ (D.heckeOnGood W p) =
    trace ℂ _ (∑ q ∈ F, (p * π q).1 W * (D.principalRep W).asAlgebraHom
    (D.e₀ - ∑ c ∈ D.goodTupleFamilies, tupleIdem D.RowIndex fun w ↦ Q q w (c w))) :=
    ((trace_comp_comm' (rangeRestrict _) ((goodForms ..).subtype ∘ₗ _)).trans (congrArg
    _ (ext fun _ ↦ (D.isCentralProj_e₀.1.map _).isProj_range.codRestrict_apply_cod _))).symm.trans
    (congrArg _ (eqLocus_eq_top.1 (top_unique (D.iSup_eigenPart W ▸ iSup_le fun d v e ↦ by
    cases em' (d ∈ F); simp_all
    simp [-map_sub, hb _ d, principalRep_mem_eigenPart, *, apply_ite]
    simp; rw [← map_sum, sum_eq_zero fun c h ↦ ((mem_filter.1 (Fintype.mem_piFinset.1
      (mem_map_equiv.1 h) 0)).2.2.imp (l d ⟨0, ·⟩ _)).elim fun w a ↦ piTensorElem_apply_eq_zero _
      (by_contra (a.2 <| m.1 d _ ⟨a.1, v, e, ·⟩))]; simp; rfl))))
  simp [E V, E V', trace_eq_sum_inner _ (stdOrthonormalBasis ..), ← e, asAlgebraHom_eq_sum_support,
    inner_sum, inner_smul_right, univ.sum_comm, ← mul_sum, -MulMemClass.coe_mul]
  congr! 5 with q _ g h k
  let ⟨i, hi⟩ : ∃ i, Irreducible (g i).1.charpoly := by contrapose! h; simp [e₀, tupleIdem, ← c, h]
  refine (Space.exists_trace_eq (h := k.1 * _) (B := D.h₂) (by cases D.m_pow; simp [towerDeg,
    P.card_infinitePlace_E, parity_simps, *]) (finrank_eq_two_mul_card_infinitePlace D.E ▸
    D.nat_le_of_hasLogBound) ?_ _ D.h D.le_of_hasLogBound).elim fun _ Z ↦ by
    simp at Z; erw [Z, Z] <;> apply_rules [isCuspKernel_paramW]
  rintro _ ⟨_, ⟨b, hb, ⟨⟩⟩, ⟨⟩⟩
  obtain ⟨t : GL _ (LocInt _), ht⟩ := mem_Kf_iff.1 (liftResidue g * b).2 (D.chosen i)
  erw [← mul_one g, ← hb, ← reduceFamily_liftResidue g, ← map_mul, show reduceFamily _ _ i =
    _ from reduceAt_eq_of_atPlace ht.symm, charpoly_map] at hi
  constructor; erw [← ht.trans (c := Gf.atPlace _ _) (by simp [mem_trivialOn.1 k.2]), charpoly_map]
  exact t.1.charpoly_monic |> fun m ↦
    m.irreducible_iff_irreducible_map_fraction_map.1 (m.irreducible_of_irreducible_map _ _ hi)
```
