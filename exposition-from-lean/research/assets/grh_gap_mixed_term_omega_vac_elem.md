---
type: lemma
title: "The mixed model of a translated vacuum is a Gaussian times the vacuum"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_data_ext, grh_gap_exists_omega_vac_elem_of_is_mixed_law, grh_gap_has_sum_theta_mixed_term, grh_data_inner_eq_quot_mean, grh_data_inner_omega, grh_data_inner_vac_elem_vac_elem]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_space_omega, grh_vac_elem, grh_vacuum_fn, grh_splitting_zero_term, grh_heis_rep, grh_std_form_2, grh_adelic_heis, grh_k_adelic, grh_i_adelic, grh_raw_theta, grh_space_u3f1, grh_space_theta, grh_quot_mean, grh_data_inner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.mixedTerm_omega_vacElem"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "615-619"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`g\in G(E,s)`$, the [adelic unitary group](../definitions/grh_g.md), and $`t\in\mathrm{GL}_p(\mathbb A_E)`$, and assume that $`g`$ is adapted to $`t`$: the [frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). For $`x\in\mathbb A_E^p`$ write $`Z_D(x)f=Z_D(\varrho_V(\tilde\ell x)f)`$ for the mixed-model term, where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`\varrho_V`$ the [Heisenberg representation](../definitions/grh_heis_rep.md) and $`\tilde\ell`$ the frame $`l`$ of $`D`$ in standard adelic coordinates. Then there is $`c\in\mathbb C`$ with $`c\ne0`$ such that for every $`x\in\mathbb A_E^p`$,
```math
Z_D(x)\bigl(\omega_V(g)\varphi^\circ_V\bigr)=c\,\bigl|\varphi^\circ_{\mathbb A}(t^*x)\bigr|^2\,\varphi^\circ_{V_0},
```
where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md), $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_0}`$ are the [vacuum elements](../definitions/grh_vac_elem.md), and $`\varphi^\circ_{\mathbb A}`$ is the [vacuum function](../definitions/grh_vacuum_fn.md) on $`\mathbb A_E^p`$.

## Proof

Throughout, $`J_{s,\mathbb A}`$ and $`J_{s_0,\mathbb A}`$ are the [standard forms](../definitions/grh_std_form_2.md), and $`\beta`$, $`\beta_0`$, $`\beta_1`$ are the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^n`$, $`\mathbb A_E^{n_0}`$ and $`\mathbb A_E^p`$ with signs $`s`$, $`s_0`$ and $`1`$. Thus $`\beta(u,u')=\psi_E\bigl(\iota(j/2)\,u'^*J_{s,\mathbb A}u\bigr)`$, and $`\beta_1(x,c)=\psi_E\bigl(\iota(j/2)\,c^*x\bigr)`$. Write $`\tilde k`$ and $`\tilde\iota`$ for the [isotropic frame](../definitions/grh_k_adelic.md) and the [inclusion](../definitions/grh_i_adelic.md) of $`D`$ in adelic coordinates, so that $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$, $`\tilde k=x_V^{-1}k_{\mathbb A}`$ and $`\tilde\iota=x_V^{-1}i_{\mathbb A}x_{V_0}`$. For a model vector $`h`$ of $`U=V`$ or $`V_0`$ and an adelic vector $`z`$, write $`h(z)=\theta^{\mathrm{raw}}_U(\varrho_U(z)h)`$ for the evaluation, with $`\theta^{\mathrm{raw}}_U`$ the [raw theta functional](../definitions/grh_raw_theta.md) and $`\varrho_U`$ the [Heisenberg operator](../definitions/grh_space_u3f1.md). Put $`T(x)=Z_D\circ\varrho_V(\tilde\ell x)`$ for $`x\in\mathbb A_E^p`$. This is a bounded complex-linear map $`\mathcal S(V)\to\mathcal S(V_0)`$, and $`T(x)f`$ is the mixed-model term $`Z_D(x)f`$ of the statement. Finally put $`u=\omega_V(g)\varphi^\circ_V`$.

**Claim 1 (Gram relations and coordinates).** *We have*
```math
\tilde\ell^*J_{s,\mathbb A}\tilde\ell=\tilde k^*J_{s,\mathbb A}\tilde k=0,\quad \tilde\ell^*J_{s,\mathbb A}\tilde k=\tilde k^*J_{s,\mathbb A}\tilde\ell=I_p,\quad \tilde\iota^*J_{s,\mathbb A}\tilde\ell=\tilde\iota^*J_{s,\mathbb A}\tilde k=0,\quad \tilde\iota^*J_{s,\mathbb A}\tilde\iota=J_{s_0,\mathbb A}.
```
*Every $`y\in\mathbb A_E^n`$ can be written uniquely as $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$ with $`a,b\in\mathbb A_E^p`$ and $`w\in\mathbb A_E^{n_0}`$.*

*Proof.* By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), $`(x_V^{-1}A_{\mathbb A})^*J_{s,\mathbb A}(x_V^{-1}B_{\mathbb A})=(A^*JB)_{\mathbb A}`$ for matrices $`A,B`$ over $`E`$. The [splitting](../definitions/grh_splitting.md) relations $`l^*Jl=k^*Jk=0`$, $`l^*Jk=I_p`$, $`i^*Jl=i^*Jk=0`$ and $`i^*Ji=J_0`$ give the identities, using $`k^*Jl=(l^*Jk)^*=I_p`$ (the Gram matrix $`J`$ is Hermitian, since $`J_{\mathbb A}=(x_V^{-1})^*J_{s,\mathbb A}x_V^{-1}`$ is Hermitian and the diagonal embedding is injective and compatible with the involutions). For the last identity, $`\tilde\iota^*J_{s,\mathbb A}\tilde\iota=x_{V_0}^*(J_0)_{\mathbb A}x_{V_0}=J_{s_0,\mathbb A}`$. Let $`F=(\tilde\ell\mid\tilde\iota\mid\tilde k)`$, a square matrix because $`|n|=|n_0|+2|p|`$, and let $`C`$ have the row blocks $`\tilde k^*J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$ and $`\tilde\ell^*J_{s,\mathbb A}`$. The identities and $`J_{s_0,\mathbb A}^2=1`$ give $`CF=1`$. Over the commutative ring $`\mathbb A_E`$ a square matrix with a left inverse is invertible (take determinants), so $`F`$ is invertible. This gives existence and uniqueness of the coordinates. $`\square`$

**Claim 2 (multiplication law).** *For $`z,z'\in\mathbb A_E^n`$ we have $`\varrho_V(z)\varrho_V(z')=\beta(z,z')\varrho_V(z+z')`$, and $`\varrho_V(0)=\mathrm{id}`$; likewise for $`V_0`$. Moreover $`\beta_1(c,x)=\beta_1(x,c)^{-1}`$ for $`x,c\in\mathbb A_E^p`$, and for model vectors $`h`$ we have $`(\varrho_V(z')h)(z)=\beta(z,z')\,h(z+z')`$.*

*Proof.* The next two formulas use pointwise values of the underlying vacuum-model functions. The Heisenberg operator acts by $`(\varrho_V(z)c)(y)=\beta(z,y)c(y-z)`$. Hence $`(\varrho_V(z)\varrho_V(z')c)(y)=\beta(z,y)\beta(z',y)\beta(z',z)^{-1}c(y-z-z')`$, by biadditivity of $`\beta`$. Expanding $`1=\beta(z+z',z+z')`$ with $`\beta(z,z)=\beta(z',z')=1`$ gives $`\beta(z,z')\beta(z',z)=1`$, so $`\beta(z',z)^{-1}=\beta(z,z')`$; this is the first law. The same expansion for $`\beta_1`$ gives $`\beta_1(c,x)\beta_1(x,c)=1`$. Also $`\beta(0,y)=1`$, so $`\varrho_V(0)=\mathrm{id}`$. Finally $`(\varrho_V(z')h)(z)=\theta^{\mathrm{raw}}_V(\varrho_V(z)\varrho_V(z')h)=\beta(z,z')\,h(z+z')`$. $`\square`$

**Claim 3 (zero term and the frames $`\tilde k`$, $`\tilde\iota`$).** *For $`f\in\mathcal S(V)`$, $`b\in\mathbb A_E^p`$ and $`w\in\mathbb A_E^{n_0}`$,*
```math
Z_D\bigl(\varrho_V(\tilde kb)f\bigr)=Z_Df,\qquad Z_D\bigl(\varrho_V(\tilde\iota w)f\bigr)=\varrho_{V_0}(w)\,Z_Df .
```

*Proof.* Fix $`y\in\mathbb A_E^{n_0}`$ and put $`\Phi(b')=f(\tilde\iota y+\tilde kb')`$. Apply [quasi-periodicity under rational vectors](grh_apply_vec_at_point_add.md) with $`\gamma=k\xi`$ for $`\xi\in E^p`$, so that $`x_V^{-1}\iota(\gamma)=\tilde k\iota(\xi)`$. Since $`\beta(\tilde k\iota(\xi),\tilde\iota y+\tilde kb')=1`$ by Claim 1, the function $`\Phi`$ is invariant under $`E^p`$. So the mean over $`Q=\mathbb A_E^p/E^p`$ in the definition of the [zero term](../definitions/grh_splitting_zero_term.md) does not depend on the representatives, and it is invariant under translations of $`Q`$. For $`z=\tilde\iota y+\tilde kb'`$, Claim 1 gives $`(\tilde kb)^*J_{s,\mathbb A}z=0`$ (the $`\tilde k^*J_{s,\mathbb A}\tilde k`$ and $`\tilde k^*J_{s,\mathbb A}\tilde\iota`$ blocks vanish), so $`\beta(z,\tilde kb)=1`$. By Claim 2 the evaluation of $`\varrho_V(\tilde kb)f`$ at $`z`$ is $`\Phi(b'+b)`$. Translation invariance of the Haar probability measure on $`Q`$ then gives $`(Z_D\varrho_V(\tilde kb)f)(y)=(Z_Df)(y)`$. For $`\tilde\iota w`$ we have $`(\tilde\iota w)^*J_{s,\mathbb A}z=w^*J_{s_0,\mathbb A}y`$, so $`\beta(z,\tilde\iota w)=\beta_0(y,w)`$. Hence
```math
\bigl(Z_D\varrho_V(\tilde\iota w)f\bigr)(y)=\beta_0(y,w)\,(Z_Df)(y+w)=\bigl(\varrho_{V_0}(w)Z_Df\bigr)(y),
```
the last step by Claim 2 for $`V_0`$. Both identities follow because [the evaluation determines the model vector](grh_data_ext.md) in $`\mathcal S(V_0)`$. $`\square`$

**Claim 4 (the mixed law).** *For all $`x\in\mathbb A_E^p`$, $`y=\tilde\ell a+\tilde\iota w+\tilde kb\in\mathbb A_E^n`$ and $`F\in\mathcal S(V)`$,*
```math
T(x)\bigl(\varrho_V(y)F\bigr)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\bigl(T(x+a)F\bigr).
```

*Proof.* By Claim 1, $`y^*J_{s,\mathbb A}\tilde\ell x=b^*x`$, so $`\beta(\tilde\ell x,y)=\beta_1(x,b)`$ and, by Claim 2, $`\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,b)\,\varrho_V(v+\tilde\iota w+\tilde kb)`$ with $`v=\tilde\ell(x+a)`$. Again by Claims 1 and 2, $`\beta(\tilde\iota w,v)=1`$ and $`\beta(\tilde kb,\tilde\iota w+v)=\psi_E\bigl(\iota(j/2)(x+a)^*b\bigr)=\beta_1(b,x+a)=\beta_1(x+a,b)^{-1}`$. So
```math
\varrho_V(\tilde kb)\varrho_V(\tilde\iota w)\varrho_V(v)=\beta_1(x+a,b)^{-1}\,\varrho_V(v+\tilde\iota w+\tilde kb).
```
Hence $`\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,b)\beta_1(x+a,b)\,\varrho_V(\tilde kb)\varrho_V(\tilde\iota w)\varrho_V(v)`$, and $`\beta_1(x,b)\beta_1(x+a,b)=\beta_1(2x+a,b)`$ by biadditivity. Applying $`Z_D`$ and Claim 3 gives
```math
T(x)\bigl(\varrho_V(y)F\bigr)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\,Z_D\bigl(\varrho_V(\tilde\ell(x+a))F\bigr)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\bigl(T(x+a)F\bigr).\qquad\square
```

By Claim 1, $`(a,w,b)`$ in Claim 4 are exactly the coordinates of $`y`$ with respect to the adelic frames of $`D`$. So the family $`T`$ obeys the law of a mixed model in the sense of [the Gaussian form of mixed-law maps on the transformed vacuum](grh_gap_exists_omega_vac_elem_of_is_mixed_law.md).

**Step 1 (existence of $`c`$).** Since $`g`$ is adapted to $`t`$ and $`T`$ obeys the mixed law, [the Gaussian form of mixed-law maps on the transformed vacuum](grh_gap_exists_omega_vac_elem_of_is_mixed_law.md) gives $`c\in\mathbb C`$ with
```math
T(x)u=c\,\bigl|\varphi^\circ_{\mathbb A}(t^*x)\bigr|^2\,\varphi^\circ_{V_0}\qquad(x\in\mathbb A_E^p).
```
This is the asserted identity. It remains to show $`c\ne0`$.

**Step 2 ($`c\ne0`$).** Suppose $`c=0`$. Then $`T(x)u=0`$ for every $`x\in\mathbb A_E^p`$. Let $`y\in\mathbb A_E^n`$ have coordinates $`(a,w,b)`$ as in Claim 1. By Claim 4, for every $`x`$,
```math
T(x)\bigl(\varrho_V(y)u\bigr)=\beta_1(2x+a,b)\,\varrho_{V_0}(w)\bigl(T(x+a)u\bigr)=0 .
```
By [the theta functional as a sum of mixed-model terms](grh_gap_has_sum_theta_mixed_term.md), applied to $`f=\varrho_V(y)u`$, the family $`\xi\mapsto\theta_{V_0}\bigl(T(\iota(\xi))\varrho_V(y)u\bigr)`$, $`\xi\in E^p`$, is summable with sum $`\theta_V(\varrho_V(y)u)`$. Every term is $`\theta_{V_0}(0)=0`$, and sums in $`\mathbb C`$ are unique, so $`\theta_V(\varrho_V(y)u)=0`$. By the definition of the [theta functional](../definitions/grh_space_theta.md) and $`\varrho_V(0)=\mathrm{id}`$ (Claim 2), $`\theta_V(\varrho_V(y)u)=\theta^{\mathrm{raw}}_V(\varrho_V(y)u)=u(y)`$. Hence $`u(y)=0`$ for every $`y\in\mathbb A_E^n`$.

Now [the model form as a quotient mean](grh_data_inner_eq_quot_mean.md) expresses $`\langle u,u\rangle_V`$ as the [quotient mean](../definitions/grh_quot_mean.md) over $`\mathbb A_E^n/R_V`$ of the function $`q\mapsto u(\tilde q)\overline{u(\tilde q)}`$, which vanishes identically. So $`\langle u,u\rangle_V=0`$, where $`\langle\cdot,\cdot\rangle_V`$ is the [model sesquilinear form](../definitions/grh_data_inner.md). On the other hand, [invariance of the model form under the Weil representation](grh_data_inner_omega.md) and [the normalization of the vacuum](grh_data_inner_vac_elem_vac_elem.md) give
```math
\langle u,u\rangle_V=\bigl\langle\omega_V(g)\varphi^\circ_V,\omega_V(g)\varphi^\circ_V\bigr\rangle_V=\langle\varphi^\circ_V,\varphi^\circ_V\rangle_V=1 .
```
This contradiction shows $`c\ne0`$, and the proof is complete. $`\blacksquare`$

## Formalization

```lean
lemma IsAdapted.mixedTerm_omega_vacElem {g t} (h : D.IsAdapted g t) : ∃ c ≠ (0 : ℂ), ∀ x,
  D.mixedTerm x (V.ω g V.vacElem) = (c * ‖vacuumFn (t.1ᴴ *ᵥ x)‖ ^ 2) • V₀.vacElem :=
```
