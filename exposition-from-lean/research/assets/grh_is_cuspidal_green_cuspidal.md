---
type: lemma
title: "Cuspidality of the Green class function"
status: draft
source:
  kind: note
depends_on: [grh_block_average_mul, grh_gap_block_average_mul_mu]
uses_definitions: [grh_hall_green_cuspidal, grh_block_average, grh_brauer_lift, grh_moebius, grh_hall_is_cuspidal]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Hall.isCuspidal_greenCuspidal"
  module: "Lib.LocalGL.Green.CuspidalFunction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalFunction.lean"
  lines: "107-109"
  statement_hash: "3e6f5d0fb144"
  proof_hash: "af9ef70a0f59"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, and let $`\eta:K\to\mathbb C`$ be any function. On similarity classes of endomorphisms of finite-dimensional $`k`$-vector spaces, let $`\beta_\eta`$ (the [Brauer lift](../definitions/grh_brauer_lift.md)) send each class to the sum of $`\eta`$ over the roots in $`K`$ of its characteristic polynomial, counted with multiplicity. Let $`\mathbf 1`$ be the constant class function with value $`1`$, let $`\mu`$ be its inverse for the Hall induction product $`*`$ (the [Hall Möbius function](../definitions/grh_moebius.md)), and let $`C_\eta=(\beta_\eta\cdot\mu)*\mathbf 1`$ be [Green's cuspidal class function](../definitions/grh_hall_green_cuspidal.md), where $`\cdot`$ denotes pointwise multiplication.

Then $`C_\eta`$ is [cuspidal](../definitions/grh_hall_is_cuspidal.md). For every pair of similarity classes of positive dimension, with representatives $`a\in\mathrm{End}_k(V)`$ and $`b\in\mathrm{End}_k(W)`$, the uniform average of $`C_\eta`$ on the similarity classes of the endomorphisms $`(w,v)\mapsto(bw,xw+av)`$ over all $`x\in\mathrm{Hom}_k(W,V)`$ is zero.

## Proof

Write $`[g]`$ for the similarity class of $`g`$ and $`\mathrm{Av}F(c,d)`$ for the [block average](../definitions/grh_block_average.md) of $`F`$ at the classes $`c,d`$. Fix positive-dimensional classes $`[a]`$ and $`[b]`$. By the similarity class of a chosen representative we can take the chosen representatives of those classes, and block averages can be computed from arbitrary representatives. All averaging sets are finite and contain the zero map. In particular, $`\mathrm{Av}\mathbf 1(c,d)=1`$ for every pair of classes, as the average of a constant.

Put $`B=\beta_\eta\cdot\mu`$. The [Mackey formula for block averaging of a Hall product](grh_block_average_mul.md) gives
```math
\mathrm{Av}C_\eta([a],[b])
=\sum_{A\text{ stable under }a}
  \bigl(\mathrm{Av}B([a|_A],-) * \mathrm{Av}\mathbf 1([\bar a_{V/A}],-)\bigr)([b]),
```
where $`a|_A`$ is the restriction of $`a`$ to $`A`$ and $`\bar a_{V/A}`$ is the endomorphism induced by $`a`$ on $`V/A`$. For each $`A`$, the second factor in this Hall product is the constant function $`\mathbf 1`$. Evaluating the first factor on the restrictions of $`b`$ to its stable subspaces, as in the expression of the Hall product as a sum over invariant subspaces, therefore gives
```math
\mathrm{Av}C_\eta([a],[b])
=\sum_{A\text{ stable under }a}\sum_{D\text{ stable under }b}
  \mathrm{Av}B([a|_A],[b|_D]).
```

For classes $`c=[u]`$ and $`d=[v]`$, [the block average](grh_gap_block_average_mul_mu.md) of $`B`$ is $`\mathrm{Av}B(c,d)=\mu(c)\mu(d)\beta_\eta([v\oplus u])`$. The characteristic polynomial of $`v\oplus u`$ is the product of the two characteristic polynomials. After mapping to $`K[X]`$, both factors are still monic, so the multiplicity of each root in $`K`$ in the product is the sum of its multiplicities in the factors. Thus $`\beta_\eta([v\oplus u])=\beta_\eta(c)+\beta_\eta(d)`$. This also applies to a zero-dimensional summand, whose characteristic polynomial is $`1`$.

Writing $`c_A=[a|_A]`$ and $`d_D=[b|_D]`$, we can now distribute and factor the finite sums to obtain
```math
\begin{aligned}
\mathrm{Av}C_\eta([a],[b])
={}&\left(\sum_A\mu(c_A)\beta_\eta(c_A)\right)
     \left(\sum_D\mu(d_D)\right)\\
 &+\left(\sum_A\mu(c_A)\right)
     \left(\sum_D\mu(d_D)\beta_\eta(d_D)\right).
\end{aligned}
```
By the sum of Hall Möbius values over invariant subspaces, the sums $`\sum_A\mu(c_A)`$ and $`\sum_D\mu(d_D)`$ are the values of the Hall multiplicative unit on $`[a]`$ and $`[b]`$, respectively. This unit is the dimension-zero part $`[\mathbf 1]_0`$ of $`\mathbf 1`$, which vanishes in every positive dimension. Both products therefore vanish, proving the required block-average identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalFunction.lean#L107-L109)

```lean
lemma isCuspidal_greenCuspidal : (greenCuspidal k η).IsCuspidal := fun a b _ _ ↦
  simClassOf_out a ▸ simClassOf_out b ▸ (blockAverage_mul ..).trans (by simp_all
  [blockAverage, -simClassOf_out, charpoly_prodMap, mul_add, ← mul_sum, ← sum_mul, mul_assoc])
```
