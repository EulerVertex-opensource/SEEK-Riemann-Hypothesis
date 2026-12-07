---
type: lemma
title: "Petersson product of two archimedean convolutions of forms"
status: draft
source:
  kind: note
depends_on: [lib_adelic_quotient_finite_volume_reductive, grh_is_mul_right_invariant_of_finite_covolume, grh_gap_real_conv_translate, grh_le_prod_op_norm]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g_inf_2, grh_is_cusp_kernel, grh_space_is_form, grh_space_petersson]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.IsForm.petersson_realConv_realConv"
  module: "Lib.Adelic.CuspForms.Petersson"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/Petersson.lean"
  lines: "186-191"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times`$ a sign vector, and $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, with [archimedean unitary group](../definitions/grh_g_inf_2.md) $`G_\infty`$ and its product Haar measure. Let $`B\in\mathbb N`$, let $`e\colon G_\infty\to\mathbb C`$ be a [cusp kernel of order](../definitions/grh_is_cusp_kernel.md) $`B`$, and let $`F,F'`$ lie in $`\mathcal A(V,e)`$, the [space of bounded automorphic forms](../definitions/grh_space_form.md) of type $`e`$ on $`V`$. Let $`\alpha,\beta\colon G_\infty\to\mathbb C`$ be integrable. Then
```math
\bigl\langle R_\infty(\alpha)F,\,R_\infty(\beta)F'\bigr\rangle=\left(\int_{G_\infty}\int_{G_\infty}\overline{\alpha(x)}\,\beta(y)\,\frac{\overline{e(x^{-1}y)}}{e(1)}\,dy\,dx\right)\langle F,F'\rangle,
```
where $`R_\infty`$ is the right convolution over $`G_\infty`$, $`\langle\cdot,\cdot\rangle`$ is the [Petersson product](../definitions/grh_space_petersson.md), and division by $`e(1)=0`$ gives $`0`$.

## Proof

Write $`V=(J,x)`$ for the pointed Hermitian space. From the framing identity $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$ we obtain $`J_{\mathbb A}=(x^*)^{-1}J_{s,\mathbb A}x^{-1}`$, which is Hermitian and invertible over $`\mathbb A_E`$ because $`J_{s,\mathbb A}`$ is diagonal with entries $`\pm 1`$ at infinite places and $`1`$ at finite places. Evaluating at any infinite place of the CM number field $`E`$, whose chosen complex embedding is injective and intertwines CM conjugation with complex conjugation, shows that $`J^*=J`$ and $`\det J\ne 0`$ over $`E`$. Conjugation by $`x`$ is a topological group isomorphism from $`G=G_\infty\times G_f`$ onto the adelic unitary group of $`J`$ over the quadratic extension $`E/E^+`$ carrying $`\Gamma_V`$ onto the rational points $`U(J)(E)`$ and pushing the product left Haar measure $`\mu_G`$ forward to a left Haar measure. By the unitary case of [finite volume of adelic quotients of unitary groups](../library/borel_finiteness_properties/assets/lib_adelic_quotient_finite_volume_reductive.md), $`\Gamma_V`$ is discrete in $`G`$ and $`\Gamma_V\backslash G`$ has finite Haar quotient volume $`\bar\mu(\Gamma_V\backslash G)<\infty`$, where $`\bar\mu`$ is the quotient measure normalized by $`\mu_G`$ and counting measure on $`\Gamma_V`$. Write $`\mu_V=\eta\,\mu_G`$ for the measure in the Petersson product, where $`\eta`$ is a nonnegative measurable cutoff for $`\Gamma_V`$ (one exists because $`\Gamma_V`$ is discrete in the second-countable group $`G`$), so that $`\sum_{\gamma\in\Gamma_V}\eta(\gamma g)=1`$ for every $`g\in G`$. By Weil's quotient integration formula applied to $`\eta`$, $`\mu_V(G)=\int_G\eta(g)\,d\mu_G(g)=\int_{\Gamma_V\backslash G}\sum_{\gamma\in\Gamma_V}\eta(\gamma g)\,d\bar\mu(\Gamma_V g)=\bar\mu(\Gamma_V\backslash G)<\infty`$. Consequently $`\mu_G`$ is also right invariant, by [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md); the group $`G_\infty`$ is unimodular as well, so inversion preserves its Haar measure. For a function $`L`$ on $`G`$ and $`x\in G_\infty`$ write $`L^x(g)=L(g(x,1))`$. Since $`e`$ is integrable, condition 5 for forms of type $`e`$ gives $`R_\infty(e)F=F`$ and $`R_\infty(e)F'=F'`$. The kernel $`e`$ is bounded: when $`n`$ is nonempty, [bounds for the product of archimedean operator norms](grh_le_prod_op_norm.md) (applied to the CM field $`E`$, the finite nonempty index set $`n`$, and the sign vector $`s`$) gives $`N(x)\ge1`$ for every $`x\in G_\infty`$, where $`N(x)=\prod_{w\in V_E^\infty}\|M_w(x)\|_{\mathrm{op}}`$, so $`N(x)^B\ge1`$ and the decay bound $`|e(x)|N(x)^B\le C`$ in the definition of a [cusp kernel](../definitions/grh_is_cusp_kernel.md) yields $`|e(x)|\le C`$; when $`n`$ is empty, each factor $`U(\mathrm{diag}(s))`$ is trivial, so $`G_\infty=\{1\}`$ and $`|e(x)|=|e(1)|`$ for every $`x\in G_\infty`$.

**Claim 1.** Let $`H,L\colon G\to\mathbb C`$ be bounded and measurable and let $`\varphi\colon G_\infty\to\mathbb C`$ be integrable. Then
```math
\langle H,R_\infty(\varphi)L\rangle=\int_{G_\infty}\varphi(x)\,\langle H,L^x\rangle\,dx,\qquad \langle R_\infty(\varphi)L,H\rangle=\int_{G_\infty}\overline{\varphi(x)}\,\langle L^x,H\rangle\,dx.
```

*Proof.* The function $`(g,x)\mapsto\overline{H(g)}\varphi(x)L(g(x,1))`$ is bounded by a constant times $`|\varphi(x)|`$, which is integrable for $`\mu_V\otimes dx`$ because $`\mu_V`$ is finite. Fubini's theorem gives the first identity, and the second follows by complex conjugation, since $`\overline{\langle A,B\rangle}=\langle B,A\rangle`$.

**Claim 2.** Let $`A,A'\colon G\to\mathbb C`$ be bounded, continuous and left $`\Gamma_V`$-invariant, and let $`h\in G`$. Then $`\langle A(\cdot\,h),A'\rangle=\langle A,A'(\cdot\,h^{-1})\rangle`$.

*Proof.* By right invariance of $`\mu_G`$, substituting $`g\mapsto gh^{-1}`$ gives
```math
\langle A(\cdot\,h),A'\rangle=\int_G\Phi(g)\,\eta(gh^{-1})\,d\mu_G(g),\qquad \Phi(g)=\overline{A(g)}A'(gh^{-1}).
```
The function $`\Phi`$ is bounded and left $`\Gamma_V`$-invariant, and $`\eta'=\eta(\cdot\,h^{-1})`$ is again a cutoff. Inserting $`1=\sum_\gamma\eta(\gamma g)`$, using left invariance of $`\mu_G`$ and of $`\Phi`$, and then $`\sum_\gamma\eta'(\gamma^{-1}g)=1`$, gives
```math
\int_G\Phi\eta'\,d\mu_G=\sum_{\gamma\in\Gamma_V}\int_G\Phi(g)\eta'(\gamma^{-1}g)\eta(g)\,d\mu_G(g)=\int_G\Phi\eta\,d\mu_G=\langle A,A'(\cdot\,h^{-1})\rangle.
```
The interchanges of sum and integral are justified because the same computation with $`|\Phi|`$ in place of $`\Phi`$ is a computation of nonnegative quantities with total $`\int_G|\Phi|\eta\,d\mu_G<\infty`$.

**Claim 3.** For every $`x\in G_\infty`$,
```math
\langle F,F'^{\,x}\rangle=\frac{\overline{e(x)}}{e(1)}\,\langle F,F'\rangle.
```

*Proof.* Using $`F=R_\infty(e)F`$, the second identity of Claim 1, Claim 2 with $`h=(z,1)`$, the identity $`\overline{e(z)}=e(z^{-1})`$, and the substitution $`z\mapsto z^{-1}`$, we get
```math
\langle F,F'^{\,x}\rangle=\int_{G_\infty}\overline{e(z)}\,\langle F,F'^{\,z^{-1}x}\rangle\,dz=\int_{G_\infty}e(z)\,\langle F,F'^{\,zx}\rangle\,dz.
```
Since $`F'^{\,zx}=(F'^{\,x})^z`$, the first identity of Claim 1 with $`L=F'^{\,x}`$ turns the right side into $`\langle F,R_\infty(e)(F'^{\,x})\rangle`$. By the [rank-one formula for translates](grh_gap_real_conv_translate.md), $`R_\infty(e)(F'^{\,x})=\frac{\overline{e(x)}}{e(1)}F'`$, which proves the claim.

**The formula.** The function $`R_\infty(\alpha)F`$ is measurable and bounded by $`\sup|F|\int|\alpha|`$. By the first identity of Claim 1,
```math
\langle R_\infty(\alpha)F,R_\infty(\beta)F'\rangle=\int_{G_\infty}\beta(y)\,\langle R_\infty(\alpha)F,F'^{\,y}\rangle\,dy.
```
By the second identity of Claim 1, then Claim 2 with $`h=(x,1)`$, then Claim 3 applied at $`x^{-1}y`$,
```math
\langle R_\infty(\alpha)F,F'^{\,y}\rangle=\int_{G_\infty}\overline{\alpha(x)}\,\langle F,F'^{\,x^{-1}y}\rangle\,dx=\left(\int_{G_\infty}\overline{\alpha(x)}\,\frac{\overline{e(x^{-1}y)}}{e(1)}\,dx\right)\langle F,F'\rangle.
```
Substituting, and exchanging the two integrals by Fubini's theorem (the integrand is bounded by $`|\alpha(x)||\beta(y)|\sup|e|/|e(1)|`$, which is integrable on $`G_\infty\times G_\infty`$), gives the asserted identity. Here $`e(1)\ne0`$, since $`e`$ is a cusp kernel.

## Formalization

```lean
lemma IsForm.petersson_realConv_realConv (hα : Integrable α) (hβ : Integrable β) : V.petersson
  (realConv α F) (realConv β F') = (∫ x, ∫ y, conj (α x) * β y * (conj (e (x⁻¹ * y)) / e 1)) *
  V.petersson F F' :=
```
