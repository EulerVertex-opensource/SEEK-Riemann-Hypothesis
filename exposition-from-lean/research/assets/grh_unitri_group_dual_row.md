---
type: lemma
title: "Row of an element of Q_j at e*_a agrees with the identity row outside the columns e*_b, b<a"
status: draft
source:
  kind: note
depends_on: [grh_mem_unitri_group]
uses_definitions: [grh_e_star, grh_bessel_index, grh_shape_2, grh_split_gram, grh_fi_level, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unitriGroup_dual_row"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "235-238"
  statement_hash: "d74441d08a5b"
  proof_hash: "3cfb5721f6ac"
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a [shape](../definitions/grh_shape_2.md), and put $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$, the middle index set. Let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$. Let $`I_{\mathrm{Bessel}}=\{0,\dots,\varrho-1\}\sqcup I_{\mathrm{mid}}\sqcup\{0,\dots,\varrho-1\}`$ be the [Bessel index set](../definitions/grh_bessel_index.md), let $`J_T`$ be the $`I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}`$ [split Gram matrix](../definitions/grh_split_gram.md), and let $`G=U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^{\mathrm H}J_Tg=J_T\}`$, where $`g^{\mathrm H}`$ is the conjugate transpose. Write $`e_b`$ for the index $`b`$ of the first block and $`e_b^*`$ for the [index](../definitions/grh_e_star.md) $`b`$ of the last block. For $`j\in\mathbb N`$, let $`Q_j`$ be the subgroup of the $`g\in G`$ with $`g_{ik}=\delta_{ik}`$ whenever $`\mathrm{lev}(k)\le\mathrm{lev}(i)`$ and ($`\max\{\mathrm{fl}(k),\mathrm{lev}(k)\}< j`$ or $`\varrho+1< j`$). Here the [level](../definitions/grh_fi_level.md) is $`\mathrm{lev}(e_i)=i`$, $`\mathrm{lev}(m)=\varrho`$ for $`m\in I_{\mathrm{mid}}`$, $`\mathrm{lev}(e_i^*)=2\varrho-i`$, and the [floor](../definitions/grh_floor_of.md) satisfies $`\mathrm{fl}(e_a)=\mathrm{fl}(e_a^*)=a`$.

Let $`j\in\mathbb N`$, $`s\in Q_j`$, and $`a\in\{0,\dots,\varrho-1\}`$ with $`a< j`$. Then for every $`k\in I_{\mathrm{Bessel}}`$ such that $`k\ne e_b^*`$ for all $`b< a`$, we have $`s(e_a^*,k)=\delta_{e_a^*,k}`$, the corresponding entry of the identity matrix.

## Proof

Since $`s^{-1}\in Q_j`$ and $`e_a`$ has floor and level $`a< j`$, column $`e_a`$ of $`s^{-1}`$ agrees with the identity in every row of level at least $`a`$; the other rows are the $`e_b`$ with $`b< a`$. The relation $`J_Ts=(s^{-1})^{\mathrm H}J_T`$ at the entry $`(e_a,k)`$ gives $`s(e_a^*,k)=\delta_{e_a^*,k}+\sum_{b< a}\overline{s^{-1}(e_b,e_a)}\,J_T(e_b,k)`$. Here $`J_T(e_b,k)=0`$ unless $`k=e_b^*`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L235-L238)

```lean
/-- For s in Q_j and a < j (hyperbolic pairs indexed from 0), the row of s at e*_a equals that
of the identity matrix in every column other than those of the e*_b with b < a. -/
lemma unitriGroup_dual_row (hs : s ∈ unitriGroup j) (ha : a < j) k : (∀ b < a, k ≠ eStar b) →
    s.1 (eStar a) k = (1 : Matrix 𝔰.BesselIndex ..) (eStar a) k := by
  obtain _ := (mem_unitriGroup.1 (inv_mem hs) · (inl a)), congr($(U.form_mul_inv_eq s⁻¹) (inl a))
  simp_all [sum_sum_type]; grind [star_zero, star_one]
```
