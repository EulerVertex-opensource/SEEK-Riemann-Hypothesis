---
type: lemma
title: "Fourier flip for the modular theta kernel of a signed Hermitian line"
status: draft
source:
  kind: note
depends_on: [grh_exists_mod_kernel_flip, grh_mod_kernel_twist, grh_norm_neg_one_inv, grh_star_norm_neg_one_mul_self]
uses_definitions: [grh_mod_kernel, grh_signed_space, grh_flip_poly, grh_flip_scalar, grh_norm_neg_one_idele, grh_weil_data, grh_space_2, grh_aut_char, grh_upsilon_u1, grh_modulus_generator, grh_norm_neg_one, grh_stably_unram, grh_prim_add_char, grh_g_neg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_modKernel_flip_line"
  module: "Lib.SiegelWeil.RallisInner.SharpData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/RallisInner/SharpData.lean"
  lines: "342-350"
  statement_hash: "05dddc9f34f3"
  proof_hash: "2b604ed3b33b"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s:I\to\{1,-1\}`$, and let $`S`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) for $`(E,I,s)`$. Thus $`S`$ has a Gram matrix over $`E`$ and an invertible adelic matrix that carries its Gram matrix to $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Fix a sign $`u\in\{1,-1\}`$, a nonzero ideal $`\mathfrak m\subseteq\mathcal O_E`$ coprime to its conjugate, characters $`b,a'\in\widehat{[U(1)]}`$, and $`k\in G_f(E,\{*\})`$. Here $`\widehat{[U(1)]}`$ consists of [continuous circle-valued characters of the norm-one adeles](../definitions/grh_aut_char.md) that are trivial on the rational norm-one points. The group $`G_f(E,J)`$ is the finite adelic unitary group of the identity form on the index set $`J`$, and $`G(E,s)`$ is its product, for $`J=I`$, with one copy of the complex unitary group of $`\mathrm{diag}(s)`$ at each infinite place.

Write $`R=\mathcal O_E/\mathfrak m`$, $`L_v=I_{(v)}`$ for the [signed diagonal space](../definitions/grh_signed_space.md) on the singleton index set $`\{*\}`$ with sign $`v`$, and $`\eta=\upsilon_{U(1)}`$ for the [norm-one restriction](../definitions/grh_upsilon_u1.md) of the splitting character. Let $`\mathsf f_{\mathfrak m}`$ be the [flip scalar](../definitions/grh_flip_scalar.md) of rank one, the finite adelic scalar $`\overline{t_{\mathfrak m}\alpha}/(t_{\mathfrak m}\alpha)`$, where $`t_{\mathfrak m}`$ is the [chosen finite idele generating the kernel of reduction modulo](../definitions/grh_modulus_generator.md) $`\mathfrak m`$ and $`\alpha`$ is the finite idele in the Weil data. Use $`\theta^{A,B}_{a,b}[D,P](g,h)`$ for the [theta kernel for a residue-matrix function and a polynomial](../definitions/grh_mod_kernel.md) at the modulus $`\mathfrak m`$.

There exist an additive character $`\psi:(R,+)\to(\mathbb C^\times,\cdot)`$ and a scalar $`c\in\mathbb C^\times`$ satisfying
```math
|c|^2\,|R^I|=1
```
and such that for every complex polynomial $`P`$ in the variables $`X_{\tau,i,*}`$ indexed by $`V_E^\infty\times I\times\{*\}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, every function $`D:\mathrm{Mat}_{I\times\{*\}}(R)\to\mathbb C`$, and every $`h\in G(E,s)`$,
```math
\theta^{L_{-u},S}_{1,b}[D,P]((1,k),h)
=c\,\theta^{S,L_u}_{a',\eta}[\widehat D_\psi,P'](h,(1,k\mathsf f_{\mathfrak m})).
```
For $`\rho\in\mathrm{Mat}_{\{*\}\times I}(R)`$, the Fourier transform is
```math
\widehat D_\psi(\rho)=\sum_{v\in\mathrm{Mat}_{I\times\{*\}}(R)}D(v)\,\psi\bigl(\mathrm{tr}(\rho v)\bigr).
```
The polynomial $`P'`$ is obtained by the complex algebra map $`X_{\tau,i,*}\mapsto -s_i u\,X_{\tau,*,i}`$. In the adelic pairs, $`1`$ denotes the archimedean identity, and the character subscript $`1`$ denotes the trivial character.

## Proof

Let $`\varepsilon\in\widehat{\mathcal O}_E^{\times}`$ be the [chosen integral unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, where $`\widehat{\mathcal O}_E`$ is the ring of everywhere-integral finite adeles. This unit is available because the Weil data make $`E`$ [stably unramified](../definitions/grh_stably_unram.md). By the [identity](grh_star_norm_neg_one_mul_self.md) $`\bar\varepsilon\varepsilon=-1`$, $`\overline\varepsilon\,\varepsilon=-1`$. Put $`d=\varepsilon^u`$, with the sign $`u`$ viewed as the integer exponent $`1`$ or $`-1`$. If $`u=1`$, then $`\overline d d=-1`$ by the stated norm identity. If $`u=-1`$, then $`\overline d d=(\overline\varepsilon\,\varepsilon)^{-1}=-1`$.

The distinguished point of $`L_v`$ is the rank-one matrix with entry $`1`$ for $`v=1`$ and $`\varepsilon_{\mathbb A}=(1,\varepsilon)`$ for $`v=-1`$, by the definitions of the signed diagonal space and of the [chosen idele of norm](../definitions/grh_norm_neg_one_idele.md) $`-1`$. Consequently $`(1,d)x_{L_u}=x_{L_{-u}}`$. For $`u=1`$ this multiplies the point $`1`$ by $`(1,\varepsilon)`$, and for $`u=-1`$ it multiplies the point $`(1,\varepsilon)`$ by $`(1,\varepsilon^{-1})`$. These are the norm and point hypotheses of the [Fourier transform under the flip of adelic theta kernels](grh_exists_mod_kernel_flip.md) for $`T=L_u`$ and $`V=L_{-u}`$.

Apply that result with the characters $`a=1`$ and $`b`$, and with the finite index set of $`T`$ equal to $`\{*\}`$. Its Fourier character is
```math
\psi(r)=\psi_{\mathfrak m}\bigl(\mathrm{red}_{\mathfrak m}(-\overline d)\,r\bigr),\qquad r\in R,
```
where $`\psi_{\mathfrak m}`$ is the [primitive additive character](../definitions/grh_prim_add_char.md) of $`R`$ and $`\mathrm{red}_{\mathfrak m}`$ is the reduction modulo $`\mathfrak m`$. Multiplication by the indicated residue is an additive homomorphism of $`R`$, so its composition with the primitive additive character is an additive character. The result gives a complex scalar $`C`$ with $`|C|^2|R|^{|I|}=1`$, since the cardinality of the line index set is $`1`$. The coordinate functions $`I\to R`$ can be chosen independently, so $`|R^I|=|R|^{|I|}`$. Thus $`C\ne 0`$ and $`|C|^2|R^I|=1`$.

Take $`g=(1,k)\in G(E,u)`$ for the singleton sign vector with value $`u`$. The [identification](../definitions/grh_g_neg.md) $`g\mapsto g^-`$ of $`G(E,u)`$ with $`G(E,-u)`$ is the identity on matrices, so it carries $`g`$ to $`(1,k)`$ in the group for sign $`-u`$. Right multiplication by $`(1,\mathsf f_{\mathfrak m})`$ gives $`g_{\mathsf f}=(1,k\mathsf f_{\mathfrak m})`$. With $`\beta=b^{-1}\eta^{|I|}`$, the flip result therefore gives, for all $`P,D,h`$,
```math
\theta^{L_{-u},S}_{1,b}[D,P]((1,k),h)
=C\,\theta^{S,L_u}_{\beta,\eta}[\widehat D_\psi,P'](h,g_{\mathsf f}).
```
The polynomial on the right is exactly $`P'`$ because the [signed transposition of variables](../definitions/grh_flip_poly.md) sends the variable at $`(\tau,i,*)`$ to the variable at $`(\tau,*,i)`$ with coefficient $`-s_i u`$. The second character is $`\eta`$ because the factor from the inverse of $`a=1`$ is trivial and the line contributes the first power of $`\eta`$.

Set $`\mu=\beta/a'`$ in $`\widehat{[U(1)]}`$. Apply [twisting the characters of the theta kernel modulo a modulus](grh_mod_kernel_twist.md) to $`(S,L_u)`$ with base characters $`(a',\eta)`$, twists $`(\mu,1)`$, and group arguments $`(h,g_{\mathsf f})`$. The twist in the first character contributes its value on the determinant of the second group argument. The twist in the second character contributes the denominator $`1`$. Since $`a'\mu=\beta`$, this gives
```math
\theta^{S,L_u}_{\beta,\eta}[\widehat D_\psi,P'](h,g_{\mathsf f})
=\mu(\det g_{\mathsf f})\,\theta^{S,L_u}_{a',\eta}[\widehat D_\psi,P'](h,g_{\mathsf f}).
```
The determinant here is the determinant homomorphism of the adelic unitary group, which takes values in the norm-one adeles. Thus $`z=\mu(\det g_{\mathsf f})`$ is a complex number of modulus $`1`$ and depends only on the fixed data. Taking $`c=Cz`$ gives a nonzero scalar with $`|c|^2|R^I|=|C|^2|R^I|=1`$. Substitution proves the asserted identity for every $`P,D,h`$ with the same witnesses $`\psi,c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/RallisInner/SharpData.lean#L342-L350)

```lean
/-- For a sign u, S of rank n, k finite, there are an additive character ψ of O_E/𝔪 and c, |c|²
= N𝔪^(−n), with θ^{⟨−u⟩,S}_{1,b}[D,P](k,h) = c·θ^{S,⟨u⟩}_{a′,υ}[D̂,P′](h,k𝗎) for all P, D,
h; D̂ the ψ-Fourier transform, P′ = `flipPoly` P, 𝗎 = `Modulus.flipScalar`. -/
lemma exists_modKernel_flip_line u 𝔪 b a' k : ∃ ψ, ∃ c : ℂˣ, ‖c.1‖ ^ 2 * card (n → 𝔪.ResRing) = 1 ∧
  ∀ P D h, modKernel (signedSpace E fun _ ↦ -u) S 1 b 𝔪 D P (1, k) h = c
  * modKernel S (signedSpace E fun _ ↦ u) a' upsilonU1 𝔪 (matrixFourier ψ D) (flipPoly (fun _ ↦
  u) s P) h (1, k * 𝔪.flipScalar) := by refine ⟨_, (𝔪.exists_modKernel_flip S _
  (normNegOne ^ u.1) ?_ _ ?_ ..).elim fun _ H ↦ ⟨.mk0 _ (fun _ ↦ by simp_all) *
  Circle.toUnits _, .trans ?_ H.1, by
  intros; erw [H.2 _ _ (1, k)]; rw [← mul_div_cancel a' (_ * _),
  mul_comm 1⁻¹, modKernel_twist]; simp [field]⟩⟩ <;> fin_cases u <;>
  simp [signedSpace, ← Matrix.ext_iff, normNegOneIdele, normNegOne_inv, mul_comm normNegOne.1.1]
```
