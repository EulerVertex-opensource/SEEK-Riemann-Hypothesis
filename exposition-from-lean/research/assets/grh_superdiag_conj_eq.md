---
type: lemma
title: "Conjugation invariance of the Bessel-frame superdiagonal entry"
status: draft
source:
  kind: note
depends_on: [grh_conj_mem_unipotent_below, grh_floor_group_apply]
uses_definitions: [grh_bessel_frame, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "superdiag_conj_eq"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "158-162"
  statement_hash: "eb957ee86f6d"
  proof_hash: "766e802acd2e"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`U(J_T)`$ for the subgroup of invertible matrices preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ obtained from $`T`$ by adjoining $`\varrho`$ hyperbolic pairs. Index these pairs by $`0\le b<\varrho`$, with basis indices $`e_{b+1}`$ and $`e^*_{b+1}`$. The [floor](../definitions/grh_floor_of.md) function assigns floor $`b`$ to both indices of pair $`b`$, floor $`\varrho`$ to $`z`$, and floor $`\varrho+1`$ to each index in $`\kappa`$. Let $`(f_{\mathfrak s}(0),\ldots,f_{\mathfrak s}(\varrho))=(e_1,\ldots,e_\varrho,z)`$ denote the [Bessel frame](../definitions/grh_bessel_frame.md) indices.

For every $`l\in\mathbb N`$, every $`a\in\{0,\ldots,\varrho-1\}`$, and every $`g,s\in U(J_T)`$, if $`g\in\mathcal N_{< l}`$ and $`s\in H_{l+1}`$, then their underlying matrix entries satisfy

```math
(sgs^{-1})_{f_{\mathfrak s}(a),f_{\mathfrak s}(a+1)}=g_{f_{\mathfrak s}(a),f_{\mathfrak s}(a+1)}.
```

Here $`H_m`$ consists of the elements of $`U(J_T)`$ whose columns at indices of floor less than $`m`$ agree with the corresponding identity columns. The subgroup $`\mathcal N_{< l}`$ consists of the elements $`u\in U(J_T)`$ with $`u_{xy}=\delta_{xy}`$ whenever $`L_l(x)\ge L_l(y)`$. The modified level $`L_l(x)`$ is the original level of $`x`$ when its floor is less than $`l`$, and is $`\varrho`$ otherwise. The original levels of $`e_{b+1}`$, a middle index in $`\kappa\sqcup\{z\}`$, and $`e^*_{b+1}`$ are $`b`$, $`\varrho`$, and $`2\varrho-b`$, respectively.

## Proof

Let $`i=f_{\mathfrak s}(a)`$ and $`j=f_{\mathfrak s}(a+1)`$, of floors $`a`$ and $`a+1`$. If $`a< l`$, then row $`i`$ of $`s`$ is an identity row, because $`\mathrm{fl}(i)<\min(l+1,\varrho)`$ and $`s`$ preserves the form. Column $`j`$ of $`s^{-1}\in H_{l+1}`$ is an identity column, so $`(sgs^{-1})_{ij}=g_{ij}`$. If $`l\le a`$, then $`L_l(i)=L_l(j)=\varrho`$. Since $`s\in H_{l+1}\subseteq H_l`$ normalizes $`\mathcal N_{< l}`$, both $`g`$ and $`sgs^{-1}`$ lie in $`\mathcal N_{< l}`$, so both entries equal $`\delta_{ij}=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L158-L162)

```lean
lemma superdiag_conj_eq (hn : g ∈ unipotentBelow l) (hs : s ∈ GT (l + 1)) :
    (s * g * s⁻¹).1 (𝔰.besselFrame a.castSucc) (𝔰.besselFrame a.succ) =
  g.1 (𝔰.besselFrame a.castSucc) (𝔰.besselFrame a.succ) := by
  by_cases a < l; simp [floorGroup_apply (l := l + 1), floorOf_besselFrame, le_of_lt, *, -coe_inv,
    -InvMemClass.coe_inv]; grind [conj_mem_unipotentBelow (floorGroup_anti l.le_succ hs) hn]
```
