---
type: lemma
title: "Points with equally valued adapted bases differ by the finite Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_gram_x_fin, grh_is_valuation_pair_ohat, grh_smith_normal_form, grh_exists_fixed_orthonormal_frame, grh_stably_unram_exists_is_unit_sub_star]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_stably_unram, grh_space_2, grh_grading_2, grh_bessel_fin, grh_graded_gram, grh_grade_of, grh_bessel_group, grh_is_profinite_ring, grh_is_tame_at_level]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Grading.IsAdaptedAt.exists_mem_besselFin"
  module: "New.Seesaw.EqualLinesOrbit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/EqualLinesOrbit.lean"
  lines: "84-106"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) that is [stably unramified](../definitions/grh_stably_unram.md). Let $`\iota`$ and $`X`$ be finite index sets, $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`\varepsilon`$ on $`\iota`$, with finite component of its point $`x_{V,f}`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$ and grading bijection $`e_Y\colon X\sqcup\{0,\dots,s-1\}\to\iota`$. Order the indices by $`\mathrm{ord}(e_Y(a))=4a+1`$ for $`0\le a< s`$ and $`\mathrm{ord}(e_Y(u))=2s`$ for $`u\in X`$.

For $`x`$ in the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`G_f(E,\iota)`$, $`b\in\mathrm{GL}_\iota(\mathbb A_{E,f})`$ and $`\beta\colon\{0,\dots,s-1\}\to\mathbb A_{E,f}^\times`$, say that $`(b,\beta)`$ is an adapted basis at $`x`$ if $`b_{ij}=0`$ whenever $`\mathrm{ord}(j)<\mathrm{ord}(i)`$, $`b^{-1}x_{V,f}\,x`$ lies in the integral general linear group $`\mathrm{GL}_\iota(\widehat{\mathcal O}_E)`$, and $`b_{e_Y(a),e_Y(a)}=\beta_a`$ for $`0\le a< s`$.

Let $`(b,\beta)`$ be an adapted basis at $`x`$ and $`(b',\beta')`$ an adapted basis at $`x'`$, and assume that

```math
\mathrm{ord}_w(\beta'_a)=\mathrm{ord}_w(\beta_a)
```

for every finite place $`w`$ and every $`a`$ with $`a\le s-1-a`$, where $`-\mathrm{ord}_w`$ is the logarithmic valuation at $`w`$. Then there is $`k`$ in the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0(E,\iota)`$ with

```math
x'\,k\,x^{-1}\in B_{Y,f},
```

the [finite Bessel subgroup](../definitions/grh_bessel_fin.md) of $`Y`$.

## Proof

Write $`A=\mathbb A_{E,f}`$ and $`\widehat{\mathcal O}=\widehat{\mathcal O}_E`$. Write $`M^*`$ for the conjugate transpose of a matrix over $`A`$ (CM conjugation at every finite place). Put $`e=e_Y`$, and let $`J_f`$ be the image of $`J`$ (the Gram matrix of $`V`$) under $`E\to A`$. Put $`x_f=x_{V,f}`$, $`g=x_fx`$ and $`g'=x_fx'`$, both in $`\mathrm{GL}_\iota(A)`$. Recall that $`x,x'\in G_f(E,\iota)`$ means $`x^*x=x'^*x'=I_\iota`$. Let

```math
\mathcal S=\{a\in\{0,\dots,s-1\}:a\le s-1-a\}=\{a:2a\le s-1\}.
```

Call an $`\iota\times\iota`$ matrix $`m`$ over $`A`$ *triangular* if $`m_{ij}=0`$ whenever $`\mathrm{ord}(j)<\mathrm{ord}(i)`$. By definition of an adapted basis, $`b`$ and $`b'`$ are triangular, $`u:=b^{-1}g`$ and $`u':=b'^{-1}g'`$ lie in $`\mathrm{GL}_\iota(\widehat{\mathcal O})`$ (they are invertible over $`A`$, and they and their inverses have all entries in $`\widehat{\mathcal O}`$), and $`b_{e(a)e(a)}=\beta_a`$, $`b'_{e(a)e(a)}=\beta'_a`$.

**Step 1 (triangular matrices).**

(T1) The identity is triangular, and triangular matrices are closed under sums and products. For products: a nonzero term $`m_{ip}m'_{pj}`$ of $`(mm')_{ij}`$ needs $`\mathrm{ord}(i)\le\mathrm{ord}(p)\le\mathrm{ord}(j)`$. If a triangular $`m`$ is invertible, then $`m^{-1}`$ is triangular. Indeed, by Cayley–Hamilton $`\sum_{r=0}^{|\iota|}c_rm^r=0`$ with $`c_0=\pm\det m\in A^\times`$. Hence $`m^{-1}=-c_0^{-1}\sum_{r\ge1}c_rm^{r-1}`$, a combination of powers of $`m`$. Right multiplication by a diagonal matrix scales columns, so it preserves triangularity.

(T2) Order facts. $`\mathrm{ord}(e(a))=4a+1`$ is odd and injective in $`a`$, and $`\mathrm{ord}(e(u))=2s`$ is even for $`u\in X`$. Hence $`\mathrm{ord}(p)=4a+1`$ holds only for $`p=e(a)`$. If $`c\in\mathcal S`$ then $`4c+1\le 2s-1<2s`$. So, for triangular $`m`$ and $`c\in\mathcal S`$, the column $`m_{\cdot,e(c)}`$ is supported on the rows $`e(c')`$ with $`c'\le c`$, and all of these have $`c'\in\mathcal S`$.

(T3) For triangular $`m,m'`$ and a string index $`a`$, we have $`(mm')_{e(a)e(a)}=m_{e(a)e(a)}m'_{e(a)e(a)}`$. A nonzero term needs $`4a+1\le\mathrm{ord}(p)\le4a+1`$, so $`p=e(a)`$ by (T2). Applied to $`b^{-1}b=I`$ (with $`b^{-1}`$ triangular by (T1)), this gives $`(b^{-1})_{e(a)e(a)}\beta_a=1`$, that is, $`(b^{-1})_{e(a)e(a)}=\beta_a^{-1}`$.

**Step 2 (normalizing $`b'`$).** Put $`\gamma_a=\beta_a`$ for $`a\in\mathcal S`$ and $`\gamma_a=\beta'_a`$ otherwise. Let $`d`$ be the diagonal matrix with $`d_{e(a)e(a)}=\beta_a'^{-1}\gamma_a`$ and $`d_{e(u)e(u)}=1`$ for $`u\in X`$. Each diagonal entry lies in $`\widehat{\mathcal O}^\times`$. This is clear when it equals $`1`$. For $`a\in\mathcal S`$, the entry is $`t=\beta_a'^{-1}\beta_a`$, and by hypothesis $`\mathrm{ord}_w(\beta_a)=\mathrm{ord}_w(\beta'_a)`$ for every finite place $`w`$. The logarithmic valuation is injective on nonzero values, so $`|\beta_{a,w}|_w=|\beta'_{a,w}|_w\neq0`$ and $`|t_w|_w=1`$ at every finite $`w`$. Hence $`t,t^{-1}\in\widehat{\mathcal O}`$. Thus $`d\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$.

Put $`b''=b'd`$. By (T1) it is triangular. Its string diagonal is $`b''_{e(a)e(a)}=\beta'_a\beta_a'^{-1}\gamma_a=\gamma_a`$. Moreover $`b''^{-1}g'=d^{-1}u'\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$. So $`(b'',\gamma)`$ is an adapted basis at $`x'`$. From now on we replace $`(b',\beta')`$ by $`(b'',\gamma)`$ and write $`u'=b'^{-1}g'`$ for the new $`b'`$. Thus

```math
\beta'_a=\beta_a\qquad(a\in\mathcal S).
```

**Step 3 (Gram entries on the first half of the string).** Let $`k_0=u^{-1}=g^{-1}b=x^{-1}x_f^{-1}b`$. Since $`x^*x=I`$, we have $`(x^{-1})^*x^{-1}=xx^*=I`$. By [the Gram identity for the finite point](grh_gram_x_fin.md), $`x_f^*J_fx_f=I`$, so $`(x_f^{-1})^*x_f^{-1}=J_f`$. Hence

```math
k_0^*k_0=b^*(x_f^{-1})^*(x^{-1})^*x^{-1}x_f^{-1}b=b^*J_fb .
```

Let $`i,j\in\mathcal S`$; then $`i+j\le s-1`$. By (T2), the columns $`b_{\cdot,e(i)}`$ and $`b_{\cdot,e(j)}`$ are supported on the rows $`e(c)`$ with $`c\le i`$ and $`e(c')`$ with $`c'\le j`$, respectively. So

```math
(b^*J_fb)_{e(i)e(j)}=\sum_{c\le i,\ c'\le j}\overline{b_{e(c)e(i)}}\,J_{e(c)e(c')}\,b_{e(c')e(j)} .
```

By the definition of the [graded Gram matrix](../definitions/grh_graded_gram.md) ($`J=J_{e,N}`$ is part of the grading), $`J_{e(c)e(c')}=0`$ unless $`c+c'=s-1`$. Since $`c+c'\le i+j\le s-1`$, a nonzero term needs $`c=i`$, $`c'=j`$ and $`i+j=s-1`$. If $`i+j=s-1`$, the sum is $`\bar\beta_iJ_{e(i)e(j)}\beta_j`$. If $`i+j< s-1`$, it is $`0=J_{e(i)e(j)}\bar\beta_i\beta_j`$. In both cases

```math
(k_0^*k_0)_{e(i)e(j)}=J_{e(i)e(j)}\,\bar\beta_i\beta_j\qquad(i,j\in\mathcal S).
```

The same computation for $`k_0'=u'^{-1}=g'^{-1}b'`$ gives $`(k_0'^*k_0')_{e(i)e(j)}=J_{e(i)e(j)}\bar\beta'_i\beta'_j`$. By Step 2 this equals $`J_{e(i)e(j)}\bar\beta_i\beta_j`$.

**Step 4 (integral Witt).** Let $`f\colon\mathcal S\to\iota`$, $`f(a)=e(a)`$, which is injective. Let $`P=(k_0)_{\cdot,f}`$ and $`P'=(k_0')_{\cdot,f}`$ be the $`\iota\times\mathcal S`$ matrices formed by the columns of $`k_0,k_0'`$ at $`f(\mathcal S)`$. Their entries lie in $`\widehat{\mathcal O}`$ because $`k_0,k_0'\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$. The $`\mathcal S\times\iota`$ matrix $`L=u_{f,\cdot}`$ (rows of $`u=k_0^{-1}`$ at $`f(\mathcal S)`$) has entries in $`\widehat{\mathcal O}`$ and satisfies $`LP=(uk_0)_{f,f}=I_{\mathcal S}`$, since $`f`$ is injective. Likewise $`L'=u'_{f,\cdot}`$ satisfies $`L'P'=I_{\mathcal S}`$. So $`P`$ and $`P'`$ are primitive over $`\widehat{\mathcal O}`$. By Step 3, $`P^*P=(k_0^*k_0)_{f,f}=(k_0'^*k_0')_{f,f}=P'^*P'`$. Since $`E`$ is stably unramified, Claim W below gives $`k\in K_0(E,\iota)`$ with

```math
kP=P'.
```

**Claim W (integral Witt for the frames $`P,P'`$).** Let $`P,P'`$ be $`\iota\times\mathcal S`$ matrices and $`L,L'`$ be $`\mathcal S\times\iota`$ matrices, all with entries in $`\widehat{\mathcal O}`$, such that $`LP=L'P'=I_{\mathcal S}`$ and $`P^*P=P'^*P'`$. Then there is $`k\in K_0(E,\iota)`$ with $`kP=P'`$.

*Proof of Claim W.* Write $`\mathcal M=\mathrm{M}_\iota(\widehat{\mathcal O})`$. CM conjugation permutes the finite places, $`w\mapsto\bar w`$, and maps $`\mathcal O_w`$ onto $`\mathcal O_{\bar w}`$. Hence the involution of $`A`$ preserves $`\widehat{\mathcal O}`$, and $`M\mapsto M^*`$ preserves matrices with entries in $`\widehat{\mathcal O}`$. For a finite place $`w`$ let $`\mathfrak p_w\subset\mathcal O_w`$ be the maximal ideal and $`\kappa_w=\mathcal O_w/\mathfrak p_w`$. Reduction $`\widehat{\mathcal O}\to\kappa_w`$, $`z\mapsto z_w\bmod\mathfrak p_w`$, is a ring homomorphism; we write $`\bar z^{(w)}`$ for it and apply it entrywise to matrices.

(W1) *Units.* An element $`z\in\widehat{\mathcal O}=\prod_w\mathcal O_w`$ is a unit of $`\widehat{\mathcal O}`$ if and only if $`\bar z^{(w)}\ne0`$ for every $`w`$. Indeed, $`z_w\notin\mathfrak p_w`$ means $`z_w\in\mathcal O_w^\times`$, and then the family $`(z_w^{-1})_w`$ is integral at every place, so it lies in $`\widehat{\mathcal O}`$. A matrix in $`\mathcal M`$ is invertible in $`\mathcal M`$ if and only if its determinant is a unit of $`\widehat{\mathcal O}`$ (adjugate formula). Such matrices are exactly the elements of $`\mathrm{GL}_\iota(\widehat{\mathcal O})`$.

(W2) *Unit completion.* For all $`\alpha,\xi,\eta\in\mathcal M`$ there is $`\Gamma\in\mathcal M`$ such that $`\alpha+(I-\alpha\xi)\Gamma(I-\eta\alpha)\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$. To prove this, note that $`\widehat{\mathcal O}\subseteq A`$ is a valuation pair by [the valuation-pair property of the integral finite adeles](grh_is_valuation_pair_ohat.md). So [the Smith normal form over a valuation pair](grh_smith_normal_form.md) gives $`U_1,U_2\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$ and $`\delta\colon\iota\to A`$ with $`\alpha=U_1DU_2`$, where $`D=\mathrm{diag}(\delta)`$. Since $`D=U_1^{-1}\alpha U_2^{-1}`$, every $`\delta_i`$ lies in $`\widehat{\mathcal O}`$. For $`i\in\iota`$ let $`\pi_i\in\widehat{\mathcal O}`$ have components $`\pi_{i,w}=1`$ if $`\delta_{i,w}\in\mathfrak p_w`$ and $`\pi_{i,w}=0`$ otherwise; it lies in $`\widehat{\mathcal O}`$ because all its components are $`0`$ or $`1`$. Put $`\Pi=\mathrm{diag}(\pi)`$ and $`\Gamma=U_1\Pi U_2\in\mathcal M`$. With $`\tilde\xi=U_2\xi U_1`$ and $`\tilde\eta=U_2\eta U_1`$ we have $`U_1^{-1}(I-\alpha\xi)U_1=I-D\tilde\xi`$ and $`U_2(I-\eta\alpha)U_2^{-1}=I-\tilde\eta D`$. Hence

```math
U_1^{-1}\bigl(\alpha+(I-\alpha\xi)\Gamma(I-\eta\alpha)\bigr)U_2^{-1}=D+(I-D\tilde\xi)\Pi(I-\tilde\eta D)=:Z .
```

Fix $`w`$ and reduce modulo $`\mathfrak p_w`$. For each $`i`$, either $`\bar\delta_i^{(w)}=0`$ and $`\bar\pi_i^{(w)}=1`$, or $`\bar\delta_i^{(w)}\ne0`$ and $`\bar\pi_i^{(w)}=0`$. So $`\bar D\bar\Pi=\bar\Pi\bar D=0`$ and $`\bar\Pi^2=\bar\Pi`$, and $`\bar D+\bar\Pi`$ is diagonal with nonzero entries (superscripts $`(w)`$ dropped). Expanding both sides and using these three relations gives

```math
\bar Z=\bar D+\bar\Pi-\bar\Pi\bar{\tilde\eta}\bar D-\bar D\bar{\tilde\xi}\bar\Pi+\bar D\bar{\tilde\xi}\bar\Pi\bar{\tilde\eta}\bar D=(I-\bar D\bar{\tilde\xi}\bar\Pi)(\bar D+\bar\Pi)(I-\bar\Pi\bar{\tilde\eta}\bar D).
```

Here $`(\bar D\bar{\tilde\xi}\bar\Pi)^2=\bar D\bar{\tilde\xi}(\bar\Pi\bar D)\bar{\tilde\xi}\bar\Pi=0`$ and likewise $`(\bar\Pi\bar{\tilde\eta}\bar D)^2=0`$. A matrix $`I-N`$ with $`N`$ nilpotent over a field has determinant $`1`$, so $`\overline{\det Z}^{(w)}=\det\bar Z=\prod_i(\bar\delta_i+\bar\pi_i)\ne0`$. This holds at every $`w`$, so $`\det Z\in\widehat{\mathcal O}^\times`$ by (W1). Thus $`Z\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$, and so is $`U_1ZU_2=\alpha+(I-\alpha\xi)\Gamma(I-\eta\alpha)`$.

(W3) *$`\widehat{\mathcal O}`$ is [profinite](../definitions/grh_is_profinite_ring.md).* The ring $`\widehat{\mathcal O}=\prod_w\mathcal O_w`$ with the product topology is compact (Tychonoff) and Hausdorff. Its open subgroups $`N\widehat{\mathcal O}`$ for integers $`N\ge1`$ form a basis of neighbourhoods of $`0`$. Indeed, $`N\widehat{\mathcal O}=\prod_{w\mid N}\mathfrak p_w^{v_w(N)}\times\prod_{w\nmid N}\mathcal O_w`$ is open, where $`v_w`$ is the normalized valuation of $`E_w`$. Conversely, a basic neighbourhood $`\prod_{w\in T}\mathfrak p_w^{r_w}\times\prod_{w\notin T}\mathcal O_w`$ with $`T`$ finite contains $`N\widehat{\mathcal O}`$ for $`N=\prod_{w\in T}\ell_w^{r_w}`$, where $`\ell_w`$ is the rational prime under $`w`$. Let $`(x_j)_{j\in\mathbb N}`$ be a sequence in $`\widehat{\mathcal O}`$ and $`\mathcal U`$ the fixed free ultrafilter. Since $`\widehat{\mathcal O}`$ is compact Hausdorff, the image ultrafilter of $`\mathcal U`$ under $`j\mapsto x_j`$ converges to exactly one $`\Lambda\in\widehat{\mathcal O}`$ (Bourbaki, *General Topology*, Ch. I, §9.1 for existence and §8.1 for uniqueness). By the neighbourhood basis, convergence to $`\Lambda`$ means that for every $`N\ge1`$ we have $`x_j-\Lambda\in N\widehat{\mathcal O}`$, i.e. $`(N\cdot1)\mid x_j-\Lambda`$, for $`\mathcal U`$-almost all $`j`$. This is the defining property, with exactly one $`\Lambda`$.

*Main argument.* Put

```math
\alpha=P'L+L'^*P^*(I-PL),\qquad\xi=L^*P'^*,\qquad\eta=PL',
```

all in $`\mathcal M`$. By (W2) choose $`\Gamma\in\mathcal M`$ with $`H:=\alpha+(I-\alpha\xi)\Gamma(I-\eta\alpha)\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$.

First, $`HP=P'`$. Using $`LP=I`$, $`\alpha P=P'+L'^*P^*(P-P)=P'`$. Using $`L'P'=I`$, $`(I-\eta\alpha)P=P-PL'P'=0`$. Hence $`HP=\alpha P=P'`$.

Second, $`H^*P'=P`$. We have $`\alpha^*=L^*P'^*+(I-L^*P^*)PL'`$, so, using $`L'P'=I`$ and $`P^*P=P'^*P'`$,

```math
\alpha^*P'=L^*P'^*P'+P-L^*P^*P=P .
```

Also $`(I-\alpha\xi)^*=I-P'L\alpha^*`$, so $`(I-\alpha\xi)^*P'=P'-P'LP=0`$. Since $`H^*=\alpha^*+(I-\eta\alpha)^*\Gamma^*(I-\alpha\xi)^*`$, we get $`H^*P'=\alpha^*P'=P`$. Consequently $`H^*HP=H^*P'=P`$.

Now apply [the fixed orthonormal frame lemma](grh_exists_fixed_orthonormal_frame.md) with $`O=\widehat{\mathcal O}`$ (involution: CM conjugation), $`\tau=\mathrm{id}`$, exponent $`1`$, and the Hermitian matrix $`H^*H`$. We check its hypotheses. $`\widehat{\mathcal O}`$ is profinite by (W3). The identity is [tame](../definitions/grh_is_tame_at_level.md) of order $`1`$ at level $`0`$: it fixes $`0`$; with $`e=1`$ the sum $`\sum_{i<1}\tau^i(1)-1=0`$ lies in $`0\cdot\widehat{\mathcal O}`$; $`\tau^1=\mathrm{id}`$; $`0<1`$; and the last condition is vacuous since no $`i`$ satisfies $`0< i<1`$. Since $`E`$ is stably unramified, [there](grh_stably_unram_exists_is_unit_sub_star.md) is $`y_0\in\mathcal O_E`$ with $`y_0-\bar y_0`$ a unit of $`\mathcal O_E`$. The diagonal map $`\mathcal O_E\to\widehat{\mathcal O}`$ is a ring homomorphism compatible with conjugation, so the image $`z_0`$ of $`y_0`$ has $`z_0-z_0^*`$ a unit of $`\widehat{\mathcal O}`$. Trivially $`\tau(z_0)=z_0`$ and $`\tau(a^*)=\tau(a)^*`$. Finally $`H^*H`$ is invertible (with inverse $`H^{-1}(H^{-1})^*`$), Hermitian, and fixed by $`\tau`$. The lemma gives $`T,W\in\mathcal M`$ with

```math
T=I+W(H^*H-I),\qquad T^*H^*HT=I .
```

Put $`k=HT\in\mathcal M`$. Then $`k^*k=I`$, so $`k`$ is invertible with $`k^{-1}=k^*\in\mathcal M`$. Thus $`k\in\mathrm{GL}_\iota(\widehat{\mathcal O})`$ and $`k^*k=I`$, i.e. $`k\in K_0(E,\iota)`$. Moreover $`TP=P+W(H^*HP-P)=P`$, so $`kP=HP=P'`$. This proves Claim W.

**Step 5 (membership in $`B_{Y,f}`$).** Since $`K_0(E,\iota)\subseteq G_f(E,\iota)`$ and $`G_f(E,\iota)`$ is a group, $`y:=x'kx^{-1}\in G_f(E,\iota)`$. Put $`M=x_fyx_f^{-1}=g'kg^{-1}`$. Since $`P=g^{-1}b_{\cdot,f}`$ and $`P'=g'^{-1}b'_{\cdot,f}`$, multiplying $`kP=P'`$ on the left by $`g'`$ gives $`Mb_{\cdot,f}=b'_{\cdot,f}`$, that is, the identity $`(*)`$:

```math
(Mb)_{i,e(c)}=b'_{i,e(c)}\qquad(i\in\iota,\ c\in\mathcal S).
```

Fix $`c\in\mathcal S`$ and $`i\in\iota`$. By (T1), $`b^{-1}`$ is triangular, so by (T2) the column $`(b^{-1})_{\cdot,e(c)}`$ is supported on the rows $`e(c')`$ with $`c'\le c`$, and these $`c'`$ lie in $`\mathcal S`$. Hence, by $`(*)`$,

```math
M_{i,e(c)}=\bigl((Mb)b^{-1}\bigr)_{i,e(c)}=\sum_{c'\le c}(Mb)_{i,e(c')}(b^{-1})_{e(c')e(c)}=\sum_{c'\le c}b'_{i,e(c')}(b^{-1})_{e(c')e(c)} .
```

Assume now $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(e(c))=s-1-2c`$.

- If $`i=e(u)`$ with $`u\in X`$, then $`\mathrm{ord}(i)=2s>4c'+1`$ for every $`c'\le c`$ (T2), so $`b'_{i,e(c')}=0`$ by triangularity. Hence $`M_{i,e(c)}=0=\delta_{i,e(c)}`$.
- If $`i=e(a)`$ is a string index, then $`s-1-2a\le s-1-2c`$ gives $`a\ge c`$. By triangularity, $`b'_{e(a),e(c')}=0`$ unless $`4a+1\le4c'+1`$, that is $`a\le c'`$. Together with $`c'\le c\le a`$ this leaves only $`a=c'=c`$. So for $`a>c`$ we get $`M_{i,e(c)}=0=\delta_{i,e(c)}`$. For $`a=c`$, using (T3) and Step 2, $`M_{e(c)e(c)}=b'_{e(c)e(c)}(b^{-1})_{e(c)e(c)}=\beta'_c\beta_c^{-1}=1`$.

Thus $`M_{ik}=\delta_{ik}`$ for every string index $`k=e(c)`$ with $`c\in\mathcal S`$ and every $`i`$ with $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$.

We now apply the explicit description of the [finite Bessel subgroup](../definitions/grh_bessel_fin.md). Write $`x_V`$ for the chosen adelic point of $`V`$ and $`x_{V,\infty}`$ for its infinite component. Membership of $`y`$ requires $`[x_V(1,y)x_V^{-1}]_{ik}=\delta_{ik}`$ whenever $`t(k)\le\mathrm{gr}_Y(k)`$ and $`\mathrm{gr}_Y(i)\le\mathrm{gr}_Y(k)`$. Here $`t(k)\le\mathrm{gr}_Y(k)`$ fails for $`k=e(u)`$, $`u\in X`$ (as $`t=1>0=\mathrm{gr}_Y`$). For $`k=e(c)`$ it means $`s-1-2c\ge0`$, that is $`c\in\mathcal S`$. Componentwise, the adelic matrix $`x_V(1,y)x_V^{-1}`$ has component $`x_{V,\infty}x_{V,\infty}^{-1}=I`$ at the infinite places and $`x_fyx_f^{-1}=M`$ at the finite adeles, because $`x_f`$ is the finite component of $`x_V`$. So its $`(i,k)`$ entry equals $`\delta_{ik}`$ exactly when $`M_{ik}=\delta_{ik}`$, and the previous paragraph gives this for all relevant $`(i,k)`$. Hence $`x'kx^{-1}=y\in B_{Y,f}`$ with $`k\in K_0(E,\iota)`$. $`\blacksquare`$

## Formalization

```lean
lemma Grading.IsAdaptedAt.exists_mem_besselFin {E X ι} [Field E] [CMType E] [Fintype ι] [Fintype X]
  {ε s N} {V : Space E ι ε} [StablyUnram E] {Y : Grading V N X s} {x x' b b' β β'} (h :
  Y.IsAdaptedAt x b β) (h' : Y.IsAdaptedAt x' b' β') (l : ∀ i w, i ≤ i.rev → ideleLogVal (β' i) w =
  ideleLogVal (β i) w) : ∃ k ∈ Kf E ι, x' * k * x⁻¹ ∈ Y.besselFin :=
```
