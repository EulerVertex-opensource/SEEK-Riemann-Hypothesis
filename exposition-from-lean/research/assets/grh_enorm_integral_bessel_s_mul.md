---
type: lemma
title: "Norms of Bessel-function means are invariant under the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_exists_bessel_u_mul_to_bessel_h]
uses_definitions: [grh_is_bessel_function, grh_bessel_u, grh_embed_h, grh_to_bessel_h, grh_wave, grh_simple_root_sum, grh_bessel_value_rep, grh_trace_one_2, grh_split_gram, grh_middle_gram]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsBesselFunction.enorm_integral_besselS_mul"
  module: "Lib.DiscreteSeries.Bessel.BesselNormInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/BesselNormInvariance.lean"
  lines: "15-20"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, $`G_1`$ the complex unitary group of the full Hermitian space, $`I`$ a finite index set, $`\pi\colon U(1_\kappa)\to U(I)`$ a monoid homomorphism, and $`W\colon G_1\to\mathbb C^I`$ a [Bessel function](../definitions/grh_is_bessel_function.md) for $`\pi`$. Let $`\mathsf S=Q_{\varrho+1}\le G_1`$ be the Bessel subgroup, unitriangular on the frame $`(e_1,\dots,e_\varrho,z)`$, and let $`s\in\mathsf S`$. Then for every function $`\beta\colon G_1\to\mathbb C`$, every $`g\in G_1`$ and every measure $`\mu`$ on $`G_1`$,
```math
\Bigl\|\int_{G_1}\beta(y)\,W(sgy)\,d\mu(y)\Bigr\|=\Bigl\|\int_{G_1}\beta(y)\,W(gy)\,d\mu(y)\Bigr\|,
```
where the integrals are Bochner integrals in $`\mathbb C^I`$ (zero for a nonintegrable integrand) and $`\|\cdot\|`$ is the Euclidean norm.

## Proof

Throughout, $`\pi(h)`$ for $`h\in U(1_\kappa)`$ is read as the complex-linear operator $`v\mapsto\pi(h)v`$ on $`\mathbb C^I`$, which is the operator $`\widehat\pi(h)`$ of the [unitary operator realization](../definitions/grh_bessel_value_rep.md) of $`\pi`$. Write $`\sigma`$ for the [sum of superdiagonal frame entries](../definitions/grh_simple_root_sum.md) and $`\iota=\iota_{\mathfrak s,1}`$ for the [embedding](../definitions/grh_embed_h.md) of $`U(1_\kappa)`$ into $`G_1`$.

**Step 1 (factorization of $`s`$).** We apply [the factorization through the middle unitary-group embedding](grh_exists_bessel_u_mul_to_bessel_h.md) with $`A=\mathbb C`$ (complex conjugation as involution) and $`N=1`$. Its hypotheses hold: $`\tau=\tfrac12`$ is a [trace-one element](../definitions/grh_trace_one_2.md), since $`\tfrac12+\overline{\tfrac12}=1`$; $`N=1`$ is a unit; and the [split Gram matrix](../definitions/grh_split_gram.md) $`J_{T_1}`$ of the [middle Gram matrix](../definitions/grh_middle_gram.md) $`T_1=\mathrm{diag}(I_\kappa,-1)`$ has real entries and is symmetric, hence Hermitian, and satisfies $`J_{T_1}^2=1`$ (because $`T_1^2=1`$ and the two identity blocks $`I_\varrho`$ swap the outer blocks), hence is invertible. The ambient group $`U(J_{T_1})`$ is $`G_1`$, and $`\iota_{\mathfrak s,1}`$ is the [block embedding](../definitions/grh_to_bessel_h.md) at $`N=1`$. Since $`s\in\mathsf S`$, there are $`u\in\mathsf U`$ (the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md)) and $`h\in U(1_\kappa)`$ with
```math
s=u\,\iota(h).
```

**Step 2 (the translated function).** Fix $`g\in G_1`$ and put $`c=\mathrm{wave}(\sigma(u))=\exp(\sigma(u)-\overline{\sigma(u)})`$, see [the wave function](../definitions/grh_wave.md). For every $`y\in G_1`$, condition 3 of the definition of a [Bessel function](../definitions/grh_is_bessel_function.md) applied with $`n=u\in\mathsf U`$ and the point $`\iota(h)gy`$, followed by condition 4 applied with $`h`$ and the point $`gy`$, gives
```math
W(sgy)=W\bigl(u\,(\iota(h)gy)\bigr)=c\,W(\iota(h)gy)=c\,\pi(h)W(gy).
```
Define $`L\colon\mathbb C^I\to\mathbb C^I`$ by $`L(v)=c\,\pi(h)v`$. It is complex-linear. The exponent $`\sigma(u)-\overline{\sigma(u)}=2i\mathrm{Im}\sigma(u)`$ is purely imaginary, so its exponential $`c`$ has modulus one. Since $`\pi(h)`$ is a unitary matrix, $`\|\pi(h)v\|=\|v\|`$. Hence $`\|L(v)\|=\|v\|`$ for all $`v`$, and $`L`$ is bijective with inverse $`v\mapsto\bar c\,\pi(h)^{-1}v`$, which is again continuous and linear. By linearity of $`L`$, for every $`y`$,
```math
\beta(y)\,W(sgy)=\beta(y)\,L\bigl(W(gy)\bigr)=L\bigl(\beta(y)\,W(gy)\bigr).
```

**Step 3 (pulling $`L`$ out of the integral).** Put $`f(y)=\beta(y)W(gy)`$, so the integrand on the left of the claim is $`L\circ f`$. We show $`\int L\circ f\,d\mu=L\bigl(\int f\,d\mu\bigr)`$, with the convention that the Bochner integral of a nonintegrable function is $`0`$. If $`f`$ is $`\mu`$-integrable, this is the standard fact that a continuous linear map commutes with the Bochner integral. If $`f`$ is not integrable, then $`L\circ f`$ is not integrable either: otherwise $`f=L^{-1}\circ(L\circ f)`$ would be integrable, as the composite of an integrable function with a continuous linear map. In that case both sides are $`0`$, because $`L(0)=0`$.

**Step 4 (conclusion).** By Steps 2 and 3 and $`\|L(v)\|=\|v\|`$,
```math
\Bigl\|\int_{G_1}\beta(y)\,W(sgy)\,d\mu(y)\Bigr\|=\Bigl\|L\Bigl(\int_{G_1}\beta(y)\,W(gy)\,d\mu(y)\Bigr)\Bigr\|=\Bigl\|\int_{G_1}\beta(y)\,W(gy)\,d\mu(y)\Bigr\|.
```
This holds for every $`\beta`$, $`g`$ and $`\mu`$, which is the claim. $`\square`$

## Formalization

```lean
variable {𝔰 I} [Fintype I] {rep W} (hW : @IsBesselFunction 𝔰 I _ rep W) {s : 𝔰.G₁} (hs :
  s ∈ besselS)

lemma enorm_integral_besselS_mul (β : _ → ℂ) g {μ : Measure _} :
    ‖∫ y, β y • W (s * g * y) ∂μ‖ₑ = ‖∫ y, β y • W (g * y) ∂μ‖ₑ :=
```
