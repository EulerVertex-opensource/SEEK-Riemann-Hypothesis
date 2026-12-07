---
type: lemma
title: "Transformation of the constant term under rational Bessel and parabolic elements or grade-raising elements"
status: draft
source:
  kind: note
depends_on: [grh_exists_splitting_const_term, grh_mem_gamma_iff_rat_coord_matrix, grh_on_hom_mem_gamma, grh_acts_on_frame_submatrix_rat_coord_matrix, grh_has_degree_ge_zero_of_mem_bessel_group, grh_pair_weil_of_mem_gamma, grh_map_mul_vec_mem_rat_vectors, grh_mem_unipotent, grh_pair_weil_apply, grh_zero_term_omega_of_incl_matrix, grh_zero_term_apply, grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_gap_exists_zero_term, grh_space_omega_u3f1, grh_on_hom_mul_vec]
uses_definitions: [grh_rat_bessel, grh_rat_parabolic, grh_unipotent, grh_rat_coord_matrix, grh_grading_const_term, grh_twisted_pair_weil, grh_to_adele_2, grh_map_degree, grh_space_hom, grh_hom_heis_op, grh_weil_data, grh_space_2, grh_grading_2, grh_grade_of, grh_aut_char, grh_string_reversal, grh_space_theta, grh_k_adelic, grh_raw_theta, grh_heis_rep, grh_std_form_2, grh_splitting, grh_adelic_heis, grh_hom_at_point]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.constTerm_mul"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "230-252"
  statement_hash: "218eaae78c7b"
  proof_hash: "8cb96373c29c"
---

## Statement

Let $`E`$ be a CM number field with a chosen CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\iota,\iota',X`$ be finite index sets and let $`X'`$ be a set. Fix $`s\in\mathbb N`$, $`N\in E`$, and sign vectors $`\varepsilon:\iota\to\mathbb Z^\times`$ and $`\varepsilon':\iota'\to\mathbb Z^\times`$. Let $`V`$ and $`V'`$ be Hermitian [spaces](../definitions/grh_space_2.md) with adelic frames over $`E`$, with index sets $`\iota`$ and $`\iota'`$ and signs $`\varepsilon`$ and $`\varepsilon'`$. Take [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',\max(s-1,0))`$. Write $`\mathrm{gr}_Y(a)`$ for the [grade](../definitions/grh_grade_of.md), which is zero on $`X`$ and the integer $`s-1-2j`$ at string index $`j`$.

Let $`d:\iota'\to\mathbb Z`$, let $`\mathbf a=(\alpha_n)_n`$ assign a character $`\alpha_n\in\widehat{[U(1)]}`$ to each finite set $`n`$, and let $`f\in\mathcal S(W)`$, where $`W=\mathrm{Hom}(V,V')`$ is the [Hom space](../definitions/grh_space_hom.md) and $`\mathcal S(W)`$ is the Weil model data space. Here $`\widehat{[U(1)]}`$ consists of the [continuous circle-valued characters of the norm-one adeles that are trivial on rational points](../definitions/grh_aut_char.md). Write $`\omega_{\mathbf a}(g,h)`$ for the [pair Weil representation](../definitions/grh_twisted_pair_weil.md) with scalar twist $`\alpha_\iota(\det h)\alpha_{\iota'}(\det g)^{-1}`$. Assume that $`d(\mathrm{rev}_{Y'}(b))=-d(b)`$ for every $`b\in\iota'`$. The [string reversal](../definitions/grh_string_reversal.md) $`\mathrm{rev}_{Y'}`$ fixes the indices from $`X'`$ and reverses the string.

Write $`G_\varepsilon=G(E,\varepsilon)`$ and $`G_{\varepsilon'}=G(E,\varepsilon')`$ for the adelic unitary groups of the standard forms with the indicated signs at each infinite place and identity form at the finite places. For a framed space $`S`$ write $`M_S(u)=x_Sux_S^{-1}`$ for the [adelic matrix](../definitions/grh_rat_coord_matrix.md) of $`u`$ in rational coordinates, where $`u`$ also denotes its adelic matrix. For row weights $`r`$ and column weights $`t`$, a matrix has degree at least $`k`$ if its $`(i,j)`$ entry is zero whenever $`r(i)< t(j)+k`$.

Let $`\gamma\in G_\varepsilon`$ and $`\delta\in G_{\varepsilon'}`$. Assume either of the following conditions.

- $`\gamma\in B_Y(E)`$, the [rational Bessel subgroup](../definitions/grh_rat_bessel.md), and $`\delta\in P_{V',d}(E)`$, the [rational parabolic subgroup](../definitions/grh_rat_parabolic.md) of $`d`$. Thus both elements are rational points in their respective framed groups. In each nonnegative-grade string column $`a`$, the entries of $`M_V(\gamma)`$ in rows of grade at most $`\mathrm{gr}_Y(a)`$ agree with the identity. The matrix $`M_{V'}(\delta)`$ has degree at least zero for $`d`$ on both index sets.
- $`\gamma\in N_Y`$, the [unipotent subgroup](../definitions/grh_unipotent.md) of $`Y`$, and $`M_{V'}(\delta)-I`$ has degree at least one for $`d`$ on both index sets. The condition on $`\gamma`$ means that $`M_V(\gamma)-I`$ has degree at least one for $`\mathrm{gr}_Y`$ on both index sets.

Then for every $`g\in G_\varepsilon`$, $`h\in G_{\varepsilon'}`$, and $`w\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb A_E)`$, the [constant term](../definitions/grh_grading_const_term.md) $`C_{Y,d}`$ along the maps of positive degree $`d(b)-\mathrm{gr}_Y(a)`$ satisfies

```math
C_{Y,d}\bigl(\omega_{\mathbf a}(\gamma g,\delta h)f;w\bigr)
=C_{Y,d}\bigl(\omega_{\mathbf a}(g,h)f;M_{V'}(\delta^{-1})(wM_V(\gamma))\bigr).
```

## Proof

Put $`\lambda(b,a)=d(b)-\mathrm{gr}_Y(a)`$ and $`P_+=\{(b,a):\lambda(b,a)>0\}`$. Write $`\varrho_{V\to V'}(v)`$ for the [Heisenberg operator](../definitions/grh_hom_heis_op.md) at an adelic matrix $`v`$ in rational coordinates. By [the splitting of the Hom space along positive degrees](grh_exists_splitting_const_term.md), the oddness of $`d`$ gives a splitting $`D`$ of $`W`$ over a residual space $`U`$. Its rational frame $`k`$ is the coordinate inclusion on $`P_+`$. With $`Z_D`$ the zero term along $`D`$, $`\theta_U`$ the [theta functional](../definitions/grh_space_theta.md) of $`U`$, and $`i`$ the matrix of $`D`$ embedding the residual space, the splitting also satisfies

```math
J_W^{-1}k(k^*J_W)=P_-,\qquad
C_{Y,d}(F;v)=\theta_U(Z_D(\varrho_{V\to V'}(v)F)),
```

where $`P_-`$ is the diagonal projection onto the coordinates with $`\lambda<0`$ and $`k^*`$ denotes conjugate transpose. The identities hold for every datum $`F`$ and every $`v`$ in the indicated matrix space. By a relation of the splitting, $`k^*J_Wi=0`$. Multiplying the projection identity by $`i`$ gives $`P_-i=0`$. Consequently the entrywise adelic image $`i_E`$ of $`i`$ has degree at least zero from the zero weight on the residual indices to $`\lambda`$.

We show that $`Z_D(\omega_{\mathbf a}(\gamma,\delta)F)(0)=Z_D(F)(0)`$ for every $`F`$. In the rational case, $`\gamma^{-1}`$ and $`\delta^{-1}`$ belong to the same rational subgroups as $`\gamma`$ and $`\delta`$. Put $`q=\rho_{\mathrm{Hom}}(\gamma^{-1},\delta^{-1})`$, the action on the Hom space. Since [the action on the Hom space preserves rational points](grh_on_hom_mem_gamma.md), the [entrywise criterion for membership in the rational unitary subgroup](grh_mem_gamma_iff_rat_coord_matrix.md) shows that every entry of $`M_W(q)`$ lies in the diagonal image of $`E`$. By the formula for the rational-coordinate matrix of the action on the Hom space,

```math
M_W(q)=M_{V'}(\delta^{-1})\otimes M_V(\gamma)^{\mathsf T}.
```

The parabolic condition on $`\delta^{-1}`$ forces a nonzero target entry in row $`b`$, column $`b_0`$ to satisfy $`d(b)\ge d(b_0)`$. Since [Bessel subgroup elements have degree at least zero in rational coordinates](grh_has_degree_ge_zero_of_mem_bessel_group.md), a nonzero entry of the transposed source matrix in row $`a`$, column $`a_0`$ requires $`\mathrm{gr}_Y(a_0)\ge \mathrm{gr}_Y(a)`$. Hence every nonzero entry of $`M_W(q)`$ has row weight at least its column weight. In particular, it has zero entries from positive-weight columns to nonpositive-weight rows. Let $`K`$ be its block on $`P_+\times P_+`$. By [the action of the positive-weight block on the isotropic frame](grh_acts_on_frame_submatrix_rat_coord_matrix.md), $`q\tilde k=\tilde kK`$, where $`\tilde k`$ is the [isotropic frame in standard adelic coordinates](../definitions/grh_k_adelic.md) and $`q`$ also denotes its adelic matrix. Let $`\tilde\ell`$ be the other isotropic frame of $`D`$ in standard adelic coordinates and put $`L=\tilde\ell^*J_{s_W,\mathbb A}`$, where $`J_{s_W,\mathbb A}`$ is the standard form of $`W`$. The splitting identity $`\ell^*J_Wk=I`$ gives $`L\tilde k=I`$ upon passing to the standard adelic coordinates. Thus $`(Lq^{-1}\tilde k)K=Lq^{-1}q\tilde k=I`$, so the square matrix $`K`$ is invertible over $`\mathbb A_E`$.

The [pullback formula for the Weil representation at rational unitary points](grh_pair_weil_of_mem_gamma.md) gives $`(\omega_{\mathbf a}(\gamma,\delta)F)(\tilde kz)=F(\tilde kKz)`$ in the pointwise realization used for the zero term. By the [pointwise formula for the zero term](grh_zero_term_apply.md), evaluation at zero averages these expressions on $`\mathbb A_E^{P_+}/E^{P_+}`$ with Haar probability measure. In the pointwise evaluation realization on $`W`$ we have $`F(x)=\theta_W^{\mathrm{raw}}(\varrho_W(x)F)`$, where $`\theta_W^{\mathrm{raw}}`$ is the [raw theta functional](../definitions/grh_raw_theta.md) and $`\varrho_W`$ is the [adelic Heisenberg representation](../definitions/grh_heis_rep.md). Since $`z\mapsto\tilde kz`$ is continuous on $`\mathbb A_E^{P_+}`$, $`x\mapsto\varrho_W(x)F`$ is continuous into $`\mathcal S(W)`$, and $`\theta_W^{\mathrm{raw}}\colon\mathcal S(W)\to\mathbb C`$ is continuous, the function $`z\mapsto F(\tilde kz)`$ is continuous.

To see that it is $`E^{P_+}`$-periodic, let $`r_{\mathbb A}\in\mathbb A_E^{P_+}`$ be the coordinatewise diagonal image of $`r\in E^{P_+}`$, and let $`z\in\mathbb A_E^{P_+}`$. Write $`x_W`$ for the adelic frame of $`W`$, $`s_W`$ for its sign vector, and $`J_{s_W,\mathbb A}`$ for its [standard form](../definitions/grh_std_form_2.md). Since $`\tilde k=x_W^{-1}k_{\mathbb A}`$ and the [diagonal embedding](../definitions/grh_to_adele_2.md) is a ring homomorphism, $`\tilde kr_{\mathbb A}=x_W^{-1}(kr)_{\mathbb A}`$ with $`kr\in E^{\iota'\times\iota}`$. By [the adelic Gram matrix in standard coordinates](grh_gram_at_point_eq_map.md) applied to $`W`$ with $`A=B=k`$,

```math
\tilde k^*J_{s_W,\mathbb A}\tilde k=(k^*J_Wk)_{\mathbb A}=0,
```

since $`k^*J_Wk=0`$ by the isotropy relation of the [splitting](../definitions/grh_splitting.md) $`D`$. Hence $`(\tilde kz)^*J_{s_W,\mathbb A}(\tilde kr_{\mathbb A})=0`$, so the bicharacter $`\beta`$ of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) on $`W`$ satisfies $`\beta(\tilde kr_{\mathbb A},\tilde kz)=1`$. Because $`\iota'\times\iota`$ is finite, [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) applied to $`F`$ on $`W`$ with the rational vector $`kr\in E^{\iota'\times\iota}`$ and adelic vector $`\tilde kz`$ gives

```math
F\bigl(\tilde k(r_{\mathbb A}+z)\bigr)=F(\tilde kr_{\mathbb A}+\tilde kz)=\beta(\tilde kr_{\mathbb A},\tilde kz)\,F(\tilde kr_{\mathbb A}+\tilde kz)=F(\tilde kz).
```

This is the case of residual coordinate zero in [periodicity along the isotropic frame, Claim 3](grh_gap_exists_zero_term.md), applied to the splitting $`D`$ of $`W`$ over $`U`$ and the datum $`F\in\mathcal S(W)`$. The descended function on the compact quotient $`\mathbb A_E^{P_+}/E^{P_+}`$ is continuous and integrable, and its value at each coset agrees with evaluation at any representative. Multiplication by $`K`$ is continuous and surjective on adelic vectors. Its entries come from $`E`$, so it sends rational vectors to rational vectors, since [rational matrices preserve rational adelic vectors](grh_map_mul_vec_mem_rat_vectors.md). Thus it induces a continuous surjective homomorphism on $`\mathbb A_E^{P_+}/E^{P_+}`$, preserving the Haar probability measure, which gives equality of the two averages.

In the grade-raising case, put $`q=\rho_{\mathrm{Hom}}(\gamma,\delta)`$ and $`B=M_W(q)`$. The unipotent subgroup is closed under inversion, so [the degree characterization of unipotent subgroup membership](grh_mem_unipotent.md) gives degree at least one for $`M_V(\gamma^{-1})-I`$ relative to $`\mathrm{gr}_Y`$. By the formula for the rational-coordinate matrix of the action on the Hom space, $`B=(I+A)\otimes(I+T)`$, where $`A=M_{V'}(\delta)-I`$ and $`T=(M_V(\gamma^{-1})-I)^{\mathsf T}`$. In $`A\otimes I`$, every nonzero entry raises $`d`$ by at least one and leaves the source index fixed. In $`I\otimes T`$, every nonzero entry lowers $`\mathrm{gr}_Y`$ by at least one and leaves the target index fixed. In $`A\otimes T`$ both changes occur. Since $`\lambda=d-\mathrm{gr}_Y`$, this expansion shows that $`B-I`$ has degree at least one for $`\lambda`$ on both index sets.

Apply [the Weil equivariance of the zero term along the positive-weight coordinate frame](grh_zero_term_omega_of_incl_matrix.md) to $`q`$, with comparison matrix $`B`$ and with the identity as the group element on $`U`$. The difference between $`M_W(q)`$ and the comparison matrix is zero. The required degree bound for $`B-I`$ with output weights $`\lambda`$ and input weights $`\min(0,\lambda)`$ follows from its bound with input weights $`\lambda`$. The remaining degree condition concerns $`Bi_E-i_E=(B-I)i_E`$. It holds with degree at least one from the zero weight to $`\lambda`$ by the lower degree bound for matrix products, using the degree-zero bound on $`i_E`$. Order the indices by increasing weight, using $`\mathrm{gr}_Y`$, $`d`$, and $`\lambda`$ for $`\gamma`$, $`\delta`$, and $`q`$, respectively. Each rational-coordinate matrix is then lower triangular with diagonal entries one, since its difference from the identity strictly raises weights. Conjugation by the corresponding adelic frame preserves the determinant, so the adelic unitary determinants of $`\gamma`$, $`\delta`$, and $`q`$ are all one. In particular the determinant in rational coordinates gives $`\det B=1`$, so the splitting-character scalar in the zero-term formula is one. The identity on $`U`$ acts as the identity in its Weil representation. The determinant twist of $`\omega_{\mathbf a}(\gamma,\delta)`$ is also one by the definition of the twist and the [evaluation of the twisted Weil representation of a unitary pair](grh_pair_weil_apply.md). The zero-term formula therefore yields $`Z_D(\omega_{\mathbf a}(\gamma,\delta)F)=Z_D(F)`$ as data on $`U`$, which implies the desired equality at zero.

In the pointwise realization on $`U`$, evaluation at zero is $`\theta_U`$ by the definitions of the pointwise realization and of the theta functional. Hence the equality at zero in either case shows that $`\theta_U\circ Z_D`$ is invariant under $`\omega_{\mathbf a}(\gamma,\delta)`$. For the given $`g,h,w`$, set $`F=\omega_{\mathbf a}(g,h)f`$ and $`v=M_{V'}(\delta^{-1})(wM_V(\gamma))`$. Apply [Weil covariance of the Heisenberg operators](grh_space_omega_u3f1.md) to the unitary action of $`(\gamma,\delta)`$ on the framed space $`W`$, with the datum $`F`$ and the [adelic frame coordinates](../definitions/grh_hom_at_point.md) of $`v`$. By [the unitary action on Hom matrices](grh_on_hom_mul_vec.md), these coordinates, read as a matrix, go from $`x_{V'}^{-1}vx_V`$ to $`\delta(x_{V'}^{-1}vx_V)\gamma^{-1}`$, which are the frame coordinates of $`M_{V'}(\delta)vM_V(\gamma^{-1})`$. The scalar twist commutes with the Heisenberg operators, giving

```math
\omega_{\mathbf a}(\gamma,\delta)\varrho_{V\to V'}(v)F=\varrho_{V\to V'}(w)\omega_{\mathbf a}(\gamma,\delta)F,
```

because $`M_{V'}(\delta)vM_V(\gamma^{-1})=w`$ by multiplicativity of the coordinate matrices. The representation law gives $`\omega_{\mathbf a}(\gamma,\delta)F=\omega_{\mathbf a}(\gamma g,\delta h)f`$. Using the splitting formula and then invariance, the constant term of this datum at $`w`$ is

```math
\theta_U\bigl(Z_D(\varrho_{V\to V'}(w)\omega_{\mathbf a}(\gamma,\delta)F)\bigr)
=\theta_U\bigl(Z_D(\omega_{\mathbf a}(\gamma,\delta)\varrho_{V\to V'}(v)F)\bigr)
=\theta_U\bigl(Z_D(\varrho_{V\to V'}(v)F)\bigr)
=C_{Y,d}(F;v).
```

Substituting $`F`$ and $`v`$ gives the claimed identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L230-L252)

```lean
/-- Let d be odd under the duality of Y'. The constant term of ω(γg, δh)f at w is that of
ω(g,h)f at δ⁻¹wγ, if γ ∈ B and δ are rational with δ⁻¹ of d-degree ≥ 0, or if γ − 1 raises
grades and δ − 1 raises d. -/
lemma constTerm_mul (o : γ ∈ Y.ratBessel ∧ δ ∈ V'.ratParabolic d ∨ γ ∈ Y.unipotent ∧
  HasDegreeGe d d 1 (V'.ratCoordMatrix δ - 1)) g h w : Y.constTerm d
  (twistedPairWeil α (γ * g, δ * h) f) w = Y.constTerm d (twistedPairWeil α (g, h) f)
  (V'.ratCoordMatrix δ⁻¹ * (w * V.ratCoordMatrix γ)) := by
  choose _ _ _ D H P L using Y.exists_splitting_constTerm hd
  have t f : D.zeroTerm (twistedPairWeil α (γ, δ) f) 0 = D.zeroTerm f 0; obtain ⟨p, q⟩ | ⟨p, q⟩ := o
  · choose c e using mem_ratMatrices.2
      (mem_Gamma_iff_ratCoordMatrix.1 (G.onHom_mem_Gamma _ _ (inv_mem p).1 (inv_mem q).1))
    have k : D.ActsOnFrame _ ((c.toBlock _ _).map toAdele) :=
      e ▸ actsOnFrame_submatrix_ratCoordMatrix D H (by
      have := (inv_mem q).2; simp_all [parabolic, BlockTriangular]; grind [HasDegreeGe,
        Y.hasDegreeGe_zero_of_mem_besselGroup p.2])
    simpa [D.zeroTerm_apply, ← k, pairWeil_of_mem_Gamma _ _ _ _ p.1 q.1] using
      quotMean_comp _ (toLin' _).toAddMonoidHom (D.isContPeriodic_along_k f 0)
      (map_mulVec_mem_ratVectors _) (mulVec_surjective_iff_isUnit.2 k.isUnit)
  have U : HasDegreeGe (Y.mapDegree d) (Y.mapDegree d) 1 ((V.hom V').ratCoordMatrix (.onHom (γ,
    δ)) - 1) := by have := Y.mem_unipotent.1 (inv_mem p); simp_all [HasDegreeGe]; grind
  simp [pairWeil_apply, det_eq_one_of_hasDegreeGe_one q, det_eq_one_of_hasDegreeGe_one
    (Y.mem_unipotent.1 p), det_eq_one_of_hasDegreeGe_one U, zeroTerm_omega_of_inclMatrix _ H
    (g₀ := 1) (fun _ _ _ ↦ sub_self _) (U · · ∘ by simp) (det_ratCoordMatrix _)
    (by simpa using U.mul (d' := 0) (by simpa [HasDegreeGe, ← ext_iff] using congr($P.symm * D.i)))]
  simp [L, ← t (homHeisOp (_ * _) _), pairWeil_homHeisOp, rep_apply_apply, ← Matrix.mul_assoc,
    ← map_mul, w.mul_assoc]
```
