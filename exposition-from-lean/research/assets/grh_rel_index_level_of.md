---
type: lemma
title: "Index of a congruence subgroup defined by simultaneous reduction"
status: draft
source:
  kind: note
depends_on: [grh_reduce_family_at_split]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_level_of_2, grh_kf, grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "relIndex_levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "159-160"
  statement_hash: "294d87554f7c"
  proof_hash: "f76ead8743ca"
---

## Statement

Let $`n`$ be a finite matrix index set, let $`\iota`$ be an index set, and let $`E`$ be a CM number field. Let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family of finite places of $`E`$, and let $`H`$ be any subgroup of $`P=\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$, where $`k_v`$ is the residue field of the ring of integers of the completion $`E_v`$. Assume that $`\iota`$ is finite, that $`\mathbf w`$ is injective, and that $`\overline{w_i}\ne w_j`$ for every $`i,j\in\iota`$, where the bar denotes the involution on finite places induced by complex conjugation on $`E`$.

Let $`\mathbb A_{E,f}`$ be the ring of finite adeles and let $`\widehat{\mathcal O}_E`$ be its subring of adeles integral at every finite place. Write $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f})\mid g^*g=1\}`$, where $`g^*`$ is conjugate transpose for the induced involution on the finite adeles, and put $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). Let $`\mathrm{red}_{\mathbf w}\colon K_0\to P`$ be the simultaneous reduction, given by reduction at each $`w_i`$. Let $`L=K(\mathbf w,H)`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) of $`G_f`$ consisting of the elements $`k\in K_0`$ with $`\mathrm{red}_{\mathbf w}(k)\in H`$. Then

```math
[K_0:L]=[P:H].
```

The left side is the relative index of $`L`$ in $`K_0`$, that is, the index of $`L\cap K_0`$ in $`K_0`$. Both indices count left cosets when their set is finite and are $`0`$ by convention when it is infinite.

## Proof

Fix $`i\in\iota`$, write $`\mathcal O_{w_i}`$ for the valuation ring of $`E_{w_i}`$, and let $`K_{w_i}\le\mathrm{GL}_n(E_{w_i})`$ be the [integral general linear subgroup](../definitions/grh_kw.md) at $`w_i`$, the image of $`\mathrm{GL}_n(\mathcal O_{w_i})`$ in $`\mathrm{GL}_n(E_{w_i})`$. Given any $`A\in\mathrm{GL}_n(k_{w_i})`$, lifting its entries along the surjective residue map $`\mathcal O_{w_i}\to k_{w_i}`$ produces an $`n\times n`$ matrix over $`\mathcal O_{w_i}`$ whose determinant maps to $`\det(A)\in k_{w_i}^\times`$ and is therefore a unit in the local ring $`\mathcal O_{w_i}`$; hence local reduction $`\mathrm{red}_{w_i}\colon K_{w_i}\to\mathrm{GL}_n(k_{w_i})`$ is surjective, so $`A=\mathrm{red}_{w_i}(k)`$ for some $`k\in K_{w_i}`$. Because $`n`$ is finite, $`\mathbf w`$ is injective, and $`\overline{w_a}\ne w_b`$ for every $`a,b\in\iota`$, the [reduction of a split-place insertion along a family of finite places](grh_reduce_family_at_split.md) applies to $`k`$ and gives an element $`\iota_{w_i}(k)\in K_0`$ whose image under $`\mathrm{red}_{\mathbf w}`$ is $`A`$ in the $`i`$-th factor and $`1`$ in every other factor. As $`\iota`$ is finite and $`\mathrm{red}_{\mathbf w}`$ is a group homomorphism, taking products of such single-factor elements shows that $`\mathrm{red}_{\mathbf w}\colon K_0\to P`$ is surjective, and since $`L\cap K_0=\mathrm{red}_{\mathbf w}^{-1}(H)`$, it induces a bijection $`K_0/(L\cap K_0)\to P/H`$, giving $`[K_0:L]=[P:H]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L159-L160)

```lean
/-- Known result: Congruence subgroups and level structures of adelic groups. -/
lemma relIndex_levelOf : (levelOf w H).relIndex (Kf ..) = H.index := (congrArg _ (comap_map_eq_self
  (by simp))).trans (H.index_comap_of_surjective (exists_reduceFamily_eq · |>.imp (by simp)))
```
