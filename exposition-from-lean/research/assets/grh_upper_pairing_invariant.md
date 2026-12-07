---
type: lemma
title: "Averaged pairing kernels are invariant under simultaneous left translation by Q_l ∩ H_j"
status: draft
source:
  kind: note
depends_on: [grh_unitri_group_anti, grh_unipotent_below_eq_bessel_u, grh_upper_measure_eq_succ_mconv, grh_lintegral_floor_measure_mul_right, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_mem_unitri_group]
uses_definitions: [grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_is_pairing_kernel, grh_upper_pairing, grh_upper_measure, grh_agree_with_one_on, grh_floor_of, grh_fi_level, grh_floor_measure, grh_bessel_u, grh_desc_conv, grh_formalization_conventions, grh_simple_root_sum]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.upperPairing_invariant"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "53-61"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure and a [place structure](../definitions/grh_place_2.md) $`P`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. For $`\ell\in\mathbb N`$ let $`H_\ell\le G`$ be the subgroup fixing every basis vector of [floor](../definitions/grh_floor_of.md) below $`\ell`$, and let $`Q_\ell\le G`$ be the subgroup unitriangular on the first $`\ell`$ frame vectors for $`\ell\le\varrho+1`$, and the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) for $`\ell>\varrho+1`$ (both are subgroups of the form $`\mathrm{GL}(A)_r`$ [↗](../definitions/grh_agree_with_one_on.md) intersected with $`G`$). Let $`\mathrm{av}_{\ge l}k`$ be the [averaged kernel](../definitions/grh_upper_pairing.md), the integral against the [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge l}`$.

If $`l\in\mathbb N`$ satisfies $`j\le l`$ and $`s\in Q_l\cap H_j`$, then for all $`g,y\in G`$

```math
(\mathrm{av}_{\ge l}k)(sg,sy)=(\mathrm{av}_{\ge l}k)(g,y).
```

## Proof

Write $`K_l=\mathrm{av}_{\ge l}k`$, and for $`l\in\mathbb N`$ let $`P(l)`$ be the assertion

```math
K_l(sg,sy)=K_l(g,y)\qquad\text{for all } s\in Q_l\cap H_j \text{ and all } g,y\in G.
```

We first record two facts about the averaged kernels, valid for every $`l\in\mathbb N`$. Both use the following preliminaries. $`G`$ carries the Borel $`\sigma`$-algebra induced by the matrix coordinates, and since $`A`$ is a Polish ring (definition of a [place structure](../definitions/grh_place_2.md)), matrix multiplication $`G\times G\to G`$, $`(a,b)\mapsto ab`$, is measurable. Part 1 of [s-finiteness of the floor measures of a level](grh_level_gauge_measure_sfinite_and_right_invariant.md) gives s-finiteness of each $`\theta_l`$ for the given level $`F`$. Thus part 6 of [measurable parameter integrals, continuous Bruhat maps and s-finite convolutions](grh_big_cell_measurable_and_conv_sfinite.md) gives s-finiteness of the [descending convolution](../definitions/grh_desc_conv.md) that defines each $`\theta_{\ge l}`$.

**Claim A (joint strong measurability).** For every $`l\in\mathbb N`$ the map $`G\times G\to\mathbb C`$, $`(g',y')\mapsto K_l(g',y')`$, is strongly measurable.

*Proof of Claim A.* Define $`f\colon(G\times G)\times G\to\mathbb C`$ by $`f((g',y'),\sigma)=k(\sigma g',\sigma y')`$. By condition 1 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md), $`k`$ is jointly measurable on $`G\times G`$. The map $`((g',y'),\sigma)\mapsto(\sigma g',\sigma y')`$ is measurable because multiplication is. Hence $`f`$ is measurable. Since $`\mathbb C`$ is second countable and metrizable, $`f`$ is strongly measurable. By the definition of the [averaged kernel](../definitions/grh_upper_pairing.md), $`K_l(g',y')=\int_G f((g',y'),\sigma)\,d\theta_{\ge l}(\sigma)`$, using item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Part 1 of [measurable parameter integrals, continuous Bruhat maps and s-finite convolutions](grh_big_cell_measurable_and_conv_sfinite.md) applies since $`f`$ is jointly measurable, $`\theta_{\ge l}`$ is s-finite, and $`\mathbb C`$ is a second-countable real normed space. The resulting map is measurable and hence strongly measurable because $`\mathbb C`$ is second countable and metrizable. $`\square`$

**Claim B (one-floor descent).** For every $`l\in\mathbb N`$ and all $`g',y'\in G`$,

```math
K_l(g',y')=\int_G K_{l+1}(\sigma g',\sigma y')\,d\theta_l(\sigma).
```

*Proof of Claim B.* Fix $`l`$, $`g'`$, $`y'`$ and put $`\phi(x)=k(xg',xy')`$.

First, $`\phi`$ is $`\theta_{\ge l}`$-integrable. It is measurable by condition 1 and the measurability of multiplication, hence strongly measurable. Condition 4 of a pairing kernel bounds the nonnegative Lebesgue integral of the extended norm $`\|\phi\|_{\mathrm e}`$ against $`\theta_{\ge l}`$ by a finite constant. Together with strong measurability, this proves Bochner integrability.

By the [successor convolution identity for upper measures](grh_upper_measure_eq_succ_mconv.md), $`\theta_{\ge l}=\theta_{\ge l+1}\ast_m\theta_l`$, the pushforward of $`\theta_{\ge l+1}\otimes\theta_l`$ under $`(a,\sigma)\mapsto a\sigma`$. Since multiplication is measurable, the change of variables formula for a pushforward measure shows that $`\Phi(a,\sigma)=\phi(a\sigma)=k(a\sigma g',a\sigma y')`$ is $`\theta_{\ge l+1}\otimes\theta_l`$-integrable, and that

```math
K_l(g',y')=\int_G\phi\,d\theta_{\ge l}=\int_{G\times G}\Phi\,d(\theta_{\ge l+1}\otimes\theta_l).
```

Both factor measures are s-finite, so Fubini's theorem applies to the integrable function $`\Phi`$. Integrating first over $`a`$ gives the iterated integral

```math
\int_G\Bigl(\int_G k(a\sigma g',a\sigma y')\,d\theta_{\ge l+1}(a)\Bigr)d\theta_l(\sigma).
```

By the definition of the averaged kernel, the inner integral is $`K_{l+1}(\sigma g',\sigma y')`$. Thus $`K_l(g',y')=\int_G K_{l+1}(\sigma g',\sigma y')\,d\theta_l(\sigma)`$; Fubini's theorem also shows that the integrand $`\sigma\mapsto K_{l+1}(\sigma g',\sigma y')`$ is $`\theta_l`$-integrable. $`\square`$

We now prove $`P(l)`$ for every $`l\ge j`$ by downward induction on $`l`$. Step 1 settles every $`l\ge\varrho+2`$. Step 2 derives $`P(l)`$ from $`P(l+1)`$ for $`j\le l\le\varrho+1`$; since $`j\le l+1`$, the statement $`P(l+1)`$ is available at that point.

**Step 1 (base case $`l\ge\varrho+2`$).** Let $`l\ge\varrho+2`$, $`s\in Q_l\cap H_j`$ and $`g,y\in G`$. In the definition of the [upper measure](../definitions/grh_upper_measure.md), the descending convolution has length $`\varrho+2-l=0`$ for $`l\ge\varrho+2`$ by item 7 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The empty convolution is $`\delta_1`$, so $`\theta_{\ge l}=\theta_{\ge\varrho+2}=\delta_1`$. So, by the definition of the [averaged kernel](../definitions/grh_upper_pairing.md), $`K_l`$ and $`K_{\varrho+2}`$ are integrals of the same integrand against the same measure, and hence $`K_l=K_{\varrho+2}`$.

Next we show $`s\in\mathcal N_{<\varrho+1}`$. Since $`\varrho+2\le l`$, the [antitonicity of the unitriangular subgroups](grh_unitri_group_anti.md) gives $`s\in Q_l\subseteq Q_{\varrho+2}`$. Recall the [entrywise criterion for membership in the unitriangular subgroup](grh_mem_unitri_group.md) for this shape and split unitary group. For $`u\in G`$, membership in $`Q_\ell`$ is equivalent to requiring $`u_{pq}=\delta_{pq}`$ for every pair of indices $`p,q`$ with $`\mathrm{lev}(q)\le\mathrm{lev}(p)`$ and with either $`\max\{\mathrm{floor}(q),\mathrm{lev}(q)\}<\ell`$ or $`\varrho+1<\ell`$. Here $`\mathrm{lev}`$ is the [index level](../definitions/grh_fi_level.md). For $`\ell=\varrho+2`$ the second alternative always holds, so $`Q_{\varrho+2}`$ consists of the $`u\in G`$ with $`u_{pq}=\delta_{pq}`$ whenever $`\mathrm{lev}(p)\ge\mathrm{lev}(q)`$. This is the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$. Since $`\varrho\le\varrho+1`$, the [equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) gives $`\mathsf U=\mathcal N_{<\varrho+1}`$. Hence $`s\in\mathcal N_{<\varrho+1}`$.

Write $`a_F`$ for the unit of the [level](../definitions/grh_level_2.md) and $`\sigma_T`$ for the [sum of the superdiagonal frame entries](../definitions/grh_simple_root_sum.md). Apply condition 2 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md) with $`\ell=\varrho+1`$ and $`n=n'=s`$ to obtain

```math
K_{\varrho+2}(sg,sy)=\psi\!\left(a_F^{-1}\bigl[\sigma_T(dsd^{-1})-\sigma_T(s)\bigr]\right)K_{\varrho+2}(g,y).
```

Since $`s\in H_j`$, condition 3 gives $`dsd^{-1}=s`$. The argument of $`\psi`$ is therefore $`a_F^{-1}\cdot 0=0`$, and $`\psi(0)=1`$ because $`\psi`$ is an additive character (definition of a [place structure](../definitions/grh_place_2.md)). Thus $`K_{\varrho+2}(sg,sy)=K_{\varrho+2}(g,y)`$, and $`K_l=K_{\varrho+2}`$ gives $`P(l)`$.

**Step 2 (inductive step).** Let $`j\le l\le\varrho+1`$, and assume $`P(l+1)`$. Fix $`s\in Q_l\cap H_j`$ and $`g,y\in G`$, and define $`h\colon G\to\mathbb C`$ by

```math
h(x)=K_{l+1}(xg,xy).
```

*(a) Both sides as floor integrals.* Write $`\theta_l`$ for the [floor measure](../definitions/grh_floor_measure.md) at floor $`l`$. Claim B, applied at the points $`(sg,sy)`$ and $`(g,y)`$, gives

```math
K_l(sg,sy)=\int_G K_{l+1}(\sigma sg,\sigma sy)\,d\theta_l(\sigma)=\int_G h(\sigma s)\,d\theta_l(\sigma),
\qquad
K_l(g,y)=\int_G h(\sigma)\,d\theta_l(\sigma).
```

So it suffices to show $`\int_G h(\sigma s)\,d\theta_l(\sigma)=\int_G h\,d\theta_l`$.

*(b) Measurability.* By Claim A (with $`l+1`$ in place of $`l`$), $`(g',y')\mapsto K_{l+1}(g',y')`$ is strongly measurable on $`G\times G`$. Right multiplication by a fixed element is measurable on $`G`$, so $`x\mapsto(xg,xy)`$ is measurable from $`G`$ to $`G\times G`$. A strongly measurable map composed with a measurable map is strongly measurable. Hence $`h`$ is strongly measurable, and in particular measurable since $`\mathbb C`$ carries its Borel $`\sigma`$-algebra. Then $`x\mapsto h(xs)`$ is measurable as well.

*(c) Left invariance.* Let $`u\in Q_{l+1}\cap H_j`$ and $`x\in G`$. By $`P(l+1)`$, applied to $`u`$ and the points $`xg,xy`$,

```math
h(ux)=K_{l+1}(u(xg),u(xy))=K_{l+1}(xg,xy)=h(x).
```

*(d) Equal laws.* Let $`B\subseteq\mathbb C`$ be a Borel set, and put $`\varphi=\mathbf 1_B\circ h\colon G\to[0,\infty]`$. By (b), $`\varphi`$ is measurable. By (c), $`\varphi(ux)=\varphi(x)`$ for all $`u\in Q_{l+1}\cap H_j`$ and $`x\in G`$. The subgroup $`H_l`$ fixes every basis vector of floor below $`l`$, and these include all basis vectors of floor below $`j`$ because $`j\le l`$; hence $`H_l\subseteq H_j`$. Finally, $`s\in Q_l\cap H_j`$. So [right-translation invariance of floor integrals for left-invariant functions](grh_lintegral_floor_measure_mul_right.md), applied with $`S=H_j`$, gives

```math
\theta_l\{x\in G: h(xs)\in B\}=\int_G\varphi(xs)\,d\theta_l(x)=\int_G\varphi(x)\,d\theta_l(x)=\theta_l\{x\in G:h(x)\in B\}.
```

Since $`B`$ was an arbitrary Borel set, the pushforward measures on $`\mathbb C`$ agree: $`\lambda:=(x\mapsto h(xs))_*\theta_l=h_*\theta_l`$.

*(e) Equal integrals.* Claim B at $`(g,y)`$ and $`(sg,sy)`$ gives $`\theta_l`$-integrability of $`h`$ and $`x\mapsto h(xs)`$, respectively, since $`(xs)g=x(sg)`$ and $`(xs)y=x(sy)`$. Both maps are measurable by (b) and have the common pushforward law $`\lambda`$ by (d). By Bochner change of variables for each map, both integrals equal the integral of the identity on $`\mathbb C`$ against $`\lambda`$. Thus

```math
\int_G h(\sigma s)\,d\theta_l(\sigma)=\int_{\mathbb C}z\,d\lambda(z)=\int_G h(\sigma)\,d\theta_l(\sigma).
```

By (a), $`K_l(sg,sy)=K_l(g,y)`$. Since $`s\in Q_l\cap H_j`$ and $`g,y\in G`$ were arbitrary, this proves $`P(l)`$.

By Step 1 and Step 2, $`P(l)`$ holds for every $`l\ge j`$, which is the statement.

## Formalization

```lean
lemma upperPairing_invariant (hl : j ≤ l) (hs : s ∈ unitriGroup l ⊓ GT j) :
  F.upperPairing l k (s * g) (s * y) = F.upperPairing l k g y := by
```
