---
type: lemma
title: "Rank and squared minor norm bounds from the link discriminant"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_int_matrix, grh_gram_link_form_eq_zero_of_le_link, grh_is_unimodular_lat_middle, grh_frame_pair_last_eq_z_form_pair_mul, grh_liouville_gram, grh_link_metric_pos_def, grh_le_gen_index_det_of_fixes_norm_at_least, grh_one_le_gen_index, grh_is_int_matrix_frame_pair, grh_gap_exists_mem_link_term_disc_eq, grh_frame_gram_inv, grh_is_adelic_ohat]
uses_definitions: [grh_link_2, grh_z_form_pair, grh_rat_middle, grh_has_integral_lifts, grh_minor_norm, grh_link_disc_sq, grh_term_disc_norm, grh_link_metric, grh_agrees, grh_terms_over, grh_filling_has_level, grh_fixes_norm_at_least, grh_g_res, grh_unipotent_char, grh_vector_fixer, grh_term_disc, grh_is_normal_form, grh_class_coord, grh_link_matrix, grh_gen_index_2, grh_lat_middle, grh_frame_pair, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.minorNorm_sq_le_linkDiscSq_mul"
  module: "New.Filling.LinkPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/LinkPairing.lean"
  lines: "193-232"
  statement_hash: "3d6472368c84"
  proof_hash: "d2411576bb8d"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\nu`$ inducing each infinite place $`\nu`$. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Fix a filling $`S`$ of this shape over $`E`$ and a class $`c\in\mathcal C_S`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity. Fix $`c'\in\mathcal C_S`$, $`\gamma\in G_S(E)`$, $`j\in\{0,\ldots,\varrho+1\}`$, $`s\in\mathsf G_S`$, and $`x\in\mathbb N`$. Assume, in order, that $`s`$ [agrees](../definitions/grh_agrees.md) with $`\chi_S`$, that $`\gamma\in\mathcal T(c,s,c')`$, the [set of terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$, that $`\gamma`$ [has level](../definitions/grh_filling_has_level.md) $`j`$, and that $`s`$ [fixes frame vectors at norm at least](../definitions/grh_fixes_norm_at_least.md) $`x`$. Here $`\mathsf G_S`$ is the [product of the general linear groups](../definitions/grh_g_res.md) on the whole-space basis over the residue fields at the chosen places for the two level primes. Agreement means that integral elements $`u,u'`$ of the Bessel unipotent subgroup with $`\mathrm{red}(u)s=s\mathrm{red}(u')`$ have equal values of the [unipotent character](../definitions/grh_unipotent_char.md). The terms-over condition means that the term position $`h_c^{-1}\gamma h_{c'}`$, expressed in the finite adelic lattice basis, belongs to the lattice stabilizer $`K^{\mathrm{lat}}`$ and reduces to $`s`$. The fixing condition means that there is a finite set of triples $`(a,p,b)`$, with $`a\in\{0,1\}`$, $`p\in\mathcal P_a`$, and $`b`$ Boolean, for which the product of the level primes $`g_a`$ over the triples is at least $`x`$ and for each triple $`s`$ belongs to the [frame-vector stabilizer](../definitions/grh_vector_fixer.md) $`\mathrm{Fixer}_S(p,(b,\xi))`$ for some nonzero residue-field frame coordinate vector $`\xi`$.

Let $`N`$ be the prime of $`S`$, let $`f`$ be the number of infinite places of $`E`$, and put $`M=\kappa\sqcup\{z\}`$ and $`I=M\sqcup M`$. The middle Gram matrix is $`T=\mathrm{diag}(1_\kappa,-N)`$. The group $`G_S(E)`$ is the unitary group of the whole Hermitian space with middle matrix $`T`$ and $`\varrho`$ hyperbolic pairs. Write $`X=\mathrm{span}_E(e_1,\ldots,e_\varrho)`$. Let $`\mathcal L=\mathrm{link}_T(\gamma)\subseteq E^I`$ be the [link](../definitions/grh_link_2.md), the image of the vectors $`t`$ orthogonal to $`X`$ and $`\gamma X`$ under the map taking the middle coordinates of $`t`$ and $`\gamma^{-1}t`$. Let $`L=\mathrm{diag}(T_{z\bullet},T_{z\bullet})`$ be the [two-row block-diagonal matrix](../definitions/grh_z_form_pair.md) with one copy of the $`z`$-row of $`T`$ on each block. Write $`\iota(A)`$ for the entrywise embedding of an $`E`$-matrix $`A`$ into $`\mathbb A_{E,f}`$ and $`A^*`$ for conjugate transpose.

Let $`d_m`$ be the leading principal minor of size $`m`$ of the frame pairing matrix $`Z(\gamma)=(h(f_a,\gamma f_b))_{a,b}`$ for the ordered frame $`(f_a)=(e_1,\ldots,e_\varrho,z)`$, with $`d_0=1`$. Let $`\mathfrak d_S(\gamma)=d_{\varrho+1}\overline{d_{\varrho+1}}-N^2d_\varrho\overline{d_\varrho}`$ be the [term discriminant](../definitions/grh_term_disc.md). The level hypothesis says that $`\gamma`$ is [in normal form](../definitions/grh_is_normal_form.md) at $`j`$, that $`d_j\ne0`$, and that $`\varrho< j`$ if and only if $`\mathfrak d_S(\gamma)\ne0`$. In this normal form there is a single $`\eta\in E`$ with $`\eta\bar\eta=1`$ such that, for each zero-based frame position $`a\ge j`$, the two frames $`(f_b)`$ and $`(\gamma f_b)`$ have a common vector with coefficients $`\eta`$ and $`1`$ at position $`a`$, respectively, and with all coefficients at positions above $`a`$ equal to zero. In inequalities and subscripts, $`j`$ denotes the natural number underlying the finite index. Let $`D=m_j(\gamma)`$ be the [normalized minor norm](../definitions/grh_minor_norm.md) and $`P`$ the [archimedean size of the term discriminant](../definitions/grh_term_disc_norm.md):
```math
D=\frac{|\mathrm{Nm}_{E/\mathbb Q}(d_j)|}{N^{2\max(j-\varrho,0)f}},\qquad P=\prod_\nu |\Phi_\nu(\mathfrak d_S(\gamma))|.
```

For all $`r,i\in\mathbb N`$, $`w\in\mathrm{Mat}_{I\times\{0,\ldots,r-1\}}(\mathbb A_{E,f})`$, $`y\in\mathrm{Mat}_{I\times\{0,\ldots,r-1\}}(E)`$, and $`v\in\mathrm{GL}_{\{0,\ldots,r-1\}}(\mathbb A_{E,f})`$, assume in order that
```math
i=0\ \Longrightarrow\ \dim_E(\mathcal L\cap\ker L)+r=\dim_E\mathcal L,
```
that the columns of $`y`$ lie in $`\mathcal L`$, that $`Ly`$ has a left inverse over $`E`$, that $`w`$ [has integral lifts](../definitions/grh_has_integral_lifts.md) for $`(c,\gamma)`$, and that $`\iota(L)w=\iota(Ly)v`$. The integral-lifts condition means that for some finite index set $`J`$ there is a matrix $`t`$ of rational columns indexed by $`J`$, orthogonal to $`X`$ and $`\gamma X`$, and a matrix $`a_0\in\mathrm{Mat}_{J\times\{0,\ldots,r-1\}}(\mathbb A_{E,f})`$ such that $`B_c^{-1}\iota(t)a_0`$ has integral finite adelic entries, where $`B_c^{-1}`$ is the [coordinate matrix](../definitions/grh_class_coord.md) of $`c`$, and $`\iota(L_\gamma t)a_0=w`$, where $`L_\gamma`$ is the [link matrix](../definitions/grh_link_matrix.md).

Let $`Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}L^*L`$ be the [link metric](../definitions/grh_link_metric.md) and let
```math
\mathrm{disc}_{Q_1}(yv)^2=|\mathrm{Nm}_{E/\mathbb Q}(\det(y^*Q_1y))|\,\mathrm{ind}(\det v)^2
```
be the [squared link discriminant](../definitions/grh_link_disc_sq.md), where the [generalized index](../definitions/grh_gen_index_2.md) $`\mathrm{ind}`$ on a unit is the reciprocal of its additive Haar measure scaling factor. Let $`x'=x`$ if $`\varrho< j`$ and $`i=0`$, and let $`x'=1`$ otherwise. Then
```math
r\le 1+\max(j-\varrho,0),\qquad (x'D)^2\le \mathrm{disc}_{Q_1}(yv)^2\,\max(P,N^fD)^2.
```
The discriminants and the inequality involving them are real. The empty determinant is $`1`$, so the statement includes $`r=0`$.

## Proof

By positivity of the normalized minor norm at level $`j`$, $`D>0`$. Since $`\gamma`$ has level $`j`$, [there is a column](grh_gap_exists_mem_link_term_disc_eq.md) $`\varepsilon_1=(a,-1;0,u)`$ in $`\mathcal L`$, in the coordinate order $`(\kappa,z;\kappa,z)`$, such that
```math
\mathfrak d_S(\gamma)=d_j\overline{d_j}(1-\bar u u).
```
Write $`F`$ for the matrix with columns $`f_b`$. For each frame position $`a\ge j`$, take normal-form coefficients $`\alpha,\beta`$ with $`F\alpha=\gamma F\beta`$. Applying $`\gamma^{-1}`$ and scaling by $`\bar\eta`$ gives $`F(\bar\eta\beta)=\gamma^{-1}F(\bar\eta\alpha)`$. Both coefficient vectors still vanish above $`a`$, and their coefficients at $`a`$ are $`\bar\eta`$ and $`\bar\eta\eta=1`$. Thus the same norm-one scalar $`\bar\eta`$ works for every $`a`$ in the inverse normal form. The split Gram matrix is Hermitian and invertible since $`T=\mathrm{diag}(1_\kappa,-N)`$ is Hermitian and invertible and the two outer blocks are paired by the identity. Since $`\gamma`$ preserves this form, the [inverse frame Gram identity](grh_frame_gram_inv.md) gives $`Z(\gamma^{-1})=Z(\gamma)^*`$. Each leading principal block therefore has conjugate determinant. In particular the $`j`$-th minor remains nonzero, and each product $`d_m\overline{d_m}`$ is unchanged, so $`\mathfrak d_S(\gamma^{-1})=\mathfrak d_S(\gamma)`$. This verifies the level-$`j`$ hypotheses for the second application of the link-vector lemma, now to $`\gamma^{-1}`$. Exchanging the two middle-coordinate blocks carries $`\mathrm{link}_T(\gamma^{-1})`$ into $`\mathrm{link}_T(\gamma)`$. Indeed, if $`t`$ is orthogonal to $`X`$ and $`\gamma^{-1}X`$, then $`\gamma t`$ is orthogonal to $`\gamma X`$ and $`X`$, and the two middle blocks used to represent the link vector occur in the opposite order. Thus we obtain a second column $`\varepsilon_2=(0,u';a',-1)`$ in $`\mathcal L`$. Let $`\varepsilon`$ be the matrix formed by these two columns.

By the [vanishing of the mixed Gram matrix for column spans contained in the same link](grh_gram_link_form_eq_zero_of_le_link.md), for two vectors in $`\mathcal L`$ the pairing by $`T`$ of their first middle blocks equals the pairing by $`T`$ of their second middle blocks. Applying this to $`\varepsilon_1,\varepsilon_2`$ gives $`Nu'=N\bar u`$, so $`u'=\bar u`$ because $`N`$ is prime. For a column $`t=(b_1,\beta;b_2,\delta)`$ in $`\mathcal L`$, the contribution of $`\tfrac12\mathrm{diag}(T,T)`$ to $`\varepsilon_1^*Q_1t`$ is their second-block pairing, $`-N\bar u\delta`$. The contribution of $`N^{-1}L^*L`$ is $`-N\beta+N\bar u\delta`$. For $`\varepsilon_2^*Q_1t`$, the corresponding contributions are their first-block pairing $`-N\overline{u'}\beta`$ and the term $`N\overline{u'}\beta-N\delta`$. Their sums are the two entries of $`Lt`$. Consequently $`\varepsilon^*Q_1Y=LY`$ for every matrix $`Y`$ with columns in $`\mathcal L`$, and in particular
```math
\varepsilon^*Q_1\varepsilon=L\varepsilon=N\begin{pmatrix}1&-\bar u\\-u&1\end{pmatrix}.
```
Its determinant is $`N^2(1-\bar u u)`$. Since $`d_j\ne0`$, this determinant is nonzero precisely when $`\mathfrak d_S(\gamma)\ne0`$, equivalently when $`j=\varrho+1`$.

The left inverse of $`Ly`$ gives independent columns, since a matrix with a left inverse acts injectively on column vectors. Since vanishing of all evaluation determinants characterizes linear dependence, we can select $`r`$ rows for which the resulting square minor of $`Ly`$ has nonzero determinant. Write the row selection as $`\lambda\colon\{0,\ldots,r-1\}\to\{1,2\}`$. The map $`\lambda`$ is injective because a repeated row would make the determinant zero. In particular $`r\le2`$. If $`r=2`$, the two rows are both selected and $`Ly`$ is invertible. In that case the rank of $`L`$ on $`\mathcal L`$ is two. To see that this forces $`j=\varrho+1`$, the level identity alone gives the criterion for invertibility of $`L\varepsilon`$, so we verify that the two columns of $`L\varepsilon`$ span the image of $`L`$ on $`\mathcal L`$ when that image has dimension two. At any chosen complex embedding, $`Q_1`$ is positive definite by [positive definiteness of the link metric](grh_link_metric_pos_def.md). If $`L\varepsilon`$ were singular, take a nonzero $`b\in E^2`$ in its kernel. Then $`(\varepsilon b)^*Q_1(\varepsilon b)=b^*L\varepsilon b=0`$, so positive definiteness and injectivity of the embedding give $`\varepsilon b=0`$. For every $`t\in\mathcal L`$ we would then have $`b^*Lt=(\varepsilon b)^*Q_1t=0`$. Since $`b^*`$ is a nonzero row, the image of $`L`$ on $`\mathcal L`$ would have dimension at most one, a contradiction. Thus $`r=2`$ forces $`j=\varrho+1`$, and $`r\le 1+\max(j-\varrho,0)`$ follows. Conversely, if $`j=\varrho+1`$ then $`L\varepsilon`$ is invertible and the rank of $`L`$ on $`\mathcal L`$ is two. If also $`i=0`$, rank–nullity and the dimension hypothesis give $`r=2`$.

Let $`A`$ consist of the columns of $`\varepsilon`$ selected in the order $`\lambda`$. The matrix $`A^*Q_1y`$ is exactly the selected row minor of $`Ly`$. Its determinant is nonzero, so
```math
B=\iota(A^*Q_1y)\,v
```
has unit determinant in $`\mathbb A_{E,f}`$, since the image of a nonzero field element is a unit and $`\det v`$ is a unit. We next show $`x'\le\mathrm{ind}(\det B)`$.

Choose the lattice stabilizer element $`k`$ representing the term position, so $`\mathrm{red}(k)=s`$. By the [existence of an integral matrix in lattice coordinates from integral lifts](grh_exists_is_int_matrix.md) there is an integral finite adelic lift matrix $`n`$ in the whole-space lattice coordinates. Put $`T_{\mathrm{lat}}=T^{\mathrm{lat}}_{S,\mathbb A_{E,f}}`$, the [middle Gram matrix in the lattice basis](../definitions/grh_lat_middle.md), let $`J_{\mathrm{lat}}=J_{T_{\mathrm{lat}}}`$ be its split Gram matrix, and form the matrix $`H=(f_{\mathrm{lat}}\mid kf_{\mathrm{lat}})^*J_{\mathrm{lat}}n`$, where $`(f_{\mathrm{lat}}\mid kf_{\mathrm{lat}})`$ is the [frame pair](../definitions/grh_frame_pair.md) in lattice coordinates. The lift lemma says that the rows of $`H`$ belonging to the isotropic positions in both frames vanish. By the [Gram rows of the last columns in the paired Bessel frame](grh_frame_pair_last_eq_z_form_pair_mul.md), the two remaining rows, in frame order, equal $`\iota(L) w`$. The adelic equality in the hypotheses identifies these with $`\iota(Ly)v`$, so selecting them in the order $`\lambda`$ gives $`B`$. The frame-pair matrix is integral by the [integrality of the frame pair](grh_is_int_matrix_frame_pair.md) because $`k`$ is integral. The split Gram matrix is integral by the [unimodularity of the middle lattice Gram matrix](grh_is_unimodular_lat_middle.md) and the passage of unimodularity to the split Gram matrix. The integral finite adeles are stable under conjugation, so $`J_{\mathrm{lat}}n`$, $`H`$, and $`B`$ are integral.

If $`\varrho< j`$ and $`i=0`$, we have $`r=2`$ and $`\lambda`$ is a bijection onto the two last-row positions. Apply the [determinant index bound from fixed vectors and character agreement](grh_le_gen_index_det_of_fixes_norm_at_least.md) with input matrix $`J_{\mathrm{lat}}n`$ and pairing matrix $`H`$. The isotropic rows are zero, the selected determinant is a unit, and the agreement and fixing conditions hold for $`\mathrm{red}(k)=s`$. This gives $`x\le\mathrm{ind}(\det B)`$. In every other case $`x'=1`$. Since the CM number field $`E`$ contains a primitive $`5040`$th root of unity, its [integral finite adeles form an adelic subring](grh_is_adelic_ohat.md) $`R=\widehat{\mathcal O}_E`$ of the locally compact Polish ring $`\mathbb A_{E,f}`$. All entries of $`B`$ lie in $`R`$, so $`\det B\in R`$ by the determinant formula. We already know that $`\det B`$ is a unit in $`\mathbb A_{E,f}`$. The [index bound for an ambient unit in an adelic subring](grh_one_le_gen_index.md) therefore gives $`1\le\mathrm{ind}(\det B)`$.

By positive definiteness of the link metric, $`Q_1`$ is positive definite at every chosen infinite embedding. Apply the [Liouville inequality for Gram determinants](grh_liouville_gram.md) to $`A,y`$, with adelic matrices $`1,v`$, mixed determinant $`\det(A^*Q_1y)\ne0`$, and the lower bound just proved for the generalized index of $`\det B`$. The generalized index of the determinant of the identity is one. The resulting inequality is
```math
(x')^2\le \mathrm{disc}_{Q_1}(yv)^2\,\bigl|\mathrm{Nm}_{E/\mathbb Q}(\det(A^*Q_1A))\bigr|.
```
For $`r=0`$, the absolute norm factor is $`1`$. For $`r=1`$, the single Gram entry is $`N`$, whichever column was selected, so the factor is $`N^{2f}`$ by the absolute field norm as a product of squared complex moduli. Both factors are bounded by $`N^{2f}`$ because $`N\ge1`$. For $`r=2`$, simultaneously permuting the rows and columns leaves the Gram determinant unchanged, so $`\det(A^*Q_1A)=N^2(1-\bar u u)`$. Again by the same product formula and the identity for $`\mathfrak d_S(\gamma)`$,
```math
\begin{aligned}
\bigl|\mathrm{Nm}_{E/\mathbb Q}(\det(A^*Q_1A))\bigr|
&=N^{4f}\prod_\nu|\Phi_\nu(1-\bar u u)|^2,\\
P&=|\mathrm{Nm}_{E/\mathbb Q}(d_j)|\prod_\nu|\Phi_\nu(1-\bar u u)|.
\end{aligned}
```
Here $`j=\varrho+1`$, so $`D=|\mathrm{Nm}_{E/\mathbb Q}(d_j)|/N^{2f}`$ and the absolute norm factor is $`(P/D)^2`$. In the cases $`r=0,1`$, multiplying the absolute norm factor by $`D^2`$ bounds it by $`(N^fD)^2`$. In the case $`r=2`$ the product equals $`P^2`$. Since $`\mathrm{disc}_{Q_1}(yv)^2\ge0`$, multiplying the Liouville inequality by $`D^2`$ and applying these bounds gives the claimed inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/LinkPairing.lean#L193-L232)

```lean
/-- Let γ have level j over (c, s, c'), s agreeing, `Filling.FixesNormAtLeast` s x;
y be r vectors of link γ
independent modulo X₀²; w satisfy `Filling.HasIntegralLifts` with w ≡ yv modulo X₀². Then r ≤ 1 +
(j−ϱ)₊ and (x'D)² ≤ `Filling.linkDiscSq`(y,v)·max(∏_v|𝗀(γ)|_v, N^fD)², D = `Filling.minorNorm` j γ;
x' = x if j > ϱ and the premise of hp (forcing r maximal) holds, else 1. -/
lemma minorNorm_sq_le_linkDiscSq_mul {r i w} (y : Matrix _ (Fin r) E) v (hp : i = 0 → finrank
  E ↥(link γ ⊓ (zFormPair (S.ratMiddle E)).mulVecLin.ker) + r = finrank E (link γ)) (hy : colSpan
  y ≤ link γ) (hi : HasLeftInv (zFormPair (S.ratMiddle E) * y)) (hl : HasIntegralLifts c γ w) (o :
  finAdeleMat (zFormPair (S.ratMiddle E)) * w = finAdeleMat (zFormPair (S.ratMiddle E) * y) * v.1) :
  r ≤ 1 + (j - 𝔰.ϱ) ∧ ite (𝔰.ϱ < j ∧ i = 0) x 1 ^ 2 * S.minorNorm j γ ^ 2 ≤
  S.linkDiscSq y v * (S.termDiscNorm γ ⊔ S.N ^ numInfPlaces E * S.minorNorm j γ) ^ 2 := by
  obtain ⟨⟨⟨_, K⟩, rfl, rfl⟩, ⟨n, I, e, q, -⟩, D, ⟨ρ, hρ⟩, C, ⟨a, u, f, l⟩, a', u', ⟨t⟩, -⟩ :=
    h, hl.exists_isIntMatrix c', hc.minorNorm_pos, not_forall.1 (minors_eq_zero_iff.1 ·
    (mulVec_injective_iff.1 hi.mulVec_injective)), hc.2,
    hc.exists_mem_link_termDisc_eq, hc.inv.exists_mem_link_termDisc_eq
  let ε := (of ((fun () ↦ a ⊕ᵥ -1 ⊕ᵥ (0 ⊕ᵥ u)) ⊕ᵥ fun () ↦ 0 ⊕ᵥ u' ⊕ᵥ (a' ⊕ᵥ -1)))ᵀ
  have ε₁ : colSpan ε ≤ link γ := by simpa [↓range_mulVecLin, span_insert, ε, f] using ⟨γ *ᵥ t, by
        simp_all [funext_iff, ↓SetLike.mem_coe]⟩
  have ε₂ {τ w} [Fintype τ] h := have := gram_linkForm_eq_zero_of_le_link (σ := τ) (u := w) ε₁ h
    show εᴴ * S.linkMetric * w = zFormPair (S.ratMiddle E) *
      w by simp [← ext_iff, ε, middleGram, linkMetric, mul_apply] at this ⊢; grind
  have k : zFormPair (S.ratMiddle E) * ε = (S.N : E) • fromBlocks 1 (-diagonal u)ᴴ
    (-diagonal u) 1 := by simpa [← ext_iff, ε, mul_apply, middleGram, add_neg_eq_zero, mul_comm,
    Unique.forall_iff] using congrFun₂ (gram_linkForm_eq_zero_of_le_link ε₁ ε₁) (.inl ()) (.inr ())
  have p : ρ.Injective := fun _ _ _ ↦ by_contra (hρ <| det_zero_of_row_eq · (by aesop))
  let g h := Equiv.ofBijective ρ (p.bijective_of_nat_card_le h)
  apply S.isUnimodular_latMiddle.splitGram.isIntMatrix.mul at I; simp_rw
    [← framePair_last_eq_zFormPair_mul, Matrix.mul_assoc, o, ← ε₂ hy] at e q
  have' L := liouville_gram linkMetric_posDef (ε.submatrix id ρ) y 1 v (ε₂ hy ▸ hρ) _ _
  erw [submatrix_mul_equiv (εᴴ * S.linkMetric) ε ρ (.refl _)] at L
  nth_grw 1 [linkDiscSq, termDiscNorm, L]
  obtain _ | _ | r := r; iterate 2 grw [← le_max_right]; swap
  grw [← S.N_prime.one_le]; simp
  cases h : ρ 0 <;> simp [*, abs_norm_eq_prod_norm_sq] <;> linear_combination
  erw [det_submatrix_equiv_self (g (by simp))] at *
  grw [← le_max_left]
  simpa [*, minorNorm, j.is_le.antisymm (C.2.2 fun _ ↦ by simp_all [← not_lt]),
    abs_norm_eq_prod_norm_sq, field, Finset.prod_pow, pow_mul] using card_le_of_injective ρ p
  positivity
  erw [conjTranspose_one, one_mul, ← congr(det (submatrix $e ρ id))]
  split; choose _ _ _ a b _ using exists_basis_extend_ker (by rw [k]; simp_all) ε₁
  use (le_genIndex_det_of_fixesNormAtLeast hs I rfl q
    (g (by simp_all [← b ▸ card_eq_finrank_colSpan a]; omega)) · hq)
  exact_mod_cast one_le_genIndex (IsIntMatrix.det_mem fun _ _ ↦
    (isIntMatrix_framePair K.isIntMatrix).isInt_conjTranspose.mul I _ _)
```
