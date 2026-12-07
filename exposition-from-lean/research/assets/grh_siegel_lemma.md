---
type: lemma
title: "Siegel’s lemma for the orthogonal complement of a subspace in a finite adelic lattice"
status: draft
source:
  kind: note
depends_on: [grh_jacobi_perp_discriminant, grh_minkowski_second, grh_move_vec_at_point, grh_gen_index_eq_inv_fin_idele_abs, grh_is_valuation_pair_ohat, grh_exists_i_c0, grh_star_norm_neg_one_mul_self, grh_gen_index_algebra_map, lib_integral_finite_adeles_compact_open, lib_strong_approximation]
uses_definitions: [grh_cm_type_2, grh_stably_unram, grh_std_space_2, grh_sublattice_disc, grh_sublattice_basis, grh_mk_adelic_gl, grh_vec_at_point, grh_arch_coords, grh_gen_index_2, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.siegel_lemma"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "27-60"
  statement_hash: "be4aaaec99f6"
  proof_hash: "428e9a3cd44a"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_v:E\to\mathbb C`$ inducing each infinite place $`v`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, that is, $`E`$ is [stably unramified](../definitions/grh_stably_unram.md). Write $`f`$ for the number of infinite places and $`\mathrm{rd}(E)`$ for the root discriminant. Let $`\kappa`$ be a finite index set and let $`u\in\mathrm{GL}_{\kappa}(\mathbb A_{E,f})`$ satisfy $`u^*u=I`$, where $`*`$ denotes conjugate transpose for the CM involution. Put $`\Lambda_u=E^\kappa\cap u\widehat{\mathcal O}_E^\kappa`$ using the diagonal embedding into the finite adeles. Here $`\widehat{\mathcal O}_E`$ consists of the finite adeles integral at every finite place. For $`z\in E^\kappa`$, set

```math
\|z\|_\infty=\left(\sum_{v\mid\infty}\sum_{j\in\kappa}|\Phi_v(z_j)|^2\right)^{1/2}.
```

Let $`T\subseteq E^\kappa`$ be an $`E`$-linear subspace and let $`s\in\mathbb N`$ satisfy $`\dim_E T+s=|\kappa|`$. Set $`d=\mathrm{disc}(L_{u^{-1}}\cap T)`$, the [discriminant of the adelic sublattice](../definitions/grh_sublattice_disc.md) for the left-inverse identity $`uu^{-1}=I`$. Explicitly, if $`M=B_{u^{-1}}(T)`$ is the [chosen finite adelic basis matrix](../definitions/grh_sublattice_basis.md) for $`T`$, with $`u^{-1}M`$ integral and admitting an integral left inverse, then $`d=\sqrt{\mathrm{ind}_{\mathbb A_{E,f}}(\det(M^*M))}`$, where $`\mathrm{ind}_{\mathbb A_{E,f}}`$ is the [generalized index](../definitions/grh_gen_index_2.md). There exists a matrix $`X\in E^{s\times\kappa}`$, with rows indexed by $`\{0,\ldots,s-1\}`$, such that

```math
\ker\bigl((X^{\mathsf T})^*:E^\kappa\to E^{s}\bigr)=T,
```

and for every $`i\in\{0,\ldots,s-1\}`$ the row $`X_i`$, viewed as a vector in $`E^\kappa`$, belongs to $`\Lambda_u`$ and is nonzero. Moreover,

```math
\left(\prod_{i=0}^{s-1}\|X_i\|_\infty\right)^{2f}
\le (8fs\mathrm{rd}(E))^{fs}\,d.
```

The case $`s=0`$ uses the empty product $`1`$ and the zeroth power $`1`$.

## Proof

Write $`m=\dim_E T`$ and write $`\iota(C)`$ for the entrywise image of a rational matrix or vector $`C`$ in the finite adeles. Take the chosen basis matrix with $`H=u^{-1}`$ and left inverse $`u`$. For $`T`$ this gives the matrix $`M=B_{u^{-1}}(T)=\iota(C) b`$ used in the definition of $`d`$, with $`C`$ a rational matrix whose $`m`$ columns form a basis of $`T`$ and $`b\in\mathrm{GL}_m(\mathbb A_{E,f})`$. The matrix $`F=u^{-1}M`$ has integral entries and an integral left inverse.

A left inverse of $`C`$ gives a right inverse of $`C^*`$ by taking conjugate transposes. Thus $`W=\ker C^*`$ has dimension $`|\kappa|-m=s`$ by rank–nullity. Taking the chosen basis matrix for $`W`$ gives $`P=B_{u^{-1}}(W)=\iota(Y) a`$, where the $`s`$ columns of $`Y`$ are an $`E`$-basis of $`W`$, $`a\in\mathrm{GL}_s(\mathbb A_{E,f})`$, and $`N=u^{-1}P`$ has integral entries and an integral left inverse. The equation $`C^*Y=0`$ holds because the columns of $`Y`$ lie in $`W`$. The finite adelic embedding commutes with conjugate transpose. Since $`u^{-1}`$ is unitary, it follows that

```math
F^*N=b^*\iota(C^*Y) a=0,\qquad F^*F=M^*M,\qquad N^*N=P^*P.
```

For the number field $`E`$, the restricted-product topology makes $`\mathbb A_{E,f}`$ a locally compact Hausdorff topological ring with compact open subring $`\widehat{\mathcal O}_E`$, by [compactness and openness of the integral finite adeles, part 1](../library/cassels_global_fields/assets/lib_integral_finite_adeles_compact_open.md). The diagonal image of the countable field $`E`$ is dense by [strong approximation](../library/cassels_global_fields/assets/lib_strong_approximation.md), applied away from one infinite place and then projected to the finite places. Thus $`\mathbb A_{E,f}`$ is separable. The open subring $`\widehat{\mathcal O}_E`$ is a countable product of metrizable local integer rings, so its countable neighborhood basis at zero is also a basis at zero in $`\mathbb A_{E,f}`$. The additive uniformity is therefore countably generated. It is complete by local compactness, so it admits a compatible complete metric. Together with separability this proves that $`\mathbb A_{E,f}`$ is Polish.

Apply the [Jacobi discriminant identity for an orthogonal complement](grh_jacobi_perp_discriminant.md) over $`\mathbb A_{E,f}`$ with integral subring $`\widehat{\mathcal O}_E`$, Hermitian matrix $`I_\kappa`$, and column matrices $`F`$ and $`N`$. The hypotheses on the subring $`\widehat{\mathcal O}_E\subseteq\mathbb A_{E,f}`$ hold under the primitive-root assumption: it is a compact open subring stable under conjugation and a [valuation pair](grh_is_valuation_pair_ohat.md), the [elements](grh_exists_i_c0.md) $`i`$ and $`\omega`$ of $`\mathcal O_E`$ serve as $`j`$ and $`t`$, and the [chosen unit of norm](grh_star_norm_neg_one_mul_self.md) $`-1`$ serves as the norm-condition witness $`\varepsilon`$. The identity matrix is Hermitian unimodular over $`\widehat{\mathcal O}_E`$, $`F`$ is integral and has a left inverse, $`N`$ is primitive over the integral subring, $`F^*N=0`$, and the column counts add to $`|\kappa|`$. Take the auxiliary matrix $`p=0`$ of size $`\kappa\times\kappa`$ and the auxiliary unit $`c=1`$. The block matrix on the right of the discriminant identity is then $`\mathrm{diag}(F^*F,I_\kappa)`$. The preimage of $`\widehat{\mathcal O}_E^\kappa`$ under $`F`$ is exactly $`\widehat{\mathcal O}_E^m`$. Integrality of $`F`$ gives one inclusion, and applying its integral left inverse gives the other. The relative index in the identity is therefore $`1`$. Taking the determinant of the block matrix and using the Gram equalities gives

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\det(P^*P))=\mathrm{ind}_{\mathbb A_{E,f}}(\det(M^*M)).
```

For each infinite place $`v`$, put $`Y_v=\Phi_v(Y)`$. Its columns are independent because the rational left inverse of $`Y`$ maps to a complex left inverse. By orthonormalization by a block upper triangular change of columns, choose $`r_v\in\mathrm{GL}_s(\mathbb C)`$ such that $`Q_v=Y_vr_v`$ satisfies $`Q_v^*Q_v=I_s`$. Let $`A=((r_v)_v,a)\in\mathrm{GL}_s(\mathbb A_E)`$ be the [adelic matrix with these components](../definitions/grh_mk_adelic_gl.md) and put $`\mu=\lvert\det A\rvert_{\mathbb A}`$, its idele norm. The formula for the adelic absolute value of the determinant of an assembled matrix gives

```math
\mu=\left(\prod_{v\mid\infty}|\det r_v|^2\right)\lvert\det a\rvert_{\mathbb A_f}>0.
```

To identify this modulus, put $`\delta=\det(Y^*Y)\in E`$. Let $`E^+`$ be the maximal totally real subfield of $`E`$, and let $`x\mapsto\bar x`$ be the CM involution, the nontrivial automorphism of the quadratic extension $`E/E^+`$. For each infinite place $`v`$, the embedding $`\Phi_v`$ maps $`E^+`$ into $`\mathbb R`$, so its complex conjugate $`\overline{\Phi_v}`$ agrees with $`\Phi_v`$ on $`E^+`$; moreover, $`\overline{\Phi_v}\ne\Phi_v`$ because $`E`$ has no real embeddings. The composite $`x\mapsto\Phi_v(\bar x)`$ likewise agrees with $`\Phi_v`$ on $`E^+`$ and differs from $`\Phi_v`$ because $`\Phi_v`$ is injective and the CM involution is nontrivial. Since $`[E:E^+]=2`$, the restriction $`\Phi_v|_{E^+}`$ admits at most two extensions to $`E`$, so $`\Phi_v(\bar x)=\overline{\Phi_v(x)}`$ for all $`x\in E`$. Applying this compatibility entrywise gives $`\Phi_v(Y^*)=Y_v^*`$, and because $`\Phi_v`$ is a ring homomorphism, entrywise application preserves matrix products and determinants, yielding $`\Phi_v(Y^*Y)=Y_v^*Y_v`$ and $`\Phi_v(\delta)=\det(Y_v^*Y_v)`$. Taking determinants and then complex moduli in $`r_v^*Y_v^*Y_vr_v=I_s`$ gives $`|\det r_v|^2\,|\Phi_v(\delta)|=1`$, hence $`|\Phi_v(\delta)|=|\det r_v|^{-2}`$. The determinant of $`P^*P`$ is $`(\det a)^*\iota(\delta)\det a`$. Use multiplicativity of $`\mathrm{ind}_{\mathbb A_{E,f}}`$, its invariance under the involution, and the fact that [the generalized index of a finite idele is its inverse absolute value](grh_gen_index_eq_inv_fin_idele_abs.md), applied to $`\det a`$. For $`\iota(\delta)`$, the [generalized index of a diagonal finite adele](grh_gen_index_algebra_map.md) is the absolute field norm, and the absolute field norm is a product of squared complex moduli over the chosen complex embeddings. Hence

```math
\mathrm{ind}_{\mathbb A_{E,f}}(\det(P^*P))
=\lvert\det a\rvert_{\mathbb A_f}^{-2}\prod_{v\mid\infty}|\Phi_v(\delta)|^2
=\mu^{-2}.
```

The discriminant identity and $`\mu>0`$ now give $`d=\mu^{-1}`$.

Apply the [adelic Minkowski second theorem](grh_minkowski_second.md) to $`A`$. It gives a matrix $`B\in E^{s\times s}`$ with nonzero determinant and integers $`z_i`$ for $`0\le i< s`$. With each row $`B_i`$ regarded as a column vector, the finite vectors $`a^{-1}\iota(B_i)`$ are integral, and the Euclidean norms of the families $`(r_v^{-1}\Phi_v(B_i))_v`$ are at most $`2^{z_i}`$. The same theorem gives

```math
\mu\,(2^{2f})^{\sum_i z_i}\le(8fs\mathrm{rd}(E))^{fs}.
```

Set $`X_i=YB_i`$, so that $`X^{\mathsf T}=YB^{\mathsf T}`$. Every row of the invertible matrix $`B`$ is nonzero, and $`Y`$ is injective, so each $`X_i`$ is nonzero. Also,

```math
u^{-1}\iota(X_i)=N\,a^{-1}\iota(B_i)\in\widehat{\mathcal O}_E^\kappa,
```

since both $`N`$ and the vector it multiplies are integral. Thus $`X_i\in\Lambda_u`$. Taking the adjoint of $`C^*Y=0`$ shows that $`Y^*`$ vanishes on $`T`$. Since $`(X^{\mathsf T})^*=(B^{\mathsf T})^*Y^*`$ with $`(B^{\mathsf T})^*`$ invertible, its kernel is $`\ker Y^*`$. A left inverse of $`Y`$ gives a right inverse of $`Y^*`$, so this kernel has dimension $`|\kappa|-s=m`$. It contains $`T`$, hence equals $`T`$.

At each infinite place, $`\Phi_v(X_i)=Q_vr_v^{-1}\Phi_v(B_i)`$. By the preservation of the sum of squared norms by a complex matrix isometry, multiplication by $`Q_v`$ preserves the sum of squared coordinate norms. Summing over $`v`$ and taking square roots gives $`\|X_i\|_\infty\le 2^{z_i}`$. Multiply these nonnegative bounds and raise to the power $`2f`$. The product of the powers of $`2`$ is $`2^{\sum_i z_i}`$, also for negative $`z_i`$, because the base is nonzero. Consequently

```math
\left(\prod_i\|X_i\|_\infty\right)^{2f}
\le (2^{2f})^{\sum_i z_i}
\le (8fs\mathrm{rd}(E))^{fs}\mu^{-1}
=(8fs\mathrm{rd}(E))^{fs}d.
```

For $`s=0`$, the auxiliary size-zero determinants and the empty products are all $`1`$. The modulus formula gives $`d=1`$, the kernel is all of $`E^\kappa=T`$, and the bound is an equality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L27-L60)

```lean
/-- Siegel's lemma: a subspace T of E^κ of codimension s is the orthogonal of s nonzero vectors
X_i of E^κ ∩ uÔ^κ with (∏‖X_i‖)^(2f) ≤ (8fs·rd_E)^(fs)·d, ‖·‖ Euclidean over all f infinite
places, d the discriminant `Filling.sublatticeDisc` of T ∩ uÔ^κ.

Known result: Siegel's lemma over number fields (Bombieri–Vaaler). -/
lemma Filling.siegel_lemma {E} [Field E] [CMType E] [StablyUnram E] {κ} [Fintype κ] u {T : Submodule
  E _} {s} (hs : finrank E T + s = card κ) : ∃ X : Matrix (Fin s) κ E, Xᵀᴴ.mulVecLin.ker = T ∧
  (∀ i, X i ∈ ((stdSpace ..).move (1, u)).baseLattice ∧ X i ≠ 0) ∧
  (∏ i, ‖((stdSpace ..).move (1, u)).archCoords (X i)‖) ^ (2 * numInfPlaces E) ≤
  (8 * (numInfPlaces E * s) * rootDiscr E) ^ (numInfPlaces E * s) * sublatticeDisc u.1.3 T := by
  rw [sublatticeDisc]; obtain ⟨m, ⟨hm, p, o, hp⟩, x, b, ⟨k⟩, hx, e⟩ := sublatticeBasis u.1.3 T
  obtain ⟨_, h₁, y, a, ⟨l, hl⟩, hy, rfl⟩ := sublatticeBasis u.1.3 _ (s := s) (add_left_cancel
    (xᴴ.mulVecLin.finrank_range_add_finrank_ker.trans (by
    rw [LinearMap.range_eq_top.2 (⟨kᴴ *ᵥ ·, _⟩)] <;> simp_all [← conjTranspose_mul])))
  obtain ⟨Z, f, t, w⟩ := congr($(mul_eq_zero_of_range_le_ker hy.le)ᴴ), exists_mul_add_mul_eq hy.ge
  have := (jacobi_perp_discriminant (by simp [_root_.IsUnimodular]) hm h₁
    ((U.gram_invariant u⁻¹ ..).trans
    (by simpa [e, finAdeleMat_conjTranspose] using congr(b.1ᴴ * finAdeleMat $Zᴴ * a.1))) (by aesop)
    (diagonal 0) 1 rfl (by tauto)).2
  choose r _ hr using fun v ↦ exists_orthonormal_mul id ⟨_, by simpa using congr($(hl).map (Φ v))⟩
  choose B z g H using minkowski_second (mkAdelicGL (r, a))
  have j := h₁.1.mul (N := a.2 * finAdeleMat Bᵀ) fun j i ↦ snd_sum.subst ((g.2 i).1 j)
  have c v := congr(‖det $(hr v)‖)
  simp [← map_conjTranspose, field, ← Matrix.map_mul, ← (yᴴ.map _).mul_assoc,
    ← RingHom.mapMatrix_apply,
    ← RingHom.map_det, ← finAdeleMat_conjTranspose, fromBlocks_add, ← fromRows_zero, by simpa using
    (U.gram_invariant u⁻¹ (b := Fin ·) (diagonal 1))] at c this H hp j Z
  use (y *ᵥ B ·), hx ▸ le_antisymm (a := (y * Bᵀ)ᴴ.mulVecLin.ker) (fun v h ↦ ⟨tᴴ *ᵥ v, by
    simpa [g] using congr($wᴴ *ᵥ v - fᴴ *ᵥ Bᵀᴴ⁻¹ *ᵥ $h)⟩) (by simp [LE.le, Z]), fun i ↦ ⟨(by
    simpa [↓move_vecAtPoint, mulVec, Space.vecAtPoint, dotProduct, snd_sum] using! j · i), fun z ↦
    g.1 (det_eq_zero_of_row_eq_zero i (by simpa [hl] using congr((l *ᵥ $z) ·)))⟩
  grw [← H, mul_right_comm, ← le_mul_of_one_le_left (by positivity), ← zpow_natCast 2, zpow_comm,
    zpow_sum_of_ne_zero (by simp), zpow_natCast, ← (g.2 _).2]
  gcongr; simpa [archCoords, ↓move_vecAtPoint, Space.vecAtPoint, PiLp.norm_eq_of_L2, sum_prod_type,
    mulVec_eq_sum, fst_sum, -coe_units_inv, ↓mulVec_mulVec] using!
    congr(√(∑ v, $(sum_norm_sq_mulVec_of_isometry (hr v) ((r v).2 *ᵥ _)))).le
  erw [← this, ideleAbs_det_mkAdelicGL, genIndex_eq_inv_finIdeleAbs a.det]
  simpa [field, c, ← Finset.prod_mul_distrib, Real.sqrt_prod, abs_norm_eq_prod_norm_sq,
    finIdeleAbs] using (AddSubgroup.relIndex_eq_one.2 fun v ↦ (by simpa [hp] using o.mulVec ·)).ge
```
