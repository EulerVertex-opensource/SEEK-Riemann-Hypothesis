---
type: lemma
title: "A mixed law applied to a named Schwartz–Bruhat vector"
status: draft
source:
  kind: note
depends_on: [grh_exists_schrodinger_comb_eq, grh_name_schrodinger_act_box_indicator, grh_smul_name, grh_adjoint_mul_vec_fin_frame_vector, grh_star_dot_fin_frame_vector, grh_psi0_congr, grh_map_proj_on_eq_const, grh_fin_heis_op_proj_on, grh_mem_std_lattice_iff_psi0, grh_space_omega_u3f1]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_heis_rep, grh_adelic_heis, grh_is_schwartz_bruhat_2, grh_name, grh_space_omega, grh_fin_vec_2, grh_proj_on, grh_lattice_measure, grh_std_lattice_psi0, grh_fin_frame_vector, grh_g_mat, grh_std_add_char, grh_space_u3f1, grh_fin_heis_op, grh_semichar, grh_std_lattice_2, grh_schrodinger_act]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.omega_name_of_isMixedLaw"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "504-520"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`S`$ be a set of finite places of $`E`$ that is disjoint from its conjugate, $`S\cap\bar S=\varnothing`$, and let $`\Psi\colon\mathbb A_{E,f}^n\to\mathbb C`$ be [Schwartz–Bruhat above](../definitions/grh_is_schwartz_bruhat_2.md) $`S`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) and $`t\in\mathrm{GL}_p(\mathbb A_E)`$, and assume that $`g`$ is adapted to $`t`$: the [frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). Let $`(T(x))_{x\in\mathbb A_E^p}`$ be continuous linear maps $`\mathcal S(V)\to\mathcal S(V_0)`$ obeying the mixed law for $`D`$: for all $`x\in\mathbb A_E^p`$, $`y\in\mathbb A_E^n`$ and $`f\in\mathcal S(V)`$,
```math
T(x)\bigl(\varrho_V(y)f\bigr)=\beta_{\mathbf 1}\bigl(x+(x+\tilde\ell^\vee y),\,\tilde k^\vee y\bigr)\,\varrho_{V_0}(\tilde\iota^\vee y)\,T(x+\tilde\ell^\vee y)f,
```
where $`\varrho_V`$ is the [Heisenberg representation](../definitions/grh_heis_rep.md), $`\tilde\ell^\vee,\tilde k^\vee,\tilde\iota^\vee`$ are the coordinate maps of the adelic frames of $`D`$ (so $`\tilde\ell^\vee(\tilde\ell a+\tilde\iota w+\tilde kb)=a`$, and similarly for the others), and $`\beta_{\mathbf 1}`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\mathbf 1}`$ on $`\mathbb A_E^p`$ with all signs $`1`$.

For $`x\in\mathbb A_{E,f}^p`$ define the slice datum $`\Psi_x\colon\mathbb A_{E,f}^{n_0}\to\mathbb C`$ by
```math
\Psi_x(y)=\int_{\Lambda_{S^c}}\psi_0\bigl(x^*(e_Sb)\bigr)\,\Psi\bigl(\mathrm{fr}_{D,f}(g,t)(x,y,b)\bigr)\,d\mu_f(b),
```
where $`\Lambda_{S^c}\subseteq\mathbb A_{E,f}^p`$ is the integral box for the complement $`S^c`$, $`\mu_f`$ the [lattice-normalized Haar measure](../definitions/grh_lattice_measure.md), $`\psi_0`$ the [additive character of the Weil datum](../definitions/grh_std_lattice_psi0.md), $`e_S`$ the idempotent finite adele of $`S`$, and $`\mathrm{fr}_{D,f}(g,t)(a,w,b)`$ the [finite frame vector](../definitions/grh_fin_frame_vector.md). Then for every $`x\in\mathbb A_{E,f}^p`$ and every $`f\in\mathcal S(V)`$,
```math
T\bigl((t^{-1})^*\lambda_f(x)\bigr)\,\omega_V(g)\bigl(\mathcal N_S(\Psi)f\bigr)=\mathcal N_S(\Psi_x)\Bigl(T\bigl((t^{-1})^*\lambda_f(e_{(S\cup\bar S)^c}\,x)\bigr)\,\omega_V(g)\,P^S_Vf\Bigr),
```
where $`\mathcal N_S`$ is the [naming map](../definitions/grh_name.md) (for $`V`$ on the left and for $`V_0`$ on the right), $`\omega_V`$ the [adelic Weil representation](../definitions/grh_space_omega.md), $`\lambda_f`$ the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), $`P^S_V`$ the [finite-place averaging operator](../definitions/grh_proj_on.md), and $`S\cup\bar S`$ the conjugation closure of $`S`$.

## Proof

**Step 0 (notation and standing facts).** Write $`R=\mathbb A_{E,f}`$, $`\widehat{\mathcal O}=\widehat{\mathcal O}_E\subseteq R`$, and $`c\mapsto c^*`$ for the involution of $`R`$ induced by CM conjugation. For vectors $`u,v`$ with the same finite index set, $`u^*\cdot v=\sum_i u_i^*v_i`$. Then $`(cu)^*\cdot v=c^*(u^*\cdot v)`$, $`u^*\cdot(cv)=c(u^*\cdot v)`$ and $`(u^*\cdot v)^*=v^*\cdot u`$. For a set $`T`$ of finite places, $`e_T\in\widehat{\mathcal O}`$ is the idempotent adele of $`T`$, and $`\Lambda_T=\{v:e_Tv\in\widehat{\mathcal O}^k\}`$ is the integral box of vectors integral at every place of $`T`$ (for $`T`$ the set of all finite places, $`\Lambda_T=\widehat{\mathcal O}^k`$, the [standard lattice](../definitions/grh_std_lattice_2.md)). We have $`e_T^*=e_{\bar T}`$, $`e_Te_{T'}=e_{T\cap T'}`$ and $`e_{T^c}=1-e_T`$. A vector lies in $`\widehat{\mathcal O}^k`$ iff both $`e_Tv`$ and $`e_{T^c}v`$ do, and $`\Lambda_{T\cup T'}=\Lambda_T\cap\Lambda_{T'}`$. Put

```math
e=e_{S\cup\bar S},\qquad e'=1-e=e_{(S\cup\bar S)^c}.
```

Then $`e^*=e`$, and because $`S\cap\bar S=\varnothing`$ we have $`e=e_S+e_S^*`$. The character $`\psi_0`$ is additive, continuous (since $`\psi_f`$ is constant on cosets of the open subgroup $`\widehat{\mathcal O}`$) and of modulus one. Also $`\tfrac12\in E\subseteq R`$ is fixed by the involution.

Let $`F=\mathrm{fr}_D(g,t)`$ be the adelic frame and $`F_f`$ its finite part, so $`\mathrm{fr}(a,w,b):=\mathrm{fr}_{D,f}(g,t)(a,w,b)=F_f(a\oplus b\oplus w)`$. For $`z\in R^p`$ put $`\hat z=(t^{-1})^*\lambda_f(z)\in\mathbb A_E^p`$. The map $`z\mapsto\hat z`$ is additive, because $`\lambda_f`$ is. Finally put

```math
u_0=\omega_V(g)P^S_Vf,\qquad u=T(\widehat{e'x})\,u_0 .
```

Here $`u`$ is the vector to which $`\mathcal N_S(\Psi_x)`$ is applied on the right side of the statement. Recall that $`\varrho_f(v)=\mathrm{sc}(v)\,\varrho(\lambda_f(v))`$ is the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md), with [semicharacter](../definitions/grh_semichar.md) $`\mathrm{sc}(v)=\psi_f(\tfrac{c_0j}{2}\alpha\alpha^*\,v^*\cdot v)`$. In particular $`\mathrm{sc}(v)`$ depends only on $`v^*\cdot v`$, and $`\mathrm{sc}(v)=1`$ when $`v^*\cdot v=0`$. The [Heisenberg operator](../definitions/grh_space_u3f1.md) $`\varrho(0)`$ is the identity, since $`\beta(0,\cdot)=1`$.

**Claim 1 (frame vectors).** (i) $`\mathrm{fr}`$ is additive in $`(a,w,b)`$ and $`c\,\mathrm{fr}(a,w,b)=\mathrm{fr}(ca,cw,cb)`$ for $`c\in R`$. (ii) Every $`y\in R^n`$ equals $`\mathrm{fr}(a,w,b)`$ for some $`a,b\in R^p`$ and $`w\in R^{n_0}`$.

*Proof.* (i) is linearity of a matrix acting on a vector. For (ii): by [the adjoint identity for frame vectors](grh_adjoint_mul_vec_fin_frame_vector.md), $`F_f^HF_f(a\oplus b\oplus w)=b\oplus a\oplus w`$, so $`F_f^HF_f=\Pi`$, the permutation matrix exchanging the two $`p`$-blocks. Then $`\Pi^2=1`$ and $`(\Pi F_f^H)F_f=1`$. Since $`|n|=|n_0|+2|p|`$ (part of the [splitting](../definitions/grh_splitting.md)), $`F_f`$ is square after a bijection of index sets. Over the commutative ring $`R`$, $`\det(\Pi F_f^H)\det F_f=1`$, so $`\det F_f`$ is a unit and $`F_f`$ is invertible, with inverse $`\Pi F_f^H`$ (adjugate formula, e.g. Lang, *Algebra*, XIII §4). Hence $`y=F_f(\Pi F_f^Hy)`$. Writing $`\Pi F_f^Hy=a\oplus b\oplus w`$ gives $`y=\mathrm{fr}(a,w,b)`$. $`\square`$

**Claim 2 (integrality of frame vectors).** For every set $`T`$ of finite places, $`\mathrm{fr}(a,w,b)\in\Lambda_T`$ iff $`a\in\Lambda_T`$, $`w\in\Lambda_T`$ and $`b\in\Lambda_T`$.

*Proof.* By adaptedness, $`F`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md), so every entry of $`F_f`$ lies in $`\widehat{\mathcal O}`$. The involution permutes the finite places and maps valuation rings to valuation rings, so the entries of $`F_f^H`$ lie in $`\widehat{\mathcal O}`$ as well. If $`a,w,b\in\Lambda_T`$, then $`e_T\mathrm{fr}(a,w,b)=F_f(e_Ta\oplus e_Tb\oplus e_Tw)`$ is an integral matrix applied to an integral vector, hence integral. Conversely, by the adjoint identity, $`e_T(b\oplus a\oplus w)=F_f^H\bigl(e_T\mathrm{fr}(a,w,b)\bigr)`$, which is integral when $`\mathrm{fr}(a,w,b)\in\Lambda_T`$. $`\square`$

**Claim 3 (the mixed law on frame vectors).** For all $`z,a,b\in R^p`$, $`w\in R^{n_0}`$ and $`h\in\mathcal S(V)`$,

```math
T(\hat z)\,\omega_V(g)\,\varrho_V\bigl(\lambda_f(\mathrm{fr}(a,w,b))\bigr)h=\psi_0\bigl(\tfrac12\,b^*\cdot(2z+a)\bigr)\,\varrho_{V_0}(\lambda_f(w))\,T(\widehat{z+a})\,\omega_V(g)h .
```

*Proof.* Products of adelic matrices are taken componentwise, and $`\lambda_f(v)`$ has zero archimedean part and finite part $`\alpha v`$, so $`M\lambda_f(v)=\lambda_f(M_fv)`$ for every adelic matrix $`M`$. Hence $`\lambda_f(\mathrm{fr}(a,w,b))=F\lambda_f(a\oplus b\oplus w)`$. By [the commutation of the Weil and Heisenberg operators](grh_space_omega_u3f1.md), $`\omega_V(g)\varrho_V\bigl(F\lambda_f(a\oplus b\oplus w)\bigr)h=\varrho_V(Y)\,\omega_V(g)h`$ with $`Y=\mathrm{mat}(g)F\lambda_f(a\oplus b\oplus w)`$. By the definition of the [frame](../definitions/grh_frame_at.md), $`\mathrm{mat}(g)F=[\tilde\ell(t^{-1})^*\mid\tilde kt\mid\tilde\iota]`$, so

```math
Y=\tilde\ell\,(t^{-1})^*\lambda_f(a)+\tilde k\,t\lambda_f(b)+\tilde\iota\,\lambda_f(w),
```

and hence $`\tilde\ell^\vee Y=\hat a`$, $`\tilde k^\vee Y=t\lambda_f(b)`$ and $`\tilde\iota^\vee Y=\lambda_f(w)`$. The mixed law at the point $`\hat z`$, applied to $`Y`$ and to $`\omega_V(g)h`$, gives

```math
T(\hat z)\varrho_V(Y)\omega_V(g)h=\beta_{\mathbf 1}\bigl(\hat z+(\hat z+\hat a),\,t\lambda_f(b)\bigr)\,\varrho_{V_0}(\lambda_f(w))\,T(\hat z+\hat a)\,\omega_V(g)h .
```

Here $`\hat z+\hat a=\widehat{z+a}`$ and $`\hat z+(\hat z+\hat a)=(t^{-1})^*\lambda_f(2z+a)`$. All signs are $`1`$, so $`J_{\mathbf 1,\mathbb A}=1`$, and by the definition of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md),

```math
\beta_{\mathbf 1}\bigl((t^{-1})^*\lambda_f(2z+a),t\lambda_f(b)\bigr)=\psi_E\bigl(\iota(j/2)\,\lambda_f(b)^*t^*(t^{-1})^*\lambda_f(2z+a)\bigr)=\psi_E\bigl(\iota(j/2)\,\lambda_f(b)^*\lambda_f(2z+a)\bigr),
```

since $`t^*(t^{-1})^*=(t^{-1}t)^*=1`$. The adele $`\lambda_f(b)^*\lambda_f(2z+a)`$ has zero archimedean part and finite part $`\alpha\alpha^*\,b^*\cdot(2z+a)`$. So, by the definition of the [standard character](../definitions/grh_std_add_char.md), the value is $`\psi_f(\tfrac j2\alpha\alpha^*\,b^*\cdot(2z+a))=\psi_0(\tfrac12 b^*\cdot(2z+a))`$. $`\square`$

**Claim 4 (the mixed law against an averaged vector).** For every $`z\in R^p`$,

```math
T(\hat z)\,u_0=\mathbf 1_{\Lambda_{S\cup\bar S}}(z)\;P^S_{V_0}\,T(\widehat{e'z})\,u_0 .
```

*Proof.* First let $`z\in\Lambda_{S\cup\bar S}`$, i.e. $`ez\in\widehat{\mathcal O}^p`$. Fix $`y\in\widehat{\mathcal O}^{n_0}`$ and put $`v=\mathrm{fr}(-ez,ey,0)`$. Since $`-ez`$, $`ey`$ and $`0`$ are integral, Claim 2 (with $`T`$ the set of all finite places) gives $`v\in\widehat{\mathcal O}^n`$, and $`ev=v`$ by Claim 1(i). So [the invariance of averaged vectors](grh_fin_heis_op_proj_on.md) gives $`\varrho_f(v)P^S_Vf=P^S_Vf`$. By [the star-dot identity](grh_star_dot_fin_frame_vector.md), $`v^*\cdot v=(ey)^*\cdot(ey)`$, so $`\mathrm{sc}_V(v)=\mathrm{sc}_{V_0}(ey)`$. Claim 3 with $`(a,w,b)=(-ez,ey,0)`$ and $`h=P^S_Vf`$ (the phase is $`\psi_0(0)=1`$) gives

```math
T(\hat z)u_0=\mathrm{sc}_V(v)\,T(\hat z)\,\omega_V(g)\,\varrho_V(\lambda_f(v))P^S_Vf=\mathrm{sc}_{V_0}(ey)\,\varrho_{V_0}(\lambda_f(ey))\,T(\widehat{z-ez})u_0=\varrho_{f}^{V_0}(ey)\,T(\widehat{e'z})\,u_0 .
```

This holds for every $`y\in\widehat{\mathcal O}^{n_0}`$. So [the averaging of a constant image](grh_map_proj_on_eq_const.md), for $`V_0`$ with $`L`$ the identity of $`\mathcal S(V_0)`$, gives $`P^S_{V_0}T(\widehat{e'z})u_0=T(\hat z)u_0`$, as claimed.

Now let $`z\notin\Lambda_{S\cup\bar S}`$. Suppose that $`T(\hat z)u_0\neq0`$. Take $`b\in\widehat{\mathcal O}^p`$ and put $`v=\mathrm{fr}(0,0,eb)`$. As before, $`v\in\widehat{\mathcal O}^n`$, $`ev=v`$ and $`\varrho_f(v)P^S_Vf=P^S_Vf`$. Moreover $`v^*\cdot v=0`$ by the star-dot identity, so $`\mathrm{sc}_V(v)=1`$. Claim 3 with $`(a,w,b)=(0,0,eb)`$, together with $`\varrho_{V_0}(0)=1`$, gives

```math
T(\hat z)u_0=T(\hat z)\,\omega_V(g)\,\varrho_V(\lambda_f(v))P^S_Vf=\psi_0\bigl((eb)^*\cdot z\bigr)\,T(\hat z)u_0 .
```

Hence $`\psi_0(b^*\cdot ez)=\psi_0((eb)^*\cdot z)=1`$ for every $`b\in\widehat{\mathcal O}^p`$, using $`e^*=e`$. By [the lattice-duality criterion](grh_mem_std_lattice_iff_psi0.md), $`ez\in\widehat{\mathcal O}^p`$, i.e. $`z\in\Lambda_{S\cup\bar S}`$, a contradiction. So $`T(\hat z)u_0=0`$, which is the claim in this case. $`\square`$

**Claim 5 (Fourier integral of a translated box).** For $`m,z\in R^p`$, the function $`r\mapsto\mathbf 1_{\Lambda_S}(r+m)\,\psi_0\bigl(e_S\,z^*\cdot(r+m)\bigr)`$ is $`\mu_f`$-integrable on $`\Lambda_{S^c}`$, and

```math
\mathbf 1_{\Lambda_S}(z)\int_{\Lambda_{S^c}}\mathbf 1_{\Lambda_S}(r+m)\,\psi_0\bigl(e_S\,z^*\cdot(r+m)\bigr)\,d\mu_f(r)=\mathbf 1_{\Lambda_{S\cup\bar S}}(z).
```

*Proof.* (a) *Orthogonality.* For $`u\in R^p`$, $`\int_{\widehat{\mathcal O}^p}\psi_0(u^*\cdot o)\,d\mu_f(o)=\mathbf 1_{\widehat{\mathcal O}^p}(u)`$. Indeed, $`\chi(o)=\psi_0(u^*\cdot o)`$ is a continuous unitary character of the compact group $`\widehat{\mathcal O}^p`$, and $`\mu_f`$ restricted to $`\widehat{\mathcal O}^p`$ is translation invariant under $`\widehat{\mathcal O}^p`$ with total mass $`1`$ (the [lattice measure](../definitions/grh_lattice_measure.md)). If $`\chi\equiv1`$, the integral is $`1`$. If $`\chi(o_0)\neq1`$ for some $`o_0`$, translation by $`o_0`$ shows that the integral $`I`$ satisfies $`I=\chi(o_0)I`$, so $`I=0`$. Next, the $`\psi_0`$-congruence [↗](grh_psi0_congr.md), with $`\tau=u^*\cdot o`$ (so $`\tau^*=o^*\cdot u`$) and with integral part $`0`$, gives $`\psi_0(u^*\cdot o)=\psi_0(-o^*\cdot u)=\psi_0(o^*\cdot u)^{-1}`$. So $`\chi\equiv1`$ iff $`\psi_0(o^*\cdot u)=1`$ for all $`o\in\widehat{\mathcal O}^p`$, iff $`u\in\widehat{\mathcal O}^p`$ by the lattice-duality criterion.

(b) For $`r\in R^p`$ put $`o=r+e_Sm`$. Then $`e_So=e_S(r+m)`$ and $`e_{S^c}o=e_{S^c}r`$, so by Step 0 we have $`r\in\Lambda_{S^c}`$ and $`r+m\in\Lambda_S`$ iff $`o\in\widehat{\mathcal O}^p`$. On this set $`r+m=o+e_{S^c}m`$, hence $`e_S\,z^*\cdot(r+m)=e_S\,z^*\cdot o`$, because $`e_Se_{S^c}=0`$. So the integrand, restricted to $`\Lambda_{S^c}`$, is a bounded measurable function supported on the set $`\widehat{\mathcal O}^p-e_Sm`$ of measure $`1`$, hence integrable. Translation invariance of $`\mu_f`$ then gives

```math
\int_{\Lambda_{S^c}}\mathbf 1_{\Lambda_S}(r+m)\,\psi_0\bigl(e_S\,z^*\cdot(r+m)\bigr)\,d\mu_f(r)=\int_{\widehat{\mathcal O}^p}\psi_0\bigl((e_S^*z)^*\cdot o\bigr)\,d\mu_f(o)=\mathbf 1_{\widehat{\mathcal O}^p}(e_{\bar S}z)=\mathbf 1_{\Lambda_{\bar S}}(z),
```

by (a) and $`e_S^*=e_{\bar S}`$. Finally $`\mathbf 1_{\Lambda_S}\mathbf 1_{\Lambda_{\bar S}}=\mathbf 1_{\Lambda_{S\cup\bar S}}`$. $`\square`$

**Step 6 (reduction to Schrödinger translates).** Since $`S\cap\bar S=\varnothing`$ and $`\Psi`$ is Schwartz–Bruhat above $`S`$, [the Schrödinger-combination lemma](grh_exists_schrodinger_comb_eq.md) gives a finitely supported $`c`$ with

```math
\Psi=\sum_{y\in\mathrm{supp}c}c(y)\,\Phi_y,\qquad \Phi_y=\sigma_S(y)\mathbf 1_{\Lambda_S},\qquad \Phi_y(z)=\psi_0\bigl(\tfrac12\,y^*\cdot e_S(2z+y)\bigr)\mathbf 1_{\Lambda_S}(z+y),
```

where $`\sigma_S`$ is the [Schrödinger operator](../definitions/grh_schrodinger_act.md). For $`w\in R^{n_0}`$ write likewise $`\Phi'_w=\sigma_S(w)\mathbf 1_{\Lambda_S}`$, a function on $`R^{n_0}`$. For each $`y\in\mathrm{supp}c`$, choose $`(a,w,b)=(a_y,w_y,b_y)`$ with $`y=\mathrm{fr}(a,w,b)`$ (Claim 1(ii)), and put

```math
B_y=b^*\cdot(2x+a),\qquad \kappa_y=\psi_0\bigl(\tfrac12\,eB_y\bigr)\,\mathbf 1_{\Lambda_{S\cup\bar S}}(x+a)\in\mathbb C .
```

We show (Step 7) that $`T(\hat x)\,\omega_V(g)\,\mathcal N_S(\Phi_y)f=\mathcal N_S(\kappa_y\Phi'_w)\,u`$, and (Step 8) that the slice datum of $`\Phi_y`$ is $`(\Phi_y)_x=\kappa_y\Phi'_w`$, with an integrable integrand.

**Step 7 (left side of one term).** Fix $`y=\mathrm{fr}(a,w,b)`$ in $`\mathrm{supp}c`$. By [the naming of Schrödinger translates](grh_name_schrodinger_act_box_indicator.md) for $`V`$ (which needs $`S\cap\bar S=\varnothing`$), $`\mathcal N_S(\Phi_y)f=\varrho_V(\lambda_f(ey))P^S_Vf`$. By Claim 1(i), $`ey=\mathrm{fr}(ea,ew,eb)`$. Claim 3 with $`z=x`$ and $`h=P^S_Vf`$ gives

```math
T(\hat x)\,\omega_V(g)\,\mathcal N_S(\Phi_y)f=\psi_0\bigl(\tfrac12(eb)^*\cdot(2x+ea)\bigr)\,\varrho_{V_0}(\lambda_f(ew))\,T(\widehat{x+ea})\,u_0 .
```

Since $`e^*=e`$ and $`e^2=e`$, we get $`(eb)^*\cdot(2x+ea)=b^*\cdot e(2x+a)=eB_y`$. Claim 4 with $`z=x+ea`$ gives $`T(\widehat{x+ea})u_0=\mathbf 1_{\Lambda_{S\cup\bar S}}(x+ea)\,P^S_{V_0}T(\widehat{e'x})u_0`$, because $`e'(x+ea)=e'x`$. Moreover $`\mathbf 1_{\Lambda_{S\cup\bar S}}(x+ea)=\mathbf 1_{\Lambda_{S\cup\bar S}}(x+a)`$, because $`e(x+ea)=e(x+a)`$. So the right side above equals $`\kappa_y\,\varrho_{V_0}(\lambda_f(ew))P^S_{V_0}u`$. By the naming of Schrödinger translates for $`V_0`$, this is $`\kappa_y\,\mathcal N_S(\Phi'_w)u`$, and by [scalars in the naming map](grh_smul_name.md) it equals $`\mathcal N_S(\kappa_y\Phi'_w)u`$.

**Step 8 (slice datum of one term).** Fix $`y=\mathrm{fr}(a,w,b)`$ and $`v\in R^{n_0}`$. For $`r\in R^p`$ put $`z=\mathrm{fr}(x,v,r)`$. By Claim 1(i), $`2z+y=\mathrm{fr}(2x+a,2v+w,2r+b)`$ and $`z+y=\mathrm{fr}(x+a,v+w,r+b)`$. The star-dot identity gives

```math
y^*\cdot e_S(2z+y)=e_S\bigl(a^*\cdot(2r+b)+b^*\cdot(2x+a)+w^*\cdot(2v+w)\bigr),
```

and Claim 2 with $`T=S`$ gives $`\mathbf 1_{\Lambda_S}(z+y)=\mathbf 1_{\Lambda_S}(x+a)\,\mathbf 1_{\Lambda_S}(v+w)\,\mathbf 1_{\Lambda_S}(r+b)`$. Next we rearrange the terms in $`r`$:

```math
x^*\cdot r+a^*\cdot r+\tfrac12\,a^*\cdot b=(x+a)^*\cdot(r+b)-\tfrac12\,(2x+a)^*\cdot b=(x+a)^*\cdot(r+b)-\tfrac12\,B_y^*.
```

With $`x^*\cdot e_Sr=e_S\,x^*\cdot r`$, the additivity of $`\psi_0`$ then shows that the integrand of the slice datum is

```math
\psi_0(x^*\cdot e_Sr)\,\Phi_y(z)=\Phi'_w(v)\;\mathbf 1_{\Lambda_S}(x+a)\;\psi_0\bigl(\tfrac12 e_SB_y-\tfrac12 e_SB_y^*\bigr)\;\mathbf 1_{\Lambda_S}(r+b)\,\psi_0\bigl(e_S\,(x+a)^*\cdot(r+b)\bigr).
```

Here $`\tfrac12 eB_y=\tfrac12(e_S+e_S^*)B_y=(\tfrac12e_SB_y-\tfrac12e_SB_y^*)+(\tau+\tau^*)`$ with $`\tau=\tfrac12e_SB_y^*`$, so the $`\psi_0`$-congruence (with integral part $`0`$) gives $`\psi_0(\tfrac12e_SB_y-\tfrac12e_SB_y^*)=\psi_0(\tfrac12eB_y)`$. By Claim 5 with $`m=b`$ and $`z=x+a`$, the integrand is integrable on $`\Lambda_{S^c}`$, and integrating it against $`\mu_f`$ gives

```math
(\Phi_y)_x(v)=\Phi'_w(v)\,\psi_0\bigl(\tfrac12eB_y\bigr)\,\mathbf 1_{\Lambda_{S\cup\bar S}}(x+a)=\kappa_y\,\Phi'_w(v).
```

**Step 9 (conclusion).** By Step 8, each integrand $`r\mapsto\psi_0(x^*\cdot e_Sr)\Phi_y(\mathrm{fr}(x,v,r))`$ is integrable on $`\Lambda_{S^c}`$. So the integral defining $`\Psi_x(v)`$, whose integrand is the finite combination $`\sum_yc(y)\psi_0(x^*\cdot e_Sr)\Phi_y(\mathrm{fr}(x,v,r))`$, splits termwise:

```math
\Psi_x=\sum_{y\in\mathrm{supp}c}c(y)\,(\Phi_y)_x=\sum_{y\in\mathrm{supp}c}c(y)\,\kappa_y\,\Phi'_{w_y}.
```

The [naming map](../definitions/grh_name.md) $`\mathcal N_S`$ is complex-linear, and $`T(\hat x)`$ and $`\omega_V(g)`$ are linear. So Step 7 gives

```math
T(\hat x)\,\omega_V(g)\bigl(\mathcal N_S(\Psi)f\bigr)=\sum_yc(y)\,T(\hat x)\,\omega_V(g)\,\mathcal N_S(\Phi_y)f=\sum_yc(y)\,\mathcal N_S(\kappa_y\Phi'_{w_y})u=\mathcal N_S(\Psi_x)\,u .
```

Since $`\hat x=(t^{-1})^*\lambda_f(x)`$ and $`u=T\bigl((t^{-1})^*\lambda_f(e_{(S\cup\bar S)^c}x)\bigr)\omega_V(g)P^S_Vf`$, this is the asserted identity. $`\blacksquare`$

## Formalization

```lean
lemma IsAdapted.omega_name_of_isMixedLaw (hS : S.IsConjDisjoint) (hΨ : IsSchwartzBruhat S Ψ) :
  T (t.1⁻¹ᴴ *ᵥ finVec x) (V.ω g (V.name S Ψ f)) = V₀.name S (D.sliceDatum S g t Ψ x)
  (T (t.1⁻¹ᴴ *ᵥ finVec (idem S.conjClosureᶜ • x)) (V.ω g (V.projOn S f))) :=
```
