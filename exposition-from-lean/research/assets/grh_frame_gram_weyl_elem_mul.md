---
type: lemma
title: "Frame Gram matrix after multiplication by the full Weyl element"
status: draft
source:
  kind: note
depends_on: [grh_coe_weyl_elem_mul, grh_floor_group_apply]
uses_definitions: [grh_weyl_elem, grh_shape_top, grh_split_gram, grh_form_frame_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameGram_weylElem_mul"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "541-543"
  statement_hash: "4d8e5558f768"
  proof_hash: "d09cc9e063ec"
---

## Statement

Let $`A`$ be a field with involution, and let $`\mathfrak{s}`$ be a shape with $`r=\varrho\in\mathbb N`$ hyperbolic pairs, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$, with $`z`$ the new index, and let $`T`$ be any $`M\times M`$ matrix over $`A`$. Order the three blocks of the full index set as $`(e_a)_{0\le a< r}`$, $`M`$, and $`(e_a^*)_{0\le a< r}`$. In these blocks let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md)
```math
J_T=\begin{pmatrix}0&0&I_r\\0&T&0\\I_r&0&0\end{pmatrix}.
```
Let $`U(J_T)`$ be the group of invertible matrices $`g`$ on this index set satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ denotes conjugate transpose. Let $`H_r`$ be the subgroup of $`U(J_T)`$ fixing every coordinate vector $`e_a`$ and $`e_a^*`$ for $`0\le a< r`$. For any matrix $`B`$ on the full index set, let the [frame Gram matrix](../definitions/grh_form_frame_gram.md) $`Z_T(B)`$ be the submatrix of $`J_TB`$ with both rows and columns taken in the frame $`(e_0,\ldots,e_{r-1},z)`$. Its indices are $`0,\ldots,r`$, with $`r`$ corresponding to $`z`$.

Let $`\sigma\in U(J_T)`$ and $`p:\mathbb N\to A^\times`$, and assume $`\sigma\in H_r`$. Write $`p_a`$ for the scalar underlying $`p(a)`$. Let $`w=w_{T,r}(p)`$ be the [Weyl element](../definitions/grh_weyl_elem.md), which sends $`e_a`$ to $`p_a e_a^*`$ and $`e_a^*`$ to $`\overline{p_a}^{-1}e_a`$ for $`0\le a< r`$, and fixes the coordinate vectors indexed by $`M`$. Then
```math
Z_T(w\sigma)
=\mathrm{diag}\bigl(p_0,\ldots,p_{r-1},\,Z_T(\sigma)_{r,r}\bigr).
```

## Proof

At cutoff $`r`$, the indices of floor less than $`r`$ are exactly the outer indices $`e_a,e_a^*`$, each of floor $`a< r`$. The hypothesis $`\sigma\in H_r`$ supplies the identity columns at these indices, and [identity entries in the low-floor columns and hyperbolic rows](grh_floor_group_apply.md) gives identity rows there as well. In particular the outer entries in the middle columns vanish, so $`\sigma=\mathrm{diag}(I_r,S,I_r)`$ with $`S=\sigma_{M,M}`$. The [full Weyl product formula](grh_coe_weyl_elem_mul.md) applies since $`\sigma\in H_r`$ and every $`p(a)`$ is a unit. It gives block rows $`(0,0,E)`$, $`(0,S,0)`$, $`(D,0,0)`$ for $`w\sigma`$, with $`D=\mathrm{diag}(p_a)`$ and $`E=\mathrm{diag}(\overline{p_a}^{-1})`$. Multiplying by $`J_T`$ on the left gives $`J_Tw\sigma=\mathrm{diag}(D,TS,E)`$. Restricting to the frame rows and columns gives $`\mathrm{diag}(p_0,\ldots,p_{r-1},(TS)_{z,z})`$, and $`(TS)_{z,z}=(J_T\sigma)_{z,z}=Z_T(\sigma)_{r,r}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L541-L543)

```lean
lemma frameGram_weylElem_mul : T.frameGram (weylElem 𝔰.ϱ p * σ).1 = diagonal (n :=
  Fin (𝔰.ϱ + 1)) (snoc (p · |>.1)
  (T.frameGram σ 𝔰.top 𝔰.top)) := by simp [↓coe_weylElem_mul hσ, ↓forall_fin_succ', eq_comm]
```
