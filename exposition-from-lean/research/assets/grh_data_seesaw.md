---
type: lemma
title: "Seesaw identity for a chain of theta lifts"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_admissible_comb_reduced_vacuum, grh_exists_last_stage_map, grh_m_eq_two_mul_varrho_add_two, grh_unfold_stage_even, grh_exists_is_admissible_comb_unfolding, grh_exists_is_good_datum_of_invariant, grh_evaluated_datum_out, grh_map_pure, grh_pure_congr, grh_fin_eval_incl_x_fin, grh_lift_pure, grh_bind, grh_is_open_principal_level, grh_mem_ud4]
uses_definitions: [grh_is_good_datum, grh_poincare, grh_ramified_columns, grh_data_b_mu, grh_pair_eval_y, grh_last_grading, grh_cut_bound, grh_tensor_chain_pure, grh_evaluated_datum, grh_two_kernel_action, grh_lift_in_pairs, grh_data_lift_kernel, grh_chain2, grh_translated_upsilon, grh_parameters_2, grh_data_2, grh_data_twist, grh_data_translations, grh_column_level, grh_central_gen, grh_to_alg_form, grh_translate_datum, grh_columns_y, grh_last_entry, grh_admissible_translations, grh_integral_away, grh_is_jointly_invariant, grh_proj_on_fin_part, grh_tensor_chain, grh_data_stage, grh_tensor_chain_lift, grh_form_y, grh_subgroup_qms, grh_alg_form_coeff, grh_last_pair, grh_unfold_stage, grh_level_y, grh_reduced_vacuum, grh_tensor_chain_map, grh_incl_x_fin, grh_middle_pair, grh_theta_kernel_2, grh_pair_weil_finite, grh_lift_weil_fin, grh_chain_comb, grh_lift_chain_y, grh_chain_char, grh_chosen_level, grh_data_n_2, grh_data_pi, grh_g_prod, grh_hom_x, grh_is_level_2, grh_kf, grh_principal_level, grh_space_finite_part, grh_space_form, grh_space_petersson, grh_upsilon_u1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.seesaw"
  module: "New.Seesaw.SeesawTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/SeesawTheorem.lean"
  lines: "135-154"
  statement_hash: "a54a044b7572"
  proof_hash: "f19a323872a3"
---

## Statement

For every parameter record $`P`$ and every admissible datum $`D`$ over $`P`$, there exists a single $`c\in\mathbb C^\times`$ with the following property. For every twist $`\vartheta\in \mathrm{Twist}`$, there is a finitely supported function $`\Psi\colon \mathrm{Translations}\to\mathbb C`$ satisfying the good-datum condition for $`D`$ and $`\vartheta`$ such that, for every $`\phi\in \mathcal C_{\mathrm{ram}}`$,

```math
\iota_{\vartheta_0}\bigl(\mathcal P_D(c\phi)\bigr)=B_{\vartheta_0}^{\Psi}(\phi).
```

Here $`\vartheta_0`$ is the underlying tame character of $`\vartheta`$. A twist is a weight-zero automorphic character of the norm-one adelic group with specified tame residue characters, trivial off a finite set $`Q`$ and nontrivial at each place of $`Q`$. The set $`Q`$ is disjoint from its conjugate, and $`\ell=\prod_{w\in Q}\mathrm Nw`$ is coprime to $`g_{\mathrm{lev}}(D)N_{\mathrm{lev}}`$. The empty set is allowed, with $`\ell=1`$. A translation tuple has, for every $`j\in\mathbb N`$, a matrix over the finite adeles of $`E_D`$ with rows indexed by $`X_{j+1}`$ and columns by $`X_j`$.

The columns are the algebraic forms of weight $`(\kappa,0)`$ on the standard definite space $`X_0`$ fixed by the column congruence subgroup $`K^{\mathrm{col}}_0`$, where $`\kappa`$ is the column-multiplicity datum of $`D`$. The ramified columns are the image on this space of $`\prod_{w\mid \pi}(1-z_w)`$, where $`\pi`$ is the chosen algebraic integer of $`D`$ with $`\pi\overline{\pi}=N_{\mathrm{lev}}`$ and $`z_w`$ is the central translation given by the chosen central generator at $`w`$. In the displayed identity, $`c\phi`$ and $`\phi`$ are viewed in the full column space. The map $`\mathcal P_D`$ sends columns to the principal-level forms on $`Y_0`$. The map $`\iota_{\vartheta_0}`$ takes the chain of $`m=m_D`$ theta lifts through the $`Y_j`$ and then applies the passage $`F\mapsto\phi_F`$ to smooth algebraic forms. The map $`B_{\vartheta_0}^{\Psi}`$ takes the $`\Psi`$-weighted sum of the chains through the definite spaces $`X_j`$ with the translated vacuum data $`x\cdot\Upsilon_j`$ and then applies the branching restriction $`\mathrm{Res}^{X_m}_{Y_m}`$. Both sides lie in the space of smooth algebraic forms on $`Y_m`$ of weight $`(\kappa_Y,e^{\mathrm{det}}_D(m))`$.

The good-datum predicate requires that $`\Psi`$ be supported on the admissible translation families $`\mathrm{Adm}_D`$ at $`\ell N_{\mathrm{lev}}`$ and have coefficients in the ring of complex numbers integral away from $`\ell`$. If $`Q=\varnothing`$, it requires $`\sum_{u\in\mathrm{supp}\Psi}|\sigma(\Psi(u))|\le \exp({x_{D,\mathrm{scale}}}^{60})`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$. It also requires that the weighted translated data be jointly invariant, which tests the weighted tensor against every linear map to the final Weyl-coordinate space for all column-level tuples equal to the identity from stage $`m`$ onward. Finally, on every stage-zero algebraic form the weighted ordinary chain must equal the weighted chain of $`\varrho+1`$ pairs obtained by projecting the translated data onto the vacuum at the places dividing $`\pi`$, with the projection restricted to the finite part, and then forming the paired translation sums $`\mathrm{Pair}_D`$, where $`\varrho=\max\{\lfloor m/2\rfloor-1,0\}`$.

## Proof

Fix $`P`$ and $`D`$. Put $`p=\varrho+1`$, so $`m=2p`$ by [Lemma A.400](grh_m_eq_two_mul_varrho_add_two.md). Write $`H=B_{\mathrm{cut}}`$ and $`d_0=H^{2m}`$. The two level primes are positive integers ([Definition A.373](../definitions/grh_data_2.md)), so the formula for the cut bound in [Definition A.301](../definitions/grh_cut_bound.md) gives $`d_0\in\mathbb Z_{>0}`$.

For each $`j`$, put $`G_j=G_f(E_D,X_j)`$ and

```math
K_j^{\mathrm{int}}=K_f(E_D,X_j)=G_j\cap\mathrm{GL}_{X_j}(\widehat{\mathcal O}_{E_D}),
```

with the finite adelic group and its integral subgroup as in [Definition A.132](../definitions/grh_kf.md) and the integral adelic subring as in [Lemma A.87](grh_mem_ud4.md). [Definition A.388](../definitions/grh_column_level.md) gives $`K_D^{\mathrm{col}}(j)\subseteq K_j^{\mathrm{int}}`$. Let $`A=g_{\mathrm{lev}}(D)N_{\mathrm{lev}}`$ in $`\mathcal O_{E_D}`$. This is nonzero because $`g_{\mathrm{lev}}(D)`$ is the product of the two level primes and $`N_{\mathrm{lev}}`$ is prime ([Definitions A.358](../definitions/grh_g_prod.md) and [A.305](../definitions/grh_data_n_2.md)). The principal congruence subgroup $`K(A)`$ of $`G_j`$ ([Definition A.149](../definitions/grh_principal_level.md)) is open by [Openness of the principal congruence subgroup of the finite adelic unitary group](grh_is_open_principal_level.md). Each element of $`K(A)`$ is integral and congruent entrywise to the identity modulo $`A\widehat{\mathcal O}_{E_D}`$. By [Definition A.385](../definitions/grh_chosen_level.md), each chosen place lies above one of the two level primes. Hence $`A`$ belongs to its prime ideal, and each element of $`K(A)`$ reduces to the identity there. The chosen algebraic integer $`\pi`$ ([Chosen algebraic integer whose product with its conjugate is the level](../definitions/grh_data_pi.md)) satisfies $`N_{\mathrm{lev}}=\pi\overline\pi`$, so $`A\widehat{\mathcal O}_{E_D}\subseteq\pi\widehat{\mathcal O}_{E_D}`$, which gives the required last-row congruence. Therefore $`K(A)\subseteq K_D^{\mathrm{col}}(j)`$. The column level is open in $`G_j`$ because it is a union of cosets of $`K(A)`$. This gives both level conditions of [Definition A.137](../definitions/grh_is_level_2.md) at every stage.

Let $`S_j`$ be the finite part of the Weil model on $`\mathrm{Hom}(X_j,X_{j+1})`$ ([Finite part spanned by Heisenberg translates of the vacuum](../definitions/grh_space_finite_part.md) and The standard Hermitian space of maps from level $`j`$ to level $`j+1`$ [↗](../definitions/grh_hom_x.md)). Let $`V`$ be the length-$`p`$ tensor chain of $`S_{2i}\otimes_{\mathbb C}S_{2i+1}`$, with pair $`0`$ acting first in the lift. For a twist $`\vartheta`$ with underlying tame character $`\vartheta_0`$ and a stage-zero algebraic form $`\phi`$, let $`J_{\vartheta,\phi}\colon V\to\mathcal A_m^{\mathrm{sm}}`$ be the linear tensor-chain lift formed from the paired definite kernels with character $`\vartheta_0`$, starting at $`\phi`$. Each kernel uses $`K_D^{\mathrm{col}}(j)`$ on its source and supplies equivariance and open orbit stabilizers ([Definition A.492](../definitions/grh_data_lift_kernel.md)). The level check supplies the remaining hypothesis of the paired chain in [Definition A.318](../definitions/grh_chain2.md). On the pure tensor of a family of pair data, $`J_{\vartheta,\phi}`$ is the composite of the $`p`$ paired lifts by [Definition A.243](../definitions/grh_tensor_chain_lift.md) and [Evaluation of a tensor-chain lift on a pure tensor](grh_lift_pure.md).

Use the last-stage map $`R\colon\mathcal A_m^{\mathrm{sm}}\to\mathcal F_Y^{\mathrm{aut}}(m)`$ from [Lemma A.569](grh_exists_last_stage_map.md). Its first property gives the desired equality of $`\iota`$ and $`B^\Psi`$ once the $`Y`$-chain equals $`R`$ applied to the weighted definite chain. For its period property, let $`\mathcal Y`$ be the terminal grading, let $`\nu`$ be its cutoff-weighted measure for the rational Bessel subgroup, and let $`\jmath`$ be the inclusion of its definite factor. For each linear functional $`t`$ on the final definite Weyl-coordinate space choose the scalar $`\gamma(t)`$ from that property. If

```math
F(\jmath(g))=F^{\mathrm{coeff}}(1,t)(\psi)(\mathrm{diag}(g,1))
```

for all $`g`$ in the definite factor, with $`\psi\in\mathcal A_m^{\mathrm{sm}}`$, then for every $`\Xi\in\mathcal F_Y^{\mathrm{aut}}(m)`$,

```math
\int F\,\overline{\Xi}\,d\nu=\gamma(t)\langle\Xi,R\psi\rangle_{\mathrm{Pet}}.
```

For a finite tuple $`y`$, let $`E_\vartheta(y)\in V`$ be the pure tensor of the evaluated pair data $`\Upsilon^{\mathrm{ev}}(\vartheta_0,y,i)`$ for $`i<p`$ ([Definition A.328](../definitions/grh_pair_eval_y.md)). The pair $`i=p-1=\varrho`$ has string lengths $`1,0,0`$ and endpoint embedding $`g\mapsto\mathrm{diag}(g,1)`$ by [Arrow-pair data for a string of length one](../definitions/grh_last_pair.md). Apply [Lemma A.333](grh_unfold_stage_even.md) at this pair with archimedean endpoint $`1`$. The condition $`2i<2\varrho+1`$ holds, and the finite evaluation is that of the last arrow pair by definition. For each archimedean tuple $`\xi`$, choose the functional $`T_\xi`$ supplied before the tame character and column. For a column $`\phi`$ and a tuple $`y`$ with $`y_m=1`$ and $`y_0\in K_{D,\mathrm{chosen}}`$, the right translation is by $`(1,1)`$, and the paired lift is $`J_{\vartheta,\phi}(E_\vartheta(y))`$. Thus $`F=F^{\mathrm{unf}}(\vartheta_0,\phi,\xi,y,m,\mathcal Y)`$ meets the period hypothesis with $`t=T_\xi`$ and $`\psi=J_{\vartheta,\phi}(E_\vartheta(y))`$.

Apply [Lemma A.335](grh_exists_is_admissible_comb_unfolding.md) at $`k=m`$ with $`\mathcal Y`$ and the scalar function $`\xi\mapsto\gamma(T_\xi)`$. The required length is $`\max(2\varrho+1-m,0)=0`$. Let $`a`$ be the scalar supplied before choosing the tame character or a map on the finite quotients. Let $`C`$ be the scalar supplied by [Lemma A.331](grh_exists_is_admissible_comb_reduced_vacuum.md), uniform over all tame characters and tuples satisfying its integrality condition. Choose $`c=d_0/(aC)`$ if $`aC\ne0`$ and $`c=1`$ otherwise. In both cases $`c\in\mathbb C^\times`$ and depends only on the fixed data and choices made before the twist.

Now fix $`\vartheta`$. On $`\prod_j G_f(Y_j)/K^Y_D(\vartheta_0,j)`$ define $`S([y])=E_\vartheta(y)`$. Each evaluated pair datum is independent of the representatives by [Lemma A.330](grh_evaluated_datum_out.md), so the pure tensor is as well by [Lemma A.241](grh_pure_congr.md). Apply [Lemma A.335](grh_exists_is_admissible_comb_unfolding.md) with this $`S`$ and let $`w\in V`$ be the resulting vector. It is an admissible combination of the $`S([y])`$ for tuples integral at all places away from $`\ell`$, with denominator parameter $`1`$ and bound $`H^m`$ when $`Q=\varnothing`$. By [Lemma A.331](grh_exists_is_admissible_comb_reduced_vacuum.md), each such $`S([y])`$ is an admissible combination of $`C\,v^{\mathrm{red}}(u)`$ for $`u\in\mathrm{Adm}_D(\ell)`$, with denominator parameter $`d_0`$ and bound $`1`$. By [Composition of admissible linear combinations](grh_bind.md),

```math
w=C\sum_u r(u)v^{\mathrm{red}}(u),
```

where the finite coefficient family is supported on $`\mathrm{Adm}_D(\ell)`$, each $`d_0r(u)`$ is integral away from $`\ell`$, and $`\sum_u|\sigma(r(u))|\le H^m`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$ when $`Q=\varnothing`$. Set $`w'=caw`$. If $`aC\ne0`$, its reduced-vacuum coefficients are $`d_0r(u)`$, with bound $`d_0H^m=H^{2m}H^{2\varrho+2}`$ since $`\sigma`$ fixes $`d_0`$. If $`aC=0`$, $`w'=0`$ has the empty expansion.

For a tuple $`b_j\in K_D^{\mathrm{col}}(j)`$ with $`b_m=1`$, let $`\Omega_b`$ be the tensor-chain endomorphism induced by the pair actions of the definite kernels ([Definition A.319](../definitions/grh_two_kernel_action.md)). Let $`h_j=i_{\mathcal Y_j,f}(b_j)`$ for $`j<m`$ and $`h_j=1`$ otherwise, acting on the quotient tuples by left multiplication. For representatives $`y`$ of $`q`$, the tuple $`(h_jy_j)_j`$ represents $`h q`$. On each $`Y`$-edge, replacing $`y`$ by this tuple applies the rank-twisted Weil action of the pair of left multipliers to the translated datum by the representation law. The translation uses the twisted Weil action (Translation of the finite datum $`\Upsilon`$ by the twisted Weil action [↗](../definitions/grh_translated_upsilon.md)), with the rank twist as in [Definition A.236](../definitions/grh_lift_weil_fin.md). The finite evaluation equivariance of [Lemma A.300](grh_fin_eval_incl_x_fin.md) moves those operators through the arrow product and evaluation, taking as base characters the chain characters at edges $`2i`$ and $`2i+1`$ ([Chain character of the norm-one torus used for each lift](../definitions/grh_chain_char.md)). For $`i<\varrho`$ the endpoint embedding is the identity as in Data in $`\mathrm{arrow\,pairs}`$ for string lengths $`s,s-1,s-2`$ with the middle hyperbolic plane removed [↗](../definitions/grh_middle_pair.md). The actions on the two definite factors are therefore at $`(b_{2i},b_{2i+1})`$ and $`(b_{2i+1},b_{2i+2})`$. For $`i=\varrho`$, the terminal input is the identity, whose block embedding is $`b_m=1`$ by [Arrow-pair data for a string of length one](../definitions/grh_last_pair.md). On the definite factor at edge $`j`$, the two rank twists use $`|X_j|`$ and $`|X_{j+1}|`$, with the restriction of the splitting character to the norm-one ideles ([Restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md)) and the base character $`\mu^0_{j+1}(\vartheta_{\mathrm{aut}})^{j+1}`$, where $`\vartheta_{\mathrm{aut}}`$ is the automorphic character in $`\vartheta_0`$. These are the characters of the definite kernel at edge $`j`$ by [Definition A.492](../definitions/grh_data_lift_kernel.md). This gives equality on every pair factor. [Lemmas A.245](grh_map_pure.md) and [A.241](grh_pure_congr.md) therefore give

```math
\Omega_b S(q)=S(h q).
```

The invariance clause of [Lemma A.335](grh_exists_is_admissible_comb_unfolding.md) gives $`\Omega_b w=w`$, so $`\Omega_b w'=w'`$. The support, coefficient bounds, and invariance of $`w'`$ satisfy [Lemma A.321](grh_exists_is_good_datum_of_invariant.md). It gives a single good $`\Psi`$ for $`D`$ and $`\vartheta`$ such that, for every stage-zero algebraic form $`\phi`$,

```math
J_{\vartheta,\phi}(w')=\Theta^{\Psi,\mathrm{translate\,datum}}_{\vartheta_0,m}(\phi),
```

where the right-hand side is the weighted sum of translated theta-lift chains in [Lemma A.569](grh_exists_last_stage_map.md).

Fix a ramified column $`\phi`$ and take any $`\Xi\in\mathcal F_Y^{\mathrm{aut}}(m)=\mathcal A(Y_m,e_m)`$, the adelic automorphic form space at stage $`m`$ (Space of adelic automorphic forms of the prescribed type on the unitary group of $`Y_j`$ [↗](../definitions/grh_form_y.md)). Its pointwise conjugate $`z=\overline\Xi`$ is continuous, bounded, and invariant under the same left rational group and open right subgroup. If $`\overline{e_m}`$ is integrable for the archimedean Haar measure, $`e_m`$ is also integrable since their moduli agree. Boundedness of $`\Xi`$ gives integrability of the convolution integrand at each $`g`$. Conjugating the defining convolution identity for $`\Xi`$ from Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md) gives

```math
(R_\infty(\overline{e_m})z)(g)
=\int_{G_\infty}\overline{e_m(h)\Xi(g(h,1))}\,dh
=\overline{(R_\infty(e_m)\Xi)(g)}
=z(g).
```

If $`\overline{e_m}`$ is nonintegrable, the type condition is vacuous. Thus $`z\in\mathcal A(Y_m,\overline{e_m})`$, as required by the period clause.

Use $`L(v)=\langle\Xi,RJ_{\vartheta,\phi}(v)\rangle_{\mathrm{Pet}}`$, which is complex-linear in $`v`$ by the definition of the Petersson pairing ([Petersson product for a pointed adelic unitary space](../definitions/grh_space_petersson.md)). At $`k=m`$, the period clause in [Lemma A.335](grh_exists_is_admissible_comb_unfolding.md) uses the same terminal grading and cutoff-weighted measure $`\nu`$ as [Lemma A.569](grh_exists_last_stage_map.md). For every $`\xi,y`$ in the period hypothesis for which $`F^{\mathrm{unf}}z`$ is integrable, the last-stage formula identifies its integral against $`\nu`$ as $`\gamma(T_\xi)L(S([y]))`$. The period clause therefore gives

```math
\left\langle\Xi,\Theta^Y(\vartheta_0,m)\bigl(\mathcal P_D(\phi)\bigr)\right\rangle_{\mathrm{Pet}}
=aL(w)
=\left\langle\Xi,RJ_{\vartheta,\phi}(aw)\right\rangle_{\mathrm{Pet}}.
```

Both second arguments lie in $`\mathcal F_Y^{\mathrm{aut}}(m)`$. Testing with their difference and using positive definiteness of the Petersson pairing makes them equal (Complex vector space of adelic automorphic forms of type $`e`$ [↗](../definitions/grh_space_form.md)). By complex linearity of $`\mathcal P_D`$, $`\Theta^Y(\vartheta_0,m)`$, $`R`$, and $`J_{\vartheta,\phi}`$, multiplication by $`c`$ gives

```math
\Theta^Y(\vartheta_0,m)\bigl(\mathcal P_D(c\phi)\bigr)
=RJ_{\vartheta,\phi}(w')
=R\bigl(\Theta^{\Psi,\mathrm{translate\,datum}}_{\vartheta_0,m}(\phi)\bigr).
```

The ramified column belongs to the full column space by [Definition A.391](../definitions/grh_ramified_columns.md), and $`\mathcal P_D(c\phi)`$ belongs to the principal-level form space from which the $`Y`$-chain starts ([Definitions A.690](../definitions/grh_poincare.md) and [A.334](../definitions/grh_lift_chain_y.md)). The first property of $`R`$ in [Lemma A.569](grh_exists_last_stage_map.md) gives

```math
\iota_{\vartheta_0}\bigl(\mathcal P_D(c\phi)\bigr)=B_{\vartheta_0}^{\Psi}(\phi).
```

The scalar $`c`$ was chosen before $`\vartheta`$, and $`\Psi`$ for the fixed twist was chosen before $`\phi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/SeesawTheorem.lean#L135-L154)

```lean
/-- The seesaw identity: there is a non-zero complex number c such that for every twist ϑ some good
datum Ψ (`Data.IsGoodDatum`) has ι(𝒫(cφ)) = B^Ψ φ for all ramified columns φ; 𝒫 is the Poincaré
series, ι = `Data.ι` the chain of m theta lifts through the spaces Y_j, and B^Ψ = `Data.Bμ` the
chain
through the definite spaces X_j with finite datum Ψ, restricted to Y_m.

Seesaw identity for a chain of theta lifts. -/
lemma seesaw : ∃ c : ℂˣ, ∀ ϑ, ∃ Ψ, IsGoodDatum ϑ Ψ ∧ ∀ φ,
  ι ϑ (D.poincare ((c.1 • D.ramifiedColumns.subtype) φ)) = Bμ ϑ Ψ φ := by
  choose C hC using D.exists_isAdmissibleComb_reducedVacuum
  choose R B c A using D.exists_last_stage_map D.m_eq_two_mul_varrho_add_two
  choose T H using (unfoldStage_even · _ .refl _ (by simp [pairEvalY]; rfl) 1)
  choose a w s₁ s₂ G using D.exists_isAdmissibleComb_unfolding _ le_rfl
    (D.lastGrading D.m_eq_two_mul_varrho_add_two) (by omega) (c ∘ T)
  refine ⟨normUnit (a * C / (D.cutBound ^ (2 * D.m))), fun ϑ ↦ (D.exists_isGoodDatum_of_invariant ϑ
    (.normUnit_smul a NeZero.out ((s₁ fun q ↦ pure (evaluatedDatum ϑ (q · |>.out)) _).bind _ 1 fun
    y _ ↦ by simpa [evaluatedDatum_out] using hC ϑ _ (y · |>.2))) fun b a ↦ ?_).imp
    fun Ψ ↦ .imp_right fun e φ ↦ B (.trans (ext_inner_left ℂ fun Ξ ↦ ?_) congr(R $(e _)))⟩
  · simp; congr; apply s₂ _ b
    simp only [← Quotient.mk_smul_out, evaluatedDatum_out, twoKernelAction, TensorChain.map_pure]
    clear * - a
    exact fun q ↦ (pure_congr fun i hi ↦ by cases hi <;> simp (disch := lia) only [evaluatedDatum,
      translatedUpsilon, *, smul_eq_mul, ← Prod.mk_mul_mk, map_mul, pairEvalY, Module.End.mul_apply,
      dite_eq_left, dite_eq_right] <;> apply_rules [ArrowPair.finEval_inclXFin, map_one]).symm
  simpa [inner_smul_right] using! G _ ⟨_, Ξ.2.conj⟩ φ (innerₛₗ ℂ Ξ ∘ₗ R ∘ₗ lift
    (TensorChain.liftInPairs (D.liftKernel ϑ · |>.lift)) φ (_ + 1)) fun ξ y a b _ ↦
    (A _ Ξ (by simpa [a] using! H ξ ϑ φ y b)).trans (by simp [evaluatedDatum_out, chain₂])
```
