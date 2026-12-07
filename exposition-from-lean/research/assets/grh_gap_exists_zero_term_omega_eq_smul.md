---
type: lemma
title: "The zero term intertwines a frame-stabilizing element with its V0-part up to a scalar"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_adapted_and_frame_eq, grh_gap_exists_omega_vac_elem_of_is_mixed_law, grh_gap_mixed_term_omega_vac_elem, grh_ext_of_vac_elem, grh_space_omega_u3f1, grh_data_ext, grh_apply_vec_at_point_add]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_g_mat, grh_k_adelic, grh_i_adelic, grh_std_form_2, grh_splitting_zero_term, grh_space_omega, grh_space_u3f1, grh_heis_rep, grh_adelic_heis, grh_std_add_char, grh_raw_theta, grh_quot_mean, grh_frame_at, grh_is_ortho_integral, grh_vac_elem, grh_vacuum_fn, grh_u1d4ae, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.exists_zeroTerm_omega_eq_smul"
  module: "Lib.Weil.MixedModel.ZeroTermLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTermLaw.lean"
  lines: "58-66"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$. Write $`\tilde k`$ for its [adelic isotropic frame](../definitions/grh_k_adelic.md), $`\tilde\iota`$ for its [adelic embedding](../definitions/grh_i_adelic.md), and $`C_i=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$ for the coordinate matrix along $`V_0`$, where $`J_{s,\mathbb A}`$, $`J_{s_0,\mathbb A}`$ are the [standard forms](../definitions/grh_std_form_2.md).

Let $`g\in G(E,s)`$ and $`g_0\in G(E,s_0)`$ be elements of the [adelic unitary groups](../definitions/grh_g.md), with [underlying adelic matrices](../definitions/grh_g_mat.md) also written $`g`$ and $`g_0`$, and let $`a\in\mathrm{GL}_p(\mathbb A_E)`$. Assume $`C_i\,g\,\tilde\iota=g_0`$ and $`g\tilde k=\tilde k\,a`$. Then there is a complex number $`c`$ such that for every $`f\in\mathcal S(V)`$,

```math
Z_D\bigl(\omega_V(g)f\bigr)=c\,\omega_{V_0}(g_0)\,Z_D(f),
```

where $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md) and $`\omega_V`$, $`\omega_{V_0}`$ are the [adelic Weil representations](../definitions/grh_space_omega.md).

## Proof

**Notation.** Let $`X\in\mathrm{GL}_n(\mathbb A_E)`$ and $`X_0\in\mathrm{GL}_{n_0}(\mathbb A_E)`$ be the adelic points of $`V`$ and $`V_0`$, and let $`J,J_0`$ be their Gram matrices, so $`X^*J_{\mathbb A}X=J_{s,\mathbb A}`$ and $`X_0^*J_{0,\mathbb A}X_0=J_{s_0,\mathbb A}`$. Here $`M_{\mathbb A}`$ is the entrywise image under the [diagonal embedding](../definitions/grh_to_adele_2.md). Since conjugation on $`E`$ corresponds to the involution of $`\mathbb A_E`$, we have $`(M^*)_{\mathbb A}=(M_{\mathbb A})^*`$. Let $`k,\ell,\iota`$ be the matrices of $`D`$, with $`k^*Jk=\ell^*J\ell=0`$, $`\ell^*Jk=I_p`$, $`\iota^*J\iota=J_0`$, $`\iota^*Jk=\iota^*J\ell=0`$ and $`|n|=|n_0|+2|p|`$. Then $`\tilde k=X^{-1}k_{\mathbb A}`$ and $`\tilde\iota=X^{-1}\iota_{\mathbb A}X_0`$, and we put $`\tilde\ell=X^{-1}\ell_{\mathbb A}`$, the frame $`\ell`$ in standard adelic coordinates. Write $`J_s=J_{s,\mathbb A}`$ and $`J_{s_0}=J_{s_0,\mathbb A}`$. Both are Hermitian, and $`J_{s_0}^2=1`$, since their entries are $`\pm1`$ at the infinite places and $`1`$ at the finite places.

Let $`\beta=\beta_s`$, $`\beta_0=\beta_{s_0}`$ and $`\beta_1`$ be the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^n`$, $`\mathbb A_E^{n_0}`$ and $`\mathbb A_E^p`$ (all signs $`1`$ on $`\mathbb A_E^p`$). Thus $`\beta(u,v)=\psi_E\bigl((j/2)\,v^*J_su\bigr)`$, $`\beta_0(u,v)=\psi_E\bigl((j/2)\,v^*J_{s_0}u\bigr)`$ and $`\beta_1(u,v)=\psi_E\bigl((j/2)\,v^*u\bigr)`$, with $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md). Write $`\varrho=\varrho_V`$ and $`\varrho_0=\varrho_{V_0}`$ for the [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\omega=\omega_V`$, $`\omega_0=\omega_{V_0}`$. For a model vector $`f`$ and an adelic vector $`z`$, $`f(z)=\theta^{\mathrm{raw}}(\varrho(z)f)`$ denotes evaluation through the [raw theta functional](../definitions/grh_raw_theta.md), as in the definition of the [zero term](../definitions/grh_splitting_zero_term.md). Put $`Q=\mathbb A_E^p/E^p`$, with Haar probability measure $`\mu_Q`$ and chosen representatives $`r(q)`$. Finally put

```math
P_k=\tilde\ell^*J_s,\qquad P_\ell=\tilde k^*J_s,\qquad C_i=J_{s_0}\tilde\iota^*J_s .
```

**Claim 1 (Gram relations).** We have

```math
\tilde k^*J_s\tilde k=0,\quad \tilde\ell^*J_s\tilde\ell=0,\quad \tilde\ell^*J_s\tilde k=I_p=\tilde k^*J_s\tilde\ell,\quad \tilde\iota^*J_s\tilde\iota=J_{s_0},
```

and all of $`\tilde\iota^*J_s\tilde k`$, $`\tilde\iota^*J_s\tilde\ell`$, $`\tilde k^*J_s\tilde\iota`$, $`\tilde\ell^*J_s\tilde\iota`$ vanish.

*Proof.* From $`X^*J_{\mathbb A}X=J_s`$ and the invertibility of $`X`$ we get $`(X^{-1})^*J_sX^{-1}=J_{\mathbb A}`$. Hence $`\tilde\ell^*J_s\tilde k=\ell_{\mathbb A}^*(X^{-1})^*J_sX^{-1}k_{\mathbb A}=(\ell^*Jk)_{\mathbb A}=I_p`$. In the same way $`\tilde k^*J_s\tilde k=(k^*Jk)_{\mathbb A}=0`$ and $`\tilde\ell^*J_s\tilde\ell=0`$. Next, $`\tilde\iota^*J_s\tilde\iota=X_0^*(\iota^*J\iota)_{\mathbb A}X_0=X_0^*J_{0,\mathbb A}X_0=J_{s_0}`$, while $`\tilde\iota^*J_s\tilde k=X_0^*(\iota^*Jk)_{\mathbb A}=0`$ and $`\tilde\iota^*J_s\tilde\ell=X_0^*(\iota^*J\ell)_{\mathbb A}=0`$. The remaining three relations are conjugate transposes of these, because $`J_s^*=J_s`$. $`\square`$

**Claim 2 (coordinates).** The nine products of $`P_k,C_i,P_\ell`$ with the frames are

```math
P_k\tilde k=I,\ P_k\tilde\iota=0,\ P_k\tilde\ell=0;\qquad C_i\tilde k=0,\ C_i\tilde\iota=I,\ C_i\tilde\ell=0;\qquad P_\ell\tilde k=0,\ P_\ell\tilde\iota=0,\ P_\ell\tilde\ell=I.
```

Moreover $`\tilde kP_k+\tilde\iota C_i+\tilde\ell P_\ell=I_n`$. Consequently every $`y\in\mathbb A_E^n`$ can be written as $`y=\tilde kb+\tilde\iota w+\tilde\ell a_y`$, and the coefficients are uniquely $`b=P_ky`$, $`w=C_iy`$ and $`a_y=P_\ell y`$.

*Proof.* The nine products are read off from Claim 1. For example $`C_i\tilde\iota=J_{s_0}\tilde\iota^*J_s\tilde\iota=J_{s_0}^2=I`$ and $`P_\ell\tilde\ell=\tilde k^*J_s\tilde\ell=I`$. Let $`M=[\tilde k\mid\tilde\iota\mid\tilde\ell]`$, with columns indexed by $`p\sqcup n_0\sqcup p`$, and let $`N`$ be the matrix with row blocks $`P_k,C_i,P_\ell`$. The nine products say $`NM=I`$. Since $`|p\sqcup n_0\sqcup p|=|n|`$, after fixing a bijection of index sets $`M`$ and $`N`$ are square matrices over the commutative ring $`\mathbb A_E`$. Then $`\det N\det M=1`$, so $`M`$ is invertible and $`MN=I`$, which is the displayed sum. The sum gives the decomposition, and $`NM=I`$ gives uniqueness. $`\square`$

**Claim 3 (Heisenberg identities).** For adelic vectors $`u,v,z`$ of $`V`$ and $`f\in\mathcal S(V)`$, and likewise for $`V_0`$:
(i) $`\beta(u,v)\beta(v,u)=1`$;
(ii) $`\varrho(0)f=f`$;
(iii) $`\varrho(u+v)f=\beta(v,u)\,\varrho(u)\varrho(v)f`$;
(iv) $`(\varrho(u)f)(z)=\beta(z,u)\,f(z+u)`$;
(v) $`\beta(u,v)=1`$ whenever $`v^*J_su=0`$.

*Proof.* (i) $`\beta`$ is multiplicative in each variable and $`\beta(x,x)=1`$, so $`1=\beta(u+v,u+v)=\beta(u,u)\beta(u,v)\beta(v,u)\beta(v,v)=\beta(u,v)\beta(v,u)`$. (ii) By the formula of the [Heisenberg representation](../definitions/grh_heis_rep.md), $`(\varrho(0)f)(x)=\beta(0,x)f(x)=\psi_E(0)f(x)=f(x)`$, since $`\psi_E(0)=1`$ by the formula for $`\psi_E`$ (take the rational element $`0`$ in the finite part). (iii) The multiplication law $`\varrho(u)\varrho(v)=\beta(u,v)\varrho(u+v)`$, multiplied by $`\beta(v,u)`$, gives the claim by (i). (iv) $`(\varrho(u)f)(z)=\theta^{\mathrm{raw}}(\varrho(z)\varrho(u)f)=\beta(z,u)\,\theta^{\mathrm{raw}}(\varrho(z+u)f)=\beta(z,u)f(z+u)`$, by the multiplication law and linearity of $`\theta^{\mathrm{raw}}`$. (v) $`\beta(u,v)=\psi_E(0)=1`$. $`\square`$

**Claim 4 (the zero term along $`\tilde\iota`$ and $`\tilde k`$).** For $`f\in\mathcal S(V)`$, $`w\in\mathbb A_E^{n_0}`$ and $`b\in\mathbb A_E^p`$:

(a) $`Z_D(\varrho(\tilde\iota w)f)=\varrho_0(w)\,Z_Df`$;

(b) $`Z_D(\varrho(\tilde kb)f)=Z_Df`$.

*Proof.* Fix $`y\in\mathbb A_E^{n_0}`$. By [extensionality by theta evaluation](grh_data_ext.md) for $`V_0`$, it suffices to compare evaluations at $`y`$.

(a) For $`u\in\mathbb A_E^p`$, Claim 3(iv) gives $`(\varrho(\tilde\iota w)f)(\tilde\iota y+\tilde ku)=\beta(\tilde\iota y+\tilde ku,\tilde\iota w)\,f(\tilde\iota(y+w)+\tilde ku)`$. By Claim 1, $`(\tilde\iota w)^*J_s(\tilde\iota y+\tilde ku)=w^*J_{s_0}y`$, so the factor equals $`\beta_0(y,w)`$, which does not depend on $`u`$. It is a nonzero constant ($`|\beta_0|=1`$), so integrability of the two integrands is equivalent and the factor comes out of the integral, also under the zero convention. Hence

```math
(Z_D\varrho(\tilde\iota w)f)(y)=\beta_0(y,w)\int_Qf\bigl(\tilde\iota(y+w)+\tilde kr(q)\bigr)\,d\mu_Q(q)=\beta_0(y,w)\,(Z_Df)(y+w)=(\varrho_0(w)Z_Df)(y),
```

where the last step is Claim 3(iv) for $`V_0`$.

(b) Put $`F(u)=f(\tilde\iota y+\tilde ku)`$ for $`u\in\mathbb A_E^p`$. By Claim 3(iv), $`(\varrho(\tilde kb)f)(\tilde\iota y+\tilde ku)=\beta(\tilde\iota y+\tilde ku,\tilde kb)F(u+b)`$. The factor is $`1`$ by Claim 3(v), because $`(\tilde kb)^*J_s(\tilde\iota y+\tilde ku)=b^*(\tilde k^*J_s\tilde\iota y+\tilde k^*J_s\tilde ku)=0`$ (Claim 1). So $`(Z_D\varrho(\tilde kb)f)(y)=\int_QF(r(q)+b)\,d\mu_Q(q)`$, and we must show that this equals $`\int_QF(r(q))\,d\mu_Q(q)=(Z_Df)(y)`$.

*$`F`$ is $`E^p`$-periodic.* Let $`\gamma\in E^p`$ and put $`a_\gamma=\tilde k\gamma_{\mathbb A}=X^{-1}(k\gamma)_{\mathbb A}`$, with $`k\gamma\in E^n`$. By [periodicity of evaluations](grh_apply_vec_at_point_add.md), $`\beta(a_\gamma,x)f(a_\gamma+x)=f(x)`$ for every $`x`$. Take $`x=\tilde\iota y+\tilde ku`$. Then $`\beta(a_\gamma,x)=1`$ by Claim 3(v), since $`x^*J_s\tilde k\gamma_{\mathbb A}=(y^*\tilde\iota^*J_s\tilde k+u^*\tilde k^*J_s\tilde k)\gamma_{\mathbb A}=0`$. Hence $`F(\gamma_{\mathbb A}+u)=F(u)`$.

*Translation.* Let $`[b]\in Q`$ be the class of $`b`$. For each $`q`$, the vectors $`r(q)+b`$ and $`r(q+[b])`$ lie in the same coset of $`E^p`$, so periodicity gives $`F(r(q)+b)=F(r(q+[b]))`$. Translation $`q\mapsto q+[b]`$ is a homeomorphism of the compact group $`Q`$ that preserves its Haar measure. So the change of variables formula gives $`\int_QF(r(q+[b]))\,d\mu_Q=\int_QF(r(q))\,d\mu_Q`$. The same change of variables shows that either both integrands are integrable or neither is, so the identity also holds under the zero convention. $`\square`$

**Claim 5 (transfer of the mixed law).** Let $`L\colon\mathcal S(V)\to\mathcal S(V_0)`$ be bounded and complex-linear, with $`L(\varrho(\tilde kb)f)=Lf`$ and $`L(\varrho(\tilde\iota w)f)=\varrho_0(w)Lf`$ for all $`b,w,f`$. Put $`T(x)=L\circ\varrho(\tilde\ell x)`$ for $`x\in\mathbb A_E^p`$; each $`T(x)`$ is bounded and linear. Let $`y\in\mathbb A_E^n`$ have coordinates $`y=\tilde\ell a_y+\tilde\iota w+\tilde kb`$ (Claim 2). Then for every $`x`$ and $`f`$,

```math
T(x)\bigl(\varrho(y)f\bigr)=\beta_1(2x+a_y,\,b)\,\varrho_0(w)\bigl(T(x+a_y)f\bigr).
```

*Proof.* By the multiplication law, $`T(x)(\varrho(y)f)=\beta(\tilde\ell x,y)\,L(\varrho(\tilde\ell x+y)f)`$. By Claim 1, $`y^*J_s\tilde\ell=b^*\tilde k^*J_s\tilde\ell+w^*\tilde\iota^*J_s\tilde\ell+a_y^*\tilde\ell^*J_s\tilde\ell=b^*`$. So $`\beta(\tilde\ell x,y)=\psi_E((j/2)b^*x)=\beta_1(x,b)`$.

Now $`\tilde\ell x+y=\tilde kb+z`$ with $`z=\tilde\iota w+\tilde\ell(x+a_y)`$. By Claim 3(iii), $`\varrho(\tilde kb+z)=\beta(z,\tilde kb)\,\varrho(\tilde kb)\varrho(z)`$. Here $`(\tilde kb)^*J_sz=b^*\tilde k^*J_s\tilde\iota w+b^*\tilde k^*J_s\tilde\ell(x+a_y)=b^*(x+a_y)`$ by Claim 1, so $`\beta(z,\tilde kb)=\beta_1(x+a_y,b)`$. Again by Claim 3(iii), $`\varrho(z)=\beta(\tilde\ell(x+a_y),\tilde\iota w)\,\varrho(\tilde\iota w)\varrho(\tilde\ell(x+a_y))`$, and the factor is $`1`$ by Claim 3(v), since $`(\tilde\iota w)^*J_s\tilde\ell(x+a_y)=0`$. Using the two hypotheses on $`L`$,

```math
T(x)(\varrho(y)f)=\beta_1(x,b)\beta_1(x+a_y,b)\,L\bigl(\varrho(\tilde kb)\varrho(\tilde\iota w)\varrho(\tilde\ell(x+a_y))f\bigr)=\beta_1(2x+a_y,b)\,\varrho_0(w)\,L\bigl(\varrho(\tilde\ell(x+a_y))f\bigr),
```

where $`\beta_1(x,b)\beta_1(x+a_y,b)=\beta_1(2x+a_y,b)`$ by multiplicativity in the first variable. The last factor is $`T(x+a_y)f`$. $`\square`$

By Claim 4, $`L=Z_D`$ satisfies the hypotheses of Claim 5. So the mixed-model family $`Z_{D,x}=Z_D\circ\varrho(\tilde\ell x)`$ obeys the mixed law.

**Claim 6 (action on the frame).** $`P_\ell\,g=(a^{-1})^*P_\ell`$, and hence $`P_\ell\,g\tilde\iota=0`$.

*Proof.* The adelic matrix of an element of $`G(E,s)`$ [↗](../definitions/grh_g.md) lies in the unitary group of $`J_s`$, so $`g^*J_sg=J_s`$. From $`g\tilde k=\tilde ka`$ and $`a\in\mathrm{GL}_p(\mathbb A_E)`$ we get $`\tilde k=g\tilde ka^{-1}`$. Hence $`P_\ell g=\tilde k^*J_sg=(a^{-1})^*\tilde k^*g^*J_sg=(a^{-1})^*\tilde k^*J_s=(a^{-1})^*P_\ell`$. By Claim 2, $`P_\ell g\tilde\iota=(a^{-1})^*P_\ell\tilde\iota=0`$. $`\square`$

**Claim 7 (the operator $`L'`$).** Let $`L'=\omega_0(g_0^{-1})\circ Z_D\circ\omega(g)`$, a bounded complex-linear map $`\mathcal S(V)\to\mathcal S(V_0)`$. Then $`L'(\varrho(\tilde kb)f)=L'f`$ and $`L'(\varrho(\tilde\iota w)f)=\varrho_0(w)L'f`$ for all $`b,w,f`$.

*Proof.* By [the intertwining of the Heisenberg operators](grh_space_omega_u3f1.md), $`\omega(g)\varrho(v)=\varrho(gv)\omega(g)`$ for every $`v`$.

First, $`\omega(g)\varrho(\tilde kb)f=\varrho(g\tilde kb)\omega(g)f=\varrho(\tilde k(ab))\omega(g)f`$. Claim 4(b) removes this operator under $`Z_D`$, so $`L'(\varrho(\tilde kb)f)=L'f`$.

Second, $`\omega(g)\varrho(\tilde\iota w)f=\varrho(g\tilde\iota w)\omega(g)f`$. By Claim 2, $`g\tilde\iota w=\tilde kb'+\tilde\iota(C_ig\tilde\iota w)+\tilde\ell(P_\ell g\tilde\iota w)`$ with $`b'=P_kg\tilde\iota w`$. The hypothesis $`C_ig\tilde\iota=g_0`$ and Claim 6 turn this into $`g\tilde\iota w=\tilde kb'+\tilde\iota g_0w`$. By Claim 3(iii), $`\varrho(\tilde kb'+\tilde\iota g_0w)=\beta(\tilde\iota g_0w,\tilde kb')\,\varrho(\tilde kb')\varrho(\tilde\iota g_0w)`$, and the factor is $`1`$ by Claims 1 and 3(v). Claim 4(b) and then Claim 4(a) give $`Z_D(\varrho(g\tilde\iota w)\omega(g)f)=Z_D(\varrho(\tilde\iota g_0w)\omega(g)f)=\varrho_0(g_0w)Z_D(\omega(g)f)`$. The intertwining for $`V_0`$ and the element $`g_0^{-1}`$, whose adelic matrix is the inverse of that of $`g_0`$ (the matrix map is a group isomorphism onto the unitary group), gives $`\omega_0(g_0^{-1})\varrho_0(g_0w)=\varrho_0(w)\omega_0(g_0^{-1})`$. Hence $`L'(\varrho(\tilde\iota w)f)=\varrho_0(w)L'f`$. $`\square`$

**Conclusion.** By [the existence of adapted elements](grh_gap_exists_is_adapted_and_frame_eq.md) with $`t=1`$, there is $`k\in G(E,s)`$ adapted to $`1`$: the [frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(k,1)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). Put $`u=\omega(k)\varphi^\circ_V`$, where $`\varphi^\circ_V`$ and $`\varphi^\circ_{V_0}`$ are the [vacuum elements](../definitions/grh_vac_elem.md) and $`\varphi^\circ_{\mathbb A}`$ is the [vacuum function](../definitions/grh_vacuum_fn.md) on $`\mathbb A_E^p`$; note $`1^*x=x`$.

- By Claims 7 and 5, the family $`T(x)=L'\circ\varrho(\tilde\ell x)`$ obeys the mixed law. So [the lemma on mixed-law maps on the transformed vacuum](grh_gap_exists_omega_vac_elem_of_is_mixed_law.md) gives $`c\in\mathbb C`$ with $`T(x)u=c\,|\varphi^\circ_{\mathbb A}(x)|^2\varphi^\circ_{V_0}`$ for all $`x`$.
- By [the mixed model of a translated vacuum](grh_gap_mixed_term_omega_vac_elem.md), there is $`c'\ne0`$ with $`Z_D(\varrho(\tilde\ell x)u)=c'\,|\varphi^\circ_{\mathbb A}(x)|^2\varphi^\circ_{V_0}`$ for all $`x`$.

Let $`y\in\mathbb A_E^n`$ and put $`y'=ky`$, with coordinates $`a=P_\ell y'`$, $`b=P_ky'`$, $`w=C_iy'`$. By the intertwining, $`\omega(k)\varrho(y)\varphi^\circ_V=\varrho(y')u`$. Apply Claim 5 at $`x=0`$, with $`T(0)=L'`$ and $`Z_{D,0}=Z_D`$ by Claim 3(ii). For $`L'`$ (Claim 7) and for $`Z_D`$ (Claim 4) this gives

```math
L'(\varrho(y')u)=\beta_1(a,b)\,\varrho_0(w)T(a)u=\beta_1(a,b)\,c\,|\varphi^\circ_{\mathbb A}(a)|^2\,\varrho_0(w)\varphi^\circ_{V_0},
```

```math
Z_D(\varrho(y')u)=\beta_1(a,b)\,c'\,|\varphi^\circ_{\mathbb A}(a)|^2\,\varrho_0(w)\varphi^\circ_{V_0}.
```

Hence $`L'(\omega(k)\varrho(y)\varphi^\circ_V)=(c/c')\,Z_D(\omega(k)\varrho(y)\varphi^\circ_V)`$ for every $`y`$. Both $`L'`$ and $`(c/c')Z_D`$ are continuous complex-linear maps into the Banach space $`\mathcal S(V_0)`$. So [extensionality on Weil transforms of Heisenberg translates of the vacuum](grh_ext_of_vac_elem.md), applied with the element $`k`$, gives $`L'=(c/c')Z_D`$.

Finally, let $`f\in\mathcal S(V)`$. Since $`\omega_0`$ is a monoid homomorphism, $`\omega_0(g_0)\omega_0(g_0^{-1})=\omega_0(1)=\mathrm{id}`$, and therefore

```math
Z_D(\omega(g)f)=\omega_0(g_0)\,L'f=\frac{c}{c'}\,\omega_0(g_0)\,Z_D(f).
```

The complex number $`c/c'`$ does not depend on $`f`$, which proves the statement. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTermLaw.lean#L58-L66)

```lean
include hi hk in
lemma exists_zeroTerm_omega_eq_smul : ∃ c : ℂ, ∀ f, D.zeroTerm (V.ω g f) =
  c • V₀.ω g₀ (D.zeroTerm f) := by
```

Here `hi : D.iCoord * (g.mat * D.iAdelic) = g₀.mat` and `hk : D.ActsOnFrame g a` (that is, `g.mat * D.kAdelic = D.kAdelic * a`) with `a : GL p (𝔸 E)` are section variables.
