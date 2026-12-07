---
type: lemma
title: "Descent from floor b+1 to the floor form at b"
status: draft
source:
  kind: note
depends_on: [grh_is_pairing_kernel_self, grh_is_pairing_kernel_translate_pairing, grh_upper_pairing_invariant, grh_frame_gram_diag_mul, grh_weyl_elem_mul_left_comm, grh_lintegral_floor_measure_mul_right, grh_mem_unitri_group_of_mem_floor_group, grh_ae_floor_measure_mem]
uses_definitions: [grh_place_2, grh_shape_n, grh_shape_form, grh_split_gram, grh_level_2, grh_bessel_u, grh_is_bessel, grh_gauge, grh_form_majorant, grh_group_measure, grh_floor_measure, grh_head_density, grh_form_integrand_one, grh_weyl_ratio, grh_weyl_elem, grh_stack_measure, grh_floor_form, grh_form_frame_gram, grh_agree_with_one_on, grh_floor_of, grh_is_pairing_kernel, grh_upper_pairing, grh_upper_measure, grh_translate_pairing, grh_pivot_modulus]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Level.integral_succ_floor_eq"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "270-303"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology and a measure-space structure, equipped with a [place structure](../definitions/grh_place_2.md) $`P`$ with modulus $`\mathrm{mod}_A`$, additive character $`\psi`$ and constant $`c`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g`$, box $`B_{\mathrm{box}}`$ and positions $`C_{\mathrm{pos}}`$, and let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Let $`I`$ be a finite index set and let $`W\colon G\to\mathbb C^I`$ be a cut Bessel function for $`F`$: $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$, and whenever $`W(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$. Assume that $`F`$ admits a [gauge](../definitions/grh_gauge.md) $`\Gamma`$. Let $`p,q\colon\mathbb N\to A^\times`$ and $`b\in\{0,\ldots,\varrho\}`$, and assume that the integral of the [form majorant](../definitions/grh_form_majorant.md) is finite:

```math
\int_G^{-}\mathcal Q^+_b(x)\,d\mathsf M(x)<\infty,
```

with $`\mathsf M`$ the [group measure](../definitions/grh_group_measure.md). Let $`\zeta`$ be an s-finite measure on $`G`$ such that $`\zeta`$-almost every element lies in $`Q_{b+1}\cap H_b`$, where $`Q_{b+1}`$ is the subgroup of elements unitriangular on the first $`b+1`$ frame vectors and $`H_b`$ is the subgroup fixing $`e_a`$ and $`e^*_a`$ for every index $`a`$ of floor below $`b`$ (both are subgroups of the form $`\mathrm{GL}(A)_r`$ [↗](../definitions/grh_agree_with_one_on.md) intersected with $`G`$, defined through the [floor](../definitions/grh_floor_of.md) of the indices). Let $`v\colon A\to G`$ and $`\rho\colon A\to[0,\infty]`$ be measurable, with $`\rho(c)<\infty`$ for almost every $`c\in A`$, and assume that the [floor measure](../definitions/grh_floor_measure.md) satisfies

```math
\theta_b=\bigl(c\mapsto v(c)^{-1}\bigr)_*(\rho\,dc)*\zeta .
```

Let $`\eta\in A`$, $`t\in\mathbb C`$, and let $`\Psi\colon A\to\mathbb C`$ satisfy, for almost every $`c\in A`$,

```math
\Psi(c)=t\,\bigl(\kappa_b\,\rho(c)\bigr)\,\psi\bigl(\eta\,Z_T(v(c))_{bb}\bigr)\int_{G\times G}\mathcal Q^{(1)}_{b+1}\bigl(w_q^{-1}w_p,\ w_{T,b}(p)\,v(c),\ h\bigr)\,d\bigl(\mathsf M\otimes((\zeta*\theta_b)*\mathsf m_{0,b})\bigr)(x,h),
```

where $`\kappa_b\in[0,\infty]`$ is the [head density](../definitions/grh_head_density.md) (the product $`\kappa_b\rho(c)`$ is read as a real number, $`\infty`$ becoming $`0`$), $`Z_T`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md), $`\mathcal Q^{(1)}_{b+1}`$ is the [integrand](../definitions/grh_form_integrand_one.md) for $`W`$ at the point $`x`$, $`w_q^{-1}w_p`$ is the [Weyl ratio](../definitions/grh_weyl_ratio.md) at $`b`$, $`w_{T,b}(p)`$ the [Weyl element](../definitions/grh_weyl_elem.md), and $`\mathsf m_{0,b}`$ the [stack measure](../definitions/grh_stack_measure.md). Then $`\Psi`$ is integrable and

```math
\int_A\Psi(c)\,dc=t\,\mathcal Q_b(\omega),\qquad \omega(y)=\psi\bigl(\eta\,Z_T(y)_{bb}\bigr),
```

where $`\mathcal Q_b`$ is the [floor form](../definitions/grh_floor_form.md) for $`p,q,W`$.

## Proof

**Step 0 (notation and standing facts).** Write $`w_p=w_{T,b}(p)`$ for the [Weyl element](../definitions/grh_weyl_elem.md) and $`d=w_q^{-1}w_p`$ for the [Weyl ratio](../definitions/grh_weyl_ratio.md). Put $`\theta=\theta_b`$, $`\mathsf m=\mathsf m_{0,b}`$, $`\nu=(\zeta*\theta)*\mathsf m`$, $`\lambda=\rho\,dc`$ (the measure on $`A`$ with density $`\rho`$), and $`S=Q_{b+1}\cap H_b`$, a subgroup of $`G`$. Define the [translate pairings](../definitions/grh_translate_pairing.md) $`k_0(u,v)=\langle W(u),W(v)\rangle`$ and $`k_1(u,v)=\langle W(u),W(dv)\rangle`$, and their [averages over the upper floors](../definitions/grh_upper_pairing.md) $`K=\mathrm{av}_{\ge b+1}k_0`$ and $`K'=\mathrm{av}_{\ge b+1}k_1`$. By the definition of the [integrand](../definitions/grh_form_integrand_one.md), for all $`x,w,h\in G`$,

```math
\mathcal Q^{(1)}_{b+1}[x](d,w,h)=K(h,hx)\,\overline{K'(w^{-1}h,w^{-1}hx)},
```

where $`[x]`$ records the point $`x`$.

(a) *Pairing kernels.* $`W`$ is cut, so by [the self-pairing lemma](grh_is_pairing_kernel_self.md) $`k_0`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(b,1_G)`$. A cut function is in particular a Bessel function of frequency $`g^{-1}`$. So [the translate-pairing lemma](grh_is_pairing_kernel_translate_pairing.md), applied with $`W'=W`$, $`j=b`$ and $`p,q`$, shows that $`k_1`$ is a pairing kernel for $`(b,d)`$.

(b) *(I1) Kernel invariance.* Let $`s\in S`$ and $`u,y\in G`$. Since $`b\le b+1`$ and $`s\in Q_{b+1}\cap H_b`$, [the invariance of averaged pairing kernels](grh_upper_pairing_invariant.md) (with $`j=b`$, $`l=b+1`$), applied to $`k_0`$ and to $`k_1`$, gives $`K(su,sy)=K(u,y)`$ and $`K'(su,sy)=K'(u,y)`$.

(c) *(I2) Weight invariance.* Put $`\omega(y)=\psi(\eta\,Z_T(y)_{bb})`$. By [the invariance of the diagonal frame Gram entry](grh_frame_gram_diag_mul.md), $`\omega(sy)=\omega(y)=\omega(ys)`$ for $`s\in S`$ and $`y\in G`$. Since $`S`$ is a subgroup, the same holds for $`s^{-1}`$.

(d) *(I3) Commutation.* For $`s\in H_b`$ and every $`y\in G`$, [the commutation lemma](grh_weyl_elem_mul_left_comm.md) gives $`w_p(sy)=s(w_py)`$ and $`w_p^{-1}(sy)=s(w_p^{-1}y)`$. With $`y=s^{-1}`$ the first identity gives $`sw_ps^{-1}=w_p`$.

(e) *Measurability, modulus, s-finiteness.* The kernels $`k_0,k_1`$ are jointly measurable (condition 1 of a pairing kernel). Hence $`K,K'`$ are jointly measurable on $`G\times G`$, as parametric integrals $`\int k_i(\sigma u,\sigma y)\,d\theta_{\ge b+1}(\sigma)`$ of a jointly measurable integrand against an s-finite measure. Group multiplication and inversion on $`G`$ are measurable. The map $`\omega`$ is measurable, because $`\psi`$ is continuous and $`Z_T(y)_{bb}`$ is a polynomial in the entries of $`y`$. Moreover $`|\omega|=1`$, because $`|\psi|=1`$ by the [place structure](../definitions/grh_place_2.md). The volume of $`A`$ is an additive Haar measure on a locally compact Polish group, hence $`\sigma`$-finite, and $`\lambda`$ is s-finite. The level measures, namely the floor measure at the top index and $`\mu_H`$, are s-finite. The floor, stack and group measures are built from these by densities, pushforwards, products and convolutions, so they are s-finite, and so are $`\nu`$ and every product measure below. Tonelli's and Fubini's theorems therefore apply to all of them. For a measurable $`f\ge0`$, the convolution formula reads $`\int f\,d(\mu*\mu')=\int\!\int f(yy')\,d\mu(y)\,d\mu'(y')`$.

**Step 1 (two functions).** On $`X=(G\times G)\times A`$, with measure $`\mathbb P=(\mathsf M\otimes\nu)\otimes\lambda`$, put

```math
\varphi((x,h),c)=\omega(v(c))\,\mathcal Q^{(1)}_{b+1}[x](d,\,w_pv(c),\,h).
```

On $`Y=((G\times G)\times G)\times G`$, with measure $`\mathbb P'=((\mathsf M\otimes\mathsf m)\otimes\theta)\otimes\theta`$, put

```math
\varphi'(((x,g),\sigma),\tau)=\omega(\sigma\tau^{-1})\,\mathcal Q^{(1)}_{b+1}[x](d,\,\sigma w_p\tau^{-1},\,\sigma g).
```

By Step 0(e) and the measurability of $`v`$, both functions are measurable.

**Step 2 (pointwise identity).** Fix a measurable $`\Phi\colon\mathbb C\to[0,\infty]`$, $`x,g\in G`$, and $`\sigma\in H_b`$. We claim

```math
\int_G\!\int_A\Phi\bigl(\omega(v(c))\,\mathcal Q^{(1)}_{b+1}[x](d,w_pv(c),n\sigma g)\bigr)\,d\lambda(c)\,d\zeta(n)
=\int_G\Phi\bigl(\omega(\sigma\tau^{-1})\,\mathcal Q^{(1)}_{b+1}[x](d,\sigma w_p\tau^{-1},\sigma g)\bigr)\,d\theta(\tau).\qquad\text{(A)}
```

Call the integrand on the right $`f(\tau)`$; it is measurable in $`\tau`$.

*$`f`$ is left $`S`$-invariant.* Let $`s\in S`$. Then $`\omega(\sigma\tau^{-1}s^{-1})=\omega(\sigma\tau^{-1})`$ by (I2). Also $`(\sigma w_p\tau^{-1}s^{-1})^{-1}\sigma g=s\tau w_p^{-1}g`$. So with $`a=\tau w_p^{-1}g`$,

```math
\mathcal Q^{(1)}_{b+1}[x](d,\sigma w_p(s\tau)^{-1},\sigma g)=K(\sigma g,\sigma gx)\,\overline{K'(sa,sax)}=K(\sigma g,\sigma gx)\,\overline{K'(a,ax)}=\mathcal Q^{(1)}_{b+1}[x](d,\sigma w_p\tau^{-1},\sigma g)
```

by (I1). Hence $`f(s\tau)=f(\tau)`$.

*Right translation by $`\sigma`$.* Since $`\sigma\in H_b`$, [floor-group elements are unitriangular](grh_mem_unitri_group_of_mem_floor_group.md) gives $`\sigma\in Q_b`$, so $`\sigma\in Q_b\cap H_b`$. Apply [right-translation invariance of floor integrals](grh_lintegral_floor_measure_mul_right.md) with $`l=b`$, the subgroup $`H_b`$ in the role of the lemma's subgroup (it contains $`H_b`$), the function $`f`$, which is left invariant under $`Q_{b+1}\cap H_b=S`$, and the translating element $`\sigma\in Q_b\cap H_b`$:

```math
\int f\,d\theta=\int f(\tau\sigma)\,d\theta(\tau)=\int\Phi\bigl(\omega(\tau^{-1})\,\mathcal Q^{(1)}_{b+1}[x](d,w_p\tau^{-1},\sigma g)\bigr)\,d\theta(\tau),
```

using $`\sigma(\tau\sigma)^{-1}=\tau^{-1}`$ and $`\sigma w_p\sigma^{-1}\tau^{-1}=w_p\tau^{-1}`$ (I3).

*Factorization of $`\theta`$.* Use $`\theta=(c\mapsto v(c)^{-1})_*\lambda*\zeta`$, the convolution formula, and the change of variables for the pushforward, which is allowed because $`v`$ is measurable. The last integral becomes

```math
\int_G\!\int_A\Phi\bigl(\omega(n^{-1}v(c))\,\mathcal Q^{(1)}_{b+1}[x](d,w_pn^{-1}v(c),\sigma g)\bigr)\,d\lambda(c)\,d\zeta(n).
```

*Comparison for $`n\in S`$.* By hypothesis, $`\zeta`$-a.e. $`n`$ lies in $`S`$; fix such an $`n`$ and any $`c`$. First, $`\omega(n^{-1}v(c))=\omega(v(c))`$ by (I2). Next, $`(w_pn^{-1}v(c))^{-1}\sigma g=v(c)^{-1}nw_p^{-1}\sigma g`$. On the left of (A) the corresponding argument is $`(w_pv(c))^{-1}n\sigma g=v(c)^{-1}w_p^{-1}n\sigma g=v(c)^{-1}nw_p^{-1}\sigma g`$, by (I3) since $`n\in H_b`$. Finally, $`K(n\sigma g,n\sigma gx)=K(\sigma g,\sigma gx)`$ by (I1). Hence

```math
\mathcal Q^{(1)}_{b+1}[x](d,w_pv(c),n\sigma g)=\mathcal Q^{(1)}_{b+1}[x](d,w_pn^{-1}v(c),\sigma g),
```

so the inner integrands agree for $`\zeta`$-a.e. $`n`$ and every $`c`$. This proves (A).

**Step 3 (equal laws).** Let $`\Phi`$ be as above. By Tonelli and the convolution formula applied twice, $`\int F\,d\nu=\int_G\int_G\int_GF(n\sigma g)\,d\zeta(n)\,d\theta(\sigma)\,d\mathsf m(g)`$ for measurable $`F\ge0`$. Hence

```math
\int_X\Phi\circ\varphi\,d\mathbb P=\int_G\!\int_G\!\int_G\Bigl[\text{left side of (A)}\Bigr]\,d\theta(\sigma)\,d\mathsf m(g)\,d\mathsf M(x),
\qquad
\int_Y\Phi\circ\varphi'\,d\mathbb P'=\int_G\!\int_G\!\int_G\Bigl[\text{right side of (A)}\Bigr]\,d\theta(\sigma)\,d\mathsf m(g)\,d\mathsf M(x).
```

By [the floor-measure support lemma](grh_ae_floor_measure_mem.md), $`\theta`$-a.e. $`\sigma`$ lies in $`H_b`$, so (A) holds for $`\theta`$-a.e. $`\sigma`$ and the two integrals coincide. Taking $`\Phi`$ to be indicators of Borel sets shows that the laws $`\varphi_*\mathbb P`$ and $`\varphi'_*\mathbb P'`$ are the same measure on $`\mathbb C`$.

**Step 4 (integrability).** We have $`|\omega|=1`$ and $`(\sigma w_p\tau^{-1})^{-1}\sigma g=\tau w_p^{-1}g`$. Hence

```math
\|\varphi'(((x,g),\sigma),\tau)\|=|K(\sigma g,\sigma gx)|\cdot|K'(\tau w_p^{-1}g,\tau w_p^{-1}gx)|.
```

The two factors depend on $`\sigma`$ and on $`\tau`$ separately, so Tonelli gives

```math
\int_Y\|\varphi'\|\,d\mathbb P'=\int_G\!\int_G\Bigl(\int|K(\sigma g,\sigma gx)|\,d\theta(\sigma)\Bigr)\Bigl(\int|K'(\tau u,\tau ux)|\,d\theta(\tau)\Bigr)_{u=w_p^{-1}g}d\mathsf m(g)\,d\mathsf M(x).
```

By the definition of the [pivot modulus](../definitions/grh_pivot_modulus.md), the two brackets are $`|k_0|_b(g,gx)`$ and $`|k_1|_b(w_p^{-1}g,w_p^{-1}gx)`$. By the definition of the [form majorant](../definitions/grh_form_majorant.md), with $`W'=W`$, the $`\mathsf m`$-integral of their product is $`\mathcal Q^+_b(x)`$. So $`\int\|\varphi'\|\,d\mathbb P'=\int\mathcal Q^+_b\,d\mathsf M<\infty`$, and since $`\varphi'`$ is measurable it is $`\mathbb P'`$-integrable. By Step 3 with $`\Phi=\|\cdot\|`$, $`\int\|\varphi\|\,d\mathbb P=\int\|\varphi'\|\,d\mathbb P'<\infty`$, so $`\varphi`$ is $`\mathbb P`$-integrable. Moreover, by the change of variables for the common law $`\mu_0=\varphi_*\mathbb P=\varphi'_*\mathbb P'`$,

```math
\int_X\varphi\,d\mathbb P=\int_{\mathbb C}z\,d\mu_0(z)=\int_Y\varphi'\,d\mathbb P'.\qquad\text{(B)}
```

**Step 5 (the two readings of (B)).** *Right side.* $`\varphi'`$ is integrable, so Fubini, applied twice to the product $`((\mathsf M\otimes\mathsf m)\otimes\theta)\otimes\theta`$, gives

```math
\int_Y\varphi'\,d\mathbb P'=\int_{G\times G}\Bigl[\int_G\!\int_G\omega(\sigma\tau^{-1})\,K(\sigma g,\sigma gx)\,\overline{K'(\tau w_p^{-1}g,\tau w_p^{-1}gx)}\,d\theta(\tau)\,d\theta(\sigma)\Bigr]\,d(\mathsf M\otimes\mathsf m)(x,g).
```

By the definition of the [floor form](../definitions/grh_floor_form.md), $`\kappa_b^{\mathbb R}\int_Y\varphi'\,d\mathbb P'=\mathcal Q_b(\omega)`$. Here $`\kappa_b^{\mathbb R}`$ is the real number attached to the [head density](../definitions/grh_head_density.md), with $`\infty\mapsto0`$, and $`K=K_{1_G}`$, $`K'=K_d`$ are the kernels of that definition.

*Left side.* By Fubini on $`(\mathsf M\otimes\nu)\otimes\lambda`$, integrating first over $`(x,h)`$, the function

```math
G_0(c)=\int_{G\times G}\varphi((x,h),c)\,d(\mathsf M\otimes\nu)(x,h)=\omega(v(c))\,I(c),\qquad I(c)=\int_{G\times G}\mathcal Q^{(1)}_{b+1}[x](d,w_pv(c),h)\,d(\mathsf M\otimes\nu)(x,h),
```

is $`\lambda`$-integrable, and $`\int_X\varphi\,d\mathbb P=\int_AG_0\,d\lambda`$. The constant factor comes out of the totalized Bochner integral unconditionally. Since $`\rho`$ is measurable and $`\rho<\infty`$ a.e., $`\lambda=\rho\,dc`$ is the measure with the real density $`\rho^{\mathbb R}`$, where $`\rho^{\mathbb R}(c)=\rho(c)`$ a.e. Hence $`c\mapsto\rho(c)^{\mathbb R}G_0(c)`$ is Lebesgue-integrable on $`A`$, and

```math
\int_AG_0\,d\lambda=\int_A\rho(c)^{\mathbb R}\,G_0(c)\,dc.
```

**Step 6 (conclusion).** The map $`[0,\infty]\to\mathbb R`$ with $`\infty\mapsto0`$ is multiplicative: if both arguments are finite this is clear; if one is $`\infty`$ and the other nonzero, both sides are $`0`$; if one is $`\infty`$ and the other $`0`$, the product is $`0`$ and both sides are $`0`$. Hence $`(\kappa_b\rho(c))^{\mathbb R}=\kappa_b^{\mathbb R}\rho(c)^{\mathbb R}`$, and the hypothesis on $`\Psi`$ reads

```math
\Psi(c)=t\,\kappa_b^{\mathbb R}\,\rho(c)^{\mathbb R}\,G_0(c)\qquad\text{for a.e. }c\in A.
```

The right side is a constant multiple of an integrable function (Step 5), so $`\Psi`$ is integrable. Combining Steps 4 and 5,

```math
\int_A\Psi(c)\,dc=t\,\kappa_b^{\mathbb R}\int_A\rho^{\mathbb R}G_0\,dc=t\,\kappa_b^{\mathbb R}\int_X\varphi\,d\mathbb P=t\,\kappa_b^{\mathbb R}\int_Y\varphi'\,d\mathbb P'=t\,\mathcal Q_b(\omega).
```

$`\blacksquare`$

## Formalization

```lean
lemma Level.integral_succ_floor_eq (b : Fin 𝔰.n) {ζ} [SFinite ζ] {v : A → _} {ρ Ψ t} (η :
  A) (hm : ∫⁻ x, F.formMajorant b p q W W x ∂F.groupMeasure ≠ ∞) (z : ∀ᵐ n ∂ζ,
  n ∈ unitriGroup (b + 1) ⊓ GT b) (hρ : ∀ᵐ c, ρ c < ∞) (hc : F.floorMeasure b =
  (volume.withDensity ρ).map (fun c ↦ (v c)⁻¹) ∗ₘ ζ) (hΨ : ∀ᵐ c, Ψ c = t * (F.headDensity b p q * ρ
  c).toReal • (ψ (η * T.frameGram (v c).1.1 b b) * ∫ z, F.formIntegrandOne (b + 1) W z.1
  (weylRatio b p q) (weylElem b p * v c) z.2 ∂F.groupMeasure.prod ((ζ ∗ₘ F.floorMeasure b) ∗ₘ
  F.stackMeasure 0 b))) (mv : Measurable v := by fun_prop) (mρ : Measurable ρ := by fun_prop) :
  Integrable Ψ ∧ ∫ c, Ψ c = t * F.floorForm b p q W fun x ↦ P.ψ (η * T.frameGram x b b) :=
```
