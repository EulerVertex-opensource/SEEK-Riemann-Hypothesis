---
type: lemma
title: "Short algebraic forms span the level space at a level with trivial stabilizers"
status: draft
source:
  kind: note
depends_on: [grh_exists_short_basis_std_space, grh_ext_weyl_eval, grh_weyl_rep_map, grh_weyl_gauge_delta_form_le, grh_norm_schur_mul_vec_le, grh_map_nabla_basis, grh_weyl_norm_sq_schur_le, grh_weyl_norm_sq_delta_form_le, grh_weyl_norm_sq_smul, grh_schur_mul_vec_weyl_eval_of_det_exp_zero, grh_schur_square_part_mul_vec, grh_weyl_norm_sq_weyl_eval_perm_array, grh_fits_ranks_refl, lib_finite_class_number, grh_schur_mul_left, lib_integral_finite_adeles_compact_open, grh_adelic_cutoff_finite_volume_level, grh_exists_is_compact_finite_part, grh_std_space_emb_fin]
uses_definitions: [grh_boxes, grh_is_short, grh_free_level_equiv, grh_weyl_rep, grh_delta_form, grh_weyl_eval, grh_weyl_gauge, grh_square_part, grh_row_pos, grh_weyl_index, grh_weight_rep, grh_conj_weyl_rep, grh_weyl_gram, lib_unitary_group_hermitian_adelic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "span_isShort_eq_top"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "105-147"
  statement_hash: "4495c6636731"
  proof_hash: "f2141e5ea64f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_\tau:E\hookrightarrow\mathbb C`$ inducing each infinite place $`\tau`$. Write $`\Sigma`$ for the set of infinite places and $`f=|\Sigma|`$. Let $`n`$ be a nonempty finite indexing set, with $`d=|n|`$. Fix weights $`\kappa:\Sigma\to(\mathbb N\to\mathbb N)`$ and $`e:\Sigma\to\mathbb Z`$. Put $`G_f=\mathrm U_n(\mathbb A_{E,f})`$, the group of invertible finite adelic matrices satisfying $`g^*g=1`$ for the standard Hermitian form, and let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. Let $`K`$ be an open subgroup of $`G_f`$ contained in $`G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Write $`\Gamma_{I_n,f}`$ for the image of $`\mathrm U_n(E)`$ in $`G_f`$. Assume that $`\Gamma_{I_n,f}\cap gKg^{-1}=\{1\}`$ for every $`g\in G_f`$.

Let $`W`$ be the complex coordinate space indexed by the [Weyl index set](../definitions/grh_weyl_index.md) $`I_{n,\kappa}`$, the families of chosen standard tableaux for $`n`$ with $`\kappa(\tau,h)`$ columns of height $`h< d`$ at each $`\tau`$. Let $`\rho=\rho^{V}_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) for the standard Hermitian space $`V`$, obtained by applying the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) $`\overline\rho_{\kappa,e}`$ to the infinite components of a rational unitary matrix. Let $`V_K`$ be the space of functions $`\phi:G_f\to W`$ satisfying $`\phi(\gamma_f g)=\rho(\gamma)\phi(g)`$ for every $`\gamma\in\mathrm U_n(E)`$ and $`g\in G_f`$, and $`\phi(gk)=\phi(g)`$ for every $`g\in G_f`$ and $`k\in K`$. Here $`\gamma_f`$ denotes the finite adelic image of $`\gamma`$. Right $`K`$-invariance gives the open right stabilizer required of an algebraic form.

For a real number $`B`$, call $`\phi\in V_K`$ $`B`$-short [↗](../definitions/grh_is_short.md) if both of the following hold.

- For every rational prime $`p`$, every unital ring homomorphism $`\iota:\mathbb C\to\mathbb C_p`$, and every $`g\in G_f`$, one has $`\|\rho_{\kappa,e}((\lambda_\tau(g^{-1}))_{\tau\in\Sigma})(\iota\circ\phi(g))\|_\infty\le 1`$. Here $`\lambda_\tau`$ is the finite adelic extension of $`a\mapsto\iota(\Phi_\tau(\bar a))`$, applied entrywise to matrices, and the norm is the supremum of the $`p`$-adic coordinate norms. On a family $`(T_\tau)_\tau`$ of invertible matrices, the [determinant-twisted Weyl representation](../definitions/grh_weyl_rep.md) $`\rho_{\kappa,e}`$ is the Schur matrix $`S_\kappa((T_\tau)_\tau)`$ multiplied by $`\prod_\tau\det(T_\tau)^{e(\tau)}`$.
- For every field automorphism $`\sigma`$ of $`\mathbb C`$ and every $`g\in G_f`$, one has $`q(\sigma\circ\phi(g))\le B`$, where $`q(\xi)=\mathrm{Re}(\overline{\xi}^{\mathsf T}G_{n,\kappa}\xi)`$ and $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](../definitions/grh_weyl_gram.md).

Let $`N,M\in\mathbb N`$ with $`N\ne0`$. Assume that the image of $`N`$ in $`\mathcal O_E`$ lies in the different ideal $`\mathfrak D_{\mathcal O_E/\mathbb Z}`$ and that
```math
df+|\kappa|_{< d}\le M,
\qquad
|\kappa|_{< d}=\sum_{\tau\in\Sigma}\sum_{h=0}^{d-1}h\,\kappa(\tau,h),
```
where $`|\kappa|_{< d}`$ is the [number of boxes in columns of height below](../definitions/grh_boxes.md) $`d`$. For every $`B\in\mathbb R`$ with $`(6N(fd)^2)^{6M}\le B`$, the complex linear span of the $`B`$-short forms in $`V_K`$ is all of $`V_K`$.

## Proof

Set $`R=6N(fd)^2`$. Since $`N,d\ge1`$ and a number field has at least one infinite place, $`1\le d\le R`$. By the existence of [a short basis for the standard space with a finite adelic translate](grh_exists_short_basis_std_space.md), choose for every $`a\in G_f`$ a matrix $`Y(a)\in\mathrm{GL}_n(E)`$ with the following two properties. Writing $`Y(a)^{\mathrm{ad}}`$ for its diagonal image in the finite adeles, the matrix $`T(a)=a^{-1}Y(a)^{\mathrm{ad}}`$ has entries in $`\widehat{\mathcal O}_E`$. Also, for every embedding $`\eta:E\hookrightarrow\mathbb C`$ and $`i,j\in n`$, one has $`|\eta(Y(a)_{ij})|\le R`$.

Let $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. The [integral unitary subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0`$ is the closed locus $`g^*g=I_n`$ in the matrix space over the [compact ring of integral finite adeles](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md), since each solution has integral inverse $`g^*`$. Thus $`K_0`$ is compact. The open subgroup $`K`$ is closed in $`G_f`$, so its containment in $`K_0`$ makes it compact.

The standard Hermitian space has all signs $`+1`$, and $`K`$ is open and contained in $`K_0`$, so [part 6 of the finite-type result for adelic levels](grh_adelic_cutoff_finite_volume_level.md) applies. By [cocompactness of the finite adelic rational image](grh_exists_is_compact_finite_part.md), a compact set meets every left $`\Gamma_{I_n,f}`$-orbit. Its image in the discrete space $`G_f/K`$ is finite and maps onto $`\Gamma_{I_n,f}\backslash G_f/K`$. The same finiteness follows from the [class-number theorem](../library/borel_finiteness_properties/assets/lib_finite_class_number.md) applied to the unitary group of $`I_n`$ over the maximal totally real subfield of $`E`$ and its open compact level $`K`$. Every stabilizer is finite since it is trivial by hypothesis. The [finite adelic embedding for the standard space](grh_std_space_emb_fin.md) applies the injection $`E\hookrightarrow\mathbb A_{E,f}`$ entrywise, hence is injective. The trivial character is $`1`$ on all of $`K`$, in particular near the identity, and its values have order one.

Fix a representative $`x`$ of a double coset in $`\Gamma_{I_n,f}\backslash G_f/K`$. Let $`\delta_x:W\to V_K`$ be the [delta form](../definitions/grh_delta_form.md) at $`x`$ for the trivial character of $`K`$. For a unital ring homomorphism $`s:\mathbb C\to F`$ into a normed field, put $`\eta_{s,\tau}(a)=s(\Phi_\tau(\bar a))`$ and define
```math
A_s=\left(\prod_{\tau\in\Sigma}\det\bigl(\eta_{s,\tau}(Y(x^{e(\tau)}))\bigr)\right)S_\kappa\bigl((\eta_{s,\tau}(Y(x)))_\tau\bigr).
```
The power $`x^{e(\tau)}`$ is taken in $`G_f`$. The determinant factors are nonzero. The Schur factor is the zero-twist representation $`\rho_{\kappa,0}`$ applied to a family of invertible matrices, so the image of the inverse family is its inverse. Thus $`A_s`$ is invertible.

Write $`b^{n,\kappa}(y)`$ for the [Weyl evaluation vector](../definitions/grh_weyl_eval.md), obtained by evaluating the basis minor products at the array $`y`$, indexed by $`((\tau,i),j)`$ with $`\tau\in\Sigma`$, $`i\in n`$, and $`j\in\mathbb N`$. Take $`y`$ to have complex roots of unity as entries and set $`w=A_{\mathrm{id}}b^{n,\kappa}(y)`$. Determinants and matrix-vector products commute with ring homomorphisms. Since [the determinant-twisted Weyl representation commutes with change of coefficients](grh_weyl_rep_map.md) and the basis minor products have integer coefficients ([change of coefficients for tableau basis polynomials](grh_map_nabla_basis.md)), applying $`s`$ coordinatewise gives
```math
s\circ w=A_s b^{n,\kappa}(s\circ y).
```
Every entry of $`s\circ y`$ has norm one, since its positive integral power is one.

Fix a prime $`p`$ and a ring homomorphism $`\iota:\mathbb C\to\mathbb C_p`$. Use the adelic extensions $`\lambda_\tau`$ in the statement. The operator in the gauge at $`x`$, applied to $`\iota\circ w`$, gives
```math
\left(\prod_\tau\det\bigl(\lambda_\tau(T(x^{e(\tau)}))\bigr)\right)
S_\kappa\bigl((\lambda_\tau(T(x)))_\tau\bigr)b^{n,\kappa}(\iota\circ y).
```
Indeed, the adelic extension sends the image of each diagonal rational entry to its image under $`\eta_{\iota,\tau}`$. In block $`\tau`$, the determinant twist $`\det(\lambda_\tau(x^{-1}))^{e(\tau)}`$ combines with $`\det(\eta_{\iota,\tau}(Y(x^{e(\tau)})))`$ to give $`\det(\lambda_\tau(T(x^{e(\tau)})))`$. Since [Schur matrices preserve left multiplication by square matrices](grh_schur_mul_left.md) at equal ranks, the Schur factors combine to give the Schur matrix of the family $`(\lambda_\tau(T(x)))_\tau`$.

Since the determinant of a matrix with entries in a subring lies in that subring, the determinant of each $`T(x^{e(\tau)})`$ is integral. Since the adelic extension has norm at most one on integral finite adeles, each determinant in the scalar product and each entry of every $`\lambda_\tau(T(x))`$ has norm at most one. The coordinates of $`b^{n,\kappa}(\iota\circ y)`$ have norm at most one because they are evaluations of integer-coefficient polynomials on the valuation ring. The equal-rank case of the [nonexpansiveness of Schur matrices of entrywise integral families](grh_norm_schur_mul_vec_le.md) bounds the norm of the Schur product by the norm of that evaluation vector. It follows that the gauge of $`w`$ at $`x`$ is at most one. The [Weyl gauge bound for delta forms with a finite-order character](grh_weyl_gauge_delta_form_le.md), with the finite-order character $`1`$, bounds the gauge of $`\delta_x(w)(g)`$ at every $`g`$ by the gauge of $`w`$ at $`x`$. This proves the first shortness condition for $`\delta_x(w)`$.

Now fix a field automorphism $`\sigma`$ of $`\mathbb C`$. As the stabilizer at $`x`$ has cardinality one, the [squared Weyl norm bound for a conjugated delta form](grh_weyl_norm_sq_delta_form_le.md) gives
```math
q(\sigma\circ\delta_x(w)(g))\le q(\sigma\circ w)\qquad(g\in G_f).
```
Write $`D_\sigma=\prod_\tau\det(\eta_{\sigma,\tau}(Y(x^{e(\tau)})))`$ for the scalar in $`A_\sigma`$. Each of its determinant matrices has entries of absolute value at most $`R`$, because $`\eta_{\sigma,\tau}`$ is a complex embedding of $`E`$. By the entrywise bound for the Euclidean operator norm, its Euclidean operator norm is at most $`d^2 R\le R^3`$. By the determinant bound by the Euclidean operator norm, its determinant has absolute value at most $`R^{3d}`$. Therefore $`|D_\sigma|^2\le R^{6df}`$.

Put $`U_\tau=\eta_{\sigma,\tau}(Y(x))`$ and form the array $`u`$ by multiplying the rows of $`\sigma\circ y`$ by $`U_\tau`$ in each block $`\tau`$. The equal-rank determinant exponent vanishes, so the [Schur matrix action on Weyl evaluations when the determinant exponents vanish](grh_schur_mul_vec_weyl_eval_of_det_exp_zero.md) gives $`S_\kappa((U_\tau)_\tau)b^{n,\kappa}(\sigma\circ y)=b^{n,\kappa}(u)`$. Each entry of $`u`$ is a sum of $`d`$ products of a matrix entry of absolute value at most $`R`$ and a root of unity. Hence every entry has absolute value at most $`dR`$.

For each $`\tau`$, number the rows by the [fixed numbering](../definitions/grh_row_pos.md) $`\mathrm{num}_\tau:n\xrightarrow{\sim}\{0,\ldots,d-1\}`$. Let $`u^{\square}_\tau`$ be the [square part](../definitions/grh_square_part.md) of $`u`$ at $`\tau`$, with entries $`u^{\square}_\tau(i,k)=u((\tau,i),\mathrm{num}_\tau(k))`$. Let $`P`$ be the array whose entry at $`((\tau,i),j)`$ is one if $`j=\mathrm{num}_\tau(i)`$ and zero otherwise. Since [the Schur matrix of the square part sends the permutation-array evaluation to the original evaluation](grh_schur_square_part_mul_vec.md) and [the Weyl evaluation at a permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md),
```math
b^{n,\kappa}(u)=S_\kappa((u^{\square}_\tau)_\tau)b^{n,\kappa}(P),\qquad q(b^{n,\kappa}(P))=1.
```
Apply the [bound for the squared Weyl norm of a Schur matrix](grh_weyl_norm_sq_schur_le.md) to $`(u^{\square}_\tau)_\tau`$, using the equal-rank condition. It supplies nonnegative reals $`a_{\tau,j}`$ with
```math
\sum_{j=0}^{d-1}a_{\tau,j}\le \sum_{i,k\in n}|u^{\square}_\tau(i,k)|^2
\le d^2(dR)^2\le R^6,
```
and bounds $`q(b^{n,\kappa}(u))`$ by $`\prod_{\tau}\prod_{j=0}^{d-1}a_{\tau,j}^{m_{\tau,j}}`$, where $`m_{\tau,j}=\sum_{j< h< d}\kappa(\tau,h)`$ is the diagram weight. Each $`a_{\tau,j}`$ is bounded by its block sum, so the product is at most $`R^{6|\kappa|_{< d}}`$. Here $`\sum_{\tau,j}m_{\tau,j}=|\kappa|_{< d}`$, since height $`h`$ contributes to precisely the $`h`$ indices $`j< h`$.

Using $`\sigma\circ w=D_\sigma b^{n,\kappa}(u)`$ and [scaling of the squared Weyl norm by a complex scalar](grh_weyl_norm_sq_smul.md), we obtain
```math
q(\sigma\circ w)=|D_\sigma|^2q(b^{n,\kappa}(u))
\le R^{6(df+|\kappa|_{< d})}
\le R^{6M}\le B.
```
The penultimate inequality uses $`R\ge1`$. Since $`\sigma`$ and $`g`$ were arbitrary, $`\delta_x(A_{\mathrm{id}}b^{n,\kappa}(y))`$ is $`B`$-short for every root-of-unity array $`y`$.

Let $`L`$ be the complex span of the $`B`$-short forms and $`\pi:V_K\to V_K/L`$ the quotient map. The linear map $`\pi\circ\delta_x\circ A_{\mathrm{id}}`$ vanishes on all the vectors $`b^{n,\kappa}(y)`$ just constructed. The roots of unity form an infinite subset of $`\mathbb C`$, since there are primitive roots of every positive integral order. Apply the fact that [Weyl evaluations with nonzero determinant product determine linear maps](grh_ext_weyl_eval.md) to this subset, comparing the map with zero. Its determinant exponent is zero, so the determinant polynomial in the testing condition is $`1`$. Its target $`V_K/L`$ is free as a complex vector space. The maps therefore agree everywhere. Since $`A_{\mathrm{id}}`$ is invertible, $`\delta_x(W)\subseteq L`$.

Finally, under the trivial-stabilizer hypothesis, the [evaluation isomorphism](../definitions/grh_free_level_equiv.md) $`\mathrm{ev}_r`$ identifies $`V_K`$ with the space of $`W`$-valued functions on that set by evaluation at representatives. Its inverse sends a family of values $`(w_x)_x`$ to the finite sum $`\sum_x\delta_x(w_x)`$. Each summand belongs to $`L`$, so every form in $`V_K`$ belongs to $`L`$. This proves the span equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L105-L147)

```lean
/-- Let K be a level with trivial stabilisers, n ≥ 1, N ≥ 1 in the different of E, nf +
`boxes` κ n ≤ M, (6N(fn)²)^{6M} ≤ B (f infinite places). Then B-short forms span those
of weight (κ, e), level K. -/
lemma span_isShort_eq_top [Nonempty n] (free : ∀ g, classAut stdRatPoints K g = ⊥) {N M} [NeZero N]
  (h : ↑N ∈ differentIdeal ℤ (𝓞 E)) (hM : Fintype.card n * Fintype.card (InfinitePlace E) + boxes κ
  (Fintype.card n) ≤ M) {B} (hB : (shortBasisConst E n N : ℝ) ^ (6 * M) ≤ B) :
  span ℂ {φ : levelSpace (algFormRep κ e) K | IsShort B φ.1} =
  ⊤ := top_unique fun φ _ ↦ (freeLevelEquiv _ _ 1 free).3 φ ▸ sum_mem fun c _ ↦ by
  choose Y b hZ using exists_short_basis_stdSpace (n := n) h
  let A {R} [NormedField R] (f : ℂ →+* R) := (∏ τ, ((Y (c.out ^ e τ)).map
    (weightEmbedding f τ)).det) • weylRep κ 0 ((Y c.out).map <| weightEmbedding f ·)
  use (ker_mkQ _).le ((A (.id _)).mulVecLin.range_le_ker_iff (g := mkQ _ ∘ₗ deltaForm ..).2
    (PolyRep.ext_weylEval 0 (fun y o _ ↦ (ker_mkQ _).ge (subset_span ?_))
    ((Set.Ioi_infinite 0).preimage (⟨_, Complex.isPrimitiveRoot_exp · ·.ne' |>.eq_orderOf.symm⟩)))
    (mulVec_surjective_iff_isUnit.2 (((Group.isUnit _).map _).smul _) _))
  have m {R} [NormedField R] (f : ℂ →+* R) : f ∘ (A (.id _) *ᵥ weylEval n κ y) =
    A f *ᵥ weylEval n κ (f ∘ y)
    ∧ ∀ x, ‖f _‖ ≤ 1 := ⟨by simp [funext_iff, A, Units.smul_def, f.map_det, weylRep_map, weylEval,
    mulVec_apply_eq_sum, map_eval], fun x ↦ (f.isOfFinOrder (by simpa using o x)).norm_eq_one.le⟩
  use fun p _ _ g ↦ ?_, fun σ g ↦ ?_
  grw [mul_one, weylGauge_deltaForm_le (by simp)]; erw [weylGauge, (m _).1]; simp [weylRep,
    Units.smul_def, A,
    -map_inv, norm_smul, ← mul_assoc, ← prod_mul_distrib, ← map_zpow, -coe_units_zpow]
  grw [Finset.prod_le_one₀ (by bound) fun τ ↦ ?_, norm_schur_mulVec_le .refl fun τ ↦ by
    simpa [mul_apply] using (norm_adeleExtension_le_one (weightEmbedding ιₚ τ) <| b c.out · ·)]
  simpa [pi_norm_le_iff_of_nonneg, weylEval, ← map_nablaBasis (Int.castRingHom ℂ_[p]),
    -map_nablaBasis] using! fun _ ↦ eval₂_mem (s := NormedField.valuation.integer) (by simp) (m _).2
  simpa [mul_comm, ↓RingHom.map_det, Function.comp_def, -coe_units_zpow] using!
    norm_adeleExtension_le_one (weightEmbedding ιₚ τ) (b _).det_mem
  set R := (shortBasisConst E n N : ℝ)
  have r : Fintype.card n ≤ R :=
    Nat.mono_cast (Nat.le_of_dvd Fin.pos' (by simp [sq, Dvd.dvd.mul_left]))
  have : 1 ≤ R := Nat.one_le_cast.2 Fin.pos'
  choose ρ hρ H using weylNormSq_schur_le (κ := κ) .refl (PolyRep.squarePart (PolyRep.rowPos n) _)
  grw [weylNormSq_deltaForm_le (by simp)]; erw [free, (m σ.toRingHom).1, smul_mulVec,
    weylNormSq_smul]; simp [weylRep]
  grw [schur_mulVec_weylEval_of_detExp_zero .refl (by simp), ← PolyRep.schur_squarePart_mulVec, H,
    PolyRep.weylNormSq_weylEval_permArray, ← hB, ← hM]
  simp [pow_add, ← FitsRanks.refl.sum_diagramWeight_eq_boxes, ← prod_pow_eq_pow_sum, pow_mul,
    ← prod_pow, prod_prod_type, prod_range]
  erw [← prod_const]; gcongr
  grw [norm_det_le_norm_pow, l2_opNorm_le_of_apply (by apply hZ _ (weightEmbedding σ _)), ← sq,
    r]; linear_combination
  grw (transparency := default) [(NNReal.coe_mono (single_le_sum_of_canonicallyOrdered (by
    simp))).trans (hρ _), norm_sum_le, norm_mul_le, hZ _ (weightEmbedding σ _), (m σ.toRingHom).2]
  simp [field]; bound
```
