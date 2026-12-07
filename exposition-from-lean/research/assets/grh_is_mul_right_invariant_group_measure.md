---
type: lemma
title: "The group measure of a level is right invariant"
status: draft
source:
  kind: note
depends_on: [grh_stack_measure_mconv_dirac, grh_floor_group_zero]
uses_definitions: [grh_place_2, grh_level_2, grh_group_measure, grh_split_gram, grh_stack_measure, grh_desc_conv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.isMulRightInvariant_groupMeasure"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "188-189"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure space structure and a [place structure](../definitions/grh_place_2.md) $`P`$, let $`\mathfrak s`$ be a shape, let $`T`$ be a middle Gram matrix over $`A`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, with unitary group $`G`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) for $`(\iota,T,m)`$ with [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. Then $`\mathsf M`$ is right invariant: for every $`x\in G`$ the pushforward of $`\mathsf M`$ under $`y\mapsto yx`$ is $`\mathsf M`$.

## Proof

For $`x\in G`$ write $`R_x\colon G\to G`$, $`y\mapsto yx`$, and $`m\colon G\times G\to G`$, $`(y,z)\mapsto yz`$. Both maps are measurable because $`G`$ is a measurable group. Convolution is $`\mu*\nu=m_*(\mu\otimes\nu)`$, as in the [stack measure](../definitions/grh_stack_measure.md) definition. By the [group measure](../definitions/grh_group_measure.md) definition, $`\mathsf M=\mathsf m_{0,\varrho+2}`$ is the [descending convolution](../definitions/grh_desc_conv.md) of the factors $`\eta_b*\theta_b`$ for $`b=\varrho+1,\ldots,0`$. Fix $`x\in G`$.

**Claim 1.** For every measure $`\mu`$ on $`G`$, $`\mu*\delta_x=(R_x)_*\mu`$.

*Proof.* Let $`E\subseteq G`$ be measurable. Then $`m^{-1}(E)`$ is measurable in $`G\times G`$. The second factor $`\delta_x`$ is finite, hence s-finite, so the product-measure formula computes $`\mu\otimes\delta_x`$ by integrating the measures of the slices:
```math
(\mu*\delta_x)(E)=(\mu\otimes\delta_x)\bigl(m^{-1}(E)\bigr)=\int_G\delta_x\bigl(\{z\in G:yz\in E\}\bigr)\,d\mu(y).
```
The integrand is $`1`$ if $`yx\in E`$ and $`0`$ otherwise. In other words, it is the indicator function of the measurable set $`R_x^{-1}(E)`$. Hence $`(\mu*\delta_x)(E)=\mu(R_x^{-1}(E))=((R_x)_*\mu)(E)`$. Two measures that agree on every measurable set are equal. $`\square`$

**Claim 2.** $`x\in H_0`$, where $`H_l`$ is the subgroup of $`G`$ fixing every basis vector of floor strictly less than $`l`$.

*Proof.* [The zeroth floor subgroup is the whole unitary group](grh_floor_group_zero.md), so $`H_0=G\ni x`$. $`\square`$

**Conclusion.** Take $`l=0`$ and $`i=\varrho+2`$, so that $`l+i=\varrho+2`$, and take $`s=x`$, which lies in $`H_0`$ by Claim 2. The [right-translation invariance of the descending stack measure](grh_stack_measure_mconv_dirac.md) applies to the same ambient data ($`A`$ with its place structure $`P`$, the shape $`\mathfrak s`$, $`T`$ with $`J_T`$ Hermitian and invertible, and the level $`F`$). It gives
```math
\mathsf M*\delta_x=\mathsf m_{0,\varrho+2}*\delta_x=\mathsf m_{0,\varrho+2}=\mathsf M.
```
By Claim 1 with $`\mu=\mathsf M`$, we get $`(R_x)_*\mathsf M=\mathsf M*\delta_x=\mathsf M`$. Since $`x\in G`$ was arbitrary, $`\mathsf M`$ is right invariant. $`\blacksquare`$

## Formalization

```lean
instance isMulRightInvariant_groupMeasure : F.groupMeasure.IsMulRightInvariant
```
