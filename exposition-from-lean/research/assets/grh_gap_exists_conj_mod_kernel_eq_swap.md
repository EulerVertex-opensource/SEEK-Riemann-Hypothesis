---
type: lemma
title: "Conjugation identity for modular theta kernels"
status: draft
source:
  kind: note
depends_on: [grh_exists_mod_kernel_neg_left, grh_exists_mod_kernel_flip]
uses_definitions: [grh_weil_data, grh_space_2, grh_aut_char, grh_modulus_2, grh_mod_kernel, grh_prim_add_char, grh_flip_poly, grh_flip_scalar, grh_space_neg, grh_g_neg, grh_norm_neg_one, grh_norm_neg_one_idele, grh_upsilon_u1, grh_stably_unram]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_conj_modKernel_eq_swap"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "330-337"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md). Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$ with residue ring $`R=\mathcal O_E/\mathfrak m`$, let $`S`$ and $`T`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) on $`(n,s)`$ and $`(m,t)`$, with $`n,m`$ finite, and let $`a,b\in\widehat{[U(1)]}`$ be [characters of the norm-one adeles](../definitions/grh_aut_char.md). Write $`\theta^{S,T}_{a,b}[D,P](g,h)`$ for the [modular theta kernel](../definitions/grh_mod_kernel.md). Then there is $`c\in\mathbb C`$ with $`|c|^2\,|R|^{|n||m|}=1`$ such that for every $`D\colon\mathrm{Mat}_{m\times n}(R)\to\mathbb C`$, every complex polynomial $`P`$ in the variables indexed by $`V_E^\infty\times(m\times n)`$, every $`g\in G(E,s)`$ and every $`h\in G(E,t)`$,

```math
\overline{\theta^{S,T}_{a,b}[D,P](g,h)}=c\;\theta^{T,S}_{b,a}\bigl[\widehat{\overline D},\,P'\bigr]\bigl(h,\ g\,\mathsf f_{\mathfrak m}\bigr),
```

where $`\widehat{\overline D}`$ is the finite Fourier transform of $`\overline D`$ for the [primitive additive character](../definitions/grh_prim_add_char.md) $`\psi_{\mathfrak m}`$, $`P'`$ is the [signed transposition of variables](../definitions/grh_flip_poly.md) for the signs $`s,t`$ applied to the polynomial $`\overline P`$ with conjugated coefficients, and $`\mathsf f_{\mathfrak m}`$ is the [flip scalar](../definitions/grh_flip_scalar.md) of rank $`|n|`$, placed in the finite component.

## Proof

Write $`q=|R|`$, $`\upsilon_1`$ for the [restricted splitting character](../definitions/grh_upsilon_u1.md), $`S^-`$ for the [negation](../definitions/grh_space_neg.md) of $`S`$ (a space on $`(n,-s)`$) and $`g\mapsto g^-`$ for the [identification](../definitions/grh_g_neg.md) $`G(E,s)\to G(E,-s)`$. Let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the chosen [unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, so $`\bar\varepsilon\varepsilon=-1`$ and $`\varepsilon^{-1}=-\bar\varepsilon`$, and let $`\eta=\mathrm{red}_{\mathfrak m}(\varepsilon)\in R^\times`$. The field $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), since the Weil data contain a primitive $`5040`$th root of unity, so these objects are defined.

**Step 1 (negation).** By [negation of the first space](grh_exists_mod_kernel_neg_left.md), applied to the pair $`(S,T)`$ (so $`n'=m`$), there is $`c_0\in\mathbb C`$ with $`|c_0|=1`$ such that for all $`a,b`$, every $`D\colon\mathrm{Mat}_{m\times n}(R)\to\mathbb C`$, every $`P`$, $`g\in G(E,s)`$ and $`h\in G(E,t)`$,

```math
\overline{\theta^{S,T}_{a,b}[D,P](g,h)}=c_0\,\theta^{S^-,T}_{a',b'}\bigl[D^\flat,\overline P\bigr](g^-,h),
\qquad a'=a^{-1}\upsilon_1^{|n|},\quad b'=b^{-1}\upsilon_1^{|m|},
```

where $`D^\flat(X)=\overline{D(\eta^{-1}X)}`$ on $`\mathrm{Mat}_{m\times n}(R)`$.

**Step 2 (flip).** Apply [the Fourier transform under the flip](grh_exists_mod_kernel_flip.md) with the following roles: its first space is $`T`$ (index set $`I=m`$, signs $`t`$), its second space is $`S`$ (index set $`J=n`$, signs $`s`$), its unit is $`\varepsilon`$, which satisfies $`\bar\varepsilon\varepsilon=-1`$, and its space $`V`$ is $`S^-`$. The hypotheses hold: $`S^-`$ has signs $`-s`$ on $`n`$, and its point is $`\varepsilon_{\mathbb A}x_S=(1,\varepsilon)x_S`$, where $`\varepsilon_{\mathbb A}`$ is the [chosen idele](../definitions/grh_norm_neg_one_idele.md) with infinite component $`1`$ and finite component $`\varepsilon`$; the condition on $`\mathfrak m`$ is part of the definition of a [modulus](../definitions/grh_modulus_2.md). Take the characters there to be $`a',b'`$. Then $`N=|m|`$, $`M=|n|`$, and there is $`C\in\mathbb C`$ with $`|C|^2q^{|n||m|}=1`$ such that for every $`D'\colon\mathrm{Mat}_{m\times n}(R)\to\mathbb C`$, every $`Q`$, $`g\in G(E,s)`$ and $`h\in G(E,t)`$,

```math
\theta^{S^-,T}_{a',b'}[D',Q](g^-,h)=C\,\theta^{T,S}_{b'^{-1}\upsilon_1^{|m|},\,a'^{-1}\upsilon_1^{|n|}}\bigl[\widehat{D'}_{\psi'},Q'\bigr]\bigl(h,\ g\,\mathsf f_{\mathfrak m}\bigr).
```

Here $`\psi'(r)=\psi_{\mathfrak m}(\mathrm{red}_{\mathfrak m}(-\bar\varepsilon)\,r)`$, $`\widehat{D'}_{\psi'}(\rho)=\sum_{v}D'(v)\,\psi'(\mathrm{tr}(\rho v))`$ for $`\rho\in\mathrm{Mat}_{n\times m}(R)`$, $`Q'`$ is the [signed transposition](../definitions/grh_flip_poly.md) of $`Q`$ for the signs $`s,t`$ (the substitution $`X_{\tau,j,i}\mapsto-t_js_iX_{\tau,i,j}`$ for $`j\in m`$, $`i\in n`$, which is the cited statement's substitution, with its signs $`s\mapsto t`$, $`t\mapsto s`$), and $`u=(1,\mathsf f_{\mathfrak m})`$ is the [flip scalar](../definitions/grh_flip_scalar.md) of rank $`M=|n|`$ in the finite component. The characters on the right are $`b'^{-1}\upsilon_1^{|m|}=b\,\upsilon_1^{-|m|}\upsilon_1^{|m|}=b`$ and $`a'^{-1}\upsilon_1^{|n|}=a`$.

**Step 3 (the Fourier transform).** Claim: $`\widehat{D^\flat}_{\psi'}=\widehat{\overline D}_{\psi_{\mathfrak m}}`$. Since multiplication by the unit $`\eta`$ is a bijection of $`\mathrm{Mat}_{m\times n}(R)`$, substituting $`v=\eta w`$ gives, for $`\rho\in\mathrm{Mat}_{n\times m}(R)`$,

```math
\widehat{D^\flat}_{\psi'}(\rho)=\sum_{v}\overline{D(\eta^{-1}v)}\,\psi_{\mathfrak m}\bigl(\mathrm{red}_{\mathfrak m}(-\bar\varepsilon)\mathrm{tr}(\rho v)\bigr)
=\sum_{w}\overline{D(w)}\,\psi_{\mathfrak m}\bigl(\mathrm{red}_{\mathfrak m}(-\bar\varepsilon)\,\eta\,\mathrm{tr}(\rho w)\bigr),
```

using $`\mathrm{tr}(\rho\,\eta w)=\eta\mathrm{tr}(\rho w)`$. As reduction is a ring homomorphism, $`\mathrm{red}_{\mathfrak m}(-\bar\varepsilon)\,\eta=\mathrm{red}_{\mathfrak m}(-\bar\varepsilon\varepsilon)=\mathrm{red}_{\mathfrak m}(1)=1`$. So the last sum is $`\sum_w\overline{D(w)}\,\psi_{\mathfrak m}(\mathrm{tr}(\rho w))=\widehat{\overline D}(\rho)`$, which proves the claim.

**Step 4 (conclusion).** Put $`c=c_0C`$; it depends only on $`S,T,\mathfrak m,a,b`$. Then $`|c|^2q^{|n||m|}=|c_0|^2\,|C|^2q^{|n||m|}=1`$. For all $`D,P,g,h`$, Step 1, Step 2 with $`D'=D^\flat`$ and $`Q=\overline P`$, and Step 3 give

```math
\overline{\theta^{S,T}_{a,b}[D,P](g,h)}=c_0C\,\theta^{T,S}_{b,a}\bigl[\widehat{\overline D},P'\bigr]\bigl(h,\ g\,\mathsf f_{\mathfrak m}\bigr),
```

with $`P'`$ the signed transposition for $`s,t`$ of $`\overline P`$. This is the statement. $`\square`$

## Formalization

```lean
lemma exists_conj_modKernel_eq_swap a b : ∃ c, ‖c‖ ^ 2 * card 𝔪.ResRing ^ (card n * card m) = 1 ∧
  ∀ D P g h, conj (modKernel S T a b 𝔪 D P g h) = c * modKernel T S b a 𝔪 (matrixFourier
  𝔪.primAddChar (conj <| D ·)) (flipPoly s t (P.map conj)) h (g * 𝔪.flipScalar n) :=
```
