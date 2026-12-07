---
type: lemma
title: "The self-norm at a floor is at most the self-norm at floor zero"
status: draft
source:
  kind: note
depends_on: [grh_self_norm_eq_add_succ]
uses_definitions: [grh_place_2, grh_shape_2, grh_shape_n, grh_split_gram, grh_level_2, grh_is_pairing_kernel, grh_self_norm, grh_weighted_square, grh_desc_conv, grh_floor_measure]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.selfNorm_le_selfNorm_zero"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "97-98"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md) with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. Let $`x\in G`$ and $`l\in\mathbb N`$ with $`l\le n`$. Then the [self-norms](../definitions/grh_self_norm.md) satisfy

```math
\mathsf Z_l(k;x)\le\mathsf Z_0(k;x)
```

in $`[0,\infty]`$.

## Proof

All quantities below lie in $`[0,\infty]`$. We prove by induction on $`l\in\mathbb N`$ the claim: if $`l\le n`$, then $`\mathsf Z_l(k;x)\le\mathsf Z_0(k;x)`$.

**Base case $`l=0`$.** Both sides are equal.

**Induction step.** Let $`l\in\mathbb N`$. Assume the claim for $`l`$, and assume $`l+1\le n`$. Since $`n=\varrho+1`$, we get $`l\le\varrho`$, and in particular $`l\le n`$. The function $`k`$ is a pairing kernel for $`(j,d)`$ and $`l\le\varrho`$, so [the one-floor splitting of the self-norm](grh_self_norm_eq_add_succ.md) gives

```math
\mathsf Z_l(k;x)=\int_G^-\mathsf A_l(k,x;g)\,d\nu_{0,l+1}(g)+\mathsf Z_{l+1}(k;x).
```

In $`[0,\infty]`$, $`b\le a+b`$ for all $`a,b`$. Taking $`a`$ to be the lower integral of the weighted square, which lies in $`[0,\infty]`$, gives $`\mathsf Z_{l+1}(k;x)\le\mathsf Z_l(k;x)`$. Since $`l\le n`$, the induction hypothesis gives $`\mathsf Z_l(k;x)\le\mathsf Z_0(k;x)`$. By transitivity, $`\mathsf Z_{l+1}(k;x)\le\mathsf Z_0(k;x)`$. This proves the claim for $`l+1`$.

Applying the claim to the given $`l\le n`$ proves the statement. $`\square`$

## Formalization

```lean
lemma selfNorm_le_selfNorm_zero (hl : l ≤ 𝔰.n) : F.selfNorm l k x ≤ F.selfNorm 0 k x :=
```
