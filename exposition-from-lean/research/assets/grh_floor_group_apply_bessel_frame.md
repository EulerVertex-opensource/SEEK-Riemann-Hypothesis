---
type: lemma
title: "Coordinates of a Bessel frame vector under the floor subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_floor_group]
uses_definitions: [grh_bessel_frame, grh_floor_of, grh_split_gram, grh_fi_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorGroup_apply_besselFrame"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "188-191"
  statement_hash: "e09d8faa3ebb"
  proof_hash: "c91c4a1b3f21"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. The middle index set is $`\kappa\sqcup\{z\}`$, and the full Bessel index set $`I`$ has the additional indices $`e_a,e_a^*`$ for $`1\le a\le\varrho`$. Let $`T`$ be any matrix over $`A`$ indexed by the middle set. Write $`J_T`$ for its [split Gram matrix](../definitions/grh_split_gram.md), with middle block $`T`$ and hyperbolic identity pairings between $`e_a`$ and $`e_a^*`$. Let $`U(J_T)`$ be the group of invertible matrices $`g`$ on $`I`$ satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose.

The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ of $`e_a`$ or $`e_a^*`$ is $`a-1`$, the floor of $`z`$ is $`\varrho`$, and the floor of a $`\kappa`$-index is $`n`$. The [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ is $`a-1`$ on $`e_a`$, $`2\varrho-(a-1)`$ on $`e_a^*`$, and $`\varrho`$ on the middle set. For $`\ell\in\mathbb N`$, let $`H_\ell`$ be the subgroup of $`U(J_T)`$ whose entries in every column $`j`$ with $`\mathrm{fl}(j)<\ell`$ agree with the identity. Let $`Q_\ell`$ be the subgroup of $`U(J_T)`$ whose entries $`(i,j)`$ agree with the identity whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and either $`\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}<\ell`$ or $`n<\ell`$. Write $`(f_{\mathfrak s}(0),\ldots,f_{\mathfrak s}(\varrho))=(e_1,\ldots,e_\varrho,z)`$ for the [Bessel frame](../definitions/grh_bessel_frame.md) of basis indices.

For all $`s,\sigma\in U(J_T)`$ and $`b\in\{0,\ldots,n-1\}`$, assume $`\sigma\in H_b`$ and $`s\in Q_{b+1}`$. Then for every $`i\in I`$,

```math
\sigma_{i,f_{\mathfrak s}(b)}=\begin{cases}
0,&\mathrm{fl}(i)< b,\\
(\sigma s)_{i,f_{\mathfrak s}(b)},&\mathrm{fl}(i)\ge b.
\end{cases}
```

## Proof

Let $`c=f_{\mathfrak s}(b)`$, which has floor and level $`b`$. If $`\mathrm{fl}(i)< b`$, the opposite index $`i'`$ also has floor below $`b`$, so $`\sigma`$ fixes $`u_{i'}`$, the coordinate vector at that index, and preservation of the form gives $`\sigma_{ic}=(J_T\sigma)_{i',c}=(J_T)_{i',c}=\delta_{ic}=0`$. If $`\mathrm{fl}(i)\ge b`$, expand $`(\sigma s)_{ic}=\sum_j\sigma_{ij}s_{jc}`$. The terms with $`\mathrm{fl}(j)< b`$ vanish because column $`j`$ of $`\sigma`$ is an identity column and $`i\ne j`$. For $`\mathrm{fl}(j)\ge b`$ we have $`\mathrm{lev}(j)\ge b`$, so $`s_{jc}=\delta_{jc}`$ by the entry condition of $`Q_{b+1}`$, and the sum is $`\sigma_{ic}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L188-L191)

```lean
/-- For 0 ≤ b ≤ ϱ, σ in H_b and s in Q_{b+1}, the vector σf_{b+1} has coordinate zero at e_a and
e*_a for a ≤ b, and the coordinate of σs f_{b+1} at every other basis vector. -/
lemma floorGroup_apply_besselFrame (h : σ ∈ GT b) (k : s ∈ unitriGroup (b + 1)) i :
  σ.1 i (𝔰.besselFrame b) = ite (floorOf i < b) 0 ((σ * s).1 i (𝔰.besselFrame
  b)) := by split; grind; exact congrFun₂ (mul_one σ.1.1) .. ▸ sum_congr _ _ fun j ↦ by
                             by_cases floorOf j < b; simp [mem_floorGroup.1 h, *]; all_goals grind
```
