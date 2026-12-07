---
type: lemma
title: "Big Bruhat cell decomposition for the unitary group of a hyperbolic frame"
status: draft
source:
  kind: note
depends_on: [grh_leading_minor_frame_gram_bessel_u_mul, grh_commute_weyl_elem, grh_floor_group_apply, grh_exists_col_eq_heisenberg_elem, grh_exists_heisenberg_elem_mem_floor_group, grh_inv_mul_mem_of_orbit_point_eq, grh_heisenberg_elem_mem_floor_unipotent, grh_floor_weyl_mem_floor_group, grh_unipotent_below_le_bessel_u, grh_weyl_elem_succ, grh_weyl_elem_mul_left_comm, grh_split_gram_eq_ite_opposite_index, grh_bessel_frame_cast_succ, grh_floor_group_zero]
uses_definitions: [grh_trace_one_2, grh_weyl_elem, grh_e_star, grh_orbit_point, grh_floor_weyl, grh_bessel_frame, grh_split_gram, grh_bessel_u, grh_heisenberg_elem, grh_is_herm_unit, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.exists_big_cell_decomp"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "517-533"
  statement_hash: "859324a762ac"
  proof_hash: "064202f1b239"
---

## Statement

Indexing convention: all hyperbolic pairs are indexed from $`0`$. They are $`(e_a,e_a^*)`$ for $`a\in\{0,\dots,\rho-1\}`$, where $`e_a`$ is the index $`a`$ of the first block and $`e_a^*`$ is the [index](../definitions/grh_e_star.md) $`a`$ of the last block. The frame is $`(f_0,\dots,f_\rho)=(e_0,\dots,e_{\rho-1},z)`$, so the [Bessel frame](../definitions/grh_bessel_frame.md) satisfies $`f_{\mathfrak s}(a)=e_a`$ for $`a<\rho`$. Let $`A`$ be a field with involution $`x\mapsto\bar x`$. Fix a [trace-one element](../definitions/grh_trace_one_2.md) $`\tau\in A`$, so that $`\tau+\bar\tau=1`$. Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, $`T`$ a Gram matrix on $`V_\rho=X_0+Az`$, and $`J_T`$ its [split Gram matrix](../definitions/grh_split_gram.md). Assume $`J_T`$ is a Hermitian unit, that is, Hermitian and invertible. Let $`G=U(J_T)=\{g\in\mathrm{GL}:g^{\mathrm H}J_Tg=J_T\}`$. For $`\gamma\in G`$ let $`Z_T(\gamma)=(J_T\gamma)[f,f]`$ be the restriction of $`J_T\gamma`$ to the frame rows and columns, a $`(\rho+1)\times(\rho+1)`$ matrix. For $`l\in\{0,\dots,\rho+1\}`$, let $`\Delta_{< l}(Z_T(\gamma))`$ be its leading principal minor, the determinant of the upper-left $`l\times l`$ block. Let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md) of $`G`$. For $`l\in\mathbb N`$, let $`H_l=\{g\in G:g_{ik}=\delta_{ik}\text{ whenever }\mathrm{fl}(k)< l\}`$. Here $`\mathrm{fl}(e_a)=\mathrm{fl}(e_a^*)=a`$, $`\mathrm{fl}(z)=\rho`$, and the floor of the indices of $`X_0`$ is $`\rho+1`$. For $`p\colon\mathbb N\to A^\times`$, let $`w_{T,l}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md) with $`e_a\mapsto p_ae_a^*`$ and $`e_a^*\mapsto e_a/\overline{p_a}`$ for $`a< l`$, fixing all other basis vectors. Statement: if $`\Delta_{< l}(Z_T(\gamma))\ne0`$ for all $`l\in\{0,\dots,\rho+1\}`$, then for every $`j\in\{0,\dots,\rho\}`$ (by default $`j=\rho`$) there exist $`u,u'\in\mathsf U`$, $`p\colon\mathbb N\to A^\times`$ and $`\sigma\in H_j`$ such that $`\gamma=u^{-1}\bigl(w_{T,j}(p)\,\sigma\bigr)u'`$.

## Proof

Facts used. (i) By the [entries of the split Gram matrix at hyperbolic indices](grh_split_gram_eq_ite_opposite_index.md), $`(J_T)_{ik}=[\mathrm{opp}(i)=k]`$ whenever $`\mathrm{fl}(i)<\rho`$ or $`\mathrm{fl}(k)<\rho`$, where $`\mathrm{opp}`$ swaps $`e_a`$ and $`e_a^*`$. (ii) By [the description of the Bessel frame on the first](grh_bessel_frame_cast_succ.md) $`\rho`$ positions, $`f_{\mathfrak s}(j)=e_j`$ for $`j<\rho`$, so frame position $`c<\rho`$ is the vector $`e_c`$.

Induct on $`j\in\{0,\dots,\rho\}`$. Let $`P(j)`$ say: there exist $`u,u'\in\mathsf U`$, $`p`$ and $`\sigma\in H_j`$ with $`\gamma=u^{-1}w_{T,j}(p)\,\sigma u'`$.

Base $`j=0`$. By [the description of the zeroth floor subgroup](grh_floor_group_zero.md), $`H_0=G`$, and $`w_{T,0}(p)=1`$ by definition. Take $`u=u'=1`$, $`\sigma=\gamma`$, and any $`p`$.

Step. Let $`j<\rho`$ and assume $`P(j)`$. Take data $`u,u',p`$ and $`\theta\in H_j`$ with $`\gamma=u^{-1}(w\theta)u'`$, where $`w=w_{T,j}(p)`$. The goal is $`P(j+1)`$.

(1) Minors. By the [invariance of leading frame Gram minors under unipotent multiplication](grh_leading_minor_frame_gram_bessel_u_mul.md) (since $`u,u'\in\mathsf U`$), $`\Delta_{< l}(Z_T(w\theta))=\Delta_{< l}(Z_T(\gamma))\ne0`$ for all $`l`$.

(2) Pivot. Put $`x=\theta_{e_j^*,e_j}`$. For frame positions $`c\le j`$, the entry of $`Z_T(w\theta)`$ at $`(c,j)`$ is $`\sum_k(J_T)_{e_c,k}(w\theta)_{k,e_j}=(w\theta)_{e_c^*,e_j}`$, by (i). For $`c< j`$, row $`e_c^*`$ of $`w`$ has only the entry $`p_c`$ at column $`e_c`$, so the entry is $`p_c\theta_{e_c,e_j}`$. Since $`\theta\in H_j`$, $`\mathrm{fl}(e_c)=c< j`$ and $`c<\rho`$, the [identity entries of floor-subgroup elements](grh_floor_group_apply.md) give $`\theta_{e_c,e_j}=\delta_{cj}=0`$. For $`c=j`$, $`w`$ acts trivially on floor-$`j`$ indices, so the entry is $`\theta_{e_j^*,e_j}=x`$. If $`x=0`$, then column $`j`$ of the upper-left $`(j+1)\times(j+1)`$ block of $`Z_T(w\theta)`$ is zero, so $`\Delta_{< j+1}(Z_T(w\theta))=0`$, since a matrix with a zero column has zero determinant. This contradicts (1). Hence $`x`$ is a unit, because $`A`$ is a field. Put $`c=x^{-1}`$.

(3) Heisenberg element. We have $`\theta\in H_j`$, $`\mathrm{fl}(e_j)=j`$, and $`\theta_{e_j^*,e_j}c=1`$. So the fact that [normalized columns of a floor subgroup are Heisenberg translates](grh_exists_col_eq_heisenberg_elem.md) gives a parameter pair $`(v,\beta)`$ with $`\theta(ce_j)=n\,e_j^*`$, where $`n=\nu_j(v,\beta)`$ is the [Heisenberg element](../definitions/grh_heisenberg_elem.md) at floor $`j`$. By [membership of the Heisenberg element in the floor unipotent subgroup](grh_heisenberg_elem_mem_floor_unipotent.md), $`n`$ lies in $`H_j`$ and in $`\mathcal N_{< j+1}`$, hence in $`\mathsf U`$ because [the unipotent subgroup below a floor lies in the Bessel unipotent subgroup](grh_unipotent_below_le_bessel_u.md). Let $`W=s_j(x)`$ be the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`j`$. It lies in $`H_j`$ by [membership of the floor Weyl element in the floor subgroup](grh_floor_weyl_mem_floor_group.md), and $`We_j=xe_j^*`$. Put $`t=nW`$, which is in $`H_j`$. Then $`te_j=x\,ne_j^*=x\,\theta(ce_j)=\theta e_j`$. In terms of [moved frame vectors](../definitions/grh_orbit_point.md), $`(\theta^{-1})^{-1}f_j=\theta e_j=te_j=(t^{-1})^{-1}f_j`$.

(4) By [equality of orbit points of inverses](grh_inv_mul_mem_of_orbit_point_eq.md), $`\theta^{-1}t`$ lies in $`Q_{j+1}\cap H_j`$. By the [Heisenberg correction to the next floor subgroup](grh_exists_heisenberg_elem_mem_floor_group.md) there is a parameter pair $`(q,\beta')`$, with $`n'=\nu_j(q,\beta')`$, such that $`\sigma'=(\theta^{-1}t)^{-1}n'=t^{-1}\theta n'`$ lies in $`H_{j+1}`$. So $`\theta=nW\sigma'n'^{-1}`$.

(5) Reassemble. $`\gamma=u^{-1}wnW\sigma'n'^{-1}u'`$. Since $`n\in H_j`$, [left multiplication by the floor subgroup commutes past the Weyl element](grh_weyl_elem_mul_left_comm.md), giving $`wng=nwg`$ for every $`g\in G`$. Hence $`\gamma=u^{-1}nwW\sigma'n'^{-1}u'`$. Since $`W\in H_j`$, the elements $`w`$ and $`W`$ commute because [the Weyl element of length](grh_commute_weyl_elem.md) $`j`$ commutes with $`H_j`$. Let $`p'`$ agree with $`p`$ except that $`p'_j=x`$. Then $`w_{T,j}(p')=w_{T,j}(p)`$, since $`w_{T,j}`$ depends only on $`p_0,\dots,p_{j-1}`$, and by the [successor identity for Weyl elements](grh_weyl_elem_succ.md), $`w_{T,j+1}(p')=s_j(p'_j)\,w_{T,j}(p')=Ww`$. So $`wW=w_{T,j+1}(p')`$. Therefore $`\gamma=(n^{-1}u)^{-1}\,w_{T,j+1}(p')\,\sigma'\,(n'^{-1}u')`$. Both $`n^{-1}u`$ and $`n'^{-1}u'`$ are in $`\mathsf U`$, since $`\mathsf U`$ is a subgroup containing $`n`$ and $`n'`$. And $`\sigma'\in H_{j+1}`$. This is $`P(j+1)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L517-L533)

```lean
/-- Bruhat's big cell: over a field with involution and an element of trace 1, if all leading
minors of Z(γ) are nonzero, then γ = u⁻¹w_pσu' with u, u' in 𝖴, w_p a Weyl element of length
ϱ and σ in U(X₀ ⊕ Az).

Known result: Isotropic flags in unitary groups: Heisenberg radicals, big Bruhat cell, Haar
measure. -/
lemma exists_big_cell_decomp [IsHermUnit T.splitGram]
    [TraceOne A] (h : ∀ l, leadingMinor (T.frameGram γ) l ≠ 0) (j :
  Fin 𝔰.n := ⟨_, .refl⟩) : ∃ᵉ (u ∈ besselU) (u' ∈ besselU) (p) (σ ∈ GT j), γ =
  u⁻¹ * (weylElem j p * σ) * u' := j.induction ⟨1, by simp, 1, by simp⟩ (by
  rintro j ⟨u, a, u', a', p, σ, s, rfl⟩
  let x := Units.mk0 (σ.1 (eStar j) (inl j)) fun z ↦ h ⟨_, by lia⟩
    ((leadingMinor_frameGram_besselU_mul a a' _).trans (det_eq_zero_of_column_eq_zero ⊤ ((show ∀ c ≤
    j, T.frameGram _ c.castSucc j.castSucc = 0 by simp_all [le_iff_eq_or_lt, ↓(commute_weylElem
    s).eq, weylElem, floorGroup_apply s]) ⟨_, by lia⟩ ·.is_le)))
  have ⟨v, e⟩ := exists_col_eq_heisenbergElem _ _ s rfl x.3
  have ⟨q, k⟩ := exists_heisenbergElem_mem_floorGroup (inv_mul_mem_of_orbitPoint_eq s
    (mul_mem (heisenbergElem_mem_floorUnipotent j v).1 (floorWeyl_mem_floorGroup (c := ↑x)))
    (by simp_all [orbitPoint, floorWeyl, funext_iff, field]) :)
  exact ⟨_, mul_mem (inv_mem (unipotentBelow_le_besselU (heisenbergElem_mem_floorUnipotent j v).2))
    a, _, mul_mem (inv_mem (unipotentBelow_le_besselU (heisenbergElem_mem_floorUnipotent j
    q).2)) a', update p j x, _, k, by simp [weylElem_succ, weylElem_mul_left_comm,
    Subgroup.mem_inf.1 (heisenbergElem_mem_floorUnipotent ..)]⟩)
```
