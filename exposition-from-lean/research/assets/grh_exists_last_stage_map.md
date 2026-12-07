---
type: lemma
title: "Final-stage restriction and the Petersson pairing in the seesaw"
status: draft
source:
  kind: note
depends_on: [grh_is_hc_param_y, grh_integral_alg_form_coeff_block_emb, grh_of_alg_form_to_alg_form, grh_star_of_alg_form, grh_integral_mul_eq_class_integral, grh_mem_bessel_group_iff, grh_rat_coord_matrix_incl_x, grh_rat_coord_matrix_eq, grh_is_embedding_rat_coord_matrix, grh_weyl_norm_sq_weyl_eval_perm_array, grh_data_n_prime, grh_exists_space_y, grh_g_ext_mat, grh_is_open_principal_level]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_2, grh_data_stage, grh_column, grh_lift_chain_y, grh_chain_comb, grh_translate_datum, grh_data_b_mu, grh_last_grading, grh_alg_form_coeff, grh_space_y, grh_restrict_to_y, grh_to_alg_form, grh_branching, grh_last_index_equiv, grh_last_entry, grh_form_y, grh_type_kernel, grh_param_y, grh_init_index, grh_rat_bessel, grh_subgroup_qms, grh_data_tame_char, grh_data_translations, grh_principal_forms, grh_data_iota, grh_weyl_index, grh_conj_weyl_rep, grh_columns_y, grh_of_alg_form, grh_space_quot_measure, grh_border_u, grh_highest_vector, grh_gram_form, grh_class_integral, grh_branch_exp, grh_kf, grh_weyl_norm_sq, grh_data_e, grh_data_pi, grh_emb_fin, grh_is_cutoff, grh_orbit_measure, grh_principal_level, grh_space_2, grh_space_petersson, grh_to_adele_2, grh_g_block_emb]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_last_stage_map"
  module: "New.Filling.DegreeBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/DegreeBounds.lean"
  lines: "18-34"
  statement_hash: "d109071699d0"
  proof_hash: "22cb160ed810"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be an admissible datum for $`P`$, and put $`m=m_D`$ and $`E=E_D`$. Let $`M\in\mathbb N`$ and let $`e`$ be an equality $`m=M`$. Use $`X_j`$ and $`Y_j`$ for the index sets of the data, $`V_j`$ for the chosen framed Hermitian space on the index set $`Y_j`$, and $`a_j`$ for the determinant exponent at stage $`j`$. Thus $`\mathcal A^{\mathrm{sm}}_j`$ is the space of smooth algebraic forms on the standard definite space with index set $`X_j`$ and weight $`(\kappa,a_j)`$. Write $`\mathcal F_Y(j)`$ for the forms on $`V_j`$ of type given by the product kernel $`e_{l_{Y_j},\epsilon_{Y_j}}`$, where $`l_{Y_j}`$ is the doubled parameter and $`\epsilon_{Y_j}`$ the basis signs of $`V_j`$, with their Petersson inner product.

Let $`I`$ be the set of initial basis indices of $`D`$ at stage $`M`$, so $`X_M=I\sqcup\{*\}`$. Write $`G_I`$ for the adelic unitary group on $`I`$ with all signs $`+1`$ and $`G_Y`$ for the adelic unitary group on $`Y_M`$ with signs $`\epsilon_{Y_M}`$, both over $`E`$. Let $`\mathcal G`$ be the terminal grading transported along $`e`$ and set $`H=\mathcal B_{\mathcal G}(E)`$. Denote by $`\mu_H`$ the cutoff-weighted measure on $`G_Y`$, formed from counting measure on $`H`$ and the ambient volume by weighting with the chosen cutoff. For $`k\in G_I`$, let $`b(k)=\mathrm{diag}(k,1)`$ in the all-positive adelic group on $`X_M`$.

There exists a complex-linear map $`R:\mathcal A^{\mathrm{sm}}_M\to\mathcal F_Y(M)`$ with both of the following properties.

For every $`\vartheta\in \mathrm{Tame}(D)`$, every finitely supported complex coefficient family $`\Psi`$ on $`\mathrm{Translations}`$, every $`y\in \mathcal F_D(V_0)`$, and every $`\phi\in \mathcal C_D`$, one has

```math
\Theta^Y(\vartheta,M)(y)=R\bigl(\Theta^{\Psi,\mathrm{translate\,datum}}_{\vartheta,M}(\phi)\bigr)
\quad\Longrightarrow\quad
\iota(\vartheta)(y)=B_\mu(\vartheta,\Psi)(\phi).
```

Here $`\Theta^{\Psi,\mathrm{translate\,datum}}_{\vartheta,M}`$ denotes the weighted sum of length-$`M`$ theta-lift chains using the finite Heisenberg translates of the normalized stage vacua. The set $`\mathrm{Translations}`$ consists of tuples of finite adelic matrices with row set $`X_{j+1}`$ and column set $`X_j`$ at each $`j\in\mathbb N`$. The form $`y`$ has type given by the doubled row parameter $`l_W`$ and the signs of $`V_0`$, and is fixed by the principal level at the chosen places above $`g_0,g_1`$. The column $`\phi`$ is a stage-zero algebraic form fixed by the column level $`K^{\mathrm{col}}_0`$ and is included in the stage-zero space when applying the chain combination.

For every complex-linear functional $`t:\mathbb C^{I^{\mathrm{Weyl}}(X_M,\kappa)}\to\mathbb C`$, there exists $`C\in\mathbb C`$ such that for every $`x\in\mathcal F_Y(M)`$, $`\psi\in\mathcal A^{\mathrm{sm}}_M`$, and function $`F:G_Y\to\mathbb C`$, the condition

```math
F\bigl(\mathcal i_{\mathcal G}(k)\bigr)=F^{\mathrm{coeff}}(1,t)(\psi)\bigl(b(k)\bigr)\qquad(k\in G_I)
```

implies

```math
\int_{G_Y}F(g)\,\overline{x(g)}\,d\mu_H(g)=C\,\langle x,R\psi\rangle_{\mathrm{Pet}}.
```

The coefficient at an element $`(z,h)`$ of the all-positive adelic group on $`X_M`$ is $`t(\rho_X(z^{-1})\psi(h))`$, where $`\rho_X`$ is the complex-conjugate Weyl representation for $`(\kappa,a_M)`$. The Petersson product is conjugate-linear in its first argument. The integral uses the convention of assigning zero to a non-integrable integrand.

## Proof

Use for $`\mu_H`$ the cutoff-weighted measure in the statement, with the cutoff chosen by the subgroup measure construction in the formalization. Transport along $`e`$ and take $`M=m`$. Put $`V=V_m`$, $`\kappa_Y=c_Y`$, and $`\ell=l_{Y_m}`$, where $`c_Y`$ is the column multiplicity function of the final weight on $`Y_m`$. At $`j=m`$, the terminal condition in [Definition A.429](../definitions/grh_space_y.md), supplied by the existence of a Hermitian space for $`Y_j`$ with a prescribed finite adelic frame [↗](grh_exists_space_y.md), gives $`\epsilon_{Y_m}=1`$ and $`x_V=I_{Y_m}`$. Thus $`V`$ is standard. The standard adelic form for the all-positive signs is the identity, so the Gram identity in [Definition A.120](../definitions/grh_space_2.md) gives $`\iota_{\mathbb A_E/E}(J_V)=I_{Y_m}`$. The diagonal embedding $`\iota_{\mathbb A_E/E}`$ (Diagonal embedding of $`E`$ into $`\mathbb A_E`$ [↗](../definitions/grh_to_adele_2.md)) is injective because its composition with an archimedean projection is a field embedding. Hence $`J_V=I_{Y_m}`$.

By the doubled Harish–Chandra parameter on $`Y_m`$ [↗](grh_is_hc_param_y.md), $`\ell`$ is twice the Harish–Chandra parameter for $`(\kappa_Y,a_m)`$. The [complex linear equivalence between forms of Harish–Chandra type and smooth algebraic forms](../definitions/grh_to_alg_form.md) gives a complex-linear isomorphism

```math
T:\mathcal F_Y(m)\xrightarrow{\ \sim\ }\mathcal A^{\mathrm{sm}}_{\kappa_Y,a_m}(Y_m).
```

For an algebraic form $`\eta`$, the underlying function of $`T^{-1}\eta`$ is $`F_\eta`$, the coefficient against the highest weight vector. Set $`S=\mathrm{Res}^{X_m}_{Y_m}`$, the normalized restriction of algebraic forms from $`X_m`$ to $`Y_m`$ [↗](../definitions/grh_restrict_to_y.md), and put $`R=T^{-1}\circ S`$. If the hypothesis in the first property holds, applying $`T`$ gives

```math
T\bigl(\Theta^Y(\vartheta,m)(y)\bigr)
=S\bigl(\Theta^{\Psi,\mathrm{translate\,datum}}_{\vartheta,m}(\phi)\bigr).
```

The left side is $`\iota(\vartheta)(y)`$ by [Definition A.337](../definitions/grh_data_iota.md) and the definition of the $`Y`$-chain in [Definition A.334](../definitions/grh_lift_chain_y.md). On the right, the chain combination of [Definition A.494](../definitions/grh_chain_comb.md) sums the same lifts using the translated vacua of [Definition A.489](../definitions/grh_translate_datum.md) with weights $`\Psi`$ as in $`B_\mu`$. Evaluating $`S`$ on this sum applies the same finite block embedding, branching matrix, and normalization factor as in [Definition A.495](../definitions/grh_data_b_mu.md). Thus the right side is $`B_\mu(\vartheta,\Psi)(\phi)`$, proving the first property.

For the second property, the terminal grading $`\mathcal G`$ has initial index set $`I`$ and empty string by [Definition A.327](../definitions/grh_last_grading.md). Its grading bijection $`q_{\mathcal G}:I\sqcup\varnothing\simeq Y_m`$ satisfies $`q_{\mathcal G}(\iota_1(i))=\alpha^{-1}(i)`$, where $`\iota_1`$ is the inclusion of the first summand and $`\alpha:Y_m\simeq I`$ is the chosen bijection from the basis indices of $`Y_m`$ to the initial basis indices of $`X_m`$ [↗](../definitions/grh_last_index_equiv.md). With no string indices, the [matrix-entry criterion for membership in the Bessel subgroup](grh_mem_bessel_group_iff.md) is vacuous. Hence the adelic Bessel subgroup $`B_{\mathcal G}`$ is $`G_Y`$, and [Definition A.283](../definitions/grh_rat_bessel.md) gives $`H=\Gamma_V\cap B_{\mathcal G}=\Gamma_V`$.

Let $`\mu_G`$ be the product of the compact-dual Cayley-chart Haar measures at the infinite places and the finite-adelic Haar measure giving $`K_f(E,Y_m)`$ mass one, as in [Definition A.155](../definitions/grh_space_quot_measure.md). In the formalization, $`\mu_H`$ is given by the subgroup measure construction for the rational Bessel subgroup. The Petersson product uses the quotient measure $`\mu_V`$ of $`V`$, given by the same construction for $`\Gamma_V`$. Both constructions use the default ambient volume $`\mu_G`$ on $`G_Y`$.

For a subgroup $`N\le G_Y`$, the [cutoff-weighted measure for a subgroup action](../definitions/grh_subgroup_qms.md) equips $`N`$ with its induced measurable structure and counting measure $`\#_N`$ and uses the action by left multiplication. A fixed choice operator selects a density $`\beta_N`$ using the [cutoff property](../definitions/grh_is_cutoff.md) that $`\beta_N`$ is measurable and satisfies

```math
\int_N^{-}\beta_N(ng)\,d\#_N(n)=1\qquad(g\in G_Y),
```

where $`\int^{-}`$ denotes the lower Lebesgue integral. The resulting [orbit measure defined by a chosen cutoff](../definitions/grh_orbit_measure.md) is $`\beta_N\mu_G`$. Since $`H=\Gamma_V`$ as subgroups of $`G_Y`$, their induced measurable structures, counting measures, and left actions agree. The two constructions therefore apply the same choice operator to the same predicate and give the same density. Thus $`\mu_H=\mu_V`$.

Since both sign vectors are all positive, relabelling the two matrix indices along $`\alpha`$ gives a group isomorphism $`r_\alpha:G_Y\to G_I`$. For $`g\in G_Y`$, the [rational-coordinate matrix formula for the inclusion of the definite factor](grh_rat_coord_matrix_incl_x.md) gives

```math
M_V\bigl(\mathcal i_{\mathcal G}(r_\alpha g)\bigr)
=(r_\alpha g)\oplus_{q_{\mathcal G},q_{\mathcal G}} I_0 ,
```

where $`M_V`$ is the rational-coordinate matrix map and $`I_0`$ is the identity on the empty string. The entry in position $`(y,y')`$ on the right is $`(r_\alpha g)_{\alpha(y),\alpha(y')}=\widetilde g_{y,y'}`$, where $`\widetilde g`$ is the adelic matrix of $`g`$. Since $`x_V=I_{Y_m}`$, the rational-coordinate conjugation formula ([The rational-coordinate matrix is conjugation by the adelic point](grh_rat_coord_matrix_eq.md)) gives $`M_V(u)=\widetilde u`$ for every $`u\in G_Y`$. Matrix injectivity ([An adelic unitary group element is determined by its matrix](grh_g_ext_mat.md)) now gives

```math
\mathcal i_{\mathcal G}(r_\alpha g)=g\qquad(g\in G_Y).
```

Let $`j:G_Y\times G(E,1_{\{*\}})\to G(E,1_{X_m})`$ be the block embedding of [Definition A.235](../definitions/grh_g_block_emb.md) for $`\alpha\sqcup\mathrm{id}:Y_m\sqcup\{*\}\simeq X_m`$. It satisfies the sign compatibility because $`\epsilon_{Y_m}=1`$. The adelic matrices of $`j(g,1)`$ and $`b(r_\alpha g)`$ both have the relabelled matrix of $`g`$ on $`I`$, bottom-right entry $`1`$, and zero mixed blocks. The same matrix injectivity gives $`j(g,1)=b(r_\alpha g)`$. Evaluating the hypothesis on $`F`$ at $`r_\alpha g`$ gives

```math
F(g)=F^{\mathrm{coeff}}(1,t)(\psi)\bigl(j(g,1)\bigr)\qquad(g\in G_Y).
```

By the [block-diagonal embedding of finite adelic unitary groups](../definitions/grh_border_u.md), the finite component of $`j((1,h),(1,1))`$ is $`\mathrm{diag}(h,1)`$, with indices relabelled by $`\alpha\sqcup\mathrm{id}`$.

Fix $`t`$. Let $`A`$ be the complex matrix of the chosen branching matrix and let $`v^+=v^+_{\kappa_Y,\ell}`$ be the highest weight coordinate vector. The space $`V`$ is standard, the block embedding has the required signs, and $`A`$ spans the branching maps for this embedding and the weights $`(\kappa,a_m)`$ and $`(\kappa_Y,a_m)`$ by the [chosen integral branching matrix and its spanning property](../definitions/grh_branching.md). Thus [block restriction of an algebraic form coefficient and its adelic period](grh_integral_alg_form_coeff_block_emb.md), applied with $`t`$ and $`v^+`$, supplies a scalar $`C_0`$ before $`x,\psi,F`$ are chosen.

Now choose $`x,\psi,F`$ satisfying the hypothesis. Put $`\widehat x=Tx`$ and let $`L_h=\langle\widehat x(h),\cdot\rangle_{G_{Y_m,\kappa_Y}}`$, which is complex-linear. By the recovery and conjugation formulas ([The algebraic matrix coefficient recovers the original automorphic form](grh_of_alg_form_to_alg_form.md) and [Complex conjugation of an algebraic-form coefficient in the definite case](grh_star_of_alg_form.md)), for all archimedean components $`z`$ and finite components $`h`$ we have

```math
\overline{x(z,h)}
=\overline{F_{\widehat x}(z,h)}
=L_h\bigl(\rho_Y(z)v^+\bigr),
```

where $`\rho_Y`$ is the complex-conjugate Weyl representation of weight $`(\kappa_Y,a_m)`$. By the definition of the space of adelic automorphic forms of the prescribed type on the unitary group of $`Y_j`$ [↗](../definitions/grh_form_y.md), $`x`$ is continuous, left $`\Gamma_V`$-invariant, and right invariant under some open finite-adelic subgroup. Its complex conjugate has the same properties. Take $`K_0=K_f(E,Y_m)`$. Every element of $`K_0`$ satisfies the congruence condition defining $`K(1)`$ in [Definition A.149](../definitions/grh_principal_level.md), so $`K(1)=K_0`$. This subgroup is open by [openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md). The block period lemma therefore applies with $`\Phi=\overline x`$, the family $`(L_h)`$, $`u=1`$, and $`K=K_0`$. Using $`[K_0:K_0]=1`$, the coefficient identity for $`F`$, and $`\mu_H=\mu_V`$ gives

```math
\int_{G_Y}F(g)\overline{x(g)}\,d\mu_H(g)=C_0J,\qquad
J=\int_{\Gamma_{I_{Y_m},f}\backslash G_f(E,Y_m)}
L_h\bigl(A\psi(\mathrm{diag}(h,1))\bigr)\,dh_{K_0}.
```

Here $`\Gamma_{I_{Y_m},f}`$ is the image of the rational unitary group of the standard space under the [finite adelic component of the rational unitary homomorphism](../definitions/grh_emb_fin.md), and $`dh_{K_0}`$ denotes the class integral normalized at $`K_0`$.

Set $`d_Y=|I^{\mathrm{Weyl}}(Y_m,\kappa_Y)|`$. Let $`\Phi_\tau:E\hookrightarrow\mathbb C`$ be the chosen embedding at $`\tau`$, and let $`e^{\mathrm{br}}_\tau`$ be the branching exponent. Put

```math
q=\prod_{\tau\mid\infty}\Phi_\tau(\overline\pi)^{e^{\mathrm{br}}_\tau}.
```

Choose a bijection from $`Y_m`$ to $`\{0,\ldots,|Y_m|-1\}`$, with empty target when $`Y_m`$ is empty, and use the same bijection at each infinite place. The [norm identity for a permutation array](grh_weyl_norm_sq_weyl_eval_perm_array.md) gives a vector in $`\mathbb C^{I^{\mathrm{Weyl}}(Y_m,\kappa_Y)}`$ of Weyl Gram squared norm $`1`$. An empty Weyl index set would give squared norm $`0`$, so $`d_Y>0`$. The [chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md) $`\pi`$ satisfies $`\pi\overline\pi=N(D)`$ in $`\mathcal O_E`$. By [Lemma A.306](grh_data_n_prime.md), $`N(D)`$ is prime. Its image in $`E`$ is nonzero since the CM field of [Definition A.351](../definitions/grh_data_e.md) has characteristic zero. Thus $`\overline\pi\ne0`$. Each $`\Phi_\tau`$ is injective, so every factor of $`q`$ is nonzero and $`q\ne0`$. The definition of $`S`$ gives

```math
(S\psi)(h)=q^{-1}A\psi(\mathrm{diag}(h,1)).
```

Since $`R\psi=T^{-1}(S\psi)`$, its underlying function is $`F_{S\psi}`$. By the [Petersson product for a pointed adelic unitary space](../definitions/grh_space_petersson.md), the pairing is

```math
\langle x,R\psi\rangle_{\mathrm{Pet}}
=\int_{G_Y}\overline{x(g)}\,F_{S\psi}(g)\,d\mu_V(g).
```

Apply [the integral of an automorphic function against an algebraic form on a standard unitary space](grh_integral_mul_eq_class_integral.md) to $`V`$, $`S\psi`$, $`\Phi=\overline x`$, $`(L_h)`$, and $`K=K_0`$, using the Harish–Chandra parameter property of $`\ell`$ and $`[K_0:K_0]=1`$. This yields

```math
\langle x,R\psi\rangle_{\mathrm{Pet}}
=d_Y^{-1}\int_{\Gamma_{I_{Y_m},f}\backslash G_f(E,Y_m)}
L_h\bigl(q^{-1}A\psi(\mathrm{diag}(h,1))\bigr)\,dh_{K_0}.
```

By linearity of $`L_h`$, the class integrand is $`q^{-1}u(h)`$, where $`u(h)=L_h(A\psi(\mathrm{diag}(h,1)))`$. Since $`q^{-1}\ne0`$, multiplication by $`q^{-1}`$ preserves the right stabilizer and support of $`u`$. In the class integral normalized at the subgroup $`K`$ [↗](../definitions/grh_class_integral.md), the normalizing index and class-sum weights therefore agree, and each weighted summand scales by $`q^{-1}`$. The weighted sums have the same support, so the scaling also holds when both sums are assigned zero by the infinite-support convention. Consequently

```math
\langle x,R\psi\rangle_{\mathrm{Pet}}=d_Y^{-1}q^{-1}J.
```

Taking $`C=C_0d_Yq`$ gives the required identity, with $`C`$ independent of $`x,\psi,F`$.

*Results from the literature on which this result depends:* Unitary group of a Hermitian form over a CM field, its real and adelic points, and its integral subgroup [V. Platonov and A. Rapinchuk, *Algebraic Groups and Number Theory*, §2.3.3, (2.21), pp. 84–85; §5.1, pp. 248–250].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/DegreeBounds.lean#L18-L34)

```lean
/-- Last step of the seesaw: a linear map R (restriction to Y_m) such that equality of the chains
through
R gives ι = B^Ψ, and each matrix coefficient of ψ, paired with a form x on Y_m, is a constant times
⟨x, Rψ⟩. -/
lemma Data.exists_last_stage_map {P} (D : Data P) {M} e : ∃ R : D.Stage M →ₗ[ℂ] _,
  (∀ {ϑ Ψ y} {φ : D.Column}, liftChainY ϑ M y = R (chainComb ϑ Ψ D.translateDatum M φ) → ι ϑ y =
  Bμ ϑ Ψ φ) ∧ ∀ t, ∃ C, ∀ x {ψ} {F : _ → ℂ}, (∀ k, F ((D.lastGrading e).inclX k) =
  algFormCoeff 1 t ψ (.blockEmb (e := .refl _) Sum.elim_one_one.symm (k, 1))) →
  (D.lastGrading e).ratBessel.qms[F * star x.1] = C * inner ℂ x (R ψ) := by
  obtain ⟨rfl, ⟨s⟩, w⟩ := e, D.isStd_spaceY, D.isHCParam_Y
  refine ⟨_ ∘ₗ D.restrictToY, (toAlgForm _ w).eq_symm_apply.1, fun t ↦
    (integral_algFormCoeff_blockEmb _ ?_ D.branching.2.2.2 t _).imp' (· * card _ * ∏ τ, _) fun C H x
    ψ F e ↦ have k := ofAlgForm_toAlgForm w x ▸
      star_ofAlgForm s; congr(∫ g, $((mul_comm ..).trans (congrArg _ ?_)) ∂$(?_)).trans
      ((H ψ _ 1 _ (Kf ..) x.2.conj.1 k).trans (congr(_ * $(integral_mul_eq_classIntegral w (Kf ..)
    x.2.conj.1 _ k)).trans
    (by simp [restrictToY]; field_simp [Finset.prod_ne_zero_iff]; rfl)).symm)⟩
  any_goals convert e (.reindex D.lastIndexEquiv (s ▸ rfl) g) <;> [apply (D.spaceY
    _).isEmbedding_ratCoordMatrix.2; apply G.ext_mat]
  repeat simp [inf_eq_left.2, LE.le, mem_besselGroup_iff, ← ext_iff, lastGrading,
    G.blockEmb, ↓ratCoordMatrix_inclX, ratCoordMatrix_eq, *]
```
