---
type: lemma
title: "The form integrand with constant weight is the product of the averaged kernels"
status: draft
source:
  kind: note
depends_on: [grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_upper_measure_eq_succ_mconv]
uses_definitions: [grh_place_2, grh_shape_2, grh_split_gram, grh_level_2, grh_gauge, grh_is_bessel, grh_bessel_u, grh_form_integrand_one, grh_form_integrand, grh_upper_pairing, grh_translate_pairing, grh_weyl_elem, grh_weyl_ratio, grh_floor_measure, grh_upper_measure, grh_is_pairing_kernel, grh_desc_conv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.formIntegrandOne_eq"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "261-264"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with additive character $`\psi`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a [shape](../definitions/grh_shape_2.md), and $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{*\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g_F`$ and box $`B_{\mathrm{box}}`$, and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$. Let $`I`$ be a finite index set and $`W\colon G\to\mathbb C^I`$ a cut Bessel function for $`F`$: $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g_F^{-1}`$, and whenever $`W(y)\ne0`$ there is $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ with $`uy\in B_{\mathrm{box}}`$.

Let $`j\in\mathbb N`$, $`p,q\colon\mathbb N\to A^\times`$ and $`x\in G`$. Write $`w_p=w_{T,j}(p)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) of length $`j`$ and $`d=w_{T,j}(q)^{-1}w_p`$ for the [Weyl ratio](../definitions/grh_weyl_ratio.md). Then for every $`g\in G`$

```math
\mathcal Q^{(1)}_j(d,w_p,g)=\mathcal Q^\circ_j(x,1;g),
```

where $`\mathcal Q^{(1)}_j(d,w,g)=K_{j,1}(g,gx)\,\overline{K_{j,d}(w^{-1}g,w^{-1}gx)}`$ is the [product of averaged kernels](../definitions/grh_form_integrand_one.md) at floor $`j`$ (with $`K_{j,b}`$ the [average over the upper floors](../definitions/grh_upper_pairing.md) from $`j`$ on of the [translate pairing](../definitions/grh_translate_pairing.md) $`\langle W,W\rangle_b`$), and $`\mathcal Q^\circ_j(x,1;g)`$ is the [form integrand](../definitions/grh_form_integrand.md) for $`p,q,W,x`$ with the constant weight $`1`$, a double integral against the [floor measure](../definitions/grh_floor_measure.md) $`\theta_j`$ of the kernels averaged from floor $`j+1`$ on.

## Proof

Fix $`g\in G`$. Write $`\theta=\theta_j`$ for the [floor measure](../definitions/grh_floor_measure.md) at $`j`$. Let $`k_0=\langle W,W\rangle_1`$ and $`k_1=\langle W,W\rangle_d`$ be the [translate pairings](../definitions/grh_translate_pairing.md), so $`k_0(u,v)=\langle W(u),W(v)\rangle`$ and $`k_1(u,v)=\langle W(u),W(dv)\rangle`$. For $`\ell\in\mathbb N`$ and $`b\in\{1,d\}`$ we have $`K_{\ell,1}=\mathrm{av}_{\ge\ell}k_0`$ and $`K_{\ell,d}=\mathrm{av}_{\ge\ell}k_1`$, where $`\mathrm{av}_{\ge\ell}`$ is the [average over the upper floors](../definitions/grh_upper_pairing.md), the integral against the [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge\ell}`$. All integrals are Bochner integrals, with value $`0`$ for a non-integrable integrand.

**Step 1 (pairing kernels).** Since $`W`$ is cut for $`F`$ and $`\Gamma`$ is a gauge for $`F`$, [the self-pairing lemma](grh_is_pairing_kernel_self.md) shows that $`k_0`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,1_G)`$. A cut function is in particular a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`g_F^{-1}`$. So [the translate-pairing lemma](grh_is_pairing_kernel_translate_pairing.md) applies with $`W'=W`$, the floor $`j`$ and the families $`p,q`$. It shows that $`k_1=\langle W,W\rangle_{w_{T,j}(q)^{-1}w_p}`$ is a pairing kernel for $`(j,d)`$.

**Claim A (one-floor descent).** Let $`h\in G`$ and let $`k\colon G\times G\to\mathbb C`$ be a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,h)`$. Then for every $`l\in\mathbb N`$ and all $`u,v\in G`$,

```math
(\mathrm{av}_{\ge l}k)(u,v)=\int_G(\mathrm{av}_{\ge l+1}k)(\sigma u,\sigma v)\,d\theta_l(\sigma).
```

*Proof of Claim A.* Write $`\mu=\theta_{\ge l+1}`$ and $`\nu=\theta_l`$. By [the successor convolution identity](grh_upper_measure_eq_succ_mconv.md), $`\theta_{\ge l}=\mu*\nu`$. This is the pushforward of the product measure $`\mu\otimes\nu`$ under the multiplication $`m(\tau,\sigma)=\tau\sigma`$. Both measures are s-finite. Each floor measure is s-finite: the two measures supplied by the level are s-finite by definition, Dirac measures are finite, and the Weyl law and the Heisenberg measure are pushforwards of s-finite measures. Convolutions of s-finite measures are s-finite. Hence $`\mu`$ is s-finite, being a finite iterated convolution of floor measures (or $`\delta_1`$).

Put $`f(z)=k(zu,zv)`$ for $`z\in G`$. Then $`f`$ is measurable: $`k`$ is jointly measurable (condition 1 of a pairing kernel), and $`z\mapsto(zu,zv)`$ is measurable because group multiplication is measurable on $`G`$. By condition 4 of a pairing kernel (at the floor $`l`$) there is $`c<\infty`$ with $`\int_G|f|\,d\theta_{\ge l}\le c`$, so $`f`$ is $`\theta_{\ge l}`$-integrable. Since $`m`$ is measurable, the change-of-variables formula for pushforward measures shows two things. First, $`\Phi(\tau,\sigma)=f(\tau\sigma)`$ is $`\mu\otimes\nu`$-integrable, since $`\int|\Phi|\,d(\mu\otimes\nu)=\int|f|\,d(\mu*\nu)<\infty`$. Second,

```math
\int_G f\,d\theta_{\ge l}=\int_{G\times G}\Phi\,d(\mu\otimes\nu).
```

By Fubini's theorem for s-finite measures (Mathlib `integral_prod`, `integral_integral_swap`), the right-hand side equals $`\int_G\big(\int_G\Phi(\tau,\sigma)\,d\mu(\tau)\big)d\nu(\sigma)`$. For each $`\sigma`$, the inner integral is

```math
\int_G k(\tau\sigma u,\tau\sigma v)\,d\theta_{\ge l+1}(\tau)=(\mathrm{av}_{\ge l+1}k)(\sigma u,\sigma v),
```

by associativity of multiplication and the definition of the [averaged kernel](../definitions/grh_upper_pairing.md). The left-hand side is $`(\mathrm{av}_{\ge l}k)(u,v)`$ by the same definition. This proves Claim A. $`\square`$

**Step 2 (one-floor descent).** Apply Claim A at the floor $`l=j`$. For the pairing kernel $`k_0`$ (with $`h=1_G`$) at the pair $`(g,gx)`$ it gives

```math
K_{j,1}(g,gx)=\int_G K_{j+1,1}(\sigma g,\sigma gx)\,d\theta(\sigma).
```

For the pairing kernel $`k_1`$ (with $`h=d`$) at the pair $`(w_p^{-1}g,\,w_p^{-1}gx)`$ it gives

```math
K_{j,d}(w_p^{-1}g,w_p^{-1}gx)=\int_G K_{j+1,d}(\tau w_p^{-1}g,\tau w_p^{-1}gx)\,d\theta(\tau).
```

**Step 3 (conjugation).** Complex conjugation is a continuous $`\mathbb R`$-linear isometric bijection of $`\mathbb C`$. So the Bochner integral commutes with it: $`\overline{\int f\,d\mu}=\int\overline f\,d\mu`$ for every measurable function $`f`$, integrable or not. Indeed, $`f`$ is integrable iff $`\overline f`$ is, and in the non-integrable case both sides are $`0`$ (Mathlib `integral_conj`). Define, for $`\sigma,\tau\in G`$,

```math
a(\sigma)=K_{j+1,1}(\sigma g,\sigma gx),\qquad b(\tau)=\overline{K_{j+1,d}(\tau w_p^{-1}g,\tau w_p^{-1}gx)}.
```

By Steps 2 and 3, and by the definition of the [product of averaged kernels](../definitions/grh_form_integrand_one.md) with $`w=w_p`$,

```math
\mathcal Q^{(1)}_j(d,w_p,g)=K_{j,1}(g,gx)\,\overline{K_{j,d}(w_p^{-1}g,w_p^{-1}gx)}=\Big(\int_G a\,d\theta\Big)\Big(\int_G b\,d\theta\Big).
```

**Step 4 (product of integrals as an iterated integral).** For a constant $`c\in\mathbb C`$ and any function $`f`$ we have $`\int f\,c\,d\mu=\big(\int f\,d\mu\big)c`$ and $`\int c\,f\,d\mu=c\int f\,d\mu`$, with no integrability hypothesis (Mathlib `integral_mul_const`, `integral_const_mul`). For $`c=0`$ both sides vanish. For $`c\ne0`$, $`fc`$ is integrable iff $`f`$ is, and in the non-integrable case both sides are $`0`$. Apply the first identity with $`f=a`$ and $`c=\int b\,d\theta`$. Then, for each $`\sigma`$, apply the second with $`c=a(\sigma)`$ and $`f=b`$. This gives

```math
\Big(\int_G a\,d\theta\Big)\Big(\int_G b\,d\theta\Big)=\int_G a(\sigma)\Big(\int_G b\,d\theta\Big)d\theta(\sigma)=\int_G\Big(\int_G a(\sigma)\,b(\tau)\,d\theta(\tau)\Big)d\theta(\sigma).
```

**Step 5 (matching the form integrand).** By the definition of the [form integrand](../definitions/grh_form_integrand.md) with the constant weight $`\omega=1`$,

```math
\mathcal Q^\circ_j(x,1;g)=\int_G\Big(\int_G 1\cdot\mathcal Q^{(1)}_{j+1}(d,\sigma w_p\tau^{-1},\sigma g)\,d\theta(\tau)\Big)d\theta(\sigma).
```

By the definition of $`\mathcal Q^{(1)}_{j+1}`$, with $`w=\sigma w_p\tau^{-1}`$ and the point $`\sigma g`$,

```math
\mathcal Q^{(1)}_{j+1}(d,\sigma w_p\tau^{-1},\sigma g)=K_{j+1,1}(\sigma g,\sigma gx)\,\overline{K_{j+1,d}\big((\sigma w_p\tau^{-1})^{-1}\sigma g,\,(\sigma w_p\tau^{-1})^{-1}\sigma gx\big)}.
```

Here $`(\sigma w_p\tau^{-1})^{-1}\sigma g=\tau w_p^{-1}\sigma^{-1}\sigma g=\tau w_p^{-1}g`$. So the integrand equals $`a(\sigma)\,b(\tau)`$ for all $`\sigma,\tau\in G`$. Hence the double integral in Step 5 coincides with the one at the end of Step 4. Combined with Step 3,

```math
\mathcal Q^{(1)}_j(d,w_p,g)=\mathcal Q^\circ_j(x,1;g).
```

Since $`g\in G`$ was arbitrary, the two functions of $`g`$ are equal. $`\square`$

## Formalization

```lean
lemma Level.formIntegrandOne_eq : F.formIntegrandOne j W x (weylRatio j p q) (weylElem j p) =
  F.formIntegrand j p q W x 1 :=
```
