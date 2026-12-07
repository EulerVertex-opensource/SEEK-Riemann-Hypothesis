---
type: lemma
title: "One-floor splitting of the self-norm"
status: draft
source:
  kind: note
depends_on: [grh_desc_conv_succ, grh_measurable_weighted_square_sum]
uses_definitions: [grh_place_2, grh_shape_2, grh_shape_n, grh_split_gram, grh_level_2, grh_is_pairing_kernel, grh_self_norm, grh_weighted_square, grh_weighted_square_sum, grh_desc_conv, grh_floor_measure, grh_floor_weight, grh_upper_pairing, grh_upper_measure, grh_floor_values, grh_volume_exponent, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.IsPairingKernel.selfNorm_eq_add_succ"
  module: "New.RealPlace.FloorKernels"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FloorKernels.lean"
  lines: "93-95"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), let $`j\in\mathbb N`$, $`d\in G`$, and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. Let $`x\in G`$ and $`l\in\mathbb N`$ with $`l\le\varrho`$. Then

```math
\mathsf Z_l(k;x)=\int_G^-\mathsf A_l(k,x;g)\,d\nu_{0,l+1}(g)+\mathsf Z_{l+1}(k;x),
```

where $`\mathsf Z_l`$ is the [self-norm](../definitions/grh_self_norm.md), $`\mathsf A_l(k,x;\cdot)`$ is the [weighted square](../definitions/grh_weighted_square.md), and $`\nu_{0,l+1}=\theta_l*\cdots*\theta_0`$ is the [descending convolution](../definitions/grh_desc_conv.md) of the [floor measures](../definitions/grh_floor_measure.md). The identity is in $`[0,\infty]`$.

## Proof

We follow the Lean proof: unfold one step of the recursion for the weighted square sum, recombine the two integrals into one integral against a convolution, use the successor identity for descending convolutions, and split the integral of a sum. Put $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)). Write $`\theta_i`$ for the [floor measures](../definitions/grh_floor_measure.md), $`D(a,r)`$ for the [descending convolution](../definitions/grh_desc_conv.md) of the family $`(\theta_i)_i`$, so that $`\nu_{0,r}=D(0,r)`$, and $`\mathsf b_i(g)=\mathsf b_i(k,x;g)`$ for the [weighted square sum](../definitions/grh_weighted_square_sum.md) at the fixed position $`x`$. Thus $`\mathsf A_l(g)=\mathsf A_l(k,x;g)=\wp_l(g,gx)\,|(\mathrm{av}_{\ge l+1}k)(g,gx)|^2`$, with $`\wp_l`$ the [floor weight](../definitions/grh_floor_weight.md) and $`\mathrm{av}_{\ge l+1}k`$ the [averaged kernel](../definitions/grh_upper_pairing.md). By the [definition of the self-norm](../definitions/grh_self_norm.md),

```math
\mathsf Z_i(k;x)=\int_G^-\mathsf b_i\,dD(0,i)\qquad(i\in\mathbb N).
```

**Step 0 (standing measure-theoretic facts).**

(a) Multiplication $`G\times G\to G`$ is measurable for the product $`\sigma`$-algebra. Indeed, the place structure makes $`A`$ a Polish topological ring with its Borel $`\sigma`$-algebra, so $`G`$ (a subspace of the units of a finite matrix ring over $`A`$) is a second-countable topological group with its Borel $`\sigma`$-algebra. For second-countable spaces the Borel $`\sigma`$-algebra of $`G\times G`$ is the product $`\sigma`$-algebra, and multiplication is continuous. In particular, for fixed $`x\in G`$ the maps $`g\mapsto(g,x)`$, $`g\mapsto(g,gx)`$ and $`(\sigma,g)\mapsto\sigma g`$ are measurable.

(b) Every floor measure $`\theta_i`$ is s-finite. For $`i=\varrho`$ and $`i=n`$ it is one of the two measures $`\theta,\mu_H`$ of the [level](../definitions/grh_level_2.md), which are s-finite by definition; for $`i>n`$ it is a Dirac mass; for $`i<\varrho`$ it is the convolution of the Weyl law and the Heisenberg measure, which are pushforwards of measures with densities with respect to the s-finite volume measures, hence s-finite. Pushforwards, products, and therefore convolutions (pushforwards of products under multiplication) of s-finite measures are s-finite. By induction on $`r`$ along the recursion $`D(a,0)=\delta_1`$, $`D(a,r+1)=D(a+1,r)*\theta_a`$, every $`D(a,r)`$ is s-finite.

(c) *Convolution formula* (Mathlib `MeasureTheory.lintegral_map` and `MeasureTheory.lintegral_prod_symm`; this is `lintegral_mconv_symm` in the Lean source). Let $`\mu,\nu`$ be s-finite measures on $`G`$ and $`f\colon G\to[0,\infty]`$ measurable. The convolution $`\mu*\nu`$ is the pushforward of $`\mu\otimes\nu`$ under $`(\sigma,g)\mapsto\sigma g`$. By the change-of-variables formula for pushforwards (valid since $`f`$ and multiplication are measurable), $`\int f\,d(\mu*\nu)=\int f(\sigma g)\,d(\mu\otimes\nu)(\sigma,g)`$. The integrand is measurable on $`G\times G`$ by (a), so Tonelli's theorem for s-finite measures gives

```math
\int_G f\,d(\mu*\nu)=\int_G\int_G f(\sigma g)\,d\mu(\sigma)\,d\nu(g).
```

(d) For a measurable $`f\colon G\to[0,\infty]`$, the lower integral $`\int^-f\,d\mu`$ is the Lebesgue integral, and for measurable $`f_1,f_2\colon G\to[0,\infty]`$ one has $`\int(f_1+f_2)\,d\mu=\int f_1\,d\mu+\int f_2\,d\mu`$ in $`[0,\infty]`$ (additivity of the Lebesgue integral of nonnegative measurable functions).

(e) *Parametric Bochner integrals* (Mathlib `MeasureTheory.StronglyMeasurable.integral_prod_right`). Let $`\nu`$ be an s-finite measure on a measurable space $`Y`$, $`X`$ a measurable space, and $`h\colon X\times Y\to\mathbb C`$ measurable. Then $`u\mapsto\int_Y h(u,v)\,d\nu(v)`$ (the Bochner integral, taken to be $`0`$ when the integrand is not integrable) is strongly measurable on $`X`$. A measurable map into the second-countable space $`\mathbb C`$ is strongly measurable, which is the hypothesis of the cited theorem.

**Claim A (the floor weight is jointly measurable).** The map $`G\times G\to[0,\infty]`$, $`(u,v)\mapsto\wp_l(u,uv)`$, is measurable for the product $`\sigma`$-algebra.

*Proof of Claim A.* Write $`\mathcal B_F`$ for the open neighbourhood of $`0`$ in $`A^I`$ with compact closure and $`g_F`$ for the self-adjoint unit of the level $`F`$, $`s_F`$ for the [volume exponent](../definitions/grh_volume_exponent.md), and $`e_a^*`$ for the [index](../definitions/grh_e_star.md) of $`a`$ in the last block. By the [definition of the floor weight](../definitions/grh_floor_weight.md),

```math
\wp_l(u,uv)=\prod_{\substack{a\in\{0,\dots,\varrho-1\}\\a< l}}\mathrm{vol}_A\bigl(\mathfrak g_a(u,uv)\bigr)^{s_F},
```

with $`\mathfrak g_a`$ the [floor values](../definitions/grh_floor_values.md). A finite product of measurable maps into $`[0,\infty]`$ is measurable (multiplication on $`[0,\infty]`$ is measurable), and $`t\mapsto t^{s_F}`$ is continuous on $`[0,\infty]`$ because $`s_F\in\mathbb N`$, hence measurable. So it suffices to fix $`a\in\{0,\dots,\varrho-1\}`$ and show that $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable.

(i) *The set $`U_a=\{((u,v),c)\in(G\times G)\times A:\ c\in\mathfrak g_a(u,uv)\}`$ is open.* Let $`((u_0,v_0),c_0)\in U_a`$. By the definition of $`\mathfrak g_a`$ there is $`w_0\in A^I`$ with $`w_0(e_a^*)=c_0`$, $`u_0^{-1}w_0\in\mathcal B_F`$, $`g_F^{-1}\bigl(u_0^{-1}w_0-(u_0v_0)^{-1}w_0\bigr)\in\mathcal B_F`$, and $`w_0(e_b^*)=0`$ for all $`b< a`$. For $`c\in A`$ let $`w_c\in A^I`$ be $`w_0`$ with its $`e_a^*`$ coordinate replaced by $`c`$; so $`w_{c_0}=w_0`$. Put

```math
O=\bigl\{((u,v),c):\ u^{-1}w_c\in\mathcal B_F\ \text{and}\ g_F^{-1}\bigl(u^{-1}w_c-(uv)^{-1}w_c\bigr)\in\mathcal B_F\bigr\}.
```

The map $`c\mapsto w_c`$ is continuous. On $`G`$, multiplication and inversion are continuous, and the matrix entries are continuous, since $`G`$ carries the subspace topology from the units of the matrix ring (Step 0(a)). Matrix-vector products and the scalar multiplication by $`g_F^{-1}`$ are polynomial in the entries, and $`A`$ is a topological ring. So the two maps $`((u,v),c)\mapsto u^{-1}w_c`$ and $`((u,v),c)\mapsto g_F^{-1}(u^{-1}w_c-(uv)^{-1}w_c)`$ are continuous. Since $`\mathcal B_F`$ is open, $`O`$ is open. It contains $`((u_0,v_0),c_0)`$ because $`w_{c_0}=w_0`$. It lies in $`U_a`$: for $`((u,v),c)\in O`$ the vector $`w_c`$ satisfies both membership conditions, $`w_c(e_a^*)=c`$, and $`w_c(e_b^*)=w_0(e_b^*)=0`$ for $`b< a`$ because $`e_b^*\ne e_a^*`$. So $`c\in\mathfrak g_a(u,uv)`$. Hence $`U_a`$ is a neighbourhood of each of its points, so it is open.

(ii) *Measurability.* The spaces $`G\times G`$ and $`A`$ are second countable (Step 0(a) and the place structure), so the Borel $`\sigma`$-algebra of $`(G\times G)\times A`$ is the product $`\sigma`$-algebra, and the open set $`U_a`$ is measurable for it. The measure $`\mathrm{vol}_A`$ is an additive Haar measure on the locally compact second-countable group $`A`$, hence finite on compact sets and $`\sigma`$-compact, so it is $`\sigma`$-finite and in particular s-finite. For a measurable set $`E`$ in a product $`X\times Y`$ and an s-finite measure $`\nu`$ on $`Y`$, the map $`p\mapsto\nu(\{c:(p,c)\in E\})`$ is measurable on $`X`$ (the section-measure part of Tonelli's theorem; Folland, *Real Analysis*, 2nd ed., Theorem 2.36 for $`\sigma`$-finite $`\nu`$; Mathlib `measurable_measure_prodMk_left`). With $`E=U_a`$ and $`\nu=\mathrm{vol}_A`$, the section at $`p=(u,v)`$ is $`\mathfrak g_a(u,uv)`$. So $`(u,v)\mapsto\mathrm{vol}_A(\mathfrak g_a(u,uv))`$ is measurable. This proves Claim A. $`\square`$

**Claim B (the averaged kernel is jointly measurable).** The map $`G\times G\to\mathbb C`$, $`(g,y)\mapsto(\mathrm{av}_{\ge l+1}k)(g,y)=\int_G k(\sigma g,\sigma y)\,d\theta_{\ge l+1}(\sigma)`$, is strongly measurable for the product $`\sigma`$-algebra, in particular measurable. Here $`\theta_{\ge l+1}`$ is the [upper measure](../definitions/grh_upper_measure.md).

*Proof of Claim B.* Since $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$, its condition 1 says that $`k\colon G\times G\to\mathbb C`$ is jointly measurable. By Step 0(a) the map $`((g,y),\sigma)\mapsto(\sigma g,\sigma y)`$ is measurable on $`(G\times G)\times G`$, so $`((g,y),\sigma)\mapsto k(\sigma g,\sigma y)`$ is measurable. The upper measure $`\theta_{\ge l+1}`$ is the descending convolution $`D(l+1,\varrho+1-l)`$ of floor measures (recall $`l\le\varrho`$), hence s-finite by Step 0(b). Step 0(e), with $`X=G\times G`$, $`Y=G`$ and $`\nu=\theta_{\ge l+1}`$, shows that $`(g,y)\mapsto\int_G k(\sigma g,\sigma y)\,d\theta_{\ge l+1}(\sigma)`$ is strongly measurable. A strongly measurable map into $`\mathbb C`$ is measurable (a pointwise limit of measurable simple functions into a metrizable space). $`\square`$

**Step 1 (measurability of the integrand).** The function $`\mathsf A_l\colon G\to[0,\infty]`$ is measurable. By Claim A, $`(u,v)\mapsto\wp_l(u,uv)`$ is measurable on $`G\times G`$; composing with the measurable map $`g\mapsto(g,x)`$ of Step 0(a) shows that $`g\mapsto\wp_l(g,gx)`$ is measurable. By Claim B, the map $`(g,y)\mapsto(\mathrm{av}_{\ge l+1}k)(g,y)`$ is measurable on $`G\times G`$. Composing with $`g\mapsto(g,gx)`$ shows that $`g\mapsto(\mathrm{av}_{\ge l+1}k)(g,gx)`$ is measurable. The map $`z\mapsto|z|^2`$ from $`\mathbb C`$ to $`[0,\infty]`$ is continuous and multiplication on $`[0,\infty]`$ is measurable, so $`\mathsf A_l`$ is measurable.

The function $`\mathsf b_{l+1}\colon G\to[0,\infty]`$ is measurable: by [measurability of the weighted square sum](grh_measurable_weighted_square_sum.md), $`(x',g)\mapsto\mathsf b_{l+1}(k,x';g)`$ is measurable on $`G\times G`$ for the pairing kernel $`k`$, and $`g\mapsto\mathsf b_{l+1}(k,x;g)`$ is its composition with the measurable map $`g\mapsto(x,g)`$. Hence $`f=\mathsf A_l+\mathsf b_{l+1}`$ is measurable, addition on $`[0,\infty]`$ being measurable.

**Step 2 (one step of the recursion).** Since $`l\le\varrho< n`$, the recursion defining the weighted square sum gives, for every $`g\in G`$,

```math
\mathsf b_l(g)=\int_G^-\bigl(\mathsf A_l(\sigma g)+\mathsf b_{l+1}(\sigma g)\bigr)\,d\theta_l(\sigma)=\int_G f(\sigma g)\,d\theta_l(\sigma).
```

Therefore

```math
\mathsf Z_l(k;x)=\int_G^-\int_G f(\sigma g)\,d\theta_l(\sigma)\,dD(0,l)(g).
```

**Step 3 (recombination into one convolution integral).** The measures $`\theta_l`$ and $`D(0,l)`$ are s-finite by Step 0(b), and $`f`$ is measurable by Step 1. The convolution formula of Step 0(c), with $`\mu=\theta_l`$ and $`\nu=D(0,l)`$, gives

```math
\int_G\int_G f(\sigma g)\,d\theta_l(\sigma)\,dD(0,l)(g)=\int_G f\,d(\theta_l*D(0,l)).
```

(Tonelli also shows that $`g\mapsto\int f(\sigma g)\,d\theta_l(\sigma)`$ is measurable, so the outer lower integral of Step 2 is this Lebesgue integral, by Step 0(d).) All floor measures are s-finite by Step 0(b), so the [successor identity for descending convolutions](grh_desc_conv_succ.md) applies to the family $`(\theta_i)_i`$ with $`i=l`$ and gives $`D(0,l+1)=\theta_l*D(0,l)`$. Hence

```math
\mathsf Z_l(k;x)=\int_G\bigl(\mathsf A_l+\mathsf b_{l+1}\bigr)\,dD(0,l+1).
```

**Step 4 (splitting the sum).** Both $`\mathsf A_l`$ and $`\mathsf b_{l+1}`$ are measurable by Step 1, so by Step 0(d),

```math
\mathsf Z_l(k;x)=\int_G\mathsf A_l\,dD(0,l+1)+\int_G\mathsf b_{l+1}\,dD(0,l+1).
```

The first term is $`\int_G^-\mathsf A_l(k,x;g)\,d\nu_{0,l+1}(g)`$, since $`\nu_{0,l+1}=D(0,l+1)`$ and the integrand is measurable. The second term is $`\int^-_G\mathsf b_{l+1}\,dD(0,l+1)=\mathsf Z_{l+1}(k;x)`$ by the definition of the self-norm at $`l+1`$. This is the asserted identity in $`[0,\infty]`$. $`\blacksquare`$

## Formalization

```lean
lemma selfNorm_eq_add_succ (hl : l ≤ 𝔰.ϱ) : F.selfNorm l k x = ∫⁻ g, F.weightedSquare l k x
  g ∂descConv F.floorMeasure 0 (l + 1) + F.selfNorm (l + 1) k x :=
```
