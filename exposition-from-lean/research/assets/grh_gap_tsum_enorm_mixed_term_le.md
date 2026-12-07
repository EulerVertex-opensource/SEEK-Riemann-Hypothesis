---
type: lemma
title: "The rational mixed terms of a vector are uniformly summable"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_data_ext, grh_gap_exists_is_adapted_and_frame_eq, grh_gap_exists_omega_vac_elem_of_is_mixed_law, grh_wiener_bound, grh_space_omega_u3f1]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_splitting_zero_term, grh_heis_rep, grh_to_adele_2, grh_k_adelic, grh_i_adelic, grh_adelic_heis, grh_heisenberg_rep, grh_vac_elem]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.tsum_enorm_mixedTerm_le"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "592-594"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

For $`x\in\mathbb A_E^p`$ write $`Z_D(x)f=Z_D\bigl(\varrho_V(\tilde\ell x)f\bigr)`$ for the mixed-model term, where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`\varrho_V`$ the [Heisenberg representation](../definitions/grh_heis_rep.md) and $`\tilde\ell`$ the frame $`l`$ of $`D`$ in standard adelic coordinates. Then there is a real number $`M\ge0`$ such that for every $`f\in\mathcal S(V)`$,
```math
\sum_{\xi\in E^p}\bigl\|Z_D(\iota(\xi))f\bigr\|\le M\,\|f\|,
```
where $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) applied coordinatewise and the sum is taken in $`[0,\infty]`$.

## Proof

Write $`\tilde k,\tilde\iota`$ for the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md) of $`D`$ in adelic coordinates, $`J_{s,\mathbb A},J_{s_0,\mathbb A}`$ for the standard forms, $`\beta`$ and $`\beta_0`$ for the bicharacters on $`\mathbb A_E^n`$ and $`\mathbb A_E^{n_0}`$, and $`h(z)=\theta^{\mathrm{raw}}(\varrho(z)h)`$ for the evaluation of a model vector $`h`$. By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md) and the [splitting](../definitions/grh_splitting.md) relations,
```math
\tilde k^*J_{s,\mathbb A}\tilde k=0,\quad\tilde\iota^*J_{s,\mathbb A}\tilde k=0,\quad\tilde\iota^*J_{s,\mathbb A}\tilde\iota=J_{s_0,\mathbb A},\quad\tilde\ell^*J_{s,\mathbb A}\tilde k=I_p,\quad\tilde\ell^*J_{s,\mathbb A}\tilde\ell=\tilde\ell^*J_{s,\mathbb A}\tilde\iota=0 .
```
In particular the square adelic matrix $`(\tilde\ell\mid\tilde\iota\mid\tilde k)`$ is invertible, so every $`z\in\mathbb A_E^n`$ is uniquely $`z=\tilde\ell a+\tilde\iota w+\tilde kb`$; write $`a=\tilde\ell^\vee z`$.

**Claim A.** *For $`f\in\mathcal S(V)`$, $`b\in\mathbb A_E^p`$ and $`w\in\mathbb A_E^{n_0}`$,*
```math
Z_D\bigl(\varrho_V(\tilde kb)f\bigr)=Z_Df,\qquad Z_D\bigl(\varrho_V(\tilde\iota w)f\bigr)=\varrho_{V_0}(w)\,Z_Df .
```

*Proof.* The multiplication law of the [Heisenberg representation](../definitions/grh_heis_rep.md) gives $`(\varrho(u)h)(z)=\beta(z,u)\,h(z+u)`$. Fix $`y\in\mathbb A_E^{n_0}`$ and put $`F(b')=f(\tilde\iota y+\tilde kb')`$. By [quasi-periodicity under rational vectors](grh_apply_vec_at_point_add.md) and the identities above, $`F`$ is continuous and invariant under $`E^p`$, so it defines a continuous function on the compact group $`\mathbb A_E^p/E^p`$ and its mean there does not depend on the representatives. For $`u=\tilde kb`$ and $`z=\tilde\iota y+\tilde kb'`$ we have $`\beta(z,u)=1`$ because $`u^*J_{s,\mathbb A}z=0`$. So the evaluation of $`\varrho_V(\tilde kb)f`$ at $`z`$ is $`F(b'+b)`$. By the formula defining the [zero term](../definitions/grh_splitting_zero_term.md) and the translation invariance of Haar measure on $`\mathbb A_E^p/E^p`$, $`(Z_D\varrho_V(\tilde kb)f)(y)=(Z_Df)(y)`$. For $`u=\tilde\iota w`$ we have $`u^*J_{s,\mathbb A}z=w^*J_{s_0,\mathbb A}y`$, so $`\beta(z,u)=\beta_0(y,w)`$ and
```math
\bigl(Z_D\varrho_V(\tilde\iota w)f\bigr)(y)=\beta_0(y,w)\,(Z_Df)(y+w)=\bigl(\varrho_{V_0}(w)Z_Df\bigr)(y).
```
Both identities follow because [the evaluation determines the model vector](grh_data_ext.md). $`\square`$

**Claim B (mixed law).** *Put $`T(x)=Z_D\circ\varrho_V(\tilde\ell x)`$ for $`x\in\mathbb A_E^p`$. For all $`x,a,b\in\mathbb A_E^p`$, $`w\in\mathbb A_E^{n_0}`$ and $`F\in\mathcal S(V)`$,*
```math
T(x)\bigl(\varrho_V(\tilde\ell a+\tilde\iota w+\tilde kb)F\bigr)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\bigl(T(x+a)F\bigr),
```
*where $`\beta_1(x,c)=\psi_E\bigl(\iota(j/2)\,c^*x\bigr)`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^p`$ with all signs $`1`$.*

*Proof.* Here $`\beta(u,u')=\psi_E\bigl(\iota(j/2)\,u'^*J_{s,\mathbb A}u\bigr)`$. The multiplication law for the [Heisenberg representation](../definitions/grh_heisenberg_rep.md) gives $`\varrho_V(z)\varrho_V(z')=\beta(z,z')\varrho_V(z+z')`$. Expanding $`\beta_1(x+c,x+c)=1`$ by multiplicativity in both variables gives $`\beta_1(x,c)\beta_1(c,x)=1`$, since both diagonal factors are $`1`$. Since $`J_{s,\mathbb A}`$ is Hermitian (a diagonal matrix of signs), taking adjoints of the identities above gives $`\tilde k^*J_{s,\mathbb A}\tilde\ell=I_p`$ and $`\tilde k^*J_{s,\mathbb A}\tilde\iota=\tilde\iota^*J_{s,\mathbb A}\tilde\ell=0`$. Put $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$ and $`v=\tilde\ell(x+a)`$. Then $`y^*J_{s,\mathbb A}\tilde\ell x=b^*x`$, so $`\beta(\tilde\ell x,y)=\beta_1(x,b)`$ and
```math
\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,b)\,\varrho_V(v+\tilde\iota w+\tilde kb).
```
Next, $`v^*J_{s,\mathbb A}\tilde\iota w=0`$ gives $`\beta(\tilde\iota w,v)=1`$, and $`(\tilde\iota w+v)^*J_{s,\mathbb A}\tilde kb=(x+a)^*b`$ gives $`\beta(\tilde kb,\tilde\iota w+v)=\beta_1(b,x+a)=\beta_1(x+a,b)^{-1}`$. Hence $`\varrho_V(\tilde kb)\varrho_V(\tilde\iota w)\varrho_V(v)=\beta_1(x+a,b)^{-1}\varrho_V(v+\tilde\iota w+\tilde kb)`$, and therefore
```math
\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,b)\beta_1(x+a,b)\,\varrho_V(\tilde kb)\varrho_V(\tilde\iota w)\varrho_V(v)=\beta_1(2x+a,b)\,\varrho_V(\tilde kb)\varrho_V(\tilde\iota w)\varrho_V(v).
```
Applying $`Z_D`$ and both identities of Claim A gives $`T(x)(\varrho_V(y)F)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\,Z_D(\varrho_V(v)F)`$, and $`Z_D(\varrho_V(v)F)=T(x+a)F`$. $`\square`$

**Choice of an adapted element.** By [existence of adapted elements](grh_gap_exists_is_adapted_and_frame_eq.md) with $`t=1`$ there is $`g\in G(E,s)`$ adapted to $`1`$ for $`D`$. Each $`T(x)`$ is a bounded complex-linear map $`\mathcal S(V)\to\mathcal S(V_0)`$, being the composite of the bounded map $`Z_D`$ with the Heisenberg operator $`\varrho_V(\tilde\ell x)`$. Since the coordinates $`(a,w,b)`$ of an adelic vector of $`V`$ with respect to $`(\tilde\ell\mid\tilde\iota\mid\tilde k)`$ are unique, Claim B says that $`T`$ obeys the law of a mixed model. So [the Gaussian form of mixed-law maps on the transformed vacuum](grh_gap_exists_omega_vac_elem_of_is_mixed_law.md), applied with $`t=1`$ (so $`t^*x=x`$), gives $`c\in\mathbb C`$ with
```math
Z_D\bigl(\varrho_V(\tilde\ell x)\,\omega_V(g)\varphi^\circ_V\bigr)=c\,|\varphi^\circ_{\mathbb A}(x)|^2\,\varphi^\circ_{V_0}\qquad(x\in\mathbb A_E^p).
```

**Applying the Wiener bound.** We use the [Wiener-type bound](grh_wiener_bound.md) with $`W=\mathbb A_E^n`$, the Heisenberg datum $`\mathsf H_{\mathbb A,s}`$, the vacuum measure and the vacuum $`\varphi^\circ_{\mathbb A}`$, so that the vacuum model is $`\mathcal S(V)`$. Take $`W_1=\mathbb A_E^p`$ with a Haar measure $`\mu_1`$, $`X=\mathcal S(V_0)`$, $`T=Z_D\circ\omega_V(g)`$, $`u=\varphi^\circ_V`$ (its underlying [vacuum function](../definitions/grh_vac_elem.md) has value $`\varphi^\circ_{\mathbb A}(0)=1`$ at the origin, as required by the Wiener bound), $`\kappa(x)=g^{-1}\tilde\ell x`$, $`t(z)=\tilde\ell^\vee(gz)`$, and
```math
G(x)=c\,|\varphi^\circ_{\mathbb A}(x)|^2\,\varphi^\circ_{V_0}.
```
The function $`G`$ is integrable because $`\varphi^\circ_{\mathbb A}`$ on $`\mathbb A_E^p`$ is integrable and bounded by $`1`$. To check the hypothesis, let $`z\in\mathbb A_E^n`$, $`x\in\mathbb A_E^p`$, and write $`gz=\tilde\ell a+\tilde\iota w+\tilde kb`$ with $`a=t(z)`$. By [the Weil operator moves Heisenberg operators](grh_space_omega_u3f1.md),
```math
T\bigl(\varrho_V(z+\kappa(x))u\bigr)=Z_D\bigl(\varrho_V(\tilde\ell(a+x)+\tilde\iota w+\tilde kb)\,\omega_V(g)\varphi^\circ_V\bigr).
```
By the multiplication law, $`\varrho_V(\tilde\ell(a+x)+\tilde\iota w+\tilde kb)`$ is a scalar of modulus one times $`\varrho_V(\tilde\iota w)\varrho_V(\tilde kb)\varrho_V(\tilde\ell(a+x))`$. Claim A and the display above then turn the right side into a scalar of modulus one times $`\varrho_{V_0}(w)G(a+x)`$. Since Heisenberg operators preserve norms, $`\|T(\varrho_V(z+\kappa(x))u)\|=\|G(t(z)+x)\|`$.

The Wiener bound gives a compact $`B\subseteq\mathbb A_E^p`$ and $`M_0\ge0`$ such that, for the additive group $`E^p`$ and the homomorphism $`\iota\colon E^p\to\mathbb A_E^p`$,
```math
\sum_{\xi\in E^p}\bigl\|Z_D\bigl(\omega_V(g)\varrho_V(g^{-1}\tilde\ell\,\iota(\xi))v\bigr)\bigr\|\le\#\iota^{-1}(B)\,M_0\,\|v\|\qquad(v\in\mathcal S(V)).
```
Since $`E^p`$ is discrete in $`\mathbb A_E^p`$, the set $`\iota^{-1}(B)`$ is finite. Given $`f\in\mathcal S(V)`$, take $`v=\omega_V(g^{-1})f`$. Then $`\omega_V(g)\varrho_V(g^{-1}\tilde\ell\iota(\xi))v=\varrho_V(\tilde\ell\iota(\xi))f`$ by the intertwining identity and $`\omega_V(g)\omega_V(g^{-1})=\mathrm{id}`$. Hence
```math
\sum_{\xi\in E^p}\|Z_D(\iota(\xi))f\|\le\#\iota^{-1}(B)\,M_0\,\|\omega_V(g^{-1})\|_{\mathrm{op}}\,\|f\|,
```
and $`M=\#\iota^{-1}(B)\,M_0\,\|\omega_V(g^{-1})\|_{\mathrm{op}}`$ works.

## Formalization

```lean
lemma tsum_enorm_mixedTerm_le : ∃ M : NNReal, ∀ f, ∑' ξ, ‖D.mixedTerm (toAdele ∘ ξ) f‖ₑ ≤
  M * ‖f‖ₑ :=
```
