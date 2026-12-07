---
type: lemma
title: "A height bound for twisted row volumes from untwisted covolumes"
status: draft
source:
  kind: note
depends_on: [grh_crude_rows, grh_one_determinant, grh_norm_map_det_gram_le, grh_covolume_sq_elim_le, grh_norm_sq_at_good_proj_translate_le, grh_good_proj_translate_mem_integral_forms, grh_le_of_has_log_bound, grh_norm_inner_le_one, grh_class_aut_eq_bot_of_le_chosen_level, grh_card_y_le, grh_iota_at_level_injective, grh_exists_extend_basis_of_span_eq_top, grh_has_gap_signs_y_param_w, grh_is_cusp_kernel_param_w, grh_is_open_level_of, grh_finite_level_space, grh_principal_forms_finite_dim, grh_has_log_bound_scales, grh_has_log_bound_rules, grh_height_le_mono, grh_twist_one_spec]
uses_definitions: [grh_is_fit_family, grh_height_le, grh_row_dim, grh_data_b, grh_data_u1d537, grh_m_fold_twist, grh_good_proj_translate, grh_data_theta, grh_data_rows, grh_index_le, grh_prime_padic_iso, grh_costs_squares, grh_iota_at_level, grh_last_res_level, grh_chosen_level, grh_data_chosen, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.heightLe_volume_rows"
  module: "New.Endgame.LongForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/LongForms.lean"
  lines: "39-58"
  statement_hash: "27f1f1501797"
  proof_hash: "8851252b9d7a"
---

## Statement

Let $`P`$ be a parameter datum and $`D\in\mathrm{Data}(P)`$. Write $`R=\mathcal R_D`$ for the complex space of good forms on $`Y_0`$, $`d=\dim_{\mathbb C}R`$, $`b=\exp(\log b_D)`$, and $`m=m_D`$. Let $`n\in\mathbb N`$, let $`y=(y_a)_{a\in\mathrm{Fin}(n)}`$ be a family in $`R`$, and let $`\delta,V\in\mathbb R`$. Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$. Assume that $`y`$ is linearly independent over $`\mathbb C`$ and that

```math
(1-4/b^2)d\le n.
```

Assume that the family of rows $`y`$ has integrality index at most $`\delta`$. This means there is a sequence $`e\colon\mathbb N\to\mathbb R`$ with $`\sum_{\ell\in U}e(\ell)\le\delta`$ for every finite $`U\subseteq\mathbb N`$ and the following property. For every prime $`\ell`$, every $`p`$-adic place $`j\colon\mathbb C\to\mathbb C_\ell`$ above $`\ell`$, and every $`m`$-fold twist $`\vartheta`$ whose level norm is coprime to $`\ell`$, there is a matrix $`A`$ indexed by $`\mathrm{Fin}(n)`$ over the valuation ring $`\{z\in\mathbb C:|j(z)|_\ell\le1\}`$. It satisfies $`|j(\det A)|_\ell\ge\exp(-e(\ell))`$, and each $`\Theta_\vartheta(\sum_c A_{ac}y_c)`$ belongs to the module of forms integral at $`j`$. Here $`\Theta_\vartheta=\Theta_{D,\vartheta}`$ is the chain of theta lifts at twist $`\vartheta`$ restricted to $`R`$.

Assume also that for every field automorphism $`\sigma`$ of $`\mathbb C`$,

```math
\mathrm{covol}_\sigma(\Theta_1\circ y)\le\exp(V),
```

where $`1`$ is the trivial twist and $`\mathrm{covol}_\sigma`$ is the absolute determinant of the pairing matrix of the forms with their values conjugated by $`\sigma`$.

Let $`\theta\colon\mathcal I_{\mathrm{padic}}\to \mathrm{Twist}^{(m)}`$ satisfy $`\mathrm{is\,fit\,family}(\theta)`$. An index $`\iota=(\ell,\iota_\ell)`$ consists of a prime $`\ell`$ and a field isomorphism $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Write $`\mathfrak z(\vartheta)=\det(\Theta_\vartheta^*\Theta_\vartheta)`$, viewed as a complex number. Then the family $`f_\iota=\mathfrak z(\theta(\iota))/\mathfrak z(1)`$ has height at most $`V+2\delta+db`$. Explicitly, there exist $`H\in\mathbb C\setminus\{0\}`$, $`\alpha\in\mathbb R`$, and $`u\colon\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le\exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\iota_\ell(Hf_\iota)|_\ell\le\exp(u(\ell))`$ for every $`\iota=(\ell,\iota_\ell)`$, and for all sufficiently large natural numbers $`M`$,

```math
\alpha+\sum_{\substack{\ell<M\\ \ell\,\mathrm{prime}}}u(\ell)\le V+2\delta+db.
```

## Proof

Let $`e`$ witness the index bound. Put $`m=m_D`$, $`t=t_{\mathrm{aux},D}`$, $`x=x_{D,\mathrm{scale}}`$, and let $`x_1`$ be the auxiliary scale of $`D`$. Use the result on spanning by forms with integral twisted lifts and bounded conjugates ([Lemma A.503](grh_crude_rows.md)) to choose nonzero complex coefficients $`c(\vartheta)`$, and write $`q_\vartheta=c(\vartheta)/c(1)`$. Both coefficients in the quotient are nonzero, so $`q_{\theta(\iota)}\ne0`$ for every $`\iota`$, as required by the Gram-determinant height bound (Lemma 5.35 of the paper). The cost-in-squares conclusion of the crude-row result and fitness give a height bound of $`g=(2m^2)(2t x^{999})`$ for the family $`\iota\mapsto (|q_{\theta(\iota)}|^2)^{-1}`$, viewed in $`\mathbb C`$.

The same crude-row result gives a spanning set of principal-level forms $`\psi`$ on $`Y_0`$ with two properties. For every twist $`\vartheta`$ and every place $`j`$ above a prime coprime to its level norm, $`q_\vartheta\,\iota^{\mathrm{lev}}_{\vartheta^{\mathrm{tame}}}(\psi)`$ is integral at $`j`$, where $`\iota^{\mathrm{lev}}`$ is the theta-lift chain at the prescribed level and $`\vartheta^{\mathrm{tame}}`$ is the underlying tame character of $`\vartheta`$. For every complex field automorphism $`\sigma`$ and every finite adelic argument on $`Y_m`$, the untwisted lift $`\iota_1(\psi)`$ into algebraic forms has squared Weyl norm after applying $`\sigma`$ to its coordinates at most $`\exp(x_1^2b^2)`$.

Let $`Q=T_D^{\mathrm{good}}(1)`$. This is the range restriction of the action of $`e_0`$, multiplied by the order of the finite group $`\mathsf G`$. The range is $`R`$, and the group order is nonzero, so the images under $`Q`$ of the auxiliary forms span $`R`$. The weight-gap result for the initial row signs gives gap $`h`$ for the doubled row parameter with the signs of $`Y_0`$ at every infinite place. Thus the type kernel of the principal forms on $`Y_0`$ is a cusp kernel of order $`h_2`$ by [Lemma A.402](grh_is_cusp_kernel_param_w.md). The chosen places form a finite family over the two level primes of $`D`$, and the principal level imposes trivial reduction there, so it is open by [Lemma A.148](grh_is_open_level_of.md). By finite-dimensionality of fixed-level forms of cusp-kernel type, the principal-level space and hence its subspace $`R`$ are finite-dimensional. Apply the basis extension theorem using a spanning set ([Lemma A.464](grh_exists_extend_basis_of_span_eq_top.md)) to extend $`y`$ by elements $`z_a=Q\psi_a`$ from this image, for $`a\in\mathrm{Fin}(k)`$. The concatenated family $`w=y\sqcup z`$ is linearly independent with $`n+k=d`$, hence is a basis. The size hypothesis gives $`k\le 4d/b^2`$.

Set $`\beta=x^{99}+x_1^2b^2`$. By the squared norm bound for the good projected translate with trivial twist (Lemma 6.15 of the paper), the squared norm of $`\Theta_1 z_a`$ at each $`\sigma`$ is at most $`\exp(\beta)`$. Applying the squared covolume bound after adjoining forms with bounded squared norms ([Lemma A.171](grh_covolume_sq_elim_le.md)) to the original lifted family and the added lifts gives $`\mathrm{covol}_\sigma(\Theta_1\circ w)\le\exp(V+k\beta)`$ for every $`\sigma`$. Thus the bound on conjugates of the Gram determinant from the squared covolume ([Lemma A.172](grh_norm_map_det_gram_le.md)) gives

```math
\bigl|\sigma\bigl(\det\mathrm{Gram}(\Theta_1\circ w)\bigr)\bigr|\le\exp(V+k\beta)
```

for every $`\sigma`$. By [Lemma A.488](grh_twist_one_spec.md), the trivial character has no twist places, so it satisfies the conditions for an $`m`$-fold twist. Thus $`\Theta_1`$ is injective by injectivity of the theta-lift chain at principal level and injectivity of the inclusion of $`R`$.

Fix $`\iota=(\ell,\iota_\ell)`$ and any ring homomorphism $`j\colon\mathbb C\to\mathbb C_\ell`$, and put $`\vartheta=\theta(\iota)`$. Take $`\Lambda(\iota,j)`$ to be the forms in the target of $`\Theta_\vartheta`$ integral at $`j`$. Fitness gives coprimality at $`\ell`$, so the index bound supplies a matrix $`A`$ for this $`\vartheta`$ and $`j`$. View its entries in $`\mathbb C`$ and form the block diagonal matrix $`B=\mathrm{diag}(A,q_\vartheta I_k)`$. The determinant of a block diagonal matrix is the product of the block determinants, and taking the determinant commutes with the coefficient inclusion. Therefore

```math
|j(\det B)|_\ell\ge\exp(-e(\ell))\,|j(q_\vartheta)|_\ell^k.
```

The first $`n`$ row combinations of $`\Theta_\vartheta\circ w`$ given by $`B`$ are integral at $`j`$ by the index bound and linearity. The remaining combinations are $`q_\vartheta\Theta_\vartheta z_a`$. These are integral at $`j`$ by the auxiliary integrality property of $`\psi_a`$ and the preservation of integrality by the scaled good projection of a translate (Lemma 6.14 of the paper) with the identity translation.

For the pairing condition of the Gram-determinant height bound, the target level of $`\Theta_\vartheta`$ reduces to the identity at each chosen place by the definition of the final residue-level subgroup $`L_\vartheta`$. It is therefore contained in the congruence subgroup at the chosen places $`K_{\mathrm{chosen}}`$. The terminal space $`Y_m`$ is standard. Write $`I_{Y_m}`$ for its basis index set. Applying [Lemma A.461](grh_card_y_le.md) at stage $`m=m_D`$ gives $`|I_{Y_m}|\le n_D(m_D)\le 2n_D(m_D)`$. This bound and the level inclusion give triviality of every class stabilizer by the rational stabilizer lemma ([Lemma A.386](grh_class_aut_eq_bot_of_le_chosen_level.md)). Each stabilizer order thus divides $`1`$. Applying integrality of a level-form pairing after clearing stabilizer orders ([Lemma A.165](grh_norm_inner_le_one.md)) with multiplier $`1`$ gives $`|j(\langle a,b'\rangle)|_\ell\le1`$ whenever $`a\in\Lambda(\iota,j\circ\mathrm{conj})`$ and $`b'\in\Lambda(\iota,j)`$.

All premises of the Gram-determinant height bound now hold for the family of maps $`\Theta_\vartheta`$, the untwisted reference map $`\Theta_1`$, the basis $`w`$, and the scalar family $`q_{\theta(\iota)}`$. The resulting ratio of squared norm determinants is $`\mathfrak z(\theta(\iota))/\mathfrak z(1)`$ by the definition of $`\mathfrak z`$. Its height is at most $`V+2\delta+k(\beta+g)`$.

Put $`L=\log x`$, $`L_1=\log x_1`$, and $`B_0'=\log b_D`$. The admissibility conditions ([Definition A.373](../definitions/grh_data_2.md)) give $`m=2^{a+1}`$ and $`s=22(a+1)`$ for some $`a\in\mathbb N`$, where $`s`$ is the tower exponent. Since $`s\le32L`$, we have $`L\ge22/32`$. The scale conditions also give $`L_1\ge10^6L`$ and $`B_0'\ge10^6L_1`$.

The logarithmic upper bounds $`L/2+2`$ for $`m`$ and $`5L+8`$ for $`t`$ from the logarithmic bounds for the scales of an admissible datum, together with $`\log 2\le2`$, give the upper exponent $`1005L+16`$ for $`g`$. The terms of $`\beta`$ have exponents $`99L`$ and $`2L_1+2B_0'`$. Bounding each sum by twice its larger term and using $`\log 2\le1`$ for these sums gives the upper exponent

```math
\max\bigl\{\max\{99L,\,2L_1+2B_0'\}+1,\,1005L+16\bigr\}+1
```

for $`\beta+g`$. The inequality $`\log 4\le4`$ gives the lower exponent $`3B_0'-4`$ for $`b^3/4`$. The scale inequalities and $`L\ge22/32`$ give $`B_0'>44`$, $`L_1\le B_0'/4`$, and $`1005L\le B_0'`$. Thus the upper exponent is at most $`5B_0'/2+18<3B_0'-4`$. [Lemma A.343](grh_le_of_has_log_bound.md) gives $`\beta+g\le b^3/4`$. Since $`b=\exp(B_0')>0`$ and $`k\le4d/b^2`$,

```math
k(\beta+g)\le k\,b^3/4\le db.
```

Apply monotonicity of the height bound (Lemma 5.12 of the paper) with the same family on both sides to obtain the asserted bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/LongForms.lean#L39-L58)

```lean
/-- Let y be n ≥ (1 − 4/b²)·dim(rows) independent rows of index ≤ δ whose untwisted lifts have
squared covolume ≤ e^V at every σ. For twists θ satisfying `Data.IsFitFamily`, the ratios
𝔷(θ_ι)/𝔷(1) have height (`HeightLe`) at most V + 2δ + b·dim(rows). -/
lemma Data.heightLe_volume_rows {θ} (o : D.IsFitFamily θ) :
    HeightLe (V + 2 * δ + D.rowDim * D.b) fun ι ↦ D.𝔷 (θ ι) / D.𝔷 (1 : D.MFoldTwist) := by
  obtain ⟨⟨e, he, I⟩, γ, hγ, s⟩ := I, D.crude_rows
  -- the basis: `z a` is the good part of the auxiliary form `ψ a`
  choose k z ψ J c using exists_extend_basis_of_span_eq_top i ((s ▸ span_image
    (D.goodProjTranslate 1)).trans (by simp [range_smul, NeZero.ne, Module.End.one_eq_id]; rfl))
  choose ψ hψ ez using ψ
  -- size and completion; the matrices of the index, extended by the scalar of the auxiliary forms
  refine (one_determinant D.Θ (by simp) J (by simpa) (fun _ ↦ norm_map_det_gram_le fun σ ↦
    Sum.comp_elim .. ▸ covolumeSq_elim_le (ez · ▸ normSqAt_goodProjTranslate_le ((hψ _).2 σ))
    (hV σ)) (by simp) (hγ θ o) he (fun _ j ↦ (integralForms ⟨j⟩).carrier) k (fun ι j _ a _ b ↦ ?_)
    fun ι j ↦ (I _ ⟨j⟩ _ (o.1 ι)).imp' ((algebraMap ..).mapMatrix · |>.fromBlocks 0 0 ((γ (θ ι) /
    γ 1 : ℂ) • 1)) fun _ ↦ .imp (by grw [·]; simp [← RingHom.map_det, -RingHom.mapMatrix_apply])
    (by simpa [Matrix.one_apply] using! And.intro · fun a ↦ ez a ▸
    goodProjTranslate_mem_integralForms ⟨j⟩ ((hψ a).1 _ _ ⟨j⟩ (o.1 ι)) 1)).mono (by
    rw [add_right_comm V, add_assoc]; simp [c, field] at *
    grw [(D.le_of_hasLogBound : _ + _ ≤ 4⁻¹ * D.b ^ 3)]; nlinarith [D.logB.exp_pos]) fun _ ↦ le_rfl
  simpa using (norm_inner_le_one _ _ ⟨j⟩
    (fun g ↦ by erw [D.classAut_eq_bot_of_le_chosenLevel (Subgroup.map_mono fun _ h ↦
    funext fun _ ↦ (h (.inl _) ⟨⟩).2) (by bound [D.card_Y_le .refl])]) a b :)
```
