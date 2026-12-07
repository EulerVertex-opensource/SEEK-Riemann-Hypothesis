---
type: lemma
title: "Integral over positions of size one bounded by the pairing norms"
status: draft
source:
  kind: note
depends_on: [grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_measurable_weighted_square_sum, grh_lintegral_self_norm_le, grh_lintegral_weyl_ratio_mul]
uses_definitions: [grh_place_2, grh_gauge, grh_level_2, grh_group_measure, grh_is_bessel, grh_is_head, grh_pairing_norm, grh_has_mat_size, grh_self_norm_product, grh_head_density, grh_floor_modulus, grh_shape_n, grh_shape_k, grh_self_norm, grh_weighted_square_sum, grh_is_pairing_kernel, grh_translate_pairing, grh_upper_measure, grh_weyl_ratio, grh_global_const, grh_desc_conv, grh_floor_measure, grh_size_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.lintegral_positions_le"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "326-343"
---

## Statement

Let $`A`$, its [place structure](../definitions/grh_place_2.md) $`P`$, $`\iota`$, the shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, $`T`$, $`m`$ and a [level](../definitions/grh_level_2.md) $`F\in\mathcal L(\iota,T,m)`$ be as in the definition of a [gauge](../definitions/grh_gauge.md), and write $`G`$ for the unitary group of $`J_T`$, $`g\in A^\times`$ for the unit of $`F`$, $`B_{\mathrm{box}}\subseteq G`$ for its box, $`C_{\mathrm{pos}}\subseteq G`$ for its positions, $`\mathsf U\le G`$ for the Bessel unipotent subgroup, $`c(A)`$ for the Plancherel constant of $`P`$, and $`n=\varrho+1`$ for the [number of frame vectors](../definitions/grh_shape_n.md). Assume that the [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ of $`F`$ is a Haar measure on $`G`$.

Let $`\Gamma`$ and $`\Gamma'`$ be gauges for $`F`$, with numbers $`\Lambda_\Gamma,\Lambda_{\Gamma'}\in[0,\infty]`$. Let $`I`$ be a finite index set, let $`W,W'\colon G\to\mathbb C^I`$, let $`j\in\mathbb N`$ with $`j\le\varrho`$, and let $`p,q\colon\mathbb N\to A^\times`$. Assume the following.

- $`W`$ is cut for $`F`$: it is a [Bessel function](../definitions/grh_is_bessel.md) of frequency $`g^{-1}`$, and for every $`x\in G`$ with $`W(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$.
- $`W'`$ is a Bessel function of frequency $`g^{-1}`$.
- $`q`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for the size underlying $`\Gamma`$.
- $`\Theta\in[0,\infty]`$ satisfies $`\mathcal N_F(W,W)\,\mathcal N_F(W,W')\le\Theta^2`$, where $`\mathcal N_F`$ is the [squared pairing integral](../definitions/grh_pairing_norm.md).
- $`S\subseteq G`$ consists of positions $`x\in C_{\mathrm{pos}}`$ such that the matrix $`g^{-1}(x-1)`$ [has size](../definitions/grh_has_mat_size.md) $`1`$ with respect to the size underlying $`\Gamma'`$.
- $`e\in[0,\infty]`$ and $`f\colon G\to[0,\infty]`$ satisfy $`f(x)^2\le e^2\,\mathsf D_j(p,q,W,W';x)`$ for every $`x\in S`$, where $`\mathsf D_j`$ is the [gauge-normalized product](../definitions/grh_self_norm_product.md) for $`\Gamma`$.

Then, with $`\kappa_j`$ the [head density](../definitions/grh_head_density.md) of $`p`$ and $`q`$ and $`\mathrm{mod}^{(l)}`$ the [floor modulus](../definitions/grh_floor_modulus.md),
```math
\kappa_j\int^-_S f\,d\mathsf M\le e\Bigl(\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g)\Bigr)\,c(A)^{|\iota|\varrho}\,\Lambda_\Gamma^{1500000\,n^3}\,\Lambda_{\Gamma'}^{50000\,n^2}\,\Theta\,\Lambda_\Gamma ,
```
where $`\int^-_S`$ is the lower integral over $`S`$ (no measurability of $`f`$ is assumed).

## Proof

**Step 0 (notation).** Write $`L=\Lambda_\Gamma`$ and $`L'=\Lambda_{\Gamma'}`$; by the [gauge](../definitions/grh_gauge.md) axioms $`2\le L,L'<\infty`$. Write $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)), and, for $`a<\varrho`$,

```math
e_a=k+1+2\max\{\varrho-(a+1),0\}=k-1+2(\varrho-a).
```

Let $`d=w_q^{-1}w_p`$ be the [ratio of the Weyl elements](../definitions/grh_weyl_ratio.md) of length $`j`$, and let $`K_0(u,v)=\langle W(u),W(v)\rangle`$ and $`K_d(u,v)=\langle W(u),W'(dv)\rangle`$ be the two [translate pairings](../definitions/grh_translate_pairing.md). Write $`\mathsf Z_\ell(K;x)`$ for the [self-norm](../definitions/grh_self_norm.md), $`\theta_{\ge0}`$ for the [upper measure](../definitions/grh_upper_measure.md) from floor $`0`$, and

```math
C_1'=\{x\in C_{\mathrm{pos}}:\ g^{-1}(x-1)\text{ has size }1\text{ for the size of }\Gamma'\},
```

so that $`S\subseteq C_1'`$ by hypothesis. Put

```math
R=\Bigl(\prod_{a=0}^{j-1}\mathrm{mod}^{(a)}\bigl(p(a)^{-1}\bigr)\Bigr)^2,\qquad
\Pi=\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g),\qquad
C'=\prod_{0\le l<\varrho}\Bigl(\mathrm{mod}^{(l)}(g)\,c(A)^{|\iota|}\,(L')^{4600n}\Bigr),
```

```math
M_j=\prod_{a=0}^{j-1}\mathrm{mod}_A\bigl(p(a)q(a)^{-1}\bigr)^{k+2(\varrho-a)},\qquad
Q=\Bigl(\prod_{a=0}^{j-1}q(a)\Bigr)^{-1}\in A^\times,
```

and $`N_1=\mathcal N_F(W,W)`$, $`N_2=\mathcal N_F(W,W')`$ ([squared pairing integrals](../definitions/grh_pairing_norm.md)). By the definition of the [gauge-normalized product](../definitions/grh_self_norm_product.md) and of the [global constant](../definitions/grh_global_const.md), for every $`x`$,

```math
\mathsf D_j(p,q,W,W';x)=R\,L^{3\cdot10^6n^3}\,\mathsf Z_0(K_0;x)\,\mathsf Z_j(K_d;x).
```

The modulus $`\mathrm{mod}_A`$ is multiplicative, so it maps units of $`A`$ to units of $`[0,\infty]`$, i.e. to numbers in $`(0,\infty)`$, and $`\mathrm{mod}_A(u^{-1})=\mathrm{mod}_A(u)^{-1}`$. In particular $`R,M_j,\mathrm{mod}_A(Q)\in(0,\infty)`$. All products below are in $`[0,\infty]`$ with $`0\cdot\infty=0`$; multiplication there is monotone in each factor. Lower integrals over a set $`E`$ are lower integrals for the restriction $`\mathsf M|_E`$, where $`\mathsf M|_E(B)=\mathsf M^*(B\cap E)`$ for measurable $`B`$, with $`\mathsf M^*`$ the outer measure.

**Step 1 (the two kernels).** Since $`W`$ is cut for $`F`$, [the self-pairing lemma](grh_is_pairing_kernel_self.md) shows that $`K_0`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(0,1_G)`$. Since moreover $`W'`$ is a Bessel function of frequency $`g^{-1}`$, [the translate-pairing lemma](grh_is_pairing_kernel_translate_pairing.md), applied to $`j,p,q`$, shows that $`K_d`$ is a pairing kernel for $`(j,d)`$.

**Step 2 (measurability of the self-norms).** By Step 1 and [joint measurability of the weighted square sum](grh_measurable_weighted_square_sum.md), the maps $`(x,g)\mapsto\mathsf b_0(K_0,x;g)`$ and $`(x,g)\mapsto\mathsf b_j(K_d,x;g)`$ on $`G\times G`$ are measurable, where $`\mathsf b_\ell`$ is the [weighted square sum](../definitions/grh_weighted_square_sum.md). The self-norm is $`\mathsf Z_\ell(K;x)=\int^-_G\mathsf b_\ell(K,x;g)\,d\nu_{0,\ell}(g)`$, with $`\nu_{0,\ell}`$ the [descending convolution](../definitions/grh_desc_conv.md) of the [floor measures](../definitions/grh_floor_measure.md) $`\theta_{\ell-1},\dots,\theta_0`$ (and $`\nu_{0,0}=\delta_1`$). Each floor measure is s-finite: $`\theta`$ and $`\mu_H`$ are s-finite by the [level](../definitions/grh_level_2.md) axioms, a Dirac measure is finite, and for $`\ell<\varrho`$ the measure $`\theta_\ell=\omega_\ell*\eta_\ell`$ is built by densities, products and pushforwards from the volume on $`A`$ (a Haar measure on a second countable locally compact group, by the [place structure](../definitions/grh_place_2.md)) and the Haar measure on $`A^-`$, all $`\sigma`$-finite; densities, products, pushforwards and hence convolutions of s-finite measures are s-finite. So $`\nu_{0,\ell}`$ is s-finite, and by Tonelli's theorem for s-finite measures the functions $`x\mapsto\mathsf Z_0(K_0;x)`$ and $`x\mapsto\mathsf Z_j(K_d;x)`$ are measurable. Hence $`x\mapsto\mathsf D_j(p,q,W,W';x)`$ and

```math
h(x)=\bigl(e^2\,\mathsf D_j(p,q,W,W';x)\bigr)^{1/2}
```

are measurable functions $`G\to[0,\infty]`$.

**Step 3 (pass from $`f`$ to $`h`$ and from $`S`$ to $`C_1'`$).** For $`x\in S`$ the hypothesis gives $`f(x)^2\le h(x)^2`$, hence $`f(x)\le h(x)`$, as $`t\mapsto t^2`$ is increasing on $`[0,\infty]`$. Let $`\varphi`$ be a nonnegative measurable simple function with $`\varphi\le f`$. The measurable set $`B=\{\varphi>h\}`$ does not meet $`S`$, so $`\mathsf M|_S(B)=\mathsf M^*(B\cap S)=0`$; thus $`\varphi\le h`$ holds $`\mathsf M|_S`$-almost everywhere and $`\int\varphi\,d\mathsf M|_S\le\int h\,d\mathsf M|_S`$. Taking the supremum over $`\varphi`$ gives $`\int^-_Sf\,d\mathsf M\le\int_Sh\,d\mathsf M`$. Since $`S\subseteq C_1'`$, outer measure is monotone, so $`\mathsf M|_S(B)\le\mathsf M|_{C_1'}(B)`$ for every measurable $`B`$; hence $`\int_Sh\,d\mathsf M\le\int_{C_1'}h\,d\mathsf M`$ (compare the integrals of simple functions below $`h`$). So

```math
\int^-_Sf\,d\mathsf M\le\int_{C_1'}h\,d\mathsf M.
```

**Step 4 (Cauchy–Schwarz).** Put $`u(x)=e^2R\,L^{3\cdot10^6n^3}\,\mathsf Z_0(K_0;x)`$ and $`v(x)=\mathsf Z_j(K_d;x)`$, measurable by Step 2, so that $`h=(uv)^{1/2}=u^{1/2}v^{1/2}`$ (the square root is multiplicative on $`[0,\infty]`$, including the cases with $`0`$ or $`\infty`$). The Cauchy–Schwarz inequality for nonnegative measurable functions (Hölder with exponents $`2,2`$, valid for $`[0,\infty]`$-valued functions) with respect to $`\mathsf M|_{C_1'}`$ gives $`\bigl(\int_{C_1'}h\bigr)^2\le\int_{C_1'}u\cdot\int_{C_1'}v`$. A constant factor in $`[0,\infty]`$ comes out of the integral of a measurable function (monotone convergence), so with Step 3

```math
\Bigl(\int^-_Sf\,d\mathsf M\Bigr)^2\le e^2R\,L^{3\cdot10^6n^3}\int_{C_1'}\mathsf Z_0(K_0;x)\,d\mathsf M(x)\int_{C_1'}\mathsf Z_j(K_d;x)\,d\mathsf M(x).
```

**Step 5 (the two self-norm integrals).** Apply [the self-norm integral bound](grh_lintegral_self_norm_le.md) to the gauge $`\Gamma'`$. The measure $`\mathsf M`$ is Haar, $`C_1(\Gamma')=C_1'`$, and Step 1 supplies the pairing kernels at floors $`0`$ and $`j`$, both at most $`\varrho`$. For a gauge with parameter $`\Lambda`$, the factor multiplying the double integral is
```math
\prod_{0\le l<\varrho}\Bigl(\mathrm{mod}^{(l)}(g)\,c(A)^{|\iota|}\,\Lambda^{4600n}\Bigr).
```
Both applications take $`\Lambda=L'`$, so this factor is $`C'`$ in each. When $`\varrho=0`$, the product is empty and $`C'=1`$.

(a) For $`K_0`$ at floor $`0\le\varrho`$: the number $`c`$ there is $`C'\int^-\int^-|\langle W(x),W(y)\rangle|^2\,d\theta_{\ge0}(y)\,d\theta_{\ge0}(x)=C'N_1`$, so $`\int_{C_1'}\mathsf Z_0(K_0;x)\,d\mathsf M(x)\le n\,C'N_1`$.

(b) For $`K_d`$ at floor $`j\le\varrho`$: here $`c=C'\int^-\bigl(\int^-|\langle W(x),W'(dy)\rangle|^2\,d\theta_{\ge0}(y)\bigr)d\theta_{\ge0}(x)`$. Fix $`x`$. Since $`W'`$ is a Bessel function it is measurable, so $`\Phi_x(y)=|\langle W(x),W'(y)\rangle|^2`$ is a measurable function $`G\to[0,\infty]`$. By [the Weyl-ratio change of variables](grh_lintegral_weyl_ratio_mul.md) (with $`j\le\varrho`$), $`\int^-\Phi_x(dy)\,d\theta_{\ge0}(y)=M_j\int^-\Phi_x\,d\theta_{\ge0}`$. Because $`0< M_j<\infty`$, a measurable simple function $`\varphi`$ lies below a function $`\Psi`$ exactly when $`M_j\varphi`$ lies below $`M_j\Psi`$, so $`\int^-M_j\Psi=M_j\int^-\Psi`$ for every $`\Psi\colon G\to[0,\infty]`$. Applying this to the outer integral gives $`c=C'M_jN_2`$, hence $`\int_{C_1'}\mathsf Z_j(K_d;x)\,d\mathsf M(x)\le n\,C'M_jN_2`$.

Combining with Step 4,

```math
\Bigl(\kappa_j\int^-_Sf\,d\mathsf M\Bigr)^2\le\bigl(\kappa_j^2RM_j\bigr)\,e^2\,L^{3\cdot10^6n^3}\,n^2C'^2\,N_1N_2.
```

**Step 6 (the moduli cancel).** We claim $`\kappa_j^2RM_j=\mathrm{mod}_A(Q)`$. Every index $`a< j`$ satisfies $`a<\varrho`$, so the exponent in the [head density](../definitions/grh_head_density.md) and in the [floor modulus](../definitions/grh_floor_modulus.md) at $`a`$ is $`e_a`$, and $`k+2(\varrho-a)=e_a+1`$. Working in $`(0,\infty)`$, with $`x_a=\mathrm{mod}_A(p(a))`$ and $`y_a=\mathrm{mod}_A(q(a))`$,

```math
\kappa_j^2=\prod_{a< j}(x_ay_a)^{e_a},\qquad
R=\prod_{a< j}\bigl(x_a^{-e_a}x_a^{-1/2}\bigr)^2=\prod_{a< j}x_a^{-2e_a-1},\qquad
M_j=\prod_{a< j}x_a^{e_a+1}y_a^{-e_a-1}.
```

The exponent of $`x_a`$ in the product is $`e_a-2e_a-1+e_a+1=0`$ and that of $`y_a`$ is $`e_a-e_a-1=-1`$. So $`\kappa_j^2RM_j=\prod_{a< j}y_a^{-1}=\mathrm{mod}_A(Q)`$.

Next, $`q`$ is a [head](../definitions/grh_is_head.md) of length $`j`$ for the size of $`\Gamma`$; taking $`\ell=j`$ in its definition, $`Q\in B_1`$. As $`1\in B_1`$ and $`B_1B_1\subseteq B_2`$ (size axioms in the [gauge](../definitions/grh_gauge.md)), $`Q=Q\cdot1\in B_2`$, and the gauge axiom on moduli gives $`\mathrm{mod}_A(Q)\le L^2`$.

**Step 7 (the numerical constants).** We have $`C'^2=\Pi^2\,c(A)^{2|\iota|\varrho}\,L'^{9200n\varrho}`$. Since $`n\le2^n\le L'^n`$ (as $`L'\ge2`$) and $`L'\ge1`$, $`n^2\le L'^{2n}\le L'^{2n^2}`$; and $`9200n\varrho\le9200n^2`$. Hence $`n^2L'^{9200n\varrho}\le L'^{9202n^2}\le L'^{100000n^2}`$, and

```math
n^2C'^2\le\Pi^2\,c(A)^{2|\iota|\varrho}\,L'^{100000n^2}.
```

**Step 8 (conclusion).** By Steps 5–7 and the hypothesis $`N_1N_2\le\Theta^2`$,

```math
\Bigl(\kappa_j\int^-_Sf\,d\mathsf M\Bigr)^2\le e^2\,\Pi^2\,c(A)^{2|\iota|\varrho}\,L^{3\cdot10^6n^3}\,L'^{100000n^2}\,\Theta^2\,L^2
=\Bigl(e\,\Pi\,c(A)^{|\iota|\varrho}\,L^{1500000n^3}\,L'^{50000n^2}\,\Theta\,L\Bigr)^2 .
```

Since $`t\mapsto t^2`$ is strictly increasing on $`[0,\infty]`$, taking square roots gives

```math
\kappa_j\int^-_Sf\,d\mathsf M\le e\Bigl(\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g)\Bigr)c(A)^{|\iota|\varrho}\,\Lambda_\Gamma^{1500000\,n^3}\,\Lambda_{\Gamma'}^{50000\,n^2}\,\Theta\,\Lambda_\Gamma .
```

$`\blacksquare`$

## Formalization

```lean
lemma Gauge.lintegral_positions_le (hq : Γ.IsHead j q) {Θ S e} {f : _ → _} (hΘ :
  F.pairingNorm W W * F.pairingNorm W W' ≤ Θ ^ 2)
  (hS : S ⊆ Γ'.positionsOfSize) (h : ∀ x ∈ S, f x ^ 2 ≤ e ^ 2 * selfNormProduct j p q W W' x Γ) :
  F.headDensity j p q * ∫⁻ x in S, f x ∂F.groupMeasure ≤ (e * ∏ l ∈ range 𝔰.ϱ, F.floorModulus l) *
  P.c ^ (card ι * 𝔰.ϱ) * Γ.Λ ^ (1500000 * 𝔰.n ^ 3) * Γ'.Λ ^ (50000 * 𝔰.n ^ 2) * Θ * Γ.Λ :=
```
