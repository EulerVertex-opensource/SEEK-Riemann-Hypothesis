---
type: lemma
title: "Surjectivity of the cone integral on determinant vectors"
status: draft
source:
  kind: note
depends_on: [grh_real_pair_weil_poly_vector, grh_poly_vector_apply, grh_hol_coord_eq, grh_weighted_norm_poly_vector_ne_top, grh_integrable_cone_integrand, grh_exists_slice_eq, grh_frame_at_real_unitary, grh_pos_proj_eq, grh_tsum_line_term, grh_poly_vector_one, grh_is_vacuum_ext]
uses_definitions: [grh_det_vectors, grh_cone_integrand, grh_scale_idele, grh_a, grh_real_signs, grh_hom_signs, grh_pair_fock, grh_poly_vector, grh_real_pair_weil, grh_det_vector_fn, grh_principal_minor, grh_pos_coord_matrix, grh_vec_to_mat, grh_line_term_real, grh_is_base_adapted, grh_frame_at, grh_weil_data, grh_space_2, grh_weighted_norm, grh_mixed_model, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "surjOn_cone_integral_detVectors"
  module: "New.Exchange.DeterminantVectors"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/DeterminantVectors.lean"
  lines: "88-144"
  statement_hash: "c980c3173b8a"
  proof_hash: "d165092e7070"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`\Sigma`$ for its set of infinite places and $`\mathbb A_E=\mathbb C^\Sigma\times\mathbb A_{E,f}`$ for its adele ring. Let $`n,n',r,r'`$ be finite index sets. Take signs $`s,s',t,t'`$ on these respective sets, with values in $`\mathbb Z^\times=\{+1,-1\}`$. Fix $`k\in\mathbb N`$ and $`m\colon\Sigma\to\mathbb N`$.

Let $`W,W',V,V'`$ be hermitian spaces on the respective index sets with these signs and with specified invertible adelic frames, as in the definition of a [Hermitian space](../definitions/grh_space_2.md). In these frames the Gram matrix is the sign diagonal at each infinite place and the identity at the finite places. Fix splittings $`A`$ of $`W'`$ over $`W`$ and $`X`$ of $`V'`$ over $`V`$, each with an ordered hyperbolic pair of isotropic columns paired to $`1`$ and an isometric embedding of the smaller space as its orthogonal complement. Assume that $`A`$ and $`X`$ are [base-adapted](../definitions/grh_is_base_adapted.md). Thus the three adelic column blocks of each splitting, in the specified frames, form an orthonormal frame at each infinite place and have integral entries at every finite place.

Write $`\mathcal F_{s,t}`$ for the [Fock space of the pair](../definitions/grh_pair_fock.md) $`(s,t)`$, the Fock space on $`\mathbb C^{\Sigma\times(r\times n)}`$ with coordinate signs $`t_i s_j`$. Its Gaussian is $`e(u)=\exp(-\sum_{w,i,j}|u_{w,i,j}|^2/2)`$. Put $`\kappa_w=(2\pi\mathrm{Im}\Phi_w(\jmath))^{-1/2}`$, where $`\jmath`$ is the distinguished imaginary element of the Weil data. For $`F\in\mathrm{Mat}_{n\times r}(\mathbb A_E)`$, write $`F_w`$ for its component at $`w`$, and set $`M_w(u;F)=\kappa_w u_w^+F_w`$, where $`u_w^+`$ is the $`r\times n`$ matrix obtained from $`u_w`$ by setting the entries with $`t_i\ne s_j`$ to zero. For an $`r\times r`$ matrix $`M`$, write $`\Delta_{t,\sigma}(M)`$ for the principal minor on $`\{i\in r:t_i=\sigma\}`$, with empty minor equal to $`1`$. Let $`\mathcal D_{s,t}(k,m)`$ be the set of vectors $`v\in\mathcal F_{s,t}`$ with all [weighted norms](../definitions/grh_weighted_norm.md) $`\|v\|_{(N)}`$ finite for which there exist $`c\in\mathbb C`$ and $`F\in\mathrm{Mat}_{n\times r}(\mathbb A_E)`$ such that, for every $`u\in\mathbb C^{\Sigma\times(r\times n)}`$,

```math
v(u)=c\,e(u)\,\overline{\prod_{w\in\Sigma}\Delta_{t,+1}(M_w(u;F))^{m(w)}\Delta_{t,-1}(M_w(u;F))^{m(w)+2k}}.
```

The weighted norm of order $`N\in\mathbb N`$ is the integral of $`(1+\|u\|_\infty)^N|v(u)|`$ against Lebesgue measure divided by $`\pi^{|\Sigma\times(r\times n)|}`$. Define $`\mathcal F_{s',t'}`$ and $`\mathcal D_{s',t'}(k,m)`$ using the primed indices and signs.

For $`\beta\in\{\mathrm{false},\mathrm{true}\}`$ and $`z\in\mathbb R`$, suppose that

```math
z\ge 1,\qquad |n'|=2\bigl(k+\#\{j\in n':s'_j=-1\}\bigr).
```

Put $`\mu(w)=k+m(w)`$ as an integer. Let $`K=K_\infty K_0`$ be the maximal compact subgroup for $`t'`$ and $`T=(\mathbb C^\Sigma)^\times`$. Here $`K`$ consists of the elements of the standard adelic unitary group for $`t'`$ that preserve the ordinary positive definite form at each infinite place and the standard integral lattice at the finite places. Let $`\nu`$ be the product of the Haar measures on $`K`$ and $`T`$. Then for every $`v\in\mathcal D_{s,t}(k,m)`$ there exists $`v'\in\mathcal D_{s',t'}(k,m)`$ such that

```math
\int_{K\times T}F^{\mathrm{cone}}_{\beta,z}(v';h,a)\,d\nu(h,a)=v.
```

Here the [cone integrand](../definitions/grh_cone_integrand.md) $`F^{\mathrm{cone}}_{\beta,z}`$, with $`A,X,\mu`$ fixed, takes values in $`\mathcal F_{s,t}`$. At $`(h,a)`$ it applies the [archimedean pair Weil operator](../definitions/grh_real_pair_weil.md) $`\omega^\infty_{\gamma,0}(1,h_\infty)`$ with $`\gamma=\lfloor |n'|/2\rfloor-\mu`$, then applies the [archimedean line-term operator](../definitions/grh_line_term_real.md) $`L^\beta_{A,X,\infty}(a)`$, and multiplies by

```math
\left(\prod_{w\in\Sigma}(a_w/|a_w|)^{2\mu(w)}\right)|\widetilde a|_{\mathbb A_E}^{z}.
```

The idele $`\widetilde a`$ has archimedean part $`a`$ and finite part $`1`$. The operator $`L^\beta_{A,X,\infty}(a)`$ is the slice in the adapted mixed model selected by [the line-term expansion](grh_tsum_line_term.md), at the coordinate equal to $`a_w`$ on the distinguished last line at each $`w`$ and zero on the other slicing coordinates. The integral is the Bochner integral, defined to be $`0`$ when the integrand is not integrable.

## Proof

Fix $`v\in\mathcal D_{s,t}(k,m)`$ and take witnesses $`c,F`$ from its defining formula. Denote the adelic column blocks of $`A`$ by $`L_A,K_A,I_A`$ and those of $`X`$ by $`L_X,K_X,I_X`$, in the order $`l,k,i`$ of the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D`$. Write $`B^*`$ for conjugate transpose, using the adelic involution for adelic matrices. Define $`G\in\mathrm{Mat}_{n'\times r'}(\mathbb A_E)`$ by

```math
G=\bigl((-\kappa_w^{-1})_{w\in\Sigma},0\bigr)(K_AK_X^*+L_AL_X^*)+I_AFI_X^*.
```

For $`w\in\Sigma`$ and $`\sigma\in\{+1,-1\}`$, let $`d_{w,\sigma}`$ be the determinant of the polynomial matrix with rows $`l`$ and columns $`i`$ both indexed by $`\{i\in r':t'_i=\sigma\}`$ and entries

```math
\sum_{j\in n':\ s'_j=t'_i}\overline{\kappa_w(G_w)_{j,l}}\,Z_{w,i,j}.
```

These variables use only the positive coordinates, namely those with $`s'_j=t'_i`$. For $`x\in\mathbb C`$, let $`R(x)`$ be the [polynomial Fock vector](../definitions/grh_poly_vector.md) of the polynomial

```math
P_x=x\prod_{w\in\Sigma}d_{w,+1}^{m(w)}d_{w,-1}^{m(w)+2k},
```

with its variables included into the full coordinate set by renaming. By [the finiteness of weighted norms of polynomial Fock vectors](grh_weighted_norm_poly_vector_ne_top.md), $`R(x)`$ has all weighted norms finite. In evaluating a polynomial Fock vector at $`U`$, the positive variables are replaced by $`\overline{U_{w,i,j}}`$ by [the evaluation formula for polynomial Fock vectors](grh_poly_vector_apply.md) and [the formula for holomorphic coordinates](grh_hol_coord_eq.md), and the polynomial is multiplied by the primed Gaussian $`e'(U)`$. Under this evaluation the matrix defining $`d_{w,\sigma}`$ is the indicated principal block of $`M'_w(U;G)^*`$, where $`M'_w(U;G)=\kappa_w U_w^+G_w`$. Consequently

```math
R(x)(U)=x\,e'(U)\,\overline{\prod_w\Delta_{t',+1}(M'_w(U;G))^{m(w)}\Delta_{t',-1}(M'_w(U;G))^{m(w)+2k}}.
```

This gives $`R(x)\in\mathcal D_{s',t'}(k,m)`$ for every $`x`$.

Let $`N_\pm=\#\{j\in n':s'_j=\pm1\}`$. Since $`N_++N_-=|n'|`$, the rank hypothesis gives $`N_+=N_-+2k`$. The first Weil weight at $`w`$ is therefore $`\gamma(w)=\lfloor |n'|/2\rfloor-\mu(w)=N_- -m(w)`$. We claim that $`\omega^\infty_{\gamma,0}(1,g)`$ fixes $`R(x)`$ whenever each $`g_w`$ belongs to $`U(\mathrm{diag}(t'))`$ and is block diagonal for $`t'`$. Indeed, [the action of the pair Weil operator on polynomial Fock vectors](grh_real_pair_weil_poly_vector.md) makes the substitution $`Z_{w,i,j}\mapsto\sum_{i'}(g_w)_{i',i}Z_{w,i',j}`$ in the positive variables. Block diagonality restricts $`i'`$ to the sign of $`i`$. After evaluation at $`U`$ this gives the principal block of $`M'_w(U;G)^*g_w`$ in the determinant defining $`d_{w,\sigma}`$. In the product of matrices, the entries with intermediate index outside this block vanish by block diagonality of $`g_w`$. Thus the multiplicativity of principal minors for block diagonal factors gives the factor $`\Delta_{t',\sigma}(g_w)`$ in each evaluated $`d_{w,\sigma}`$. The scalar prefactors from that action have exponents $`\gamma(w)-N_-=-m(w)`$ on the positive block and $`\gamma(w)-N_+=-(m(w)+2k)`$ on the negative block. They cancel the determinant factors from the substitution. Each block of $`g_w`$ is invertible, so this cancellation also holds when the corresponding minor of $`M'_w(U;G)`$ vanishes. This proves the claimed equality at every $`U`$. For $`h\in K`$, the description of the maximal compact subgroup supplies exactly the required block diagonality of $`g=h_\infty`$.

Fix $`a\in T`$. Use the adapted splitting selected by the line-term expansion for $`\beta`$, and let $`\widehat a`$ be its real slicing coordinate with last component $`a_w`$ at each $`w`$ and all other components zero. For each smaller Fock coordinate $`u`$, [the evaluation of slices of positive-part vectors](grh_exists_slice_eq.md) gives a primed coordinate $`Y`$ whose positive projection is $`-L\widehat a+Iu^+-K\widehat a`$, where $`L,I,K`$ are the matrices of that mixed model. The same $`Y`$ evaluates the slice at $`u`$ for every polynomial supported on the positive variables. In particular, applying the evaluation to $`P_x`$ computes the slice of $`R(x)`$, and applying it to the constant polynomial $`1`$, using [the polynomial Fock vector](grh_poly_vector_one.md) of $`1`$ and the value of the slice on the vacuum (the third condition in the definition of a [mixed model](../definitions/grh_mixed_model.md)), gives

```math
e'(Y)=\exp\left(-\sum_{w\in\Sigma}|a_w|^2\right)e(u).
```

We compute $`M'_w(Y;G)`$ at a fixed $`w`$, suppressing the place subscript on the frame matrices. Let $`S_d=\mathrm{diag}(d)`$ for a sign vector $`d`$ and put $`H=\begin{pmatrix}0&1\\1&0\end{pmatrix}`$. The frames $`P_A=[L_A,K_A,I_A]`$ and $`P_X=[L_X,K_X,I_X]`$ at $`w`$ satisfy

```math
P_A^*P_A=1,\quad P_AP_A^*=1,\quad S_{s'}P_A=P_A(H\oplus S_s),
\qquad P_X^*P_X=1,\quad P_XP_X^*=1,\quad S_{t'}P_X=P_X(H\oplus S_t).
```

These are [the real unitarity of the adapted frame](grh_frame_at_real_unitary.md) at the identity for the two base-adapted splittings. In particular, the coordinate rows $`A^{(l)},A^{(k)},A^{(i)}`$ of $`A`$ for $`l,k,i`$ at $`w`$ are $`K_A^*S_{s'}=L_A^*`$, $`L_A^*S_{s'}=K_A^*`$, and $`S_s I_A^*S_{s'}=I_A^*`$. By the definition of the mixed model $`\mathcal M^{\mathrm{mix}}`$ its three real matrices are the archimedean components of the three column blocks of the adapted frame in the line-term expansion. The middle block in the mixed-model expression $`-L\widehat a+Iu^+-K\widehat a`$ comes from $`I_X\otimes(A^{(i)})^T`$. The two terms involving $`\widehat a`$ use the last columns of the first and second frame blocks. For $`\beta=\mathrm{true}`$ these columns come from $`K_X\otimes(A^{(k)})^T`$ and $`L_X\otimes(A^{(l)})^T`$, respectively. For $`\beta=\mathrm{false}`$ the two exchange places. The identity relating Kronecker products and matrix vectorization turns each Kronecker product into left and right matrix multiplication. In both cases this yields

```math
Y_w^+=-a_w(K_XK_A^*+L_XL_A^*)+I_Xu_w^+I_A^*.
```

By orthonormality of the column blocks of $`P_A`$, all cross terms between distinct blocks vanish in the product $`\kappa_wY_w^+G_w`$. The two isotropic columns each give $`a_w`$ on their own line, and the remaining block gives $`\kappa_w u_w^+F_w`$. Hence

```math
M'_w(Y;G)=P_X\bigl(a_w 1_2\oplus M_w(u;F)\bigr)P_X^*.
```

The relation $`S_{t'}P_X=P_X(H\oplus S_t)`$ identifies the $`\sigma`$ eigenspace of $`S_{t'}`$ unitarily with the direct sum of the one-dimensional $`\sigma`$ eigenspace of $`H`$ and the $`\sigma`$ coordinate space for $`t`$. Compressing the displayed matrix to the $`\sigma`$ eigenspace thus gives an operator unitarily equivalent to $`a_w\oplus M_w(u;F)|_{t=\sigma}`$, where the second block means the principal submatrix. Taking determinants gives, for each sign,

```math
\Delta_{t',\sigma}(M'_w(Y;G))=a_w\Delta_{t,\sigma}(M_w(u;F)).
```

In particular, if the smaller sign block is empty, the new minor is $`a_w`$.

The slice of $`R(dc)`$ for real $`d`$ now evaluates at $`u`$ to $`d\,v(u)`$ multiplied by the Gaussian factor $`\exp(-\sum_w|a_w|^2)`$ and by $`\prod_w\overline{a_w}^{2\mu(w)}`$. The Weil action in the integrand fixes $`R(dc)`$ by the earlier calculation. Since each $`a_w\ne 0`$, its phase factor satisfies $`(a_w/|a_w|)^{2\mu(w)}\overline{a_w}^{2\mu(w)}=|a_w|^{2\mu(w)}`$. Thus the pointwise evaluation, and hence equality of Fock vectors by [the extensionality of vacuum representations](grh_is_vacuum_ext.md), gives

```math
F^{\mathrm{cone}}_{\beta,z}(R(dc);h,a)=b(h,a)\,d\,v,
\qquad b(h,a)=\exp\left(-\sum_w|a_w|^2\right)|\widetilde a|_{\mathbb A_E}^{z}\prod_w|a_w|^{2\mu(w)}.
```

The function $`b`$ is everywhere strictly positive because $`a_w\ne 0`$ and the positivity of the idelic absolute value gives $`|\widetilde a|_{\mathbb A_E}>0`$.

If $`v=0`$, take $`v'=R(0)=0`$, whose cone integral is zero. If $`v\ne 0`$, [the integrability of the cone integrand](grh_integrable_cone_integrand.md) applied to $`R(c)`$ gives Bochner integrability of the integrand for $`d=1`$, using $`z\ge1`$ and the finiteness of all its weighted norms. The norm of that integrand is $`b\,\|v\|`$. Dividing this integrable real function by the positive constant $`\|v\|`$ shows that $`b`$ is integrable. The product Haar measure is nonzero since each Haar measure gives positive measure to nonempty open sets. Thus $`C=\int b\,d\nu`$ is finite and strictly positive. Take $`v'=R(C^{-1}c)`$. It is a determinant vector by the formula for $`R(x)`$, and integrating the last pointwise identity with $`d=C^{-1}`$ gives $`C^{-1}(\int b\,d\nu)v=v`$, as required.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/DeterminantVectors.lean#L88-L144)

```lean
/-- Let W′, V′ be W, V plus a hyperbolic plane, with adapted splittings, z ≥ 1 and rk W′ = 2k +
2·(negative signs of W′). Every determinant vector v (`detVectors` k m) is the cone
integral at z, with weights k + m, of a determinant vector v′. -/
lemma surjOn_cone_integral_detVectors β z (hz : 1 ≤ z) (hn : card n' = 2 * (k + negCount s')) :
  (detVectors k m).SurjOn
  (∫ p, coneIntegrand A X (k + m ·) β z · p ∂.prod .haar .haar) (detVectors k m) :=
  fun v ⟨_, c, F, e⟩ ↦ (tsum_lineTerm A X β).2.choose_spec.choose_spec.elim fun _ ⟨hy, l⟩ ↦ by
  let G := ((-(scaleIdele E).1.1⁻¹, 0) :
    𝔸 E) • (A.kAdelic * X.kAdelicᴴ + A.lAdelic * X.lAdelicᴴ) + A.iAdelic * F * X.iAdelicᴴ
  let d w σ := det (of fun l i : {i // t' i = σ} ↦ ∑ j, C (star ((scaleIdele E * G j l).1
    w)) * if h : _ = 1 then .X (⟨(w, i, j), h⟩ : {c // realSigns E (homSigns s' t') c = 1}) else 0)
  let R x : PairFock E s' t' :=
    polyVector _ (rename (↑) (C x * ∏ w, d w 1 ^ m w * d w (-1) ^ (m w + 2 * k)))
  have K x g (h : ∀ w, g w ∈ blockDiagAlg t') u :
      realPairWeil (card n' / 2 - (k + m ·) ·) 0 (1, g) (R x) u = detVectorFn s' t' k m x G u := by
    erw [realPairWeil_polyVector _ _ (by simp) h, IsVacuum.smul_apply, polyVector_apply,
      aeval_bind₁]
    set f := fun _ : _ × _ ↦ _
    simp [detVectorFn, pow_add, hn, zpow_sub₀, two_mul k, (by
      simpa [hn, two_mul, ← add_assoc] using negCount_neg_add s' :), fun w σ ↦ show
      eval f (rename (↑) (d w σ)) =
      principalMinor (posCoordMatrix s' t' G u w)ᴴ (t' · = σ) * principalMinor (g w) (t' · = σ) by
      rw [← principalMinor_mul (by clear * - h; grind [mem_blockDiagAlg])]
      simp [f, principalMinor, eval_rename, RingHom.map_det, d]; congr!; ext
      simp +contextual [posProj, mul_apply, vecToMat, toSquareBlockProp, apply_dite (eval _),
        sum_mul, holCoord_eq, @sum_comm n', mul_sum, ite_sum_zero, -sum_ite_irrel]
      clear * - h; grind [mem_blockDiagAlg]]; ring
  have H x := by simpa using K x 1
  have Φ q : ∃ φ : ℝ, ∀ d : ℝ, coneIntegrand A X (k + m ·) β z (R (d * c)) q = φ.exp • d • v := ?_
  choose φ Φ using Φ
  use R ((∫ q, (φ q).exp ∂.prod .haar .haar)⁻¹ * c),
    ⟨(weightedNorm_polyVector_ne_top · _), _, _, H _⟩
  by_cases v = 0 <;> simp [↓Φ, *, fun h ↦ (integral_exp_pos ((integrable_smul_const h).1 (funext
    (Φ · 1) ▸ (integrable_coneIntegrand _ _ _ _ hz (weightedNorm_polyVector_ne_top · _)).1))).ne']
  choose y a₁ a₃ using PositivePart.exists_slice_eq hy _
  use -∑ w, ‖q.2.1 w‖ ^ 2 + .log (ideleAbs (q.2.map (.inl ..)) ^ z *
    ∏ w, normSq (q.2.1 w) ^ (k + m w)); intro; ext u
  erw [Real.exp_add, Real.exp_log (by simp [Real.rpow_pos_of_pos, prod_pos]), coneIntegrand, ext
    (K _ _ (mem_maxCompactU.1 <| q.1.2.1 · ⟨⟩) · |>.trans (H ..).symm), lineTermReal,
    IsVacuum.smul_apply, a₃, H]
  have a w σ : principalMinor (posCoordMatrix s' t' G (y u) w) (t' · = σ) =
    q.2.1 w * principalMinor (posCoordMatrix s t F u w) (t · = σ) := ?_
  simp [*, ← (by simpa [star_dot_self_eq_sum] using a₃ u 1 :), ← Complex.coe_smul, detVectorFn,
    pow_add, ← conj_mul',
    normSq_eq_conj_mul_self, _root_.zpow_mul, prod_pow, pow_right_comm _ 2, prod_eq_zero_iff]; ring
  have := frameAt_real_unitary (by simp [IsAdapted, IsBaseAdapted.isOrthoIntegral] :
    X.IsAdapted 1 1) w; extract_lets P at this
  rw [(?_ : posCoordMatrix _ _ G _ w =
    P * (scalar (Unit ⊕ Unit) (q.2.1 w)).fromBlocks 0 0 (posCoordMatrix s t F u w) * Pᴴ)]
  fin_cases σ <;> simp [↓principalMinor_sign_eq_det, principalMinor_eq_det, ← posProj.eq_1,
    posProj_eq, mul_apply, sub_eq_add_neg, this, ← (signMatrix _).mul_assoc P, ← this.1.elim
    det_conj_of_mul_eq_one, ↓(det_classical _).symm.trans (det_fin_two _), ← fromBlocks_one',
    ← Pᴴ.mul_assoc P, fromBlocks_add, fromBlocks_neg, ← det_submatrix_equiv_self (.ofBijective
    ![.inl (), Sum.inr ()] (by open Calc in decide +kernel)), fromBlocks_smul] <;> ring_nf <;> simp
  rw [Splitting.frameAt, inv_one, _root_.G.mat_one, Matrix.one_mul, fromCols_ext_iff] at l
  simp_rw [posCoordMatrix, a₁, map_add, IsAdapted.mixedModel, realVec_realMatrix_mulVec, l.2,
    fromCols_inj l.1]
  cases β <;> simp [kronecker_mulVec_eq_matToVec, ← Pi.zero_def, ← matToVec_add, Function.comp_def,
    mk_zero_zero, G] <;> ext <;> simp [↓← (vecToMat _).mul_assoc, mul_apply, P,
    vecToMat, -Matrix.mul_assoc, field] <;> ring
```
