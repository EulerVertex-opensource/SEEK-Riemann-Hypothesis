---
type: lemma
title: "Common lifts are compatible with multiplication by the Hall Möbius function"
status: draft
source:
  kind: note
depends_on: [grh_lift_mul_2]
uses_definitions: [grh_hall, grh_lift_2, grh_moebius, grh_descends_to]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.mulMu"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "321-326"
---

## Statement

Let $`k`$ and $`k'`$ be finite fields with a specified $`k`$-algebra structure on $`k'`$, and let $`R`$ be a commutative ring with a specified $`R`$-algebra structure on $`\mathbb C`$. Let $`F\in\mathrm{Hall}(k)`$ and $`F'\in\mathrm{Hall}(k')`$ be [complex functions on similarity classes](../definitions/grh_hall.md), and write $`F\cdot\mu`$ for the pointwise product with the [Hall Möbius function](../definitions/grh_moebius.md), and likewise $`F'\cdot\mu`$ over $`k'`$. If $`F`$ [lifts](../definitions/grh_lift_2.md) to $`F'`$ over $`R`$, then $`F\cdot\mu`$ lifts to $`F'\cdot\mu`$ over $`R`$.

## Proof

Three routine facts follow from the definition of [descent](../definitions/grh_descends_to.md), which in size $`m`$ only involves the values of a Hall function on classes of dimension $`m`$. If $`\Phi`$ and $`\Psi`$ descend to $`X`$ and $`Y`$, then $`a\Phi+b\Psi`$ descends to $`aX+bY`$ for $`a,b\in R`$, and the pointwise product $`\Phi\Psi`$ descends to the pointwise product $`XY`$. Since $`R`$ is a ring, $`\mathrm{vchar}_R`$ is closed under these operations, so lifts over $`R`$ are closed under $`R`$-linear combinations and pointwise products. The trivial character descends to $`\mathbf 1`$ in every size, so $`\mathbf 1_k`$ lifts to $`\mathbf 1_{k'}`$; and the Hall unit $`1`$ lifts to $`1`$, using the trivial character in size $`0`$ and the zero function in positive size.

Fix $`m\in\mathbb N`$ and put $`P=\sum_{i=0}^m(1-\mathbf 1)^i`$, Hall powers in $`\mathrm{Hall}(k)`$, and $`P'`$ the same expression over $`k'`$. By the facts above and [multiplicativity of lifts](grh_lift_mul_2.md), $`P`$ lifts to $`P'`$ over $`R`$. The function $`1-\mathbf 1`$ vanishes on the class of dimension $`0`$, and a Hall product of functions vanishing below dimensions $`a`$ and $`b`$ vanishes below dimension $`a+b`$; so $`(1-\mathbf 1)^{m+1}`$ vanishes on classes of dimension at most $`m`$. Since $`\mu*\mathbf 1=1`$ by the defining identity of the Möbius function and $`\mathbf 1\,P=1-(1-\mathbf 1)^{m+1}`$,
```math
P=\mu-\mu\,(1-\mathbf 1)^{m+1},
```
which agrees with $`\mu`$ on classes of dimension $`m`$; the same holds over $`k'`$.

Now let $`\Phi\in\mathrm{vchar}_R(H_m)`$ descend to $`F`$ and $`F'`$, and let $`\Psi\in\mathrm{vchar}_R(H_m)`$ descend to $`P`$ and $`P'`$. Then $`\Phi\Psi\in\mathrm{vchar}_R(H_m)`$ descends to the pointwise products $`F\cdot P`$ and $`F'\cdot P'`$, which agree on classes of dimension $`m`$ with $`F\cdot\mu`$ and $`F'\cdot\mu`$. As $`m`$ was arbitrary, $`F\cdot\mu`$ [lifts to](../definitions/grh_lift_2.md) $`F'\cdot\mu`$ over $`R`$.

## Formalization

```lean
lemma Lift.mulMu [Finite k]
    (h : Lift R F F') : Lift R F.mulMu F'.mulMu :=
```
