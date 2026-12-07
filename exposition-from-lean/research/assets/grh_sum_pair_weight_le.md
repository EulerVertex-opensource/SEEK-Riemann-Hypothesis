---
type: lemma
title: "Total pair weight at a fixed level is at most twice the squared tail scale"
status: draft
source:
  kind: note
depends_on: [grh_of_size_bounds, grh_tsum_inv_pow_weight_le_of_codim_le, grh_submodule_index_dvd_of_le, grh_submodule_index_g_idele_smul, grh_one_le_x_rows_index_and_saturation_index, grh_mem_link, grh_isotropic_frame_pair_mul_vec_eq_zero_iff, grh_mem_link_iff_orthogonal, grh_principal_level_eq_unitary_level, grh_class_coord_eq_from_blocks, grh_class_coord_mul_isotropic_frame_pair, grh_coe_term_position, grh_frame_image_mul, grh_frame_image_term_position, grh_class_coord_gram, grh_sum_lattice_disc_inv_le, grh_pow_le_tail_scale]
uses_definitions: [grh_pair_weight, grh_tail_scale, grh_shape_k, grh_is_labelled_term, grh_congruent_terms, grh_common_link, grh_term_weight, grh_submodule_elem, grh_g_idele, grh_frame_image, grh_term_elem, grh_lat_middle, grh_sublattice_basis, grh_bessel_index, grh_rat_gram, grh_isotropic_frame_pair, grh_bessel_frame, grh_link_2, grh_class_coord, grh_filling_class_basis, grh_filling_is_admissible, grh_filling_classes, grh_g_res, grh_term_position, grh_x_rows_index, grh_frame_value_index, grh_class_coord_x0, grh_saturation_index, grh_lattice_disc, grh_reduced_image, grh_inv_pow_weight, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.sum_pairWeight_le"
  module: "New.Filling.BlockBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BlockBound.lean"
  lines: "232-297"
  statement_hash: "b3ebd3b91f8e"
  proof_hash: "25236850bdde"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, with $`\rho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Fix $`j\in\{0,\ldots,\rho+1\}`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity, and let $`S`$ be an [admissible](../definitions/grh_filling_is_admissible.md) filling of shape $`\mathfrak s`$ over $`E`$.

Write $`k=|\kappa|`$, let $`f`$ be the number of infinite places of $`E`$, and set $`\tau=\tau_S=b^{kf/4}`$, the [tail scale](../definitions/grh_tail_scale.md), where $`b`$ is the scale of $`S`$ and the exponent is real. Let $`\mathcal C_S`$ be the finite [double-coset set](../definitions/grh_filling_classes.md) for the standard unitary group on $`E^\kappa`$, with the rational image on the left and the column level on the right. Let $`G_S(E)`$ be the group of invertible matrices over $`E`$ preserving the Hermitian form consisting of $`\rho`$ hyperbolic pairs and the middle form $`\mathrm{diag}(I_\kappa,-N)`$, where $`N`$ is the prime of $`S`$.

For $`c,d\in\mathcal C_S`$ and $`\gamma,\delta\in G_S(E)`$, let $`\mathsf w_j(c,d;\gamma,\delta)`$ be the [pair weight](../definitions/grh_pair_weight.md). It is zero unless $`\gamma`$ and $`\delta`$ are both chosen near representatives of level $`j`$ and both lie over $`(c,s,d)`$ for a common residue element $`s\in \mathsf G_S`$, the [residue group](../definitions/grh_g_res.md). On that support it is the [term weight](../definitions/grh_term_weight.md) at the ordered terms $`(d,\gamma),(d,\delta)`$, their common-link subspace, and its codimension. Then, in $`[0,\infty]`$,

```math
\sum_{c\in\mathcal C_S}\sum_{d\in\mathcal C_S}\sum_{\gamma\in G_S(E)}\sum_{\delta\in G_S(E)} \mathsf w_j(c,d;\gamma,\delta)\le \max(2\tau^2,0).
```

The sums over $`G_S(E)`$ are the extended nonnegative sums, defined as suprema of finite subsums. Here $`\max(x,0)`$ is viewed in $`[0,\infty]`$.

## Proof

Put $`n=\rho+1`$ and $`g=g_0g_1`$, the product of the two level primes of $`S`$. Use the same symbol $`g`$ for its image as a unit of the finite adele ring $`\mathbb A_{E,f}`$. Let $`O=\widehat{\mathcal O}_E`$ be the integral finite adeles. Write $`J_E`$ and $`J_f`$ for the full Gram matrices in the rational and finite adelic lattice bases. Let $`F`$ be the coordinate matrix of the ordered frame $`(e_1,\ldots,e_\rho,z)`$ in either basis, let $`X`$ be the span of the first $`\rho`$ frame vectors, and let $`F_X`$ be their matrix. Write $`X_0=E^\kappa`$. The notation $`M^*`$ means conjugate transpose, and $`\mathrm{col}_O(M)`$ is the $`O`$-span of the columns of $`M`$.

For $`c\in\mathcal C_S`$ and a term $`u=(d,\eta)`$, let $`K_u=\mathrm{pos}_S(c,d,\eta)`$ be the [finite adelic element of the term](../definitions/grh_term_elem.md), that is, the [term position](../definitions/grh_term_position.md). Lying over $`(c,s,d)`$ means that $`K_u`$ belongs to the integral stabilizer and has reduction $`s`$. Let $`B_c^{-1}`$ be the [coordinate matrix of the class](../definitions/grh_class_coord.md) $`c`$, taking rational coordinates to the lattice coordinates of class $`c`$. Writing $`P_f`$ for the entrywise adelic image of a rational matrix $`P`$, [the formula for the finite adelic matrix of a term position](grh_coe_term_position.md) gives $`K_u=B_c^{-1}\eta_f B_d`$.

For two $`O`$-submodules $`U,V`$, use $`I(U,V)=[V:U\cap V]`$, with infinite index recorded as zero. Define $`R_u=\mathrm{col}_O((K_u F)^*J_f F_X)`$, and let $`R_{u,j}`$ be the span of its first $`\min(j,\rho)`$ generating columns. Thus the [row-span index](../definitions/grh_x_rows_index.md) is $`i_j(K_u)=I(R_{u,j},R_u)`$. Write $`I_j=\{a\in\{0,\ldots,\rho-1\}:a< j\}`$ and $`J_j=[O^{I_j}:gO^{I_j}]`$ with the same index convention. For $`T\subseteq X_0`$, take the [chosen adelic basis matrix](../definitions/grh_sublattice_basis.md) for $`T`$ and class $`c`$. In full lattice coordinates its matrix is $`H_T=B_c^{-1}P_f a`$, where the columns of $`P`$ are a rational basis of $`T`$ embedded in the $`X_0`$ block and $`a`$ is the invertible adelic change-of-basis matrix from that choice. The primitivity assertion makes $`H_T`$ integral. Set $`M_u(T)=\mathrm{col}_O((K_uF)^*J_f H_T)`$. By the defining formula for the [frame-value index](../definitions/grh_frame_value_index.md), its values $`o_c(K_u,1,T)`$ and $`o_c(K_u,g,T)`$ are $`I(R_u,M_u(T))`$ and $`I(gR_u,M_u(T))`$, respectively. Indeed, $`B_c^{-1}`$ restricted to the $`X_0`$ columns has middle block $`B_c^{-1}|_{X_0}`$, the [standard basis coordinates](../definitions/grh_class_coord_x0.md) of $`X_0`$ in the middle lattice, and zero outer blocks by [the block decomposition of the class coordinate matrix](grh_class_coord_eq_from_blocks.md).

Let $`Q_u=(F_X\mid K_uF_X)`$ and $`\sigma_u=I(\mathrm{col}_O(Q_u),O^{I_{\mathrm{Bessel}}}\cap\mathrm{span}_{\mathbb A_{E,f}}Q_u)`$, the [saturation index](../definitions/grh_saturation_index.md) $`\mathrm{sat}(K_u)`$, where $`I_{\mathrm{Bessel}}`$ is the [Bessel basis index set](../definitions/grh_bessel_index.md). Write $`D_c(T)=\mathrm{disc}(L_c\cap T)`$ for the [discriminant of the class lattice](../definitions/grh_lattice_disc.md) on $`T`$. Let $`\overline{\mathsf S}`$ be the [reduced image](../definitions/grh_reduced_image.md) of the adelic Bessel subgroup, namely the reduction of its intersection with the integral stabilizer. Put $`h=|\overline{\mathsf S}|`$, $`C=|\mathcal C_S|`$, and $`A_m=(hC/N^{kf})(2\tau^2)^m`$. In this notation the term weight $`\mathsf w^{\mathrm{term}}_{j,m}(c;q,p;T)`$ is

```math
\max(A_m^{-1},0)\,\max((D_c(T)^{k+1})^{-1},0)\,\max(((J_j I(R_q,M_q(T)))^k)^{-1},0)\,\max((\sigma_p^k)^{-1},0).
```

The inverses in this formula are real inverses, with the inverse of zero equal to zero. In particular, the last two factors are the two [inverse-power weight](../definitions/grh_inv_pow_weight.md) factors of the definition.

The chosen decomposition of the residue group into quotient and subgroup components assigns to each $`s\in \mathsf G_S`$ a component $`t\in\overline{\mathsf S}`$. For fixed $`c,t`$, a labelled term means a [labelled term of level](../definitions/grh_is_labelled_term.md) $`j`$ over $`c`$ with label $`t`$. It consists of a chosen near representative of level $`j`$ together with the property that it lies over some residue whose subgroup component is $`t`$. Consider the sum of the displayed term weights over $`m\in\mathbb N`$, $`t\in\overline{\mathsf S}`$, $`c\in\mathcal C_S`$, subspaces $`T\subseteq X_0`$ of codimension $`m`$, labelled terms $`q=(d,\gamma)`$, and labelled terms $`p=(d',\delta)`$ such that $`\gamma`$ and $`\delta`$ are [congruent terms](../definitions/grh_congruent_terms.md) over $`(c,d')`$ and the [common link](../definitions/grh_common_link.md) satisfies $`\mathrm{link}^\circ(\gamma,\delta)=T`$. The original sum is bounded by this sum. To see this, group the new terms by their image $`(c,d',\gamma,\delta)`$. Each pair satisfying the support condition of $`\mathsf w_j`$ has a common residue $`s`$. Set $`d'=d`$, choose $`t`$ from $`s`$, and take $`T=\mathrm{link}^\circ(\gamma,\delta)`$ and $`m=k-\dim_E T`$. This subtraction gives the codimension since $`T\subseteq X_0`$. These data give a term in the corresponding fiber equal to $`\mathsf w_j(c,d;\gamma,\delta)`$. Off the support the required bound is by nonnegativity. The fiber inequalities are then summed fiberwise, as extended nonnegative sums.

For fixed $`m,t,c,T`$, we first bound the sum over $`q`$ of the factor involving $`J_jI(R_q,M_q(T))`$. For every such labelled $`q`$, [the positivity of the row index and saturation index](grh_one_le_x_rows_index_and_saturation_index.md) gives $`1\le I(R_{q,j},R_q)`$ from the level condition and the residue witness. Since $`R_{q,j}\subseteq R_q`$, [the equality of scaling indices for nested finite-index submodules](grh_submodule_index_g_idele_smul.md) gives $`[R_q:gR_q]=[R_{q,j}:gR_{q,j}]`$. The latter index divides $`J_j`$ because the map from $`O^{I_j}`$ onto $`R_{q,j}`$ given by the generating columns induces a surjection on the quotients by $`g`$. Also, for $`M=M_q(T)`$ and $`R=R_q`$,

```math
I(gR,M)=I(R,M)\,[M\cap R:M\cap gR],
```

and the last index divides $`[R:gR]`$ by the injection of the corresponding quotient into $`R/gR`$. These product and divisibility statements use the zero convention for infinite indices. In the product formula the total index is finite exactly when both factors are finite. In the divisibility statements a finite ambient quotient gives ordinary cardinal divisibility, and an infinite ambient quotient gives divisibility into zero. This proves $`I(gR_q,M_q(T))\mid J_j I(R_q,M_q(T))`$. Applying [the codimension bound for the inverse-power sum of labelled terms](grh_tsum_inv_pow_weight_le_of_codim_le.md) with subspace $`T`$ and codimension bound $`m`$ gives

```math
\sum_q\max(((J_j I(R_q,M_q(T)))^k)^{-1},0)\le\max(b^{2000n^6(m+1)f},0).
```

For the sum over $`p`$ with $`q=(d,\gamma)`$ fixed, let $`L`$ be the subspace of $`T`$ consisting of the vectors whose embedding in the $`X_0`$ block is orthogonal to every column of $`\gamma F`$. The map on $`T`$ given by pairing with those $`n`$ columns has rank at most $`n`$. Its kernel is $`L`$, so rank-nullity gives $`k\le\dim_E L+m+n`$. We prove for every eligible $`p=(d',\delta)`$ that

```math
I(gR_p,M_p(L))\mid\sigma_p.
```

Take $`H_L=B_c^{-1}P_f a`$ as above. By the definition of $`L`$, $`(\gamma F)^*J_E P=0`$. For a column $`x`$ of $`P`$, put $`v=\gamma^{-1}x`$. Unitarity gives $`F^*J_Ev=0`$, using the intertwining relation $`J_E\gamma^{-1}=\gamma^*J_E`$. These pairings say that the dual-isotropic block of $`v`$ and its $`z`$ coordinate vanish, since the pairings with the $`e_i`$ read off the dual block and the pairing with $`z`$ reads off the $`z`$ coordinate multiplied by $`-N`$. Both $`x`$ and $`v`$ therefore have zero dual block. The pair of their middle blocks belongs to the [link](../definitions/grh_link_2.md) $`\mathrm{link}_{T_{S,E}}(\gamma)`$ by the kernel-and-image definition of the link, or by [the kernel criterion for the isotropic frame pair](grh_isotropic_frame_pair_mul_vec_eq_zero_iff.md) and the action of the link matrix on vectors.

As the $`X_0`$ coordinate of $`x`$ belongs to $`T=\mathrm{link}^\circ(\gamma,\delta)`$, there is a second middle vector $`z'`$ such that $`(x_{\mathrm{mid}},z')`$ belongs to both links and both components are orthogonal to $`z`$. Subtracting in $`\mathrm{link}_{T_{S,E}}(\gamma)`$ gives $`(0,v_{\mathrm{mid}}-z')`$ in that link. Since [the link equals its orthogonal complement](grh_mem_link_iff_orthogonal.md), its self-pairing for the difference of the two middle forms vanishes. The difference $`v_{\mathrm{mid}}-z'`$ has zero $`z`$ coordinate. Now the vanishing of a vector of zero Hermitian norm with zero last coordinate implies $`v_{\mathrm{mid}}=z'`$. Since $`(x_{\mathrm{mid}},z')`$ belongs to $`\mathrm{link}_{T_{S,E}}(\delta)`$, [the block-coordinate criterion for membership in the link](grh_mem_link.md) gives a vector $`a_x\in X`$ such that $`\delta(a_x+z')`$ has the same middle and dual blocks as $`x`$, with $`z'`$ embedded in the middle block. Also $`v-(a_x+z')\in X`$. Hence $`\delta v-x\in X+\delta X`$. Doing this for each column, the matrix factorization from columnwise range membership gives a rational matrix $`B`$ with

```math
\delta\gamma^{-1}P-P=(F_X\mid\delta F_X)B.
```

Use the common residue in the congruence condition to set $`K=\mathrm{pos}_S(c,d',\gamma)`$ and $`K'=K_p`$. Both lie in the integral stabilizer with that residue, so $`\Delta=K'K^{-1}`$ lies in the principal level. In particular $`g^{-1}(\Delta-1)`$ is integral by [the equality of the principal level with the unitary congruence subgroup](grh_principal_level_eq_unitary_level.md). The columns of $`Y=g^{-1}(1-\Delta)H_L`$ are integral because $`H_L`$ is integral. The term-position coordinate formula gives $`\Delta=B_c^{-1}(\delta\gamma^{-1})_fB_c`$. The rational matrix identity just proved and [the class coordinates of the isotropic frame pair](grh_class_coord_mul_isotropic_frame_pair.md) then give $`Y=-g^{-1}Q_pB_fa`$. Thus the columns of $`Y`$ belong to the integral part of the adelic column span of $`Q_p`$.

Consider the $`O`$-linear map $`\Psi`$ given by the matrix $`g(K'F)^*J_f`$. It maps the columns $`F_X`$ into $`gR_p`$ and maps the columns $`K'F_X`$ to zero, since $`(K'F)^*J_fK'F_X=F^*J_fF_X=0`$. Consequently $`\Psi(\mathrm{col}_O(Q_p))\subseteq gR_p`$. On the other hand, $`K'F=\Delta KF`$ and the invariance of the mixed Gram matrix under the unitary action gives

```math
\Psi Y=(K'F)^*J_fH_L-(KF)^*J_fH_L=(K'F)^*J_fH_L.
```

For the last equality, [the frame image of a term position](grh_frame_image_term_position.md) writes $`KF=B_c^{-1}(\gamma F)_f`$, so [the Gram pairing in finite adelic class coordinates](grh_class_coord_gram.md) identifies the second term with $`((\gamma F)^*J_E P)_f a=0`$. Thus $`M_p(L)`$ is contained in the image under $`\Psi`$ of the integral part of the adelic column span of $`Q_p`$. Apply [the divisibility of relative submodule indices under a linear map](grh_submodule_index_dvd_of_le.md) with source modules $`\mathrm{col}_O(Q_p)`$ and the integral part of its adelic span, and target modules $`gR_p`$ and $`M_p(L)`$. The two inclusions just proved give the desired divisibility.

The eligible $`p`$ form a subset of the labelled terms for $`c,t`$. Applying the [codimension bound for the inverse-power sum of labelled terms](./grh_tsum_inv_pow_weight_le_of_codim_le.md) to this subset, with subspace $`L`$, codimension bound $`m+n`$, and the saturation index as index function, gives for each $`q`$

```math
\sum_p\max((\sigma_p^k)^{-1},0)\le\max(b^{2000n^6(m+n+1)f},0).
```

Multiply the two labelled-term bounds using nonnegativity and distributivity of extended nonnegative sums. Sum the remaining discriminant factor over $`c`$ and all $`T`$ of codimension $`m`$. [The bound for the sum of inverse powers of lattice discriminants](grh_sum_lattice_disc_inv_le.md) gives at most $`\max((C/N^{kf})\tau^{m+1},0)`$ for this discriminant sum. The bounds are uniform over the $`h`$ labels. Thus the part of the enlarged sum with fixed $`m`$ is at most the nonnegative real number

```math
A_m^{-1}h\frac{C}{N^{kf}}\tau^{m+1} b^{2000n^6(2m+n+2)f}=\frac{\tau^{m+1}}{(2\tau^2)^m}b^{2000n^6(2m+n+2)f}.
```

The cancellation is valid since the residue subgroup and class set are nonempty and [the size bounds for a filling datum](grh_of_size_bounds.md) supply $`N>0`$, $`b\ge1`$, and $`\tau\ge2`$. By [the bound on powers of the filling parameter by the tail scale](grh_pow_le_tail_scale.md), $`b^{10^5n^9f}\le\tau`$. For $`n\ge1`$,

```math
2m+n+2\le(n+2)(m+1)\le 50n^3(m+1).
```

It follows that $`b^{2000n^6(2m+n+2)f}\le\tau^{m+1}`$. The contribution at codimension $`m`$ is therefore at most $`2^{-m}\tau^2`$. Summing the geometric series over $`m\ge0`$ gives $`2\tau^2`$, which proves the stated bound.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BlockBound.lean#L232-L297)

```lean
/-- Under the standing hypotheses, for each level j the pair weights `Filling.pairWeight`, summed
over all classes c, c' and all pairs p of terms, total at most 2τ², where τ = b^(kf/4). -/
lemma sum_pairWeight_le : ∑ c, ∑ c', ∑' (γ) (γ'), S.pairWeight j c c' γ γ' ≤
  .ofReal (2 * S.tailScale ^ 2) := by
  apply S.of_size_bounds; intros; apply ((tsum_fiberwise (fun (⟨i, t, c, T, q, p⟩ : Σ i t c, Σ (T :
    {T : Submodule E (𝔰.κ → E) // finrank E T + i = 𝔰.k}) (q : ofPred (S.IsLabelledTerm j c t)),
    {p | S.IsLabelledTerm j c t p ∧ S.CongruentTerms c p.1 q.1.2 p.2 ∧ commonLink q.1.2 p.2 = T}) ↦
    S.termWeight j i c q p T) fun ⟨_, _, c, _, q, p⟩ ↦ (c, p.1.1, q.1.2, p.1.2)).trans_le ?_).trans'
  · simp -iota [pairWeight]; gcongr; split_ifs with h; have ⟨h@⟨s, o, o'⟩, m, m'⟩ := h
    exact .trans (by rfl) (ENNReal.le_tsum ⟨⟨_, _, _, ⟨commonLink .., by simp [(finrank_le
      _).trans]⟩, ⟨(_, _), m, s, o, rfl⟩, (_, _), ⟨m', s, o', rfl⟩, h, rfl⟩, rfl⟩)
    simp
  simp [ENNReal.tsum_sigma', termWeight]
  grw [ENNReal.tsum_le_tsum (g := (.ofReal <| 2⁻¹ ^ · * S.tailScale ^ 2)) fun m ↦ ?_]
  simp [-inv_pow]
  grw [tsum_invPowWeight_le_of_codim_le (m + 𝔰.ϱ + 1) (by exact inf_le_left) ?T ?A ?C, ENNReal.tsum_mul_right.le,
    tsum_invPowWeight_le_of_codim_le m (by rfl) _ (by exact fun p h ↦ (relIndex_dvd_of_le_left _ inf_le_left).trans ((
                        relIndex_inf_mul_relIndex _ (toAddSubgroup _) _).symm.dvd.trans (mul_dvd_mul ((submoduleIndex_dvd_of_le
                        (K' := _ ⊓ _) .id le_rfl (by simp)).trans ((submoduleIndex_gIdele_smul (one_le_xRowsIndex_and_saturationIndex h.2.choose_spec.1 h.1.2).1
                        (colLattice_le (col_mem_colLattice ·.1))).dvd.trans (submoduleIndex_dvd_of_le _ (fun | _, ⟨v, h, rfl⟩ => ⟨_, ⟨_, h, rfl⟩,
                                                  by simp⟩) le_sup_left))) dvd_rfl))) (by exact a.2.ge)]
  case T T => exact T.1 ⊓ (frameMiddle a.1.2.1).toRows₁ᴴ.mulVecLin.ker
  case' C T => rw [← map_comap_subtype, ← LinearMap.ker_domRestrict]
  · set N := (mulVecLin _).domRestrict T.1
    obtain ⟨e : _ = _⟩ := T.2, N.finrank_range_add_finrank_ker, N.range.finrank_le
    simp_all [SubmoduleElem]; omega
  case' A c _ T => refine fun y ⟨_, ⟨s, ⟨k, rk, ek⟩, k', rk', ek'⟩, f⟩ ↦
    submoduleIndex_dvd_of_le (S.gIdele • ((frameImage (S.termElem c y).1.1)ᴴ *
    (S.latMiddle (𝔸f E)).splitGram).mulVecLin) (colLattice_le (Sum.rec (⟨_, col_mem_colLattice ·, by
    ext1; simp [frameGram, splitGram, mulVec_eq_sum, mul_apply, Units.smul_def]⟩) fun a ↦
    ⟨0, by simp, congrArg _ (funext fun i ↦ .trans (by cases i using Fin.lastCases <;> simp)
    (congrFun₂ (termElem ..).2 ..).symm)⟩)) (le_sup_of_le_left ?_)
  · set γ := a.1.2; set L := T.1 ⊓ _; obtain ⟨_, ⟨hb, -⟩, p, a, -, hp, rfl⟩ := sublatticeBasis _ L
    rintro _ ⟨r, hy, rfl⟩
    let P : Matrix 𝔰.BesselIndex .. := fromRows 0 ((p.fromRows 0).fromRows 0)
    have φ : (frameImage γ.1.1)ᴴ * S.ratGram * P = 0 := .trans (by simp [P, splitGram, entrywise,
      middleGram]) (mul_eq_zero_of_range_le_ker (hp.le.trans inf_le_right))
    obtain ⟨w, hw⟩ := exists_mul_eq_of_col_mem_range (x := isotropicFramePair y.2) (y :=
      y.2.1.1 * (γ⁻¹.1.1 * P) - P) fun i ↦ by
      obtain ⟨z, ⟨⟨h, h'⟩, hq⟩, e⟩ := f.ge (hp.le ⟨_, p.mulVec_single_one i⟩).1
      obtain ⟨w, a, e'⟩ := congr(($(U.form_mul_inv_eq _) *ᵥ _) ∘ 𝔰.besselFrame).trans congr($φᵀ i),
        mem_link.1 h'
      rw [← mulVec_mulVec] at w; set u := γ⁻¹.1.1 *ᵥ _
      simp [funext_iff, middleGram, splitGram, mulVec_eq_sum, Fin.forall_fin_succ'] at hq e w
      have l := (link γ).sub_mem ⟨_, isotropicFramePair_mulVec_eq_zero_iff.2 ⟨fun _ ↦ rfl, w.1⟩,
        rfl⟩ h
      have f := by simpa [funext_iff] using
        eq_zero_of_ratMiddle_form_eq_zero (u ∘ .inr ∘ .inl - z ∘ .inr) (by simp [*]) (by
        simpa [-Finset.sum_add_distrib, dot_mulVec_eq_sum_sum, u, P, *, ← neg_add,
          -neg_add_rev] using mem_link_iff_orthogonal.1 l _ l)
      use (y.2.1.1 *ᵥ (a ⊕ᵥ (z ∘ .inr ⊕ᵥ 0))) ∘ .inl ⊕ᵥ (u ∘ .inl - a); show _ = _ *ᵥ u - _
      simp [funext_iff, mulVec_eq_sum, sub_mul, P, w.1] at e' ⊢; grind-linarith only
    refine ⟨_, ⟨((S.principalLevel_eq_unitaryLevel.le ⟨k' * k⁻¹, by simp [*], rfl⟩).2.mul (N :=
      S.classCoord c * (finAdeleMat P * a.1)) (by simpa [IsIntMatrix, P,
      classCoord_eq_fromBlocks] using hb)).neg.mulVec hy, -(S.gIdele⁻¹ • finAdeleMat w * a.1) *ᵥ r,
      ?_⟩, ?_⟩ <;> simp [-sub_mulVec, ← smul_mulVec, -coe_units_inv] <;> congr
    simpa [↓← classCoord_mul_isotropicFramePair, ek, ek', coe_termPosition, Matrix.map_sub,
      classCoord, ← (classBasis _).1.mul_assoc, -coe_units_inv]
      using! congr(S.classCoord c * finAdeleMat ($hw) * a.1)
    simp [← ek', by simpa [↓← frameImage_mul] using congr($((U.gram_invariant (k' * k⁻¹).1
      (frameImage k) (S.classCoord c * finAdeleMat P)).trans (by erw [ek, frameImage_termPosition,
      classCoord_gram, φ])) * a.1)]
    simp [entrywise, P, classCoord_eq_fromBlocks, splitGram]
  conv_lhs => simp [ENat.card_eq_coe_natCard, ← Finset.sum_mul]
  grw [sum_latticeDisc_inv_le, ← ofReal_natCast]
  simp (disch := positivity) only [mul_pow, ← ofReal_mul, ofReal_le_ofReal_iff, inv_pow, field]
  rw [← pow_succ, sq S.tailScale, mul_pow]; nth_grw 3 [← pow_le_tailScale le_rfl]
  simp [← pow_mul, mul_assoc, ← pow_add]; gcongr; lia
```
