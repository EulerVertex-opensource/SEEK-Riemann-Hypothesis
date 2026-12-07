---
type: lemma
title: "Bound on the total normalized loss of the row and Tate blocks"
status: draft
source:
  kind: note
depends_on: [grh_exists_induces_place, grh_block_defect_le_at_place, grh_obeying_crys_rels, grh_in_class_of_is_lattice_in, grh_in_class_of_jointly_injective, grh_rel_length_obeying_cocycles_le, grh_exists_inertia_eigenvalues, grh_is_tame_type_of_roots, grh_sum_complex_emb_of_le, grh_t_odd, grh_in_class_is_pot_crys, grh_index_eq_card_range, grh_finrank_eq_two_mul_card_infinite_place, grh_is_primitive_root_zeta, grh_exists_jump_of_linear_independent]
uses_definitions: [grh_is_apt, grh_is_row_2, grh_is_labelled_column, grh_twisted_label, grh_row_block_index, grh_coeff_ring, grh_block_rep_2, grh_data_e, grh_place_over, grh_norm_length, grh_block_loss, grh_data_f, grh_loss_2, grh_the_prime, grh_unram_cm_field, grh_places_above_g, grh_parameters_2, grh_data_2, grh_aux_pair_2, grh_data_twist, grh_is_row_type, grh_coeff_emb, grh_in_class, grh_poly_kills_at, grh_is_tame_type, grh_places_dividing, grh_parameters_e, grh_parameters_n1, grh_is_lattice_in]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sum_blockLoss_le"
  module: "New.Selmer.RibetElement"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/RibetElement.lean"
  lines: "80-114"
  statement_hash: "54d7a817f58a"
  proof_hash: "5688f1951ead"
---

## Statement

Fix a prime $`\ell`$, a ring isomorphism $`\iota_\ell\colon\mathbb C\simeq\overline{\mathbb Q}_\ell`$, [admissible parameters](../definitions/grh_parameters_2.md) $`P`$, and an [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$. Let $`E`$ be the CM field of $`D`$, $`G=\mathrm{Gal}(\Omega/E)`$ for the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$ containing the chosen image of $`E`$, and $`f`$ the number of infinite places of $`E`$. Write $`r_D`$ and $`t_D`$ for the row rank and the auxiliary rank parameter of $`D`$, and $`g_0,g_1`$ for its level primes. Let $`Y,n,r`$ be finite index sets and $`t\in\mathbb N`$. Fix an [auxiliary pair](../definitions/grh_aux_pair_2.md) $`V`$ for $`(E,r,n)`$, a [twist](../definitions/grh_data_twist.md) $`\vartheta\in\mathrm{Twist}`$, and polynomials $`c_a\in k(w^{\mathrm{ch}}_a)[X]`$ for $`a\in I_{\mathrm{ch}}`$, the chosen indices of $`V`$ with chosen places $`w^{\mathrm{ch}}_a`$, where $`k(v)`$ is the residue field at $`v`$. Assume that $`V`$ and $`c`$ are [apt](../definitions/grh_is_apt.md) for $`\vartheta`$.

Let $`\tau,\tau'`$ assign a finite multiset of integers to each embedding $`E\hookrightarrow\mathbb C`$, and let $`S`$ be any set of finite places of $`E`$. Let $`R\colon G\to\mathrm{GL}_r(\overline{\mathbb Q}_\ell)`$ and $`R'_x\colon G\to\mathrm{GL}_n(\overline{\mathbb Q}_\ell)`$ for $`x\in Y`$ be group homomorphisms. Assume that $`R`$ satisfies the [row conditions](../definitions/grh_is_row_2.md) for $`t`$ and $`\tau`$. For every $`x\in Y`$ assume that $`R'_x`$ is a [labelled column](../definitions/grh_is_labelled_column.md) for $`V`$, $`c'`$, $`t`$, $`\tau'`$ and $`S`$, where $`c'_a=\tilde c_a(X-1)^t`$. Here the [twisted label](../definitions/grh_twisted_label.md) $`\tilde c_a`$ is obtained by scaling the roots of $`c_a`$ by the residue-field unit naming the inverse of the tame character of $`V`$ at its $`a`$-th chosen place.

Put $`I=\{\ast\}\sqcup\{e\in\mathbb N:e< t\}`$, with $`B_\ast=r`$ and $`B_e`$ a singleton. Fix a bijection $`\epsilon\colon\coprod_{i\in I}B_i\to n`$ and an index $`\pi\in Y`$. For all sufficiently large coefficient rings $`O`$, ordered by inclusion, the following holds. A coefficient ring is the ring of integers of a finite Galois extension of $`\mathbb Q_\ell`$ inside $`\overline{\mathbb Q}_\ell`$. Take any monoid homomorphisms $`T,T_0\colon G\to\mathrm{Mat}_r(O)`$ and $`u_x\colon G\to\mathrm{Mat}_n(O)`$ for $`x\in Y`$, and any function $`M\colon I\to\mathbb N`$. Set $`\rho_\ast=T`$ and let $`\rho_e`$ be the one-dimensional representation given by the $`-e`$ power of the $`\ell`$-adic cyclotomic character. Assume that for every $`g\in G`$, $`u_\pi(g)`$ is the block diagonal matrix with blocks $`\rho_i(g)`$, reindexed on both axes by $`\epsilon`$. Assume that each $`u_x`$ is an integral form of $`R'_x`$ and that $`T_0`$ is an integral form of $`R`$. Being an integral form means that the matrices become conjugate by a single invertible change of basis over $`\overline{\mathbb Q}_\ell`$ for all $`g`$. Finally, assume that $`T`$ and $`T_0`$ agree on the decomposition group of the chosen place of $`\Omega`$ above each finite place $`v\mid\ell`$ of $`E`$. Then

```math
\sum_{i\in I}\lambda_O\!\bigl(\mathrm{loss}_{\mathrm{blk}}(\rho_i,u;M(i))\bigr)
\le 4\,|r|\,f\,\mathrm{loss}(D,\ell).
```

Here $`\mathrm{loss}(D,\ell)`$ is the nonnegative real constant given by the [local loss](../definitions/grh_loss_2.md) of $`D`$ at $`\ell`$. For a block $`\rho`$, the [block loss](../definitions/grh_block_loss.md) $`\mathrm{loss}_{\mathrm{blk}}`$ is the $`O`$-module length of $`A/(A\cap C)`$ at modulus $`\ell^m`$, with $`m`$ the indicated exponent. The module $`A`$ consists of all $`\rho`$-cocycles with values in $`(O/\ell^m O)^{B}`$, where $`B`$ indexes the block, satisfying $`\sum_g\theta(g)z(g)=0`$ for every finitely supported $`\theta\colon G\to O`$ such that $`\sum_g\theta(g)(u_x(g)-1)=0`$ for every $`x\in Y`$. The module $`C`$ consists of functions whose restriction at every chosen decomposition group satisfies, modulo $`\ell^m O`$, every finitely supported matrix relation satisfied by all integral crystalline cocycles of the restricted block. The modulus $`m=0`$ gives the zero quotient ring. The [normalized length](../definitions/grh_norm_length.md) $`\lambda_O`$ multiplies ordinary length by the valuation of a uniformizer of $`O`$, with the valuation normalized by $`v_O(\ell)=1`$. The inequality is in $`[0,\infty]`$.

## Proof

Put $`d=|r|`$, $`b=t_D`$, and $`\mathcal L=\mathrm{loss}(D,\ell)`$. For each $`v\mid\ell`$, let $`A_v`$ be the [chosen valuation subring](../definitions/grh_place_over.md) of $`\Omega`$ over $`v`$ and let $`H_v`$ be its decomposition group in $`G`$. The local chart $`\iota_{\ell,v}`$ gives an embedding $`e_v\colon E\hookrightarrow\overline{\mathbb Q}_\ell`$ by restriction of the chosen embedding of $`\Omega`$, and a compatible open embedding $`j_v\colon H_v\to G_\ell`$, where $`G_\ell=\mathrm{Gal}(\overline{\mathbb Q}_\ell/\mathbb Q_\ell)`$. Its image is the pointwise stabilizer of $`e_v(E)`$. Write $`q_v=[G_\ell:j_v(H_v)]`$. The row hypothesis supplies the [row type](../definitions/grh_is_row_type.md) required by [the local defect bound for a block at one place above](grh_block_defect_le_at_place.md) $`\ell`$. Apply that theorem to the chart at each $`v`$. Since there are finitely many places over $`\ell`$, there is a single eventual condition on $`O`$ under which all these local estimates are available. Fix such an $`O`$ and fix $`T,T_0,u,M`$ satisfying the hypotheses.

For $`g\in G_\ell`$ write $`\gamma_g`$ for the [Galois-twisted coefficient embedding](../definitions/grh_coeff_emb.md), the map $`a\mapsto g(a)`$ followed by inclusion into $`\mathbb C_\ell`$, and put $`\sigma_v(g)=\iota_\ell^{-1}\circ g^{-1}\circ e_v`$. Let $`L_{v,i}`$ be the lattice $`O^{B_i}`$ with $`H_v`$ acting through $`\rho_i|_{H_v}`$. Applying [the Hodge–Tate jumps, crystallinity and inertial annihilation for a column lattice](grh_in_class_of_is_lattice_in.md) to each $`u_x`$ gives its exact jump multiset $`\tau'(\sigma_v(g))`$ at $`\gamma_g`$ and puts all the restricted column lattices in a common class $`\mathcal Q_v`$, the lattices that [lie in the class](../definitions/grh_in_class.md) $`(F_v,K_v,U_v)`$. In this application the predicate on rational representations is the common labelled-column predicate in the statement. More explicitly, let $`B_G=\mathcal P_{g_0g_1}`$ be the set of [places](../definitions/grh_places_above_g.md) over $`g_0`$ or $`g_1`$. The filter $`F_v`$ is bottom for $`v\in B_G`$ and top otherwise. For $`s\in H_v`$ and $`Q\in O[X]`$, $`K_v(s,Q)`$ requires $`v\in B_G`$ and, for each rational representation satisfying that labelled-column predicate, a polynomial over $`\overline{\mathbb Q}_\ell`$ that [annihilates](../definitions/grh_poly_kills_at.md) it at $`(A_v,s)`$ and whose every root is a zero of $`Q`$. Finally, $`U_v(\gamma)`$ is the support of $`\tau'(\sigma_v(g))`$ for the preimage $`g`$ of $`\gamma`$ given by the right inverse in the column-lattice result. The preimage exists because every coefficient-ring embedding is the restriction of a local Galois automorphism.

The coordinate map $`F\colon O^n\to\prod_{i\in I}O^{B_i}`$ given by $`(Fx)_i(a)=x(\epsilon(i,a))`$ is an $`O`$-linear isomorphism. The assumed block matrix identity gives $`(F(u_\pi(h)x))_i=\rho_i(h)(Fx)_i`$ for every $`h\in H_v`$. Thus inserting the $`i`$-th coordinate and applying $`F^{-1}`$ is an equivariant injection of $`L_{v,i}`$ into the restricted lattice of $`u_\pi`$. Applying [the closure of the lattice class under jointly injective families](grh_in_class_of_jointly_injective.md) to this single injection puts $`L_{v,i}`$ in $`\mathcal Q_v`$. In particular, each block is potentially crystalline by [the potential crystallinity of a lattice in the class](grh_in_class_is_pot_crys.md). The coordinate projections from $`u_\pi|_{H_v}`$ to the blocks are equivariant and jointly injective, since a vector whose coordinates all vanish is zero. If $`a\in U_v(\gamma)`$, choose the prescribed preimage $`g`$ with $`\gamma_g=\gamma`$. The exact jump multiset for $`u_\pi|_{H_v}`$ gives a nonzero jump multiplicity at $`a`$. Apply [the jump criterion for linearly independent coordinate vectors](grh_exists_jump_of_linear_independent.md) to these projections, with the identity on $`O`$ and the same embedding $`\gamma`$ on every block. The column and blocks are finite free over the DVR $`O`$, which is finite over $`\mathbb Z_\ell`$, and the blocks are potentially crystalline. In the standard basis of the column and the chosen bases of the blocks, the combined coordinate matrix represents the isomorphism $`F`$. Applying $`\gamma`$ to this matrix and its inverse gives inverse matrices over $`\mathbb C_\ell`$, so its columns remain linearly independent. The criterion therefore gives a block $`L_{v,i}`$ with nonzero jump multiplicity at $`a`$ at $`\gamma`$.

We verify the other hypotheses of the one-place estimate. If $`v\notin B_G`$, then $`F_v`$ is top and $`K_v`$ is identically false. If $`v\in B_G`$, choose $`k`$ with $`v`$ over $`g_k`$. The quotient of the ring of integers of $`E`$ by the prime at $`v`$ has characteristic both $`\ell`$ and $`g_k`$ by the characteristic of the quotient at a finite place, so $`\ell=g_k`$. For $`s\in H_v`$ with $`(j_v(s),0)`$ a Weil pair, the characterization of inertia by Weil pairs of exponent zero puts $`s`$ in inertia at $`A_v`$. By [the uniform annihilating polynomials for inertia at conjugate places](grh_exists_inertia_eigenvalues.md) there is a single multiset $`\mu_s`$ of $`d+t`$ elements of $`\overline{\mathbb Q}_\ell`$ such that $`P_s(X)=\prod_{y\in\mu_s}(X-y)`$ kills every representation satisfying the common labelled-column predicate at $`(A_v,s)`$. Each $`y\in\mu_s`$ satisfies $`y^{\ell^a-1}=1`$ for some $`1\le a\le r_D`$. Also $`d+t\le r_D+b`$ by the rank bound in aptness and the bound $`t\le t_D`$ in the row type. If $`Q\in O[X]`$ vanishes on $`\mu_s`$, every root of $`P_s`$ is a zero of $`Q`$, since a product of field elements can vanish only when a factor vanishes. The polynomial $`P_s`$ therefore witnesses the polynomial requirement of $`K_v(s,Q)`$ for each representation. Applying [the tame type criterion from a multiset of roots of unity](grh_is_tame_type_of_roots.md) shows that $`K_v(s,\cdot)`$ is of [tame type](../definitions/grh_is_tame_type.md) $`(r_D,(r_D+b)r_D)`$, with rank bound $`r_D`$ and degree bound $`(r_D+b)r_D`$. This verifies the required tame alternative.

At $`\gamma_g`$ the distinguished block has the jump multiset $`\tau(\sigma_v(g))`$. Indeed its action on $`H_v`$ agrees with $`T_0`$, and the jump assertion of the column-lattice result applies to $`T_0`$ by the column part of the row hypothesis and its integral-form property. Each remaining block has rank one and acts on $`H_v`$ by $`(\chi_\ell\circ j_v)^{-e}`$ by the local cyclotomic action on a rank-one Tate twist, where $`\chi_\ell`$ is the local cyclotomic character. By the Hodge–Tate jumps of a scalar cyclotomic power its jump multiset is therefore the singleton $`\{e\}`$. The distinguished block has rank $`d`$. These exact multiplicities, the coverage of $`U_v`$, and the class membership verified above supply the remaining inputs to the local defect bound.

For each $`i`$, let $`A_i`$ be the cocycle submodule defining its block loss, and let $`C_{v,i}`$ be the submodule defined by the crystalline relations at $`v`$ alone, pulled back by restriction to $`H_v`$. Write $`\mathrm{length}_O(A/(A\cap C))`$ for the relative length. Let $`s_D`$ be the exponent of $`D`$. By definition, the [CM field](../definitions/grh_data_e.md) $`E`$ of $`D`$ is the [cyclotomic splitting field](../definitions/grh_parameters_e.md) of order $`N_1=N_0\,3^{\ell_3(s_D)+5}2^{s_D}`$ [↗](../definitions/grh_parameters_n1.md) over the parameter quadratic field, where $`\ell_3(s_D)=\lfloor\log_3 s_D\rfloor`$ for $`s_D\ge 1`$ and $`\ell_3(0)=0`$. Since $`18480\mid N_0`$ from the admissibility of $`P`$ and $`3\mid 3^{\ell_3(s_D)+5}2^{s_D}`$, the product $`3\cdot 18480=11\cdot 5040`$ divides $`N_1`$, so $`5040\mid N_1`$; moreover $`N_1>0`$ since $`N_0`$ divides $`2(p+1)>0`$ for the prime parameter $`p`$ of $`P`$. By [the chosen cyclotomic element is a primitive root of unity](grh_is_primitive_root_zeta.md), $`E`$ contains a primitive $`N_1`$-th root of unity $`\zeta`$, and hence $`\zeta^{N_1/5040}\in E`$ is a primitive $`5040`$-th root of unity. Since [global crystalline relations are imposed by restriction to the local decomposition groups](grh_obeying_crys_rels.md), the second submodule in the block loss is $`\bigcap_{v\mid\ell}C_{v,i}`$. By the subadditivity of relative length under finite intersections and monotonicity and additivity of normalized length,

```math
\lambda_O(\mathrm{loss}_{\mathrm{blk}}(\rho_i,u;M(i)))
\le \sum_{v\mid\ell}\lambda_O\bigl(\mathrm{length}_O(A_i/(A_i\cap C_{v,i}))\bigr).
```

For each summand, [the crystalline duality bound for the relative length of relation-obeying cocycles](grh_rel_length_obeying_cocycles_le.md) applies with the open embedding from the local chart, the class memberships of all $`u_x|_{H_v}`$ and of $`L_{v,i}`$, and modulus exponent $`M(i)`$. It bounds the relative length by the length of the crystalline cocycles of the Tate dual $`L_{v,i}^{\vee}(1)`$ modulo their intersection with the cup-orthogonal submodule for $`\mathcal Q_v`$. By monotonicity of normalized length, the one-place estimate just verified bounds the normalized summand by $`q_v d\mathcal L`$ for $`i=\ast`$ and by $`q_v\mathcal L/b`$ for every $`i=e`$. The denominator in the distinguished-block case of that estimate is $`1`$.

Summing over the blocks and places now gives

```math
\sum_{i\in I}\lambda_O(\mathrm{loss}_{\mathrm{blk}}(\rho_i,u;M(i)))
\le \mathcal L\left(d+\frac{t}{b}\right)\sum_{v\mid\ell}q_v.
```

Here $`b>0`$ by [the oddness](grh_t_odd.md) of $`t_D`$, and the row type gives $`d\ge1`$ and $`t\le b`$, so $`d+t/b\le 2d`$. By [the index formula for a completion group](grh_index_eq_card_range.md), $`q_v`$ is the cardinality of the range of $`\sigma_v`$. Apply [the bound for the sum of weights of complex embeddings indexed by places above](grh_sum_complex_emb_of_le.md) $`\ell`$ to the constant function $`1`$ on the complex embeddings of $`E`$. This gives $`\sum_{v\mid\ell}q_v\le [E:\mathbb Q]`$. Since $`E`$ is totally complex, the [degree of a totally complex number field](./grh_finrank_eq_two_mul_card_infinite_place.md) gives $`[E:\mathbb Q]=2f`$. Substitution yields the claimed bound $`4df\mathcal L`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/RibetElement.lean#L80-L114)

```lean
/-- Fix a row of rank r and finitely many `IsLabelledColumn` representations with common jumps,
level and apt labels times (X − 1)^t. For O large, lattices u_x in them, one being
T ⊕ O ⊕ … ⊕ O(1 − t), T a lattice in the row above ℓ: the losses of the blocks, at any moduli,
total ≤ 4rf·loss.

Crystalline losses above ℓ are affordable. -/
lemma sum_blockLoss_le (hc : IsApt V c ϑ) {τ τ' S R} {R' : Y → _} (hT : IsRow D t τ R)
    (hC : ∀ x, IsLabelledColumn V t τ' (twistedLabel V c · * (X - 1) ^ t) S (R' x)) (ϵ :
  Sigma (@RowBlockIndex r t) ≃ n) π : ∀ᶠ O : CoeffRing ℓ in atTop, ∀ T {T₀} (u : Y → _ →* Matrix n n
  O) (M : Option (Fin t) → ℕ), (∀ g, u π g = reindex ϵ ϵ (blockDiagonal' (blockRep T · g))) →
  (∀ x, IsLatticeIn (R' x) (u x)) → IsLatticeIn R T₀ → (∀ v : placesDividing D.E ℓ,
  T.comp (decompGroup _ (placeOver v.1)).subtype = T₀.comp (Subgroup.subtype _)) →
  ∑ i, O.normLength (blockLoss (blockRep T i) u (M i)) ≤ 4 * card r * D.f * loss D ℓ := by
  have he v := (localChart ℓ D.E v).inducesPlace.2
  filter_upwards [Eventually.all (block_defect_le_at_place hT.2 <| he ·)] with O h T _ u M hπ Z Y H
  simp_rw [blockLoss, obeying_crysRels]
  let L H i := matrixLattice ((blockRep (t := t) T i).comp (Subgroup.subtype H))
  let f := .funCongrLeft O O ϵ ≪≫ₗ .piCurry _ fun _ _ ↦ _
  have hf H i g x : f (u π g.1 *ᵥ x) i = (L H i).ρ g (f x i) := by simp +zetaDelta [funext_iff,
    hπ, mulVec_apply_eq_sum, reindex_equiv ϵ, Fintype.sum_sigma, blockDiagonal'_apply', Sigma.curry]
  have hu v x := inClass_of_isLatticeIn v (hC x).1 (hC x) (Z x)
  have S v i :=
    InClass.of_jointly_injective (fun _ ↦ (hu v π).2) (fun () ↦ f.symm ∘ₗ .single _ (L _ ·) i)
    (by simp [f.symm_apply_eq, funext_iff, hf, (Pi.apply_single fun i ↦ (L _ i).ρ ·)]) (by simp)
  grw (transparency := default) [relLength_iInf_le, (map_sum ..).le,
    relLength_obeyingCocycles_le (he _).1
    (hu _ · |>.2) _ (S ..), fun v i ↦ h v ((em (v.1 ∈ placesAboveG D)).imp (·.imp fun k b ↦ by
    cases (v.1.charP_quotient b).eq _ (v.1.charP_quotient v.2)
    use rfl, fun s w ↦ ((exists_inertia_eigenvalues n hc b v.1.isPlaceOver_placeOver
      _).choose_spec.2 _ ((localChart ..).isWeilPair_zero_iff.1 w)).elim fun μ H ↦
      isTameType_of_roots (by grw [H.1, hc.rank_le.1, hT.t_le]) (H.2.1 · · |>.2.2) fun _ _ ↦
      ⟨⟨k, b⟩, fun _ N ↦ ⟨_, (H.2.2 N).1, by simpa [eval_multiset_prod]⟩⟩) (by simp [·,
    funext_iff])) (fun g a this ↦ exists_jump_of_jointly_injective (S v · |>.isPotCrys) (.proj · ∘ₗ
    f.1) (hf _) (by simp [← funext_iff, ← Pi.zero_def]) (surjInv_eq coeffEmb_surjective g ▸
    ((hu v π).1 ..).trans_ne (by simpa))) (Option.rec (H v ▸ inClass_of_isLatticeIn v hT.1 hT Y).1
    fun c _ _ ↦ by rw [hasJumps_of_cyclotomicGp_zpow _ (tateTwist_smul _), finrank_pi]; simp!)
    (finrank_pi _) i (S ..)]
  simp! [L, (he _).index_eq_card_range, ← sum_mul]; simp_rw [Finset.card_eq_sum_ones]; norm_cast
  grw [sum_complexEmbOf_le, hT.t_le.trans (le_mul_of_one_le_left' hT.rank_mem.1)]
  have := D.t_odd.pos.ne'
  simp [Embeddings.card, finrank_eq_two_mul_card_infinitePlace, field]; linarith
```
