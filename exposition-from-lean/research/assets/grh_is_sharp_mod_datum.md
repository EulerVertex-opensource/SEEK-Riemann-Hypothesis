---
type: lemma
title: "Sharpness of modular Weil data at principal congruence level"
status: draft
source:
  kind: note
depends_on: [grh_is_primitive_matrix_of_lift_fn_ne_zero, grh_name_mem_finite_part, grh_proj_on_name_vac_elem, grh_std_level_index_level_of_subgroup, grh_integrated_name, grh_mod_datum_vac_vector, grh_pair_weil_mod_datum_kf, grh_apply_det_eq_char_of_tame_part, grh_pair_weil_apply, grh_omega_name, grh_data_inner_name, grh_mem_local_level, grh_proj_on_vac_elem, grh_data_inner_vac_elem_vac_elem, grh_local_inner_lift_fn, grh_vac_elem_mem_finite_part, grh_proj_on_integrated, grh_mem_kf_iff, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_has_weight, grh_is_sharp, grh_space_hom, grh_modulus_lift_fn, grh_vec_to_mat, grh_vac_elem, grh_level_of_subgroup, grh_weil_matrix_coeff, grh_local_inner, grh_weil_data, grh_space_2, grh_name, grh_proj_on, grh_integrated, grh_pair_weil, grh_is_clean, grh_is_schwartz_bruhat_2, grh_kf, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isSharp_modDatum"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "451-470"
  statement_hash: "e80782d6851d"
  proof_hash: "c660bc9b995c"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\mathfrak m`$ be a nonzero ideal of $`\mathcal O_E`$ coprime to its complex conjugate. Write $`R=\mathcal O_E/\mathfrak m`$ for the residue ring, let $`\mathcal P=\mathrm{places}(\mathfrak m)`$ be the set of finite places dividing $`\mathfrak m`$, and put $`\mathcal P_0=\mathcal P\cup\overline{\mathcal P}`$. Let $`n`$ and $`m`$ be finite index sets and let $`s\colon n\to\{\pm1\}`$ and $`t\colon m\to\{\pm1\}`$ be sign functions. Equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`S`$ and $`T`$ be [spaces of adelic Gram points](../definitions/grh_space_2.md) of signs $`s`$ and $`t`$. Each consists of a Gram matrix over $`E`$ and an invertible adelic frame in which the Gram matrix becomes the diagonal sign matrix at every infinite place and the identity at every finite place.

Let $`b`$ be a continuous circle-valued character of the norm-one adeles of $`E`$, trivial on rational norm-one elements. Assume that either $`s(i)=s(j)`$ for every $`i,j\in n`$ or $`\mathcal P`$ is nonempty. Fix $`L\in\mathrm{Mat}_{n\times m}(R)`$ and $`F\colon\mathrm{Mat}_{m\times n}(R)\to\mathbb C`$ such that, for every $`y\in\mathrm{Mat}_{m\times n}(R)`$, $`F(y)\ne0`$ implies $`Ly=I_n`$. Let $`\gamma`$ assign an integer to each infinite place and let $`\psi_w`$ be a complex-valued multiplicative character of the residue field at each finite place $`w`$. Suppose $`b`$ [has weight](../definitions/grh_has_weight.md) $`\gamma`$ with tame residue characters $`\psi`$. Thus all but finitely many $`\psi_w`$ are trivial, and on a norm-one adele $`u`$ with integral finite part, $`b(u)`$ is the product of the archimedean factors $`u_v^{\gamma(v)}`$ and the tame factors $`\psi_w(u_f\bmod w)`$. Assume that $`\psi_w`$ is the trivial multiplicative character for every $`w\notin\mathcal P`$ and that $`Q=\sum_{y\in\mathrm{Mat}_{m\times n}(R)}|F(y)|^2\ne0`$.

Put $`V=\mathrm{Hom}(S,T)`$ with its induced [space structure](../definitions/grh_space_hom.md), and let $`\varphi^\circ_V`$ be its [adelic vacuum](../definitions/grh_vac_elem.md). Define $`\widetilde F=\mathrm{infl}_{\mathfrak m}(F\circ\mathrm{vec}^{-1})`$ on finite adelic $`m\times n`$ matrices, the [inflation](../definitions/grh_modulus_lift_fn.md) of $`F`$, by applying $`F`$ to the entrywise reduction modulo $`\mathfrak m`$ when the matrix is integral at all places of $`\mathcal P`$, and by assigning zero otherwise. In forming this reduction one first sets the components outside $`\mathcal P`$ to zero. Let $`D=\mathcal N_{\mathcal P}(\widetilde F)\varphi^\circ_V`$, using the [naming map](../definitions/grh_name.md) $`\mathcal N_{\mathcal P}`$ of $`V`$ and the identification of matrix entries with coordinates indexed by $`m\times n`$ via $`\mathrm{vec}^{-1}`$, which [reshapes a function on index pairs into a matrix](../definitions/grh_vec_to_mat.md). Let $`G_f`$ be the finite adelic unitary group of the identity form on the $`n`$ coordinates, let $`K_0`$ be its [standard integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), and let $`J=K_{\mathfrak m}(\{1\})`$ be the kernel of reduction $`K_0\to\mathrm{GL}_n(R)`$, the [level cut out](../definitions/grh_level_of_subgroup.md) by the trivial subgroup, viewed as a subgroup of $`G_f`$.

Then $`D`$ is [sharp](../definitions/grh_is_sharp.md) for $`(b,\mathcal P_0,J,c)`$ with mass

```math
c=\frac{Q}{\#(R^{m\times n})\,\#\mathrm{GL}_n(R)}.
```

In detail, $`\langle D,D\rangle_V\ne0`$ and $`D`$ belongs to the span of the finite Heisenberg translates of $`\varphi^\circ_V`$. For every set $`A`$ of finite places and every $`v`$ in the archimedean Fock space of $`V`$, if $`A\cap\mathcal P_0=\varnothing`$, the [finite-place averaging operator](../definitions/grh_proj_on.md) $`P^A_V`$ fixes $`D_v=I_V(v)D`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md). For every $`g\in G_f`$ with $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$ at every $`w\notin\mathcal P_0`$, the diagonal [matrix coefficient](../definitions/grh_weil_matrix_coeff.md) $`c^b_{D,D}((1,g))=\langle D,\omega_{1,b}((1,g),1)D\rangle_V`$, with $`\omega_{a,b}`$ the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md), equals $`\langle D,D\rangle_V`$ on $`J\cap K_0`$ and is zero elsewhere. Here $`(1,g)`$ has trivial archimedean component. The quotient $`\langle D,D\rangle_V/[K_0:J\cap K_0]`$ equals the displayed mass. Finally, for every such Fock vector $`v`$, $`D_v`$ is [clean](../definitions/grh_is_clean.md). This means that either all signs of $`s`$ agree or there exist a conjugate-disjoint set $`A'`$, a function $`\Psi`$ that is [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`A'`$, a finite place $`w`$, and a datum $`f`$ on $`V`$ such that $`D_v=\mathcal N_{A'}(\Psi)f`$ and every $`X`$ with $`\Psi(X)\ne0`$ has a left inverse after evaluation at $`w`$. The unit ideal is allowed, with $`\mathcal P`$ empty and $`R`$ the zero ring.

## Proof

The modulus condition gives $`\mathcal P\cap\overline{\mathcal P}=\varnothing`$. Denote $`\#(R^{m\times n})`$ by $`N`$. For any function $`F'`$ on $`\mathrm{Mat}_{m\times n}(R)`$, under the coordinate identification by matrix entries via $`\mathrm{vec}^{-1}`$, its lift $`\widetilde{F'}=\mathrm{infl}_{\mathfrak m}(F'\circ\mathrm{vec}^{-1})`$ is Schwartz–Bruhat above $`\mathcal P`$ by [part 6 of completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md); in particular this applies to both $`\widetilde F`$ and $`\widetilde{F'}`$. Let $`D(F')=\mathcal N_{\mathcal P}(\widetilde{F'})\varphi^\circ_V`$. Since $`\mathcal P\cap\overline{\mathcal P}=\varnothing`$ and both $`\widetilde F`$ and $`\widetilde{F'}`$ are Schwartz–Bruhat above $`\mathcal P`$, the [factorization of the mixed-model inner product](grh_data_inner_name.md) identifies $`\langle D,D(F')\rangle_V`$ with the [local inner product](../definitions/grh_local_inner.md) of the two lifts times the self-pairing of the projected vacuum. Since [the projection fixes the vacuum vector](grh_proj_on_vac_elem.md), and by the [normalization of the adelic vacuum](grh_data_inner_vac_elem_vac_elem.md), that self-pairing is one. The local inner product is the normalized finite pairing by the [local inner product of lifted residue-ring functions](grh_local_inner_lift_fn.md). Reindexing the sum from functions on $`m\times n`$ to matrices therefore gives

```math
\langle D,D(F')\rangle_V=\frac{1}{N}\sum_{y\in\mathrm{Mat}_{m\times n}(R)}\overline{F(y)}F'(y).
```

In particular $`\langle D,D\rangle_V=Q/N\ne0`$, since the finite matrix set contains the zero matrix. [The vacuum element lies in the finite part](grh_vac_elem_mem_finite_part.md), and since [the naming operator preserves the finite part](grh_name_mem_finite_part.md), $`D`$ belongs to it as well. For $`A`$ disjoint from $`\mathcal P_0`$, [projections away from the conjugation closure fix named vacuum vectors](grh_proj_on_name_vac_elem.md), so $`P^A_V`$ fixes $`D`$. Since the [finite-place projection commutes with the integrated archimedean Heisenberg action](grh_proj_on_integrated.md), it also fixes $`D_v`$.

We will use the following support consequence twice. Every residue matrix on which $`F`$ is nonzero has the left inverse $`L`$. Thus [local primitivity wherever the adelic lift is nonzero](grh_is_primitive_matrix_of_lift_fn_ne_zero.md), applied with the matrix of coordinate labels $`(i,j)`$, shows that whenever $`\widetilde F(X)\ne0`$, the matrix $`X_w`$ has integral entries and an integral left inverse at every $`w\in\mathcal P`$.

Fix $`g\in G_f`$ that belongs to $`\mathrm{GL}_n(\mathcal O_w)`$ locally for every $`w\notin\mathcal P_0`$. First suppose $`g\in K_0`$, and write $`r`$ for its reduction in $`\mathrm{GL}_n(R)`$. [The modulus datum at the Gaussian vacuum](grh_mod_datum_vac_vector.md) identifies $`D`$ with the modular datum for $`F`$ and the archimedean vacuum vector. Hence the [action of integral finite adelic unitary elements on modulus data](grh_pair_weil_mod_datum_kf.md), applied with the identity in the second unitary factor, sends $`D`$ to $`b(\det(1,g))^{-1}D(F_r)`$, where $`F_r(y)=F(yr)`$. By the finite pairing formula, the coefficient is

```math
b(\det(1,g))^{-1}\frac{1}{N}\sum_{y\in\mathrm{Mat}_{m\times n}(R)}\overline{F(y)}F(yr).
```

If $`r=I_n`$, the determinant character is one. Indeed the [identification of the determinant under an automorphic character with the tame-part character](grh_apply_det_eq_char_of_tame_part.md) expresses $`b(\det(1,g))`$ as the tame character of $`\det r`$, using the triviality of the tame part off $`\mathcal P`$. Its value at $`1`$ is one. In this case the coefficient is $`Q/N`$ and $`g\in J`$. If $`r\ne I_n`$, a nonzero summand would give both $`Ly=I_n`$ and $`L(yr)=I_n`$. Associativity gives $`L(yr)=(Ly)r=r`$, a contradiction. Every summand is therefore zero.

Now suppose $`g\notin K_0`$. Since $`J\subseteq K_0`$, the required coefficient is zero. By the [evaluation of the twisted Weil representation of a unitary pair](grh_pair_weil_apply.md) the pair action is a scalar times the ordinary Weil operator for the action $`h`$ on $`V`$ given in matrix coordinates by $`X\mapsto Xg^{-1}`$. Here the action on finite coordinates follows from the Hom action $`\rho_{\mathrm{Hom}}`$, and its inverse acts by $`X\mapsto Xg`$. By the second identity of the [Weil action on mixed-model names](grh_omega_name.md), the ordinary Weil operator sends $`D`$ to $`\mathcal N_{\mathcal P}(X\mapsto\widetilde F(Xg))U_g`$. The auxiliary datum $`U_g`$ is the ordinary Weil operator for $`h`$ applied to $`\mathcal N_{\mathcal P}(\mathbf 1_{\mathcal P}\circ h)\varphi^\circ_V`$, where $`\mathbf 1_{\mathcal P}`$ indicates integrality at every place in $`\mathcal P`$ and the pullback uses the finite action. The function $`X\mapsto\widetilde F(Xg)`$ is Schwartz–Bruhat above $`\mathcal P`$ by [part 4 of completeness of the vacuum model and Schwartz–Bruhat functions at finite places](grh_weil_model_complete_schwartz_bruhat.md), since this is pullback of $`\widetilde F`$ by the invertible linear action of $`h^{-1}`$ on the finite adelic coordinates. By the [factorization of the mixed-model inner product](./grh_data_inner_name.md) and linearity in the second entry, the coefficient is a scalar multiple of

```math
\int_{\{X\,\mid\, X\text{ is integral at every }w\notin\mathcal P\}}\overline{\widetilde F(X)}\,\widetilde F(Xg)\,d\mu(X),
```

where $`\mu`$ is the finite adelic Haar measure giving the standard lattice mass one. At any point where the integrand is nonzero, both $`X_w`$ and $`(Xg)_w=X_wg_w`$ are primitive integral matrices for every $`w\in\mathcal P`$, by the support consequence above. The cancellation equivalence that left multiplication by a primitive matrix preserves and reflects primitivity makes $`g_w`$ primitive integral. Explicitly, multiplying $`X_wg_w`$ by an integral left inverse of $`X_w`$ gives $`g_w`$, and multiplying $`X_w`$ by an integral left inverse of $`X_wg_w`$ gives $`g_w^{-1}`$. Thus $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$, as in the characterization of primitive matrices by the general linear group over a subring. By the integrality of local unitary components at conjugate places, the same local membership holds at the conjugate places. The hypothesis on $`g`$ supplies membership at the remaining places. Now the place-by-place test for membership in $`K_0`$ gives $`g\in K_0`$, a contradiction. The integrand vanishes pointwise on the integration domain, so the integral is zero. This proves the matrix coefficient identity in both cases.

By the [standard level index of a subgroup defined by reduction](grh_std_level_index_level_of_subgroup.md), the standard level index of $`J`$ equals the index of the trivial subgroup in $`\mathrm{GL}_n(R)`$. This is $`\#\mathrm{GL}_n(R)`$, which is finite and positive. Dividing $`Q/N`$ by that index gives the claimed mass.

Finally, fix an archimedean Fock vector $`v`$. If all signs of $`s`$ agree, the first alternative in the definition of a clean vector applies. Otherwise the sign-or-place hypothesis gives a place $`w\in\mathcal P`$. Use the witnesses $`A'=\mathcal P`$, $`\Psi=\widetilde F`$, this $`w`$, and $`f=I_V(v)\varphi^\circ_V`$. The set $`\mathcal P`$ is conjugate-disjoint, the lift is Schwartz–Bruhat above $`\mathcal P`$, and the integral left inverses on its support are left inverses over $`E_w`$. The equality $`D_v=\mathcal N_{\mathcal P}(\widetilde F)f`$ holds because [the integrated Fock action commutes with the finite-adelic name operator](grh_integrated_name.md). These are all the conditions for $`D_v`$ to be clean, completing the proof.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L451-L470)

```lean
/-- Suppose the signs of S agree or 𝔪 ≠ (1), b has trivial tame part off 𝔪, and F ≠ 0 on
matrices mod 𝔪 has Ly = 1 on its support, L fixed. Then F ⊗ vac is sharp for principal level
𝔪, at the places dividing 𝔪𝔪̄. -/
lemma isSharp_modDatum b (hn : (∀ i j, s i = s j) ∨ Nonempty 𝔪.places) (L : Matrix n m 𝔪.ResRing)
  {F : Matrix m n _ → ℂ} (u : ∀ y, F y ≠ 0 → L * y = 1) {γ ψ} [hb : AutChar.HasWeight b γ ψ] (hψ :
  ∀ w ∉ 𝔪.places, ψ w = 1) (ne : star F ⬝ᵥ F ≠ 0) : IsSharp b 𝔪.places.conjClosure
  ((S.hom T).name 𝔪.places (𝔪.liftFn (F ∘ vecToMat)) (Space.vacElem _)) (𝔪.levelOfSubgroup ⊥)
  (star F ⬝ᵥ F / Fintype.card (m × n → 𝔪.ResRing) / Fintype.card (GL n 𝔪.ResRing)) := by
  erw [← comp_equiv_dotProduct_comp_equiv _ _ (.curry ..)] at *
  have q := isPrimitiveMatrix_of_liftFn_ne_zero Prod.mk fun _ ↦ (⟨L, u _ ·⟩)
  refine ⟨by simpa, Space.name_mem_finitePart .., by simp_all [Space.projOn_name_vacElem], fun g _ ↦
    ?_, by simp [Modulus.stdLevelIndex_levelOfSubgroup]; rfl, fun _ ↦ hn.imp_right fun ⟨w⟩ ↦ ⟨_, _,
    _, _, by simp, inferInstance, fun _ ↦ (q w.2 ·|>.2.imp (by tauto)), Space.integrated_name ..⟩⟩
  by_cases k :
    g ∈ Kf E n; erw [weilMatrixCoeff, ← modDatum_vacVector, pairWeil_modDatum_Kf _ _ _ _ _ ⟨g, k⟩ 1]
  split <;> simp_all [hb.apply_det_eq_charOfTamePart hψ ⟨g, k⟩]
  exact .inr (Finset.sum_eq_zero (by simp; grind [=_ Matrix.mul_assoc, Units.val_eq_one]))
  rw [weilMatrixCoeff, pairWeil_apply, (Space.omega_name ..).2, map_smul, Space.dataInner_name,
    localInner, MeasureTheory.setIntegral_eq_zero_of_forall_eq_zero] <;> simp_intro .. [k]
  by_contra! c
  have o w h : IsPrimitiveMatrix _ (g.atPlace w).1 :=
    (q h c.1).mul_iff.1 (Matrix.map_mul.subst (q h c.2 :))
  grind [mem_Kf_iff, Gf.atPlace_star_mem_iff, mem_localLevel, isPrimitiveMatrix_iff_mem_intGL]
```
