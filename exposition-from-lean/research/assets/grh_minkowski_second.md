---
type: lemma
title: "Adelic Minkowski second theorem over a CM field"
status: draft
source:
  kind: note
depends_on: [lib_adelic_minkowski_second, grh_exists_has_fund_domain_to_adele, grh_root_discr_pos]
uses_definitions: [grh_to_adele_2, grh_mk_adelic_gl, grh_dyadic_diag, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "minkowski_second"
  module: "Lib.Adelic.Reduction.MinkowskiSecond"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/MinkowskiSecond.lean"
  lines: "161-193"
  statement_hash: "1a6108a3ca0b"
  proof_hash: "336946e65392"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Write $`W=V_E^\infty`$ for its set of infinite places, $`f=|W|=\#\mathrm{Inf}(E)`$ for their number, $`\mathbb A_E=\mathbb C^W\times\mathbb A_{E,f}`$ for its adele ring, and $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal embedding](../definitions/grh_to_adele_2.md) using the chosen embeddings at infinity. Let $`I`$ be a finite index set, possibly empty, and put $`m=|I|`$, $`d=fm`$, and $`r=\mathrm{rd}(E)=\lvert\mathrm{disc}E\rvert^{1/[E:\mathbb Q]}`$, the root discriminant. Write $`\lvert\cdot\rvert_{\mathbb A}`$ for the idele module, the product of the squared complex absolute values at infinity and the finite local norms.

For every $`y\in\mathrm{GL}_I(\mathbb A_E)`$ there exist a matrix $`Y\in E^{I\times I}`$ and a function $`x\colon I\to\mathbb Z`$ such that $`\det Y\ne0`$ and the following bounds hold. For each $`j\in I`$, regard the row $`Y_j`$ as a column vector and set $`v_j=y^{-1}\iota(Y_j)`$, applying $`\iota`$ entrywise. The finite part of every coordinate of $`v_j`$ belongs to $`\widehat{\mathcal O}_E`$, and its infinite components satisfy

```math
\left(\sum_{w\in W}\sum_{i\in I}|v_{j,w}(i)|^2\right)^{1/2}\le 2^{x_j}.
```

The same $`Y`$ and $`x`$ satisfy

```math
\lvert\det y\rvert_{\mathbb A}\,(2^{2f})^{\sum_{i\in I}x_i}\le (8dr)^d.
```

The powers with exponents $`x_j`$ and $`\sum_i x_i`$ are integer powers. The power with exponent $`d`$ is a natural-number power and equals $`1`$ when $`d=0`$.

## Proof

The [Minkowski second theorem over a number field](../library/bombieri_siegels_lemma/assets/lib_adelic_minkowski_second.md) is stated for the lattice $`\mathcal O_K^N`$; the adelic version needed here, with the crude constant $`(8dr)^d`$, follows from Minkowski's first theorem by a descent on the successive lengths, as in the cited theory. If $`I`$ is empty, take $`Y`$ and $`x`$ empty: then $`|\det y|_{\mathbb A}=1`$ and both sides of the inequality are $`1`$. Assume $`m\ge1`$, so $`d\ge1`$.

Equip $`\mathbb A_E`$ with the product of Lebesgue measure on $`\mathbb C^W`$ and the Haar measure on $`\mathbb A_{E,f}`$ with $`\widehat{\mathcal O}_E`$ of volume $`2^f/\sqrt{|\mathrm{disc}E|}=(2/r)^f`$ (all places of $`E`$ are complex and $`[E:\mathbb Q]=2f`$), and $`\mathbb A_E^I`$ with the product measure. For $`g\in\mathrm{GL}_I(\mathbb A_E)`$ and measurable $`S\subseteq\mathbb A_E^I`$ one has $`\mathrm{vol}(gS)=|\det g|_{\mathbb A}\mathrm{vol}(S)`$, place by place. By [the volume-one fundamental domain](grh_exists_has_fund_domain_to_adele.md), $`\iota(E)`$ has a fundamental domain of volume $`1`$ in $`\mathbb A_E`$, hence $`\iota(E^I)`$ has one in $`\mathbb A_E^I`$; so for every measurable $`\varphi\ge0`$ on $`\mathbb A_E^I`$, $`\int\varphi\,d\mathrm{vol}=\int_Q\sum_{\xi\in E^I}\varphi(\tilde q+\iota(\xi))\,dq`$, where $`dq`$ is the Haar probability measure on $`Q=\mathbb A_E^I/\iota(E^I)`$ and $`\tilde q`$ is any representative of $`q`$.

**Claim A (Minkowski's first theorem with multiplicity).** For $`g\in\mathrm{GL}_I(\mathbb A_E)`$ let $`T_g`$ be the set of $`\xi\in E^I`$ such that every coordinate of $`g^{-1}\iota(\xi)`$ has integral finite part and infinite components of modulus $`<1`$. Then $`|\det g|_{\mathbb A}\le(2r)^d\,\#T_g`$.

*Proof.* Let $`B\subseteq\mathbb A_E^I`$ be the set of vectors whose coordinates have integral finite parts and infinite components of modulus $`<1/2`$; then $`\mathrm{vol}(B)=\bigl((\pi/4)(2/r)\bigr)^{fm}=(\pi/2r)^d`$. For $`z\in\mathbb A_E^I`$ let $`A_z=\{\xi\in E^I:g^{-1}(\iota(\xi)+z)\in B\}`$. Unfolding $`\varphi=\mathbf 1_{gB}`$ gives
```math
|\det g|_{\mathbb A}\mathrm{vol}(B)=\mathrm{vol}(gB)=\int_Q\#A_{\tilde q}\,dq.
```
If $`\eta\in A_z`$, then $`\xi\mapsto\xi-\eta`$ maps $`A_z`$ injectively into $`T_g`$: the coordinates of $`g^{-1}\iota(\xi-\eta)`$ are differences of two vectors in $`B`$, so their finite parts are integral and their infinite components have modulus $`<1`$. Hence $`\#A_z\le\#T_g`$ for all $`z`$, and $`|\det g|_{\mathbb A}(\pi/2r)^d\le\#T_g`$. Since $`\pi\ge1`$, the claim follows.

**Claim B (weighted Gram–Schmidt).** Let $`X\in\mathrm{GL}_I(\mathbb C)`$ and $`x\colon I\to\mathbb Z`$. There is $`b\in\mathrm{GL}_I(\mathbb C)`$ such that $`Xb`$ is unitary and both $`b`$ and $`b^{-1}`$ satisfy $`b_{kl}=0`$ whenever $`x_k>x_l`$.

*Proof.* Enumerate $`I`$ as $`j_1,\dots,j_m`$ with $`x_{j_1}\le\dots\le x_{j_m}`$ and apply Gram–Schmidt to $`e_{j_1},\dots,e_{j_m}`$ for the inner product $`\langle u,v\rangle_X=(Xu)^*(Xv)`$. The resulting orthonormal vectors $`q_t\in\mathrm{span}(e_{j_1},\dots,e_{j_t})`$ are the columns of $`b`$, in positions $`j_t`$. Then $`(Xb)^*(Xb)=1`$, and $`b`$ is upper triangular in this enumeration, hence so is $`b^{-1}`$. If $`x_k>x_l`$, then $`k`$ comes after $`l`$ in the enumeration, so the $`(k,l)`$ entries of $`b`$ and $`b^{-1}`$ vanish.

**Admissible pairs.** Call $`(Y,x)`$ admissible if $`\det Y\ne0`$ and every $`v_j=y^{-1}\iota(Y_j)`$ has integral finite parts and archimedean length at most $`2^{x_j}`$. Admissible pairs exist: the finite part of $`y^{-1}`$ has bounded denominators, so for a suitable nonzero integer $`N`$ the pair $`Y=N\cdot1_I`$, with each $`x_j`$ large, is admissible. Suppose, for contradiction, that every admissible pair satisfies
```math
|\det y|_{\mathbb A}\,(2^{2f})^{\sum_ix_i}>(8dr)^d.\qquad\text{(H)}
```
Then $`\sum_ix_i`$ is bounded below on admissible pairs, and we may fix an admissible $`(Y,x)`$ with $`\sum_ix_i`$ minimal.

**The descent.** Let $`Z=Y^{\mathsf T}`$, so the $`j`$-th column of $`Z`$ is $`Y_j`$, and put $`g=\iota(Z)^{-1}y`$. Then $`g^{-1}\iota(e_j)=v_j`$, and $`|\det g|_{\mathbb A}=|\det y|_{\mathbb A}`$ by the product formula for $`\det Z\in E^\times`$. Write $`A_w=g_w`$ for the infinite components and $`g_f`$ for the finite part. For each $`w`$, Claim B applied to $`X=2\sqrt d\,A_w^{-1}`$ and to the weights $`x`$ gives $`b_w`$ with $`Q_w=2\sqrt d\,A_w^{-1}b_w`$ unitary. Let $`y'\in\mathrm{GL}_I(\mathbb A_E)`$ have infinite components $`b_w\mathrm{diag}(2^{x_i})`$ and finite part $`g_f`$. Since $`|\det b_w|=(2\sqrt d)^{-m}|\det A_w|`$,
```math
|\det y'|_{\mathbb A}=(4d)^{-d}\,|\det g|_{\mathbb A}\,(2^{2f})^{\sum_ix_i}>(4d)^{-d}(8dr)^d=(2r)^d
```
by (H). By Claim A, $`T_{y'}`$ contains some $`c\ne0`$. Thus $`g_f^{-1}c`$ is integral, and $`|(b_w^{-1}c)_i|<2^{x_i}`$ for every $`w`$ and $`i`$. Choose $`j`$ with $`c_j\ne0`$ and $`x_j`$ maximal among the indices in the support of $`c`$.

For $`i`$ with $`x_i>x_j`$ we have $`(b_w^{-1}c)_i=\sum_l(b_w^{-1})_{il}c_l=0`$, since a nonzero term would need $`x_i\le x_l`$ and $`c_l\ne0`$, hence $`x_l\le x_j`$. The vector $`\eta=Zc\in E^I`$ satisfies $`y^{-1}\iota(\eta)=g^{-1}c`$. Its finite part is $`g_f^{-1}c`$, which is integral, and at each $`w`$, as $`Q_w`$ is unitary,
```math
|A_w^{-1}c|^2=\frac{|b_w^{-1}c|^2}{4d}=\frac1{4d}\sum_{x_i\le x_j}|(b_w^{-1}c)_i|^2\le\frac{m\,4^{x_j}}{4d}.
```
Summing over the $`f`$ infinite places, the archimedean length of $`y^{-1}\iota(\eta)`$ is at most $`2^{x_j-1}`$. Replace the row $`Y_j`$ by $`\eta^{\mathsf T}=\sum_ic_iY_i`$ and $`x_j`$ by $`x_j-1`$. The new matrix has determinant $`c_j\det Y\ne0`$, and the other rows are unchanged, so the new pair is admissible with a smaller sum of exponents. This contradicts the minimality, so (H) fails for some admissible pair $`(Y,x)`$, which is the assertion.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/MinkowskiSecond.lean#L161-L193)

```lean
/-- A form of Minkowski's second theorem: for y in GL_n(𝔸) there are a basis Y_j of E^n and
integers x_j with y⁻¹Y_j integral at finite places, of Euclidean length ≤ 2^{x_j} over all f
infinite places together, and |det y|_𝔸 · 4^{f∑x_j} ≤ (8fn·rd)^{fn}, rd the root
discriminant. -/
lemma minkowski_second (y : GL n _) : ∃ᵉ (Y) (x : n → ℤ), (det Y ≠ 0 ∧ ∀ j,
  let v := y⁻¹.1 *ᵥ toAdele ∘ Y j
  (∀ i, (v i).2 ∈ Ô E) ∧ ‖WithLp.toLp 2 fun p : _ × _ ↦ (v p.2).1 p.1‖ ≤ 2 ^ x j) ∧ ideleAbs y.det *
  (2 ^ (2 * numInfPlaces E)) ^ ∑ i, x i ≤
  (8 * (numInfPlaces E * card n) * NumberField.rootDiscr E) ^ (numInfPlaces E * card n) := by
  cases isEmpty_or_nonempty n; simp [univ_eq_empty, ideleAbs]; by_contra! H
  choose N o h using exists_forall_mul_mem_Ô (Prod.snd ∘ y.2.uncurry)
  obtain ⟨_, ⟨Y, x, hY, ⟨⟩⟩, hm⟩ :=
    @exists_least_of_bdd (∃ Y x, _ ∧ Finset.univ.sum x = ·) ⟨_, fun _ ⟨Y, x, h, e⟩ ↦
    e ▸ (le_zpow_iff_clog_le (by simp) (by simp [rootDiscr_pos, zero_lt_iff])).1 (@cast_pow .. ▸
    (div_le_iff₀' ideleAbs_pos).2 (H Y x h).le)⟩ ⟨_, Matrix.diagonal N, _, ⟨by simpa, fun j ↦
    ⟨by simpa [apply_ite, mul_comm] using! (h ⟨·, j⟩), self_le_zpow_clog _root_.one_lt_two _⟩⟩, rfl⟩
  let g := .map toAdele (.mk'' Yᵀ (by simp [*]))⁻¹ * y
  let A w := g.map (evalInf w); let B := g.map (.snd ..)
  choose b t u using fun w ↦
    exists_orthonormal_mul x ⟨_, (Units.mk0 (2 * √(numInfPlaces E * card n)) (by simp) • (A w)⁻¹).4⟩
  choose c hc _ using exists_ne_zero_inv_mulVec_mem (mkAdelicGL (b, B) * dyadicDiag x) (by
    contrapose! H; use Y, x, hY
    have e w := by simpa [field, (A _).det_ne_zero] using congr(‖$(u w).det‖).symm
    have : ideleAbs g.det = _ := ideleAbs_det_mkAdelicGL A B
    simp_all [g, ideleAbs_det_dyadicDiag, ideleAbs_det_mkAdelicGL]
    grw [H]; ring; norm_num [pow_mul', mul_comm])
  choose j hj hj' using c.support.exists_max_image x Subtype.finite (by simpa)
  refine (hm _ ⟨_, x - Pi.single j 1, ⟨(Y.det_updateRow_sum j c).trans_ne (by simp_all),
    (and_forall_ne j).1 ⟨?_, fun i k ↦ by simpa [k] using hY.2 i⟩⟩, rfl⟩).not_gt (by simp)
  simp [← mulVec_mulVec, dyadicDiag, -coe_units_inv, field, forall_and, pi_norm_lt_iff] at hc
  simpa [← vecMul_eq_sum, comp_def, RingHom.map_vecMul, mulVec_vecMul, zpow_sub₀, sum_prod_type,
    PiLp.norm_eq_of_L2, mul_pow, @mul_comm ℝ, field, ← mul_sum, -coe_units_inv, Real.sqrt_le_iff]
    using! (hc.symm.imp_right fun h ↦ sum_mono fun w ↦ (sum_norm_sq_mulVec_of_isometry (u w)
    ((b w).2 *ᵥ _)).trans_le (sum_le_card_nsmul _ _ ((2 ^ x j) ^ 2) fun l _ ↦ by
      gcongr; by_contra! k; have := by simpa using k.trans (h ..)
      simp +contextual [Finset.sum_eq_zero, or_iff_not_imp_right, not_lt.2,
        blockTriangular_inv_of_blockTriangular (t w) (this.trans_le' (hj' ..))] at k) :)
```
