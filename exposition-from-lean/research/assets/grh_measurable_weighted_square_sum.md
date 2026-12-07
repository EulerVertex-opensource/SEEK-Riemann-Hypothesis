---
type: lemma
title: "The weighted square sum of a pairing kernel is jointly measurable"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2, grh_level_2, grh_is_pairing_kernel, grh_weighted_square_sum, grh_split_gram, grh_weighted_square, grh_floor_weight, grh_floor_measure, grh_upper_measure, grh_upper_pairing, grh_shape_n, grh_floor_values, grh_volume_exponent, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.measurable_weightedSquareSum"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "63-64"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s`$ a shape with $`\varrho`$ hyperbolic pairs. Let $`T`$ be a square matrix over $`A`$ indexed by the middle index set of $`\mathfrak s`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, write $`G`$ for the unitary group of $`J_T`$, and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md). Let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. Then for every $`l\in\mathbb N`$ the map

```math
G\times G\to[0,\infty],\qquad (x,g)\longmapsto\mathsf b_l(k,x;g)
```

is measurable for the product $`\sigma`$-algebra, where $`\mathsf b_l(k,x;g)`$ is the [weighted square sum](../definitions/grh_weighted_square_sum.md) of $`F`$ for the kernel $`k`$ and the position $`x`$, evaluated at $`g`$.

## Proof

We follow the Lean proof, a downward induction along the recursion that defines $`\mathsf b_l`$. Put $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Write $`\theta_l`$ for the [floor measures](../definitions/grh_floor_measure.md) of $`F`$, $`\theta_{\ge r}`$ for the [upper measures](../definitions/grh_upper_measure.md), $`\mathrm{av}_{\ge r}k`$ for the [averaged kernel](../definitions/grh_upper_pairing.md), and $`\wp_l`$ for the [floor weight](../definitions/grh_floor_weight.md). We write $`\mathsf A_l(x;h)=\wp_l(h,hx)\,|(\mathrm{av}_{\ge l+1}k)(h,hx)|^2`$ for the [weighted square](../definitions/grh_weighted_square.md) at the position $`x`$. By the [definition of the weighted square sum](../definitions/grh_weighted_square_sum.md), for all $`x,g\in G`$,

```math
\mathsf b_l(k,x;g)=\int_G^-\bigl(\mathsf A_l(x;\sigma g)+\mathsf b_{l+1}(k,x;\sigma g)\bigr)\,d\theta_l(\sigma)\quad(l< n),\qquad \mathsf b_l(k,x;g)=0\quad(l\ge n).
```

**Step 0 (standing measure-theoretic facts).**

(a) *Multiplication on $`G`$ is measurable.* The place structure makes $`A`$ a Polish topological ring with its Borel $`\sigma`$-algebra. So the matrix ring over $`A`$ on the finite index set of $`\mathfrak s`$ is Polish. The invertible matrices, with the units topology, embed into the product of two copies of this matrix ring, and $`G`$ carries the subspace topology. Hence $`G`$ is a second-countable topological group with its Borel $`\sigma`$-algebra. For second-countable spaces the Borel $`\sigma`$-algebra of $`G\times G`$ equals the product $`\sigma`$-algebra. Multiplication $`G\times G\to G`$ is continuous, hence measurable for the product $`\sigma`$-algebra. Consequently, maps such as $`(x,h)\mapsto(h,hx)`$ and $`((x,g),\sigma)\mapsto(x,\sigma g)`$ are measurable.

(b) *s-finiteness.* Every floor measure $`\theta_l`$ is s-finite. For $`l=\varrho`$ and $`l=n`$ it is one of the measures $`\theta,\mu_H`$ of the [level](../definitions/grh_level_2.md), which are s-finite by definition. For $`l>n`$ it is a Dirac mass. For $`l<\varrho`$ it is a convolution of the Weyl law and the Heisenberg measure. Both are pushforwards of measures with densities with respect to Haar measures on second-countable locally compact groups, and such measures are s-finite. Pushforwards, products and convolutions (pushforwards of products) of s-finite measures are s-finite. By the same closure properties every upper measure $`\theta_{\ge r}`$, an iterated convolution of floor measures, is s-finite.

(c) *Two standard facts on parametric integrals* (Mathlib `MeasureTheory.StronglyMeasurable.integral_prod_right` and `Measurable.lintegral_prod_right'`). Let $`\nu`$ be an s-finite measure on a measurable space $`Y`$ and $`X`$ a measurable space.
 - (c1) If $`f\colon X\times Y\to\mathbb C`$ is measurable, then $`u\mapsto\int_Y f(u,v)\,d\nu(v)`$ is measurable. Here the Bochner integral is taken with value $`0`$ when the integrand is not integrable. A measurable map into the second-countable space $`\mathbb C`$ is strongly measurable, which is the hypothesis of the cited theorem.
 - (c2) If $`f\colon X\times Y\to[0,\infty]`$ is measurable, then $`u\mapsto\int_Y f(u,v)\,d\nu(v)`$ is measurable. For a measurable integrand the lower integral $`\int^-`$ is the Lebesgue integral.

**Step 1 (the averaged kernel is jointly measurable).** Let $`r\in\mathbb N`$. Since $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$, condition 1 says $`k\colon G\times G\to\mathbb C`$ is jointly measurable. By Step 0(a) the map $`((g,y),\sigma)\mapsto(\sigma g,\sigma y)`$ is measurable, so $`((g,y),\sigma)\mapsto k(\sigma g,\sigma y)`$ is measurable on $`(G\times G)\times G`$. The measure $`\theta_{\ge r}`$ is s-finite by Step 0(b). So Step 0(c1) shows that

```math
(g,y)\longmapsto(\mathrm{av}_{\ge r}k)(g,y)=\int_G k(\sigma g,\sigma y)\,d\theta_{\ge r}(\sigma)
```

is measurable on $`G\times G`$. This is the only place where the pairing-kernel hypothesis is used.

**Claim A (the floor weight is jointly measurable).** For every $`l\in\mathbb N`$ the map $`G\times G\to[0,\infty]`$, $`(u,v)\mapsto\wp_l(u,uv)`$, is measurable for the product $`\sigma`$-algebra.

*Proof of Claim A.* Write $`\mathcal B`$ for the open neighbourhood of $`0`$ in $`A^I`$ and $`g_F`$ for the self-adjoint unit of the level $`F`$, $`s_F`$ for the [volume exponent](../definitions/grh_volume_exponent.md), and $`e_a^*`$ for the [index](../definitions/grh_e_star.md) of $`a`$ in the last block. By the [definition of the floor weight](../definitions/grh_floor_weight.md),

```math
\wp_l(u,uv)=\prod_{\substack{a\in\{0,\dots,\varrho-1\}\\a< l}}\mathrm{vol}_A\bigl(\mathfrak g_a(u,uv)\bigr)^{s_F},
```

with $`\mathfrak g_a`$ the [floor values](../definitions/grh_floor_values.md). A finite product of measurable maps into $`[0,\infty]`$ is measurable (multiplication on $`[0,\infty]`$ is measurable, as used in Step 2 below), and $`t\mapsto t^{s_F}`$ is continuous on $`[0,\infty]`$ because $`s_F\in\mathbb N`$, hence measurable. So it suffices to fix $`a\in\{0,\dots,\varrho-1\}`$ and show that $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable.

(i) *The set $`U_a=\{((u,v),c)\in(G\times G)\times A:\ c\in\mathfrak g_a(u,uv)\}`$ is open.* Let $`((u_0,v_0),c_0)\in U_a`$. By the definition of $`\mathfrak g_a`$ there is $`w_0\in A^I`$ with $`w_0(e_a^*)=c_0`$, $`u_0^{-1}w_0\in\mathcal B`$, $`g_F^{-1}\bigl(u_0^{-1}w_0-(u_0v_0)^{-1}w_0\bigr)\in\mathcal B`$, and $`w_0(e_b^*)=0`$ for all $`b< a`$. For $`c\in A`$ let $`w_c\in A^I`$ be $`w_0`$ with its $`e_a^*`$ coordinate replaced by $`c`$; so $`w_{c_0}=w_0`$. Put

```math
O=\bigl\{((u,v),c):\ u^{-1}w_c\in\mathcal B\ \text{and}\ g_F^{-1}\bigl(u^{-1}w_c-(uv)^{-1}w_c\bigr)\in\mathcal B\bigr\}.
```

The map $`c\mapsto w_c`$ is continuous. On $`G`$, multiplication and inversion are continuous, and the matrix entries are continuous, since $`G`$ carries the subspace topology from the units embedding of Step 0(a). Matrix-vector products and the scalar multiplication by $`g_F^{-1}`$ are polynomial in the entries, and $`A`$ is a topological ring. So the two maps $`((u,v),c)\mapsto u^{-1}w_c`$ and $`((u,v),c)\mapsto g_F^{-1}(u^{-1}w_c-(uv)^{-1}w_c)`$ are continuous. Since $`\mathcal B`$ is open, $`O`$ is open. It contains $`((u_0,v_0),c_0)`$ because $`w_{c_0}=w_0`$. It lies in $`U_a`$: for $`((u,v),c)\in O`$ the vector $`w_c`$ satisfies both membership conditions, $`w_c(e_a^*)=c`$, and $`w_c(e_b^*)=w_0(e_b^*)=0`$ for $`b< a`$ because $`e_b^*\ne e_a^*`$. So $`c\in\mathfrak g_a(u,uv)`$. Hence $`U_a`$ is a neighbourhood of each of its points, so it is open.

(ii) *Measurability.* The spaces $`G\times G`$ and $`A`$ are second countable (Step 0(a) and the place structure), so the Borel $`\sigma`$-algebra of $`(G\times G)\times A`$ is the product $`\sigma`$-algebra, and the open set $`U_a`$ is measurable for it. The measure $`\mathrm{vol}_A`$ is an additive Haar measure on the locally compact second-countable group $`A`$, hence finite on compact sets and $`\sigma`$-compact, so it is $`\sigma`$-finite and in particular s-finite. For a measurable set $`E`$ in a product $`X\times Y`$ and an s-finite measure $`\nu`$ on $`Y`$, the map $`p\mapsto\nu(\{c:(p,c)\in E\})`$ is measurable on $`X`$ (the section-measure part of Tonelli's theorem; Folland, *Real Analysis*, 2nd ed., Theorem 2.36 for $`\sigma`$-finite $`\nu`$; Mathlib `measurable_measure_prodMk_left`). With $`E=U_a`$ and $`\nu=\mathrm{vol}_A`$, the section at $`p=(u,v)`$ is $`\mathfrak g_a(u,uv)`$. So $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable. This proves Claim A. $`\square`$

**Step 2 (the weighted square is jointly measurable).** Let $`l\in\mathbb N`$. We claim that $`(x,h)\mapsto\mathsf A_l(x;h)`$ is measurable on $`G\times G`$. By Claim A, the map $`(u,v)\mapsto\wp_l(u,uv)`$ is measurable on $`G\times G`$. Composing with the measurable swap $`(x,h)\mapsto(h,x)`$ shows that $`(x,h)\mapsto\wp_l(h,hx)`$ is measurable. By Step 0(a) the map $`(x,h)\mapsto(h,hx)`$ is measurable, and by Step 1 with $`r=l+1`$ so is $`(x,h)\mapsto(\mathrm{av}_{\ge l+1}k)(h,hx)`$. The map $`z\mapsto|z|^2`$ from $`\mathbb C`$ to $`[0,\infty]`$ is continuous, hence measurable. Multiplication $`[0,\infty]\times[0,\infty]\to[0,\infty]`$ is measurable (in Mathlib, the `MeasurableMul₂` instance on `ℝ≥0∞`). So the product $`\mathsf A_l(x;h)`$ is measurable in $`(x,h)`$.

**Step 3 (downward induction).** For every $`N\in\mathbb N`$ we prove, by induction on $`N`$, that every $`l\in\mathbb N`$ with $`n-l=N`$ (truncated subtraction) makes $`(x,g)\mapsto\mathsf b_l(k,x;g)`$ measurable. This proves the lemma, since every $`l`$ has some value of $`n-l`$.

*Case $`N=0`$.* Then $`l\ge n`$ and $`\mathsf b_l(k,x;g)=0`$ for all $`x,g`$. A constant map is measurable.

*Case $`N+1`$.* Then $`n-l=N+1\ge1`$, so $`l< n`$ and $`n-(l+1)=N`$. By the induction hypothesis $`(x,h)\mapsto\mathsf b_{l+1}(k,x;h)`$ is measurable. Define $`\Phi\colon(G\times G)\times G\to[0,\infty]`$ by

```math
\Phi((x,g),\sigma)=\mathsf A_l(x;\sigma g)+\mathsf b_{l+1}(k,x;\sigma g).
```

The map $`((x,g),\sigma)\mapsto(x,\sigma g)`$ is measurable by Step 0(a). Composing it with the measurable maps of Step 2 and of the induction hypothesis, and using that addition on $`[0,\infty]`$ is measurable, shows that $`\Phi`$ is measurable. The measure $`\theta_l`$ is s-finite by Step 0(b). So Step 0(c2) shows that

```math
(x,g)\longmapsto\int_G\Phi((x,g),\sigma)\,d\theta_l(\sigma)=\mathsf b_l(k,x;g)
```

is measurable, where the equality is the recursion displayed above for $`l< n`$. This completes the induction and the proof. $`\blacksquare`$

## Formalization

```lean
@[fun_prop] lemma measurable_weightedSquareSum : Measurable ↿(F.weightedSquareSum k · l ·)
```
