---
type: lemma
title: "Existence of an integral matrix in lattice coordinates from integral lifts"
status: draft
source:
  kind: note
depends_on: [grh_frame_pair_last_eq_z_form_pair_mul, grh_class_coord_mul_frame_pair, grh_class_coord_gram, grh_class_coord_eq_from_blocks]
uses_definitions: [grh_has_integral_lifts, grh_term_position, grh_lat_middle, grh_z_form_pair, grh_link_matrix, grh_rat_middle, grh_isotropic_frame_pair, grh_class_coord_x0, grh_filling_2, grh_split_gram, grh_class_coord, grh_af, grh_fin_adele_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.HasIntegralLifts.exists_isIntMatrix"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "130-138"
  statement_hash: "809cd15ad786"
  proof_hash: "60a07c64b6d2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Write $`A=\mathbb A_{E,f}`$ for its finite adele ring and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Write $`\iota`$ for the entrywise map from matrices over $`E`$ to matrices over $`A`$, and use $`^*`$ for conjugate transpose with respect to the corresponding involution.

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`E`$ and $`\mathfrak s`$. Put $`M=\kappa\sqcup\{z\}`$ and $`B=\{0,\dots,\varrho-1\}\sqcup(M\sqcup\{0,\dots,\varrho-1\})`$. Write $`P`$ for the projection onto the middle rows of a $`B`$-indexed matrix. For a middle form $`U`$, let $`J_U`$ be its [split Gram matrix](../definitions/grh_split_gram.md), with $`U`$ in the middle block, identity blocks pairing the two outer summands, and zeros elsewhere. Let $`\mathrm{diag}(U_{z\bullet},U_{z\bullet})`$ be the [two-row block diagonal matrix](../definitions/grh_z_form_pair.md) with two copies of the $`z`$-row of $`U`$. For a unitary matrix $`g`$ in these coordinates, let $`L_g=\binom{P}{Pg^{-1}}`$ be the [link matrix](../definitions/grh_link_matrix.md) and let the [isotropic frame pair](../definitions/grh_isotropic_frame_pair.md) $`(f_X\mid gf_X)`$ have columns given by the first isotropic block of standard basis vectors and their images under $`g`$, in that order. Set $`T_0=T_{S,E}`$, the [standard Gram matrix of the middle summand](../definitions/grh_rat_middle.md) over $`E`$, let $`B_c^{-1}`$ be the [coordinate matrix](../definitions/grh_class_coord.md) of a class $`c`$, and let $`B_c^{-1}|_{X_0}`$ be its [restriction](../definitions/grh_class_coord_x0.md) to $`X_0`$.

Let $`\tau`$ be any column index type, $`c\in\mathcal C_S`$, $`\gamma\in G_S(E)`$, and $`m\in\mathrm{Mat}_{M\sqcup M,\tau}(A)`$. For each $`c'\in\mathcal C_S`$, suppose $`m`$ [has integral lifts](../definitions/grh_has_integral_lifts.md) for $`(c,\gamma)`$. Explicitly, there exist a finite index type $`\rho`$, $`t\in\mathrm{Mat}_{B,\rho}(E)`$, and $`w\in\mathrm{Mat}_{\rho,\tau}(A)`$ such that

```math
(f_X\mid\gamma f_X)^*J_{T_0}t=0,\qquad B_c^{-1}\iota(t)w\in\mathrm{Mat}_{B,\tau}(\widehat{\mathcal O}_E),\qquad \iota(L_\gamma t)w=m.
```

Set $`k=\mathrm{pos}_S(c,c',\gamma)`$, the [term position](../definitions/grh_term_position.md), and $`T=T^{\mathrm{lat}}_{S,A}`$, the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md). Then there exists $`n\in\mathrm{Mat}_{B,\tau}(A)`$ with every entry in $`\widehat{\mathcal O}_E`$ such that

```math
\mathrm{diag}(T_{z\bullet},T_{z\bullet})L_kn=\iota\bigl(\mathrm{diag}(T_{0,z\bullet},T_{0,z\bullet})\bigr)m,\qquad (f_X\mid kf_X)^*J_Tn=0.
```

Moreover, this same $`n`$ satisfies the following implication for every $`p\in\mathrm{Mat}_{\kappa,\tau}(A)`$. If the first $`M`$-row block of $`m`$ is $`\binom{p}{0}`$, with zero $`z`$-row, then $`Pn=B_c^{-1}|_{X_0}\,p`$.

## Proof

Choose $`\rho,t,w`$ from the integral-lift hypothesis and set $`Y=\iota(t)w`$ and $`n=B_c^{-1}Y`$. The hypothesis gives entrywise integrality of $`n`$.

For a group element $`g`$, write $`(f\mid gf)`$ for the frame pair consisting of $`(e_1,\ldots,e_\varrho,z)`$ and its image under $`g`$. In addition to the selection $`(f_X\mid gf_X)`$ of the isotropic columns, write $`D_z(g)`$ for the two columns obtained by taking the last column from each of the two frames. By the [frame pair in finite adelic class coordinates](grh_class_coord_mul_frame_pair.md), $`(f\mid kf)=B_c^{-1}\iota((f\mid\gamma f))`$. Column selection commutes with left multiplication and entrywise embedding. Indeed, the entry in a selected column of a product is the same finite sum as the entry in the corresponding original column. Consequently, for either selection $`D(g)=(f_X\mid gf_X)`$ or $`D=D_z`$, we have $`D(k)=B_c^{-1}\iota(D(\gamma))`$. Associativity and the [Gram pairing in finite adelic class coordinates](grh_class_coord_gram.md), applied to $`D(\gamma)`$ and $`t`$, give

```math
\begin{aligned}
D(k)^*J_Tn
&=(B_c^{-1}\iota(D(\gamma)))^*J_T(B_c^{-1}\iota(t))w\\
&=\iota\bigl(D(\gamma)^*J_{T_0}t\bigr)w.
\end{aligned}
```

For $`D(g)=(f_X\mid gf_X)`$, the right-hand side vanishes by the integral-lift hypothesis. For $`D=D_z`$, the [Gram rows of the last columns in the paired Bessel frame](grh_frame_pair_last_eq_z_form_pair_mul.md) identify $`D_z(g)^*J_U`$ with $`\mathrm{diag}(U_{z\bullet},U_{z\bullet})L_g`$ for the middle form $`U`$ of $`g`$. Applying this identity at $`(k,T)`$ and $`(\gamma,T_0)`$ yields

```math
\mathrm{diag}(T_{z\bullet},T_{z\bullet})L_kn=\iota\bigl(\mathrm{diag}(T_{0,z\bullet},T_{0,z\bullet})L_\gamma t\bigr)w=\iota\bigl(\mathrm{diag}(T_{0,z\bullet},T_{0,z\bullet})\bigr)m.
```

The last equality uses the lift identity and the fact that the entrywise embedding preserves matrix products, since the scalar embedding preserves sums and products and the contracted index sets are finite.

It remains to compute the middle rows of $`n`$. The first block of $`L_\gamma`$ is $`P`$, so the first $`M`$-row block of $`m=\iota(L_\gamma t)w`$ is $`PY`$. This follows by taking the middle rows of $`t`$ before applying the entrywise embedding and right multiplication by $`w`$. By the [block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md), the middle output block of $`B_c^{-1}`$ depends only on the middle input block. Its columns indexed by $`\kappa`$ form $`B_c^{-1}|_{X_0}`$ and its $`z`$-column is the coordinate vector $`e_z`$ supported at $`z`$ with value $`1`$. Thus if the first $`M`$-row block of $`m`$ is $`\binom{p}{0}`$, block multiplication gives

```math
Pn=P(B_c^{-1}Y)=\begin{pmatrix}B_c^{-1}|_{X_0}&e_z\end{pmatrix}\binom{p}{0}=B_c^{-1}|_{X_0}\,p.
```

This holds for every such $`p`$ with the same choice of $`n`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L130-L138)

```lean
lemma HasIntegralLifts.exists_isIntMatrix c' : HasIntegralLifts c γ
  m → let k := S.termPosition c c' γ; let T := S.latMiddle (𝔸f E); ∃ n : Matrix 𝔰.BesselIndex
      τ _, IsIntMatrix (Ô E) n ∧ zFormPair T * linkMatrix k * n = finAdeleMat (zFormPair
      (S.ratMiddle E)) * m ∧ (isotropicFramePair k)ᴴ * T.splitGram * n = 0 ∧ ∀ p, m.toRows₁ =
      fromRows p 0 → n.toRows₂.toRows₁ = S.classCoordX₀ c * p | ⟨_, _, _, w, a, i, e⟩ => ⟨_, i, by
  simp_rw [← framePair_last_eq_zFormPair_mul, isotropicFramePair, ← classCoord_mul_framePair,
    ← Matrix.mul_assoc _ _ w]; erw [classCoord_gram, framePair_last_eq_zFormPair_mul,
    classCoord_gram, a]
  simp +contextual [← e, ← ext_iff, classCoord_eq_fromBlocks, linkMatrix, mul_apply]⟩
```
