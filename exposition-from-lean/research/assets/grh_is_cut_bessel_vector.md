---
type: lemma
title: "The finite Bessel vector of an intermediate group is cut"
status: draft
source:
  kind: note
depends_on: [grh_inv_mul_simple_root_sum_mem]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_is_bessel, grh_bessel_u, grh_is_lattice_level, grh_simple_root_sum, grh_bessel_frame, grh_fi_level, grh_place_2, grh_is_bounded_measurable]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.isCut_besselVector"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "140-144"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and additive character $`\psi`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and box $`B_{\mathrm{box}}`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g\colon G\to\mathbb C`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md). Let $`\mathcal C_Z`$ be the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, and fix for each $`c\in\mathcal C_Z`$ a representative $`a_c\in Z`$. The finite Bessel vector of $`Z`$ is the map $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ (with the standard Hermitian inner product) given by

```math
W_Z(y)_c=\chi_g\bigl(y\,a_c^{-1}\bigr)\qquad(c\in\mathcal C_Z).
```

Then $`W_Z`$ is a cut Bessel function for $`F`$: $`W_Z`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$, that is, it is bounded and measurable and $`W_Z(ux)=\psi\bigl(g^{-1}\sigma(u)\bigr)W_Z(x)`$ for every $`u`$ in the [block unitriangular subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ and every $`x\in G`$, with $`\sigma(u)`$ the sum of the superdiagonal frame entries of $`u`$; and whenever $`W_Z(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$.

## Proof

Throughout, $`G=U(J_T)`$ carries the topology induced by the entrywise topology on $`I\times I`$ matrices over $`A`$ and its Borel measurable structure. Here $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$ is the full index set, $`\ell\colon I\to\mathbb N`$ the [level function](../definitions/grh_fi_level.md) used to define $`\mathsf U`$, and $`(f_0,\ldots,f_\varrho)=(e_1,\ldots,e_\varrho,z)`$ the [Bessel frame](../definitions/grh_bessel_frame.md). Recall that $`\ell(f_a)=a`$ for $`0\le a\le\varrho`$: the index $`f_a`$ with $`a<\varrho`$ is index $`a`$ of the first copy, of level $`a`$, and $`f_\varrho=z`$ lies in the middle block, of level $`\varrho`$. By the definition of $`\mathsf U`$, every $`u\in\mathsf U`$ satisfies $`u_{pq}=\delta_{pq}`$ whenever $`\ell(p)\ge\ell(q)`$. We write $`\sigma=\sigma_T`$ for the [simple-root sum](../definitions/grh_simple_root_sum.md) and $`\Gamma(a)=\Gamma_{J_T}(a)`$.

**Claim 0 (congruence subgroups).** For $`a\in A^\times`$, $`\Gamma(a)`$ is a subgroup of $`G`$, and $`\Gamma(g)\le\Gamma(1)=G\cap\mathrm{GL}_I(R)`$. Moreover $`\Gamma(g)`$ is open in $`G`$.

*Proof.* If $`x,y\in\Gamma(a)`$, then $`xy`$ and $`(xy)^{-1}=y^{-1}x^{-1}`$ have entries in $`R`$, and $`a^{-1}(xy-1)=a^{-1}(x-1)y+a^{-1}(y-1)`$ has entries in $`R`$. Also $`a^{-1}(x^{-1}-1)=-x^{-1}\,a^{-1}(x-1)`$ has entries in $`R`$, and $`1\in\Gamma(a)`$. So $`\Gamma(a)`$ is a subgroup. For $`a=1`$ the condition that $`x-1`$ has entries in $`R`$ is automatic for $`x\in\mathrm{GL}_I(R)`$, so $`\Gamma(1)=G\cap\mathrm{GL}_I(R)\supseteq\Gamma(g)`$. For openness, note that for $`x\in G`$ the relation $`x^*J_Tx=J_T`$ with $`J_T`$ invertible gives $`x^{-1}=J_T^{-1}x^*J_T`$. The involution of $`A`$ is continuous (it is part of the [place structure](../definitions/grh_place_2.md) underlying the [integral place](../definitions/grh_integral_place.md)), and ring operations of $`A`$ are continuous. Hence each entry of $`x`$, of $`x^{-1}=J_T^{-1}x^*J_T`$ and of $`g^{-1}(x-1)`$ is a continuous function of $`x\in G`$. The set $`\Gamma(g)`$ is the intersection of the finitely many preimages of the open set $`R`$ under these functions, hence open in $`G`$. $`\square`$

**Claim 1 (additivity of $`\sigma`$ on $`\mathsf U`$).** For $`h,u\in\mathsf U`$, $`\sigma(hu)=\sigma(h)+\sigma(u)`$.

*Proof.* Fix $`0\le a<\varrho`$ and put $`p=f_a`$, $`q=f_{a+1}`$, so $`\ell(p)=a`$ and $`\ell(q)=a+1`$. Then $`(hu)_{pq}=\sum_{k\in I}h_{pk}u_{kq}`$. Split the sum according to the level of $`k`$. If $`\ell(k)\le a=\ell(p)`$, then $`h_{pk}=\delta_{pk}`$, so these terms contribute $`u_{pq}`$ (the term $`k=p`$, which has level $`a`$). If $`\ell(k)\ge a+1=\ell(q)`$, then $`u_{kq}=\delta_{kq}`$, so these terms contribute $`h_{pq}`$ (the term $`k=q`$, which has level $`a+1`$). Hence $`(hu)_{pq}=h_{pq}+u_{pq}`$, and summing over $`a`$ gives the claim (both sides are $`0`$ when $`\varrho=0`$). $`\square`$

**Claim 2 (the phase does not depend on the witness).** Let $`x\in G`$ and $`u\in\mathsf U`$ with $`u^{-1}x\in\Gamma(g)`$. Then $`\chi_g(x)=\psi\bigl(g^{-1}\sigma(u)\bigr)`$.

*Proof.* The set $`S_{g,x}`$ of the [Bessel phase](../definitions/grh_integral_place_phase.md) contains $`u`$, so it is nonempty and $`\chi_g(x)=\psi(g^{-1}\sigma(v))`$ for the chosen witness $`v=u_{g,x}\in S_{g,x}`$. Put $`w=v^{-1}u`$. Then $`w\in\mathsf U`$ since $`\mathsf U`$ is a subgroup, and $`w=(v^{-1}x)(u^{-1}x)^{-1}\in\Gamma(g)`$ by Claim 0. Thus $`w`$, $`w^{-1}`$ have entries in $`R`$ and $`g^{-1}(w-1)`$ has entries in $`R`$. By [the integrality of the normalized simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (applied with ambient ring $`A`$, subring $`Q=R`$ and unit $`g`$), $`g^{-1}\sigma(w)\in R`$. Requirement 2 of the [integral place](../definitions/grh_integral_place.md), applied to $`a=g^{-1}\sigma(w)\in R`$ with $`r=1\in R`$, gives $`\psi(g^{-1}\sigma(w))=1`$. By Claim 1, $`\sigma(u)=\sigma(vw)=\sigma(v)+\sigma(w)`$, so since $`\psi`$ is an additive character,

```math
\psi\bigl(g^{-1}\sigma(u)\bigr)=\psi\bigl(g^{-1}\sigma(v)\bigr)\,\psi\bigl(g^{-1}\sigma(w)\bigr)=\chi_g(x).\qquad\square
```

**Claim 3 (left translation law of the phase).** For $`u\in\mathsf U`$ and $`y\in G`$, $`\chi_g(uy)=\psi\bigl(g^{-1}\sigma(u)\bigr)\chi_g(y)`$.

*Proof.* Suppose first $`S_{g,y}\ne\varnothing`$, and let $`w\in S_{g,y}`$. Then $`uw\in\mathsf U`$ and $`(uw)^{-1}uy=w^{-1}y\in\Gamma(g)`$. By Claim 2 (twice) and Claim 1,

```math
\chi_g(uy)=\psi\bigl(g^{-1}\sigma(uw)\bigr)=\psi\bigl(g^{-1}\sigma(u)\bigr)\psi\bigl(g^{-1}\sigma(w)\bigr)=\psi\bigl(g^{-1}\sigma(u)\bigr)\chi_g(y).
```

Suppose now $`S_{g,y}=\varnothing`$, so $`\chi_g(y)=0`$. If some $`v\in S_{g,uy}`$ existed, then $`u^{-1}v\in\mathsf U`$ and $`(u^{-1}v)^{-1}y=v^{-1}uy\in\Gamma(g)`$, so $`u^{-1}v\in S_{g,y}`$, a contradiction. Hence $`S_{g,uy}=\varnothing`$ and $`\chi_g(uy)=0`$, which is the claim. $`\square`$

**Claim 4 (size and local constancy of the phase).** $`|\chi_g(y)|\le1`$ for every $`y\in G`$, and $`\chi_g`$ is continuous on $`G`$.

*Proof.* The value $`\chi_g(y)`$ is either $`0`$ or a value of $`\psi`$, and $`|\psi|=1`$ by the place structure. For $`k\in\Gamma(g)`$ and $`u\in\mathsf U`$, $`u^{-1}yk\in\Gamma(g)`$ if and only if $`u^{-1}y\in\Gamma(g)`$, since $`\Gamma(g)`$ is a subgroup; so $`S_{g,yk}=S_{g,y}`$. If this set is empty, both values are $`0`$. Otherwise pick $`u`$ in it; by Claim 2 both $`\chi_g(yk)`$ and $`\chi_g(y)`$ equal $`\psi(g^{-1}\sigma(u))`$. Thus $`\chi_g`$ is constant on each left coset $`y\Gamma(g)`$. This coset is the preimage of the open set $`\Gamma(g)`$ (Claim 0) under the continuous map $`x\mapsto y^{-1}x`$ of $`G`$ (matrix multiplication is polynomial in the entries), so it is an open neighbourhood of $`y`$. A locally constant function is continuous. $`\square`$

**Step 1 (measurability).** Each coordinate $`y\mapsto W_Z(y)_c=\chi_g(ya_c^{-1})`$ is continuous by Claim 4, right multiplication by $`a_c^{-1}`$ being continuous. So $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ is continuous, hence Borel measurable. A Borel measurable map into the finite-dimensional space $`\mathbb C^{\mathcal C_Z}`$ is strongly measurable. Indeed, let $`r_n\colon\mathbb R\to\mathbb R`$ send $`t`$ to $`2^{-n}\lfloor 2^nt\rfloor`$ if $`|t|\le n`$ and to $`0`$ otherwise. Applying $`r_n`$ to the real and imaginary parts of every coordinate gives a Borel map $`\rho_n`$ of $`\mathbb C^{\mathcal C_Z}`$ with finite image, and $`\rho_n(v)\to v`$ for every $`v`$. Then $`\rho_n\circ W_Z`$ are simple functions converging pointwise to $`W_Z`$.

**Step 2 (boundedness).** By Claim 4, for every $`y\in G`$,

```math
\|W_Z(y)\|^2=\sum_{c\in\mathcal C_Z}|\chi_g(ya_c^{-1})|^2\le|\mathcal C_Z|,
```

so $`\|W_Z(y)\|\le|\mathcal C_Z|^{1/2}`$, a constant independent of $`y`$. With Step 1, $`W_Z`$ is boundedly strongly measurable.

**Step 3 (the Bessel law).** Let $`u\in\mathsf U`$ and $`x\in G`$. For each $`c\in\mathcal C_Z`$, Claim 3 applied to $`y=xa_c^{-1}`$ gives

```math
W_Z(ux)_c=\chi_g\bigl(u\,xa_c^{-1}\bigr)=\psi\bigl(g^{-1}\sigma(u)\bigr)\chi_g\bigl(xa_c^{-1}\bigr)=\psi\bigl(g^{-1}\sigma(u)\bigr)W_Z(x)_c.
```

Hence $`W_Z(ux)=\psi(g^{-1}\sigma(u))\,W_Z(x)`$. With Steps 1 and 2, $`W_Z`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$.

**Step 4 (the cut condition).** Let $`x\in G`$ with $`W_Z(x)\ne0`$. Then some coordinate is nonzero: $`\chi_g(xa_c^{-1})\ne0`$ for some $`c\in\mathcal C_Z`$. By the definition of $`\chi_g`$, the set $`S_{g,xa_c^{-1}}`$ is nonempty, so there is $`v\in\mathsf U`$ with $`v^{-1}xa_c^{-1}\in\Gamma(g)`$. Put $`u=v^{-1}\in\mathsf U`$. Then

```math
ux=\bigl(v^{-1}xa_c^{-1}\bigr)\,a_c\in\Gamma(g)\,Z\subseteq\Gamma(1),
```

because $`\Gamma(g)\le\Gamma(1)`$ (Claim 0), $`a_c\in Z\le\Gamma(1)`$, and $`\Gamma(1)`$ is a subgroup. Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), it is in particular a [lattice level](../definitions/grh_is_lattice_level.md), whose box condition gives $`B_{\mathrm{box}}=\Gamma(1)`$. Hence $`ux\in B_{\mathrm{box}}`$.

Steps 3 and 4 together say that $`W_Z`$ is a cut Bessel function for $`F`$. $`\blacksquare`$

## Formalization

```lean
lemma isCut_besselVector : F.IsCut Z.besselVector :=
```
