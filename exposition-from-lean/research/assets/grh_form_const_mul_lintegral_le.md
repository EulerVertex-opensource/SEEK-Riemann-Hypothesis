---
type: lemma
title: "Normalized integral bound for the real-place cut Bessel form"
status: draft
source:
  kind: note
depends_on: [grh_is_cut_complex_level, grh_form_majorant_sq_le, grh_has_fibre_bound_floor_quadric, grh_volume_exponent_eq, grh_gap_has_mat_size_sub_one_of_floor_values, grh_gap_lintegral_positions_le, grh_haar_ratio_spec, grh_floor_mass_le_one]
uses_definitions: [lib_unitary_group_volume, grh_is_bessel, grh_bessel_quot_measure, grh_shape_k, grh_form_const, grh_band_const, grh_shape_n, grh_real_place_sizes_gauge, grh_floor_modulus, grh_pairing_norm, grh_upper_measure, grh_wave, grh_real_place_sizes, grh_is_cut_pair, grh_is_bessel_function, grh_in_cut, grh_group_measure, grh_is_head, grh_form_majorant, grh_self_norm_product, grh_pivot_modulus, grh_self_norm, grh_stack_measure, grh_haar_ratio, grh_head_density, grh_floor_mass_le, grh_floor_values]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutBessel.formConst_mul_lintegral_le"
  module: "New.RealPlace.ComplexShells"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexShells.lean"
  lines: "56-101"
  statement_hash: "edc94cb909ed"
  proof_hash: "e067ba2a18de"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is finite, and $`k_0\in\kappa`$. Put $`N=\varrho+1`$, $`k=|\kappa|`$, and $`r=2\varrho+k+1`$. Let $`G_1`$ be the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity form on $`X_0=\mathbb C^\kappa`$, and the form $`-1`$ on the remaining line. Write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](../definitions/grh_bessel_quot_measure.md), the measure on $`G_1`$ obtained by weighting its Haar measure with the chosen cutoff for the left action of the Bessel unipotent subgroup $`\mathsf U`$.

Fix $`j,s,n\in\mathbb N`$, a finite index set $`I`$, continuous maps $`F,F_0:G_1\to\mathbb C^I`$, a group homomorphism $`\mathrm{rep}:U(X_0)\to U(\mathbb C^I)`$, sequences $`p,q:\mathbb N\to\mathbb C^\times`$, real numbers $`\rho,Y,t,\varepsilon,b`$, and a function $`W:G_1\to\mathbb C^I`$. Equip $`\mathbb C^I`$ with its Euclidean norm. Assume that $`h_F`$ witnesses that $`F`$ is a cut Bessel function for $`(\mathrm{rep},\rho,s,b,F_0,n)`$, and that $`j\le\varrho`$. Thus $`(F_0,F)`$ is a [cut pair](../definitions/grh_is_cut_pair.md) for $`(b,n,\mathrm{rep})`$, and $`(\rho,s,b)`$ satisfies the [real-place size conditions](../definitions/grh_real_place_sizes.md) for $`\mathfrak s`$, namely

```math
\rho=b^{6N+2},\qquad 8r\le\rho,\qquad k=s+3N+2,\qquad 10^9N^3< s,\qquad N^7\le k,\qquad 10^8\le\varrho,\qquad 2\le b.
```

In the cut-pair condition, both functions are [Bessel functions](../definitions/grh_is_bessel_function.md) for $`\mathrm{rep}`$. The full function $`F_0`$ is integrable for $`d\dot g_{\mathfrak s}`$, its squared-norm integral is $`|I|`$, and the squared-norm integral of $`F`$ is at most $`|I|`$. At every point $`y`$ where $`F`$ is nonzero, $`y`$ [lies in the cut](../definitions/grh_in_cut.md) for $`b`$. The squared-norm integral of $`F-F_0`$ is at most $`b^{-10r^2}|I|`$. The condition also supplies a measurable, left $`\mathsf U`$-invariant function $`A:G_1\to[0,\infty]`$ and a finite measure $`m`$ on $`G_1`$. For every $`y\in G_1`$ and each $`H\in\{F_0,F\}`$, one has $`a(y)\|H(y)\|\le A(y)`$, where $`a(y)=1`$ if $`F_0(y)=F(y)`$ and $`a(y)=b^{3r^3n}`$ otherwise. For every $`y`$, one has $`A(y)\le m\{g:yg\text{ lies in the cut for }b\}`$, and $`m(G_1)\int^\infty A\,d\dot g_{\mathfrak s}\le b^{2r^3}|I|`$.

Assume $`I`$ is nonempty and $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`1`$. That is, $`W`$ is strongly measurable and bounded, and $`W(uy)=\exp(\sigma(u)-\overline{\sigma(u)})W(y)`$ for every $`u\in\mathsf U`$ and $`y\in G_1`$, where $`\sigma(u)`$ sums the entries just above the diagonal on the frame $`(e_1,\ldots,e_\varrho,z)`$. Let $`[a]_+=\max(a,0)`$ denote the conversion of a real scalar to $`[0,\infty]`$. Assume

```math
\int_{G_1}^{\infty}\|W(y)\|^2\,d\dot g_{\mathfrak s}(y)\le [\varepsilon]_+^2|I|,\qquad 0\le\varepsilon.
```

Given $`\rho\le Y`$, let $`L_{\mathbb C}`$ be the complex level attached to the size conditions of $`h_F`$, let $`\mathsf M`$ be its [group measure](../definitions/grh_group_measure.md), and write $`\mathsf G_R`$ for its [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) at any $`R\ge\rho`$. The size-$`a`$ scalars of $`\mathsf G_R`$ have modulus at most $`R^a`$, and its gauge constant is $`R^2`$. Assume $`p`$ and $`q`$ are [heads](../definitions/grh_is_head.md) of length $`j`$ for $`\mathsf G_Y`$, so for each $`0\le\ell\le j`$ the inverse of each prefix product $`\prod_{a=0}^{\ell-1}p(a)`$ and $`\prod_{a=0}^{\ell-1}q(a)`$ has modulus at most $`Y`$. Assume that for every $`y\in G_1`$ with $`W(y)\ne0`$, the coset $`Q_jy`$ meets the box $`\{g\in G_1:\|g\|_{\mathrm{op}}\le\rho\}`$, where $`Q_j`$ is the subgroup unitriangular on the first $`j`$ frame vectors.

Use the [form majorant](../definitions/grh_form_majorant.md) $`\mathcal Q^+_j(x)`$ of $`L_{\mathbb C}`$ for $`(p,q,F,W)`$ and the [gauge-normalized self-norm product](../definitions/grh_self_norm_product.md) $`\mathsf D_j(x)=\mathsf D_j(p,q,F,W;x)`$ for the gauge $`\mathsf G_Y`$. More explicitly, let $`w_p,w_q`$ be the Weyl elements for $`p,q`$ of length $`j`$. Set $`K_0(u,v)=\langle F(u),F(v)\rangle`$ and $`K_1(u,v)=\langle F(u),W(w_q^{-1}w_pv)\rangle`$, with the inner product conjugate-linear in its first argument. If $`\lvert K\rvert_j(u,v)`$ is the [pivot modulus](../definitions/grh_pivot_modulus.md) and $`\mathsf Z_a(K;x)`$ is the [self-norm](../definitions/grh_self_norm.md) for $`L_{\mathbb C}`$, then

```math
\begin{aligned}
\mathcal Q^+_j(x)&=\int_{G_1}^{\infty} \lvert K_0\rvert_j(u,ux)\,\lvert K_1\rvert_j(w_p^{-1}u,w_p^{-1}ux)\,d\mathsf m_j(u),\\
\mathsf D_j(x)&=\left(\prod_{a=0}^{j-1}\mathrm{mod}^{(a)}(p(a)^{-1})\right)^2 (Y^2)^{3\cdot10^6N^3} \mathsf Z_0(K_0;x)\mathsf Z_j(K_1;x),
\end{aligned}
```

where $`\mathsf m_j`$ is the [stack measure](../definitions/grh_stack_measure.md) and $`\mathrm{mod}^{(a)}`$ is the [floor modulus](../definitions/grh_floor_modulus.md) of $`L_{\mathbb C}`$.

For any $`f:G_1\to[0,\infty]`$, suppose $`1\le t`$, $`f(x)\le \mathcal Q^+_j(x)`$ for every $`x\in G_1`$, and for every $`x\in G_1`$ one has the implication

```math
1< t\quad\Longrightarrow\quad f(x)^2\le \left[\frac{(\pi\rho^{24})^k}{t^s}\right]_+^2\mathsf D_j(x).
```

Let $`\mathrm{vol}U(d)=\prod_{a=0}^{d-1}2\pi^{a+1}/a!`$ be the [volume of the compact unitary group](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md), let $`\lambda_{\mathrm{Haar}}`$ be the positive finite [Haar ratio](../definitions/grh_haar_ratio.md) of $`L_{\mathbb C}`$, and let the [normalization constant](../definitions/grh_form_const.md) $`c_{\mathrm{cut}}`$, the [band constant](../definitions/grh_band_const.md) $`\Theta_{\mathfrak s}`$, and the [head density](../definitions/grh_head_density.md) $`\kappa_j`$ be

```math
c_{\mathrm{cut}}=\frac{\mathrm{vol}U(k)/\mathrm{vol}U(r)}{(\lambda_{\mathrm{Haar}}|I|)^2},\qquad \Theta_{\mathfrak s}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\pi^{(2\varrho+1)k},\qquad \kappa_j=\prod_{a=0}^{j-1}|p(a)q(a)|^{k-1+2(\varrho-a)}.
```

Then

```math
[|c_{\mathrm{cut}}|]_+\left(\kappa_j\int_{G_1}^{\infty} f(x)\,d\mathsf M(x)\right)
\le \left[\Theta_{\mathfrak s} Y^{10^9N^4}\rho^{24k}\frac{t^{9900000N^3}}{t^s}\varepsilon\right]_+.
```

For any $`h\colon G_1\to[0,\infty]`$, the notation $`\int^\infty h\,d\mu`$ denotes the lower Lebesgue integral, the supremum of $`\int u\,d\mu`$ over nonnegative measurable simple functions $`u\le h`$. All empty products are $`1`$.

## Proof

The complex level has unit $`1`$ and all of $`G_1`$ as its position set. Its group measure $`\mathsf M`$ is Haar. By [the cut property](grh_is_cut_complex_level.md) of $`F`$ at the complex level, $`F`$ is cut for this level. In particular, $`F`$ is Bessel of frequency $`1`$, and whenever $`F(y)\ne0`$ there is a $`u\in\mathsf U`$ with $`uy`$ in the box. By [the computation of the volume exponent](grh_volume_exponent_eq.md), the volume exponent of the level is $`s`$. The numerical conditions give $`4\le\rho\le Y`$.

Write $`\omega=\theta_{\ge 0}`$ for the [upper measure](../definitions/grh_upper_measure.md) of $`L_{\mathbb C}`$ at $`0`$ and $`m_I=|I|`$. For $`H=F,W`$, the function $`\|H\|^2`$ is measurable by strong measurability and is left $`\mathsf U`$-invariant by the Bessel law and the unit modulus of the character. Thus [the Haar normalization of the complex level](grh_haar_ratio_spec.md), the cut-pair norm bound, and the hypothesis on $`W`$ give

```math
\int_{G_1}^{\infty}\|F\|^2\,d\omega\le\lambda_{\mathrm{Haar}} m_I,
\qquad
\int_{G_1}^{\infty}\|W\|^2\,d\omega\le\lambda_{\mathrm{Haar}}\varepsilon^2m_I.
```

Let $`\mathcal N_{L_{\mathbb C}}(H,H')`$ denote the [squared pairing integral](../definitions/grh_pairing_norm.md) for the complex level. The inner-product inequality bounds its integrand by $`\|H(u)\|^2\|H'(v)\|^2`$. Integrating first in $`v`$ and then in $`u`$ bounds $`\mathcal N_{L_{\mathbb C}}(F,F)`$ by $`(\lambda_{\mathrm{Haar}} m_I)^2`$ and $`\mathcal N_{L_{\mathbb C}}(F,W)`$ by $`\varepsilon^2(\lambda_{\mathrm{Haar}} m_I)^2`$. Set $`B=\varepsilon(\lambda_{\mathrm{Haar}} m_I)^2`$. The product of the two pairing norms is at most $`B^2`$.

For $`i\ge0`$ put $`T_i=tY^{11Ni}`$ and $`R_i=T_{i+1}^{99N}`$. Each $`R_i\ge\rho`$. Let $`P_i=C^{\mathsf G_{R_i}}_{\mathrm{pos}}`$ be the positions of size one for $`\mathsf G_{R_i}`$, so $`x\in P_i`$ exactly when every entry of $`x-1`$ has modulus at most $`R_i`$. Each $`P_i`$ is closed, since the finitely many matrix entries of $`x-1`$ depend continuously on $`x`$. These measurable sets cover $`G_1`$ because $`R_i\to\infty`$ and each matrix has finitely many entries. Set $`S_i=P_i\setminus\bigcup_{h< i}P_h`$. These sets partition $`G_1`$ and satisfy $`S_i\subseteq P_i`$.

We show for every $`i`$ and $`x\in S_i`$ that $`f(x)^2\le e_i^2\mathsf D_j(x)`$, where

```math
e_i=\frac{(\pi\rho^{24})^k\rho^{9999N}}{T_i^s}.
```

If $`i=0`$ and $`t>1`$, this follows from the assumed pointwise bound, since $`T_0=t`$ and $`\rho^{9999N}\ge1`$. In the other cases, use [the squared bound for the form majorant under a floor-volume cap](grh_form_majorant_sq_le.md) with gauge $`\mathsf G_Y`$ and with $`\sigma_i`$ equal to the area of the open complex ball of radius $`T_i^{-1}`$. Thus $`\sigma_i=\pi/T_i^2`$. For its floor-mass parameter take $`V=\rho^{2574N+24(k-1)}`$. Indeed, apply [the fibre bound for the floor quadric measure](grh_has_fibre_bound_floor_quadric.md) at the index $`j< N`$ and size index $`7`$ using $`\mathsf G_\rho`$. In [the uniform floor-mass bound from a fibre bound at size seven](grh_floor_mass_le_one.md) the resulting fibre bound is $`(\rho^2)^{99N(7+6)}`$. The other factor is the volume of the size-$`11`$ scalars to the power $`|\kappa\setminus\{k_0\}|=k-1`$. By the volume condition of the gauge that volume is at most $`(\rho^2)^{12}`$. Their product shows that the floor-$`j`$ mass of $`1`$ over near translates is at most $`V`$ (in the sense of [the floor-mass bound](../definitions/grh_floor_mass_le.md)), and $`V\ge1`$.

The remaining premise of the squared form-majorant bound concerns the case $`\sigma_i<1`$. It requires that for every $`y`$ with $`\langle F(y),F(yx)\rangle\ne0`$, for which $`w_p^{-1}y`$ and $`w_q^{-1}yx`$ are near at $`j`$, there is an index $`a`$ with $`j\le a<\varrho`$ and

```math
\mathrm{vol}\bigl(\mathfrak g_a(y,yx)\bigr)\le\sigma_i,
```

where $`\mathfrak g_a(y,yx)`$ is the set of [floor values](../definitions/grh_floor_values.md). When $`i=0`$ in this branch, $`t=1`$ and hence $`\sigma_0=\pi>1`$. Now suppose $`i\ge1`$, fix a $`y`$ satisfying the premises, and suppose the required $`a`$ does not exist. For every $`a`$ with $`j\le a<\varrho`$, the floor-value set then has volume greater than $`\sigma_i`$. Monotonicity of volume shows it is not contained in the open ball of radius $`T_i^{-1}`$. Choose a value $`c`$ outside this ball. Then $`c\ne0`$ and $`|c^{-1}|\le T_i`$.

Apply the [lemma that bounds the size](grh_gap_has_mat_size_sub_one_of_floor_values.md) of $`x-1`$ through the inverse floor values, with the heads in $`\mathsf G_Y`$ and both the box-difference and inverse floor-value bounds in $`\mathsf G_{T_i}`$. This latter gauge exists because $`T_i\ge Y\ge\rho`$. The size comparison in the lemma follows from $`Y^{10N}\le T_i`$, since $`i\ge1`$ and $`t\ge1`$. The nonzero inner product implies $`F(y)\ne0`$ and $`F(yx)\ne0`$. The cut property supplies $`u,v\in\mathsf U`$ with $`uy`$ and $`v(yx)`$ in the box. By the box condition for the [closed-disk gauge](../definitions/grh_real_place_sizes_gauge.md) $`\mathsf G_Y`$, every entry of each matrix has modulus at most $`Y`$. Thus every entry of $`v(yx)-uy`$ has modulus at most $`2Y\le Y^2\le T_i^2`$. Since the level unit is $`1`$, the scaled difference is $`v(yx)-uy`$ itself and has size $`2`$ in $`\mathsf G_{T_i}`$. Together with the two near conditions and the inverse floor-value bounds, the lemma gives size $`99N`$ for $`x-1`$ in $`\mathsf G_{T_i}`$. In other words, every entry has modulus at most $`T_i^{99N}=R_{i-1}`$. This puts $`x`$ in $`P_{i-1}`$, contrary to $`x\in S_i`$. The argument also covers $`j=\varrho`$, when the universal condition on inverse floor values has an empty index set.

We may therefore apply the squared form-majorant bound. Using $`f\le \mathcal Q^+_j`$ gives $`f(x)^2\le\sigma_i^sV^2\mathsf D_j(x)`$. Since $`s\le 2k`$, $`\pi\ge1`$, and $`\rho\ge1`$, we have

```math
\sigma_i^sV^2=\frac{\pi^s\rho^{5148N+48(k-1)}}{T_i^{2s}}
\le \frac{\pi^{2k}\rho^{19998N+48k}}{T_i^{2s}}=e_i^2.
```

This proves the pointwise estimate on all $`S_i`$.

Use the [bound for integrals over a set of positions](grh_gap_lintegral_positions_le.md) on $`S_i`$ with gauges $`\mathsf G_Y`$ and $`\mathsf G_{R_i}`$, pairing parameter $`B`$, and pointwise coefficient $`e_i`$. The cut hypothesis, the Bessel hypothesis with the level unit equal to $`1`$, $`j\le\varrho`$, and the head condition for $`q`$ supply the other premises. All the floor moduli at the level unit are $`1`$. The complex place has Plancherel constant $`\pi^2`$, the orthonormal index set has $`k-1`$ elements, and the two gauge constants are $`Y^2`$ and $`R_i^2=T_{i+1}^{198N}`$. Put $`E=9900000N^3`$. The bound from the lemma is

```math
\kappa_j\int_{S_i}^{\infty} f\,d\mathsf M\le e_i\pi^{2(k-1)\varrho}Y^{3000000N^3+2}T_{i+1}^{E}B.
```

All scalar coefficients here are finite and nonnegative. The Haar ratio is positive and finite by [the Haar normalization of the complex level](grh_haar_ratio_spec.md), and $`m_I>0`$. Consequently $`c_{\mathrm{cut}}>0`$ and $`c_{\mathrm{cut}}B=(\mathrm{vol}U(k)/\mathrm{vol}U(r))\varepsilon`$, including when $`\varepsilon=0`$. Multiplying the last bound by $`c_{\mathrm{cut}}`$ and using $`k+2(k-1)\varrho\le(2\varrho+1)k`$ yields

```math
c_{\mathrm{cut}}\kappa_j\int_{S_i}^{\infty}f\,d\mathsf M
\le \Theta_{\mathfrak s}\rho^{24k}\varepsilon\,\rho^{9999N}Y^{3000000N^3+2}\frac{T_{i+1}^{E}}{T_i^s}.
```

The last ratio is $`(t^E/t^s)Y^{11NE-11Ni(s-E)}`$. Since $`s>10^9N^3`$, we have $`11N(s-E)\ge1`$, and $`Y^{-11Ni(s-E)}\le 2^{-i}`$. Also $`\rho\le Y`$ and, since $`N\ge1`$,

```math
9999N+3000000N^3+2+11NE+1\le 10^9N^4.
```

Using $`Y\ge2`$ to absorb the extra factor $`2`$ gives the shell bound

```math
c_{\mathrm{cut}}\kappa_j\int_{S_i}^{\infty}f\,d\mathsf M
\le 2^{-(i+1)}\Theta_{\mathfrak s} Y^{10^9N^4}\rho^{24k}\frac{t^E}{t^s}\varepsilon.
```

Let $`u\le f`$ be any nonnegative measurable simple function. The shells $`S_i`$ form a countable measurable partition, so $`\int u\,d\mathsf M=\sum_i\int_{S_i}u\,d\mathsf M`$. Each restriction of $`u`$ to $`S_i`$ is a simple minorant of $`f`$ there, hence its integral is at most $`\int_{S_i}^{\infty}f\,d\mathsf M`$. Taking the supremum over $`u`$ gives $`\int_{G_1}^{\infty}f\,d\mathsf M\le\sum_i\int_{S_i}^{\infty}f\,d\mathsf M`$. Multiply by the fixed nonnegative factors $`c_{\mathrm{cut}}\kappa_j`$ and sum the shell bounds. The weights $`2^{-(i+1)}`$ sum to $`1`$. This gives the asserted inequality in $`[0,\infty]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexShells.lean#L56-L101)

```lean
/-- Let F be cut, j ≤ ϱ, p, q heads for L ≥ ρ, W Bessel, supported on points near at j, ‖W‖₂² ≤
ε²|I|, ε ≥ 0, t ≥ 1, f ≤ `Level.formMajorant`, and f² ≤ (π^kρ^{24k}t^{−s})²`Gauge.selfNormProduct`
if t > 1. Then `IsCutBessel.formConst`·κ_j∫ f d𝖬 ≤ ΘL^{10⁹(ϱ+1)⁴}ρ^{24k}t^{9.9·10⁶(ϱ+1)³−s}ε, with k
= rank X₀, κ_j = `Level.headDensity`, Θ = `Shape.bandConst`. -/
lemma formConst_mul_lintegral_le [Nonempty I] (hW : Place.IsBessel W 1)
  (hε : ∫⁻ y, ‖W y‖ₑ ^ 2 ∂besselQuotMeasure ≤ .ofReal ε ^ 2 * card I) (ε0 : 0 ≤ ε) {hL : ρ ≤
  L} (hp : (hF.gauge hL).IsHead j p) (hq : (hF.gauge hL).IsHead j q) (hs : ∀ {y}, W y ≠ 0 →
  hF.complexLevel.IsNear j y) {f} (ht : 1 ≤ t) (hf : f ≤ hF.complexLevel.formMajorant j p q F W)
  (h : ∀ {x}, 1 < t → f x ^ 2 ≤ .ofReal ((π * ρ ^ 24) ^ 𝔰.k / t ^ s) ^ 2 *
  (hF.gauge hL).selfNormProduct j p q F W x) : ‖(hF.formConst : ℂ)‖ₑ * (hF.complexLevel.headDensity
  j p q * ∫⁻ x, f x ∂hF.complexLevel.groupMeasure) ≤ .ofReal (𝔰.bandConst * L ^ (10 ^ 9 * 𝔰.n ^ 4) *
  ρ ^ (24 * 𝔰.k) * t ^ (9900000 * 𝔰.n ^ 3) / t ^ s * ε) := by
  obtain ⟨⟨l, _, _⟩ : 2 ≤ L ∧ 1 ≤ ρ ∧ 1 ≤ L, c, _, ⟨_, _⟩, -, N, -⟩ := by bound [hF.ten_le],
    hF.isCut_complexLevel, one_le_two.trans two_le_pi, hF.haarRatio_spec
  let T i := t * L ^ (11 * 𝔰.n * i)
  have o i a b (h : a ≤ 11 * 𝔰.n * i * b := by lia) : L ^ a ≤ T i ^ b := by
    grw [h, pow_mul, ← one_mul (L ^ _), ht]
  have g i b := hL.trans (pow_one L ▸ o (.succ i) 1 (.succ b))
  grw [← mul_one (ENNReal.ofReal _), ← setLIntegral_univ, ← Set.iUnion_eq_univ_iff (f := fun i ↦
    (hF.gauge (g i (99 * 𝔰.ϱ + 98))).positionsOfSize).2 fun x ↦
    (pow_unbounded_of_one_lt _ (by linarith)).imp
    fun i e ↦ ⟨⟨⟩, fun _ _ ↦ (norm_apply_le_l2_opNorm ..).trans (e.le.trans ((o _ i _).trans_eq
    (pow_mul ..)))⟩, ← iUnion_disjointed, lintegral_iUnion_le, ← tsum_two_zpow_neg_add_one]
  simp [← ENNReal.tsum_mul_left, disjointed]; gcongr 1 with i; grw [lintegral_positions_le _ _ c hW
    hj hq (Θ := .ofReal ε * (hF.haarRatio * card I) ^ 2) ?_ sdiff_le (e := .ofReal
    ((π * ρ ^ 24) ^ 𝔰.k * ρ ^ (9999 * 𝔰.n) / T i ^ s)) fun x m ↦ ?_]
  have := @toReal_ne_zero
  simp (disch := finiteness) [RealPlaceSizes.gauge, floorModulus, ← toReal_le_toReal,
    *, T, formConst, bandConst, volU, field,
    mul_pow, ← pow_mul, abs_of_nonneg, ENNReal.zpow_sub, ENNReal.zpow_neg]
  nth_grw 1 [tsub_le_self, l, l, hL, ← hF.mul_cube_lt_s]; ring_nf; gcongr <;> omega
  repeat grw [Level.pairingNorm, (ofReal_norm _).ge, norm_inner_le_norm]
  simp +contextual [mul_pow, lintegral_mul_const, N, hW.2, c.law, -upperMeasure, enorm_smul,
    ← ofReal_norm (wave _), hW.stronglyMeasurable.enorm.pow, c.stronglyMeasurable.enorm.pow]
  grw [hε, hF.lintegral_sq_cut_le]; ring_nf; rfl
  by_cases i = 0 ∧ 1 < t; grw [h] <;> bound
  grw [hf x, formMajorant_sq_le _ c hW hj hp ⟨⟩
    (by grw [hF.gauge.floorMassLe_one ⟨j, by lia⟩ hasFibreBound_floorQuadric ·, volume_le]) (σ :=
    volume (Metric.ball (0 : ℂ) (T i)⁻¹)) (by bound) hs fun z _ a b d ↦ ?_, hF.volumeExponent_eq]
  gcongr; simp (disch := finiteness) [RealPlaceSizes.gauge,
    ← toReal_le_toReal]; ring_nf; gcongr <;> grind [RealPlaceSizes]
  cases i; simp_all [T, ht.antisymm', ← NNReal.coe_lt_one, not_lt_of_ge]
  contrapose m
  simpa using fun _ ↦ ⟨_, le_rfl, ⟨⟩, by simpa [RealPlaceSizes.gauge, HasMatSize] using!
    ((hF.gauge (g _ 0)).hasMatSize_sub_one_of_floorValues _ hj hp hq (by
    simpa [RealPlaceSizes.gauge] using fun _ _ ↦
      (o _ _ 1).trans') ((c.2 (by aesop)).imp fun u ⟨h, j⟩ ↦ ⟨h, (c.2 (by aesop)).imp fun v ⟨k, l⟩ ↦
    ⟨k, j, l, by simpa using (hasMatSize_box _ l).sub (hasMatSize_box _ j)⟩⟩)
    b d fun a h ↦ (Set.not_subset.1 (m ⟨a, h, measure_mono ·⟩)).elim fun c ⟨d, r⟩ ↦ ⟨.mk0 c
    (r <| by simp [·]; bound), d, by simp [RealPlaceSizes.gauge] at r ⊢; grw [← r, inv_inv]⟩)⟩
```
