---
type: lemma
title: "Pairing a Hall product with a cuspidal function"
status: draft
source:
  kind: note
depends_on: [grh_rank_inner_mul_eq_sum_skew]
uses_definitions: [grh_fin_mean, grh_hall_is_cuspidal, grh_block_average, grh_hall_skew]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.rankInner_mul_of_isCuspidal"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "33-37"
  statement_hash: "207044385913"
  proof_hash: "2dd359d7991d"
---

## Statement

Let $`k`$ be a finite field, let $`F,H,c`$ be complex-valued functions on the similarity classes of square matrices over $`k`$ of all sizes, and let $`d\in\mathbb N`$. Assume that $`c`$ is cuspidal and that $`d\ne 0`$. Then
```math
\langle c,F*H\rangle_d
=\langle c,F\rangle_d\langle\mathbf 1,H\rangle_0
 +\langle\mathbf 1,F\rangle_0\langle c,H\rangle_d.
```
Here $`\langle A,B\rangle_n`$ is the rank-$`n`$ pairing, the average of $`\overline{A([g])}B([g])`$ over $`g\in\mathrm{GL}_n(k)`$, where $`[g]`$ denotes the similarity class of $`g`$. The group $`\mathrm{GL}_0(k)`$ consists of the unique automorphism of the zero vector space, and $`\mathbf 1`$ is the constant function with value $`1`$ in every size. The Hall product $`(F*H)([g])`$ is the sum of $`F([g|_W])H([\bar g_{V/W}])`$ over all $`g`$-stable subspaces $`W`$ of the space $`V`$ on which $`g`$ acts, with $`g|_W`$ the restriction and $`\bar g_{V/W}`$ the induced endomorphism. [Cuspidality](../definitions/grh_hall_is_cuspidal.md) means that for every pair of positive-dimensional similarity classes $`a,b`$, the average of $`c`$ on block upper triangular matrices with diagonal blocks representing $`a,b`$, over all choices of the upper-right block, is zero.

## Proof

Write $`z`$ for the unique similarity class in dimension zero and $`\mathrm{Av}c(a,b)`$ for the [block average](../definitions/grh_block_average.md) of $`c`$ at $`a,b`$. If either diagonal block is zero-dimensional, the vector space of off-diagonal maps consists of the zero map alone. The resulting endomorphism is identified with the other diagonal block by the canonical isomorphism that removes the zero summand. Thus $`\mathrm{Av}c(a,z)=c(a)`$ and $`\mathrm{Av}c(z,b)=c(b)`$.

For $`j\in\mathbb N`$, write $`S_j=H^{\perp}_jc`$ for the rank-$`j`$ [skew](../definitions/grh_hall_skew.md) of $`c`$ by $`H`$. By definition,
```math
S_j(a)=\frac{1}{|\mathrm{GL}_j(k)|}\sum_{h\in\mathrm{GL}_j(k)}\overline{H([h])}\,\mathrm{Av}c(a,[h]).
```
[Frobenius reciprocity for the Hall induction product](grh_rank_inner_mul_eq_sum_skew.md) gives
```math
\langle F*H,c\rangle_d
=\sum_{\substack{i,j\in\mathbb N\\i+j=d}}\langle F,S_j\rangle_i.
```
If $`i,j>0`$, then for every $`g\in\mathrm{GL}_i(k)`$ and $`h\in\mathrm{GL}_j(k)`$ the classes $`[g]`$ and $`[h]`$ have dimensions $`i`$ and $`j`$, respectively, by the dimension of the similarity class of an endomorphism. Cuspidality makes $`\mathrm{Av}c([g],[h])=0`$. Hence $`S_j([g])=0`$ for every such $`g`$, and $`\langle F,S_j\rangle_i=0`$. Since $`d\ne0`$, the pairs $`(d,0)`$ and $`(0,d)`$ are distinct and are the only pairs with a zero coordinate.

At $`(d,0)`$ the average defining $`S_0`$ has a single term, so $`S_0(a)=\overline{H(z)}c(a)`$. Pulling the constant out of the finite average yields $`\langle F,S_0\rangle_d=\overline{H(z)}\langle F,c\rangle_d`$. At $`(0,d)`$, the formula $`\mathrm{Av}c(z,[h])=c([h])`$ gives $`S_d(z)=\langle H,c\rangle_d`$. The rank-zero pairing therefore gives $`\langle F,S_d\rangle_0=\overline{F(z)}\langle H,c\rangle_d`$. Consequently,
```math
\langle F*H,c\rangle_d
=\overline{H(z)}\langle F,c\rangle_d+\overline{F(z)}\langle H,c\rangle_d.
```
Complex conjugation commutes with finite means. Since conjugating $`\overline{A([g])}B([g])`$ gives $`\overline{B([g])}A([g])`$, one has $`\overline{\langle A,B\rangle_d}=\langle B,A\rangle_d`$. Conjugating the last displayed identity and using $`\langle\mathbf 1,H\rangle_0=H(z)`$ and $`\langle\mathbf 1,F\rangle_0=F(z)`$ gives the claimed formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L33-L37)

```lean
lemma Hall.rankInner_mul_of_isCuspidal : rankInner d c (F * H) =
  rankInner d c F * rankInner 0 constOne H + rankInner 0 constOne F * rankInner d c H := by
  have := star_inj.2 (rankInner_mul_eq_sum_skew d c F H)
  rw [Finset.sum_eq_add (d, 0) (0, d)] at this <;> simp_all [← finMean_conj, mul_comm]
  simp [finMean, Finset.sum_mul, field, mul_assoc]; aesop
```
