---
type: lemma
title: "Common lifts are compatible with the Möbius twist, induction against one and a rank part"
status: draft
source:
  kind: note
depends_on: [grh_gap_lift_mul_mu, grh_lift_mul_2]
uses_definitions: [grh_hall, grh_lift_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.rankPart_mulMu_mul_constOne"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "328-333"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a $`k`$-algebra structure on $`k'`$, let $`R`$ be a commutative ring with an $`R`$-algebra structure on $`\mathbb C`$, and let $`F\in\mathrm{Hall}(k)`$ and $`F'\in\mathrm{Hall}(k')`$ be [functions on similarity classes](../definitions/grh_hall.md). Assume that $`F`$ [lifts](../definitions/grh_lift_2.md) to $`F'`$ over $`R`$. Then for every $`m\in\mathbb N`$, $`(-1)^mR_m\bigl((F\cdot\mu_k)*\mathbf 1_k\bigr)`$ lifts to $`(-1)^mR_m\bigl((F'\cdot\mu_{k'})*\mathbf 1_{k'}\bigr)`$ over $`R`$. Here $`F\cdot\mu`$ is pointwise multiplication by the Hall Möbius function, $`\mathbf 1`$ is the constant-one function, $`*`$ is the Hall induction product, and $`R_m`$ is the dimension-$`m`$ part.

## Proof

By [lifting of the product with the Möbius function](grh_gap_lift_mul_mu.md), $`F\cdot\mu_k`$ lifts to $`F'\cdot\mu_{k'}`$ over $`R`$. The constant function $`\mathbf 1_k`$ lifts to $`\mathbf 1_{k'}`$, since the trivial character descends to $`\mathbf 1`$ in every size. By [multiplicativity of lifts](grh_lift_mul_2.md), $`G=(F\cdot\mu_k)*\mathbf 1_k`$ lifts to $`G'=(F'\cdot\mu_{k'})*\mathbf 1_{k'}`$ over $`R`$, so a single element $`\Phi\in\mathrm{vchar}_R(H_m)`$ descends to both $`G`$ and $`G'`$ in size $`m`$. To see that $`R_m(G)`$ lifts to $`R_m(G')`$ over $`R`$, fix any $`n\in\mathbb N`$. By definition, descent in size $`n`$ evaluates the target Hall functions only at similarity classes $`[\gamma]`$ of invertible matrices $`\gamma\in\mathrm{GL}_n(k)`$ and $`\gamma\in\mathrm{GL}_n(k')`$; each such matrix represents an endomorphism of an $`n`$-dimensional vector space, so $`[\gamma]`$ has dimension $`n`$. Recall that $`R_m`$ keeps the value of a Hall function on classes of dimension $`m`$ and sends all classes of dimension different from $`m`$ to $`0`$. When $`n=m`$, we have $`R_m(G)([\gamma])=G([\gamma])`$ and $`R_m(G')([\gamma])=G'([\gamma])`$ on every tested class, so the same witness $`\Phi\in\mathrm{vchar}_R(H_m)`$ descends to both $`R_m(G)`$ and $`R_m(G')`$. When $`n\neq m`$, both $`R_m(G)([\gamma])`$ and $`R_m(G')([\gamma])`$ vanish on every tested class, so the zero virtual character $`0\in\mathrm{vchar}_R(H_n)`$ descends to both. Thus $`R_m(G)`$ lifts to $`R_m(G')`$ over $`R`$. For even $`m`$ this is the claim. For odd $`m`$, negate the descending virtual character $`\Psi\in\mathrm{vchar}_R(H_n)`$ in every size $`n`$: $`-\Psi`$ lies in $`\mathrm{vchar}_R(H_n)`$ because $`R`$ is a ring, and descent is linear in both the function and its target.

## Formalization

```lean
lemma Lift.rankPart_mulMu_mul_constOne [Finite k]
    {m} (h : Lift R F F') : Lift R ((-1 : ℂ) ^ m • rankPart m
  (F.mulMu * constOne)) ((-1 : ℂ) ^ m • rankPart m (F'.mulMu * constOne)) :=
```
