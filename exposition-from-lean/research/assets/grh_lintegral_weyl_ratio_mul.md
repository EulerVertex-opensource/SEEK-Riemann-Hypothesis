---
type: lemma
title: "Left translation by a Weyl ratio scales the upper measure"
status: draft
source:
  kind: note
depends_on: [grh_desc_conv_add, grh_desc_conv_floor_measure_succ, grh_measurable_floor_weyl]
uses_definitions: [grh_place_2, grh_level_2, grh_upper_measure, grh_weyl_ratio, grh_weyl_elem, grh_shape_k, grh_split_gram, grh_floor_measure, grh_desc_conv, grh_weyl_law, grh_floor_weyl]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.lintegral_weylRatio_mul"
  module: "New.RealPlace.LevelGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LevelGauge.lean"
  lines: "144-155"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and put $`k=|\kappa|`$ ([number of indices of the shape](../definitions/grh_shape_k.md)). Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, write $`G`$ for the unitary group of $`J_T`$, and let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), with [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge0}`$ from floor $`0`$.

Let $`j\in\mathbb N`$ with $`j\le\varrho`$, let $`p,q\colon\mathbb N\to A^\times`$, and let $`w_q^{-1}w_p\in G`$ be the [ratio](../definitions/grh_weyl_ratio.md) of the [Weyl elements](../definitions/grh_weyl_elem.md) of length $`j`$. Let $`\Phi\colon G\to[0,\infty]`$ be measurable. Then

```math
\int_G^-\Phi\bigl(w_q^{-1}w_p\,x\bigr)\,d\theta_{\ge0}(x)=\Bigl(\prod_{a=0}^{j-1}\mathrm{mod}_A\bigl(p(a)q(a)^{-1}\bigr)^{k+2(\varrho-a)}\Bigr)\int_G^-\Phi\,d\theta_{\ge0}.
```

## Proof

Throughout, $`p,q`$ and the measurable $`\Phi`$ are fixed, and $`r_l=w_{T,l}(q)^{-1}w_{T,l}(p)`$ denotes the [Weyl ratio](../definitions/grh_weyl_ratio.md) of length $`l`$. We index the hyperbolic pairs as $`(e_{a+1},e^*_{a+1})`$, $`0\le a<\varrho`$, as in the definition of the [floor Weyl element](../definitions/grh_floor_weyl.md). In this indexing the [Weyl element](../definitions/grh_weyl_elem.md) $`w_{T,l}(p)`$ sends $`e_{a+1}\mapsto p(a)e^*_{a+1}`$ and $`e^*_{a+1}\mapsto\overline{p(a)}^{-1}e_{a+1}`$ for $`a< l`$, and fixes all other basis vectors. Write $`\theta_l`$ for the [floor measures](../definitions/grh_floor_measure.md), $`D(a,i)`$ for their [descending convolution](../definitions/grh_desc_conv.md), and $`*`$ for convolution of measures on $`G`$. Then $`\theta_{\ge0}=D(0,\varrho+2)`$.

**Step 0 (standing facts).** (a) *s-finiteness.* The volume of $`A`$ is an additive Haar measure on a locally compact Polish group, hence $`\sigma`$-finite; the same holds for $`\mathrm{vol}_{A^-}`$ and the product volumes. Measures with a measurable density with respect to an s-finite measure, pushforwards of s-finite measures, products and convolutions of s-finite measures, and Dirac measures are s-finite. The measures $`\theta,\mu_H`$ of the level are s-finite by definition. Hence every [Weyl law](../definitions/grh_weyl_law.md) $`\omega_l`$, every Heisenberg measure $`\eta_l`$, every $`\theta_l`$ and every $`D(a,i)`$ is s-finite. So Tonelli's theorem, associativity of convolution, and the convolution formula
```math
\int^- f\,d(\mu*\nu)=\int^-\!\!\int^- f(yx)\,d\nu(x)\,d\mu(y)\qquad(f\ge0\text{ measurable})
```
all hold for them; these are the standard facts for s-finite measures on a measurable group (Mathlib `Measure.lintegral_mconv`, `Measure.mconv_assoc`). Group multiplication on $`G`$ is measurable, so $`x\mapsto\Phi(gx)`$ is measurable for each $`g\in G`$, and $`(y,x)\mapsto\Phi(gyx)`$ is jointly measurable.

(b) *Units.* For $`u\in A^\times`$ we have $`\mathrm{mod}_A(u)\mathrm{mod}_A(u^{-1})=\mathrm{mod}_A(1)=1`$, so $`\mathrm{mod}_A(u)\in(0,\infty)`$. Applying the place axiom on linear changes of variables to the $`1\times1`$ matrix $`(u)`$, whose determinant $`u`$ is a unit, and identifying $`A^{\{0\}}`$ with $`A`$ by the measure-preserving evaluation map, gives
```math
(c\mapsto uc)_*\mathrm{vol}_A=\mathrm{mod}_A(u)^{-1}\,\mathrm{vol}_A .
```
Hence, for measurable $`h\colon A\to[0,\infty]`$, $`\int^- h\,dc=\mathrm{mod}_A(u)\int^- h\,d\bigl((c\mapsto uc)_*\mathrm{vol}_A\bigr)=\mathrm{mod}_A(u)\int^- h(uc)\,dc`$, where the first equality uses $`\mathrm{mod}_A(u)\mathrm{mod}_A(u)^{-1}=1`$ (valid since $`\mathrm{mod}_A(u)\ne0,\infty`$).

(c) *Almost every element is a unit.* By the place structure, $`\mathrm{vol}_A`$-a.e. $`c\in A`$ is a unit.

**Step 1 (induction).** We prove the statement by induction on $`j`$, for the fixed $`\Phi`$.

*Case $`j=0`$.* The Weyl element of length $`0`$ is the identity, so $`r_0=1`$, and the empty product equals $`1`$. Both sides equal $`\int^-\Phi\,d\theta_{\ge0}`$.

*Inductive step.* Assume the statement for $`j`$ and let $`j+1\le\varrho`$; then $`j<\varrho`$ and $`j\le\varrho`$. Put $`u=p(j)q(j)^{-1}\in A^\times`$ and $`e=k+1+2(\varrho-(j+1))`$, which is the exponent $`d_j`$ of the Weyl law $`\omega_j`$ (since $`\varrho-(j+1)\ge0`$); note $`e+1=k+2(\varrho-j)`$. Splitting off the factor $`a=j`$ of the product and applying the induction hypothesis, the right-hand side for $`j+1`$ equals
```math
\mathrm{mod}_A(u)^{k+2(\varrho-j)}\Bigl(\prod_{a=0}^{j-1}\mathrm{mod}_A\bigl(p(a)q(a)^{-1}\bigr)^{k+2(\varrho-a)}\Bigr)\int^-\Phi\,d\theta_{\ge0}
=\mathrm{mod}_A(u)^{e+1}\int^-\Phi(r_jx)\,d\theta_{\ge0}(x).
```
So it suffices to prove
```math
\int^-\Phi(r_{j+1}x)\,d\theta_{\ge0}(x)=\mathrm{mod}_A(u)^{e+1}\int^-\Phi(r_jx)\,d\theta_{\ge0}(x).\qquad\text{(1)}
```

**Step 2 (splitting off the Weyl law at floor $`j`$).** Since $`\varrho+2=j+(\varrho-j+2)`$, [splitting a descending convolution](grh_desc_conv_add.md) (with $`a=0`$, $`i=j`$) gives $`\theta_{\ge0}=D(j,\varrho-j+2)*D(0,j)`$. As $`j<\varrho`$, the [successor formula for floor measures](grh_desc_conv_floor_measure_succ.md) (with $`l=j`$, $`i=\varrho-j+1`$) gives $`D(j,\varrho-j+2)=(\omega_j*D(j+1,\varrho-j+1))*\eta_j`$. By associativity of convolution (Step 0(a)),
```math
\theta_{\ge0}=\omega_j*\mu,\qquad \mu=D(j+1,\varrho-j+1)*\bigl(\eta_j*D(0,j)\bigr),
```
with $`\mu`$ s-finite. Let $`g\in G`$. By the convolution formula, then the definition $`\omega_j=(c\mapsto s_j(c)^{-1})_*\bigl(\mathrm{mod}_A(c)^e\,dc\bigr)`$ with the change of variables for a pushforward (the map $`c\mapsto s_j(c)^{-1}`$ is measurable by [measurability of the floor Weyl map](grh_measurable_floor_weyl.md) and of inversion), and then the integral against a measure with the measurable density $`\mathrm{mod}_A^e`$,
```math
\int^-\Phi(gx)\,d\theta_{\ge0}(x)=\int^-_A\mathrm{mod}_A(c)^e\,I_g(c)\,dc,\qquad I_g(c)=\int^-\Phi\bigl(g\,s_j(c)^{-1}x\bigr)\,d\mu(x).\qquad\text{(2)}
```
Here $`I_g`$ is measurable in $`c`$ by Tonelli, since $`(c,x)\mapsto\Phi(g\,s_j(c)^{-1}x)`$ is jointly measurable; this justifies each step.

**Step 3 (change of variables $`c\mapsto uc`$).** Apply (2) with $`g=r_{j+1}`$ and then Step 0(b) to the measurable function $`h(c)=\mathrm{mod}_A(c)^eI_{r_{j+1}}(c)`$. Since $`\mathrm{mod}_A`$ is multiplicative, $`\mathrm{mod}_A(uc)^e=\mathrm{mod}_A(u)^e\mathrm{mod}_A(c)^e`$, and therefore
```math
\int^-\Phi(r_{j+1}x)\,d\theta_{\ge0}(x)=\mathrm{mod}_A(u)\int^-_A\mathrm{mod}_A(uc)^e\,I_{r_{j+1}}(uc)\,dc=\mathrm{mod}_A(u)^{e+1}\int^-_A\mathrm{mod}_A(c)^e\,I_{r_{j+1}}(uc)\,dc.\qquad\text{(3)}
```

**Step 4 (the matrix identity).** We claim that for every unit $`c\in A^\times`$,
```math
r_{j+1}\,s_j(uc)^{-1}=r_j\,s_j(c)^{-1}.\qquad\text{(4)}
```
By the definition of the Weyl element, $`w_{T,l}(q)^{-1}`$ sends $`e_{a+1}\mapsto\overline{q(a)}e^*_{a+1}`$ and $`e^*_{a+1}\mapsto q(a)^{-1}e_{a+1}`$ for $`a< l`$ and fixes the other basis vectors. Composing, $`r_l`$ sends $`e_{a+1}\mapsto p(a)q(a)^{-1}e_{a+1}`$ and $`e^*_{a+1}\mapsto\overline{p(a)}^{-1}\overline{q(a)}\,e^*_{a+1}`$ for $`a<\min(l,\varrho)`$, and fixes all other basis vectors. Since $`j<\varrho`$, $`r_{j+1}`$ and $`r_j`$ agree on every basis vector except $`e_{j+1},e^*_{j+1}`$, which $`r_j`$ fixes and $`r_{j+1}`$ scales: $`r_{j+1}e_{j+1}=ue_{j+1}`$ and $`r_{j+1}e^*_{j+1}=\bar u^{-1}e^*_{j+1}`$ (as $`A`$ is commutative and the involution is multiplicative, $`\overline{p(j)}^{-1}\overline{q(j)}=\overline{u^{-1}}=\bar u^{-1}`$). For a unit $`c'`$ and $`j<\varrho`$, the floor Weyl element gives $`s_j(c')^{-1}e_{j+1}=\overline{c'}\,e^*_{j+1}`$ and $`s_j(c')^{-1}e^*_{j+1}=c'^{-1}e_{j+1}`$, and $`s_j(c')^{-1}`$ fixes the other basis vectors. Now $`uc`$ is a unit, and we evaluate both sides of (4) on the basis:
- $`e_{j+1}`$: the left side gives $`\overline{uc}\,r_{j+1}e^*_{j+1}=\bar u\bar c\,\bar u^{-1}e^*_{j+1}=\bar c\,e^*_{j+1}`$, and the right side gives $`\bar c\,r_je^*_{j+1}=\bar c\,e^*_{j+1}`$.
- $`e^*_{j+1}`$: the left side gives $`(uc)^{-1}r_{j+1}e_{j+1}=(uc)^{-1}u\,e_{j+1}=c^{-1}e_{j+1}`$, and the right side gives $`c^{-1}r_je_{j+1}=c^{-1}e_{j+1}`$.
- Any other basis vector $`b`$: both Weyl factors fix $`b`$, and $`r_{j+1}b=r_jb`$.

Two matrices that agree on a basis are equal, which proves (4).

**Step 5 (conclusion).** By (4), $`I_{r_{j+1}}(uc)=I_{r_j}(c)`$ for every unit $`c`$, hence for $`\mathrm{vol}_A`$-a.e. $`c`$ by Step 0(c). So the last integral in (3) equals $`\int^-_A\mathrm{mod}_A(c)^eI_{r_j}(c)\,dc`$, which is $`\int^-\Phi(r_jx)\,d\theta_{\ge0}(x)`$ by (2) with $`g=r_j`$. This proves (1) and completes the induction. $`\blacksquare`$

## Formalization

```lean
lemma lintegral_weylRatio_mul {p q} : j ≤ 𝔰.ϱ → Measurable Φ → ∫⁻ x, Φ (weylRatio j p q *
  x) ∂F.upperMeasure 0 = (∏ a ∈ .range j, md (p a / q a).1 ^ (𝔰.k + 2 * (𝔰.ϱ - a))) * ∫⁻ x,
  Φ x ∂F.upperMeasure 0
```
