---
type: lemma
title: "A standard level has a gauge of every integral self-conjugate depth"
status: draft
source:
  kind: note
depends_on: [grh_one_le_gen_index, grh_gap_hermite, grh_apply_inr_of_mem_bessel_u, grh_lintegral_content_index_pow_le, grh_quadric_measure_cone_le]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_gauge, grh_size_2, grh_place_2, grh_gen_index_2, grh_is_adelic, grh_is_valuation_pair, grh_shape_n, grh_is_lattice_level, grh_ideal_zeta, grh_vecs_of_size, grh_quadric_measure, grh_close_pairs, grh_orthonormal_part, grh_volume_exponent, grh_bessel_u, grh_e_star]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.gauge"
  module: "New.Filling.StandardLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/StandardLevel.lean"
  lines: "148-198"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution $`a\mapsto\bar a`$ and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and modulus $`\mathrm{mod}_A`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md). Let $`\alpha\in A^\times`$ with $`\alpha\in R`$ and $`\bar\alpha=\alpha`$. Then there is a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$ whose [size](../definitions/grh_size_2.md) has the sets

```math
B_j=\{x\in A:\alpha^jx\in R\}\qquad(j\in\mathbb N)
```

and whose constant is $`\Lambda=2/\mathrm{mod}_A(\alpha)`$. The default depth is $`\alpha=1`$, which satisfies the hypotheses.

## Proof

Write $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), $`J=J_T`$, $`G=U(J)`$, $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$ and $`r=|I|`$. Write $`\mathrm{vol}`$ for the Haar measure of $`A`$ and its products, and $`\mathrm{mod}=\mathrm{mod}_A`$. Put

```math
B_j=\{x\in A:\alpha^jx\in R\}\quad(j\in\mathbb N),\qquad \Lambda=\frac{2}{\mathrm{mod}(\alpha)}\in[0,\infty].
```

We show that $`(B_j)_j`$ is a [size](../definitions/grh_size_2.md) for $`T`$ and that, together with $`\Lambda`$, it is a [gauge](../definitions/grh_gauge.md) for $`F`$. Since $`F`$ is a [level](../definitions/grh_level_2.md) for the parameter $`m+1`$, the integer called $`m`$ in the definition of a gauge is $`m+1`$ here. In particular the [volume exponent](../definitions/grh_volume_exponent.md) is $`s_F=\max\{0,|\iota|-(3n+1+(m+1))\}`$. The [standard level](../definitions/grh_is_std_level.md) hypothesis gives that $`F`$ is a [lattice level](../definitions/grh_is_lattice_level.md), that $`\zeta_R(m)^n\le1+2^{-n}`$, $`m<9n`$ and $`13n\le|\iota|`$.

**Step 0 (preliminaries).**

*Claim 0(a).* $`0<\mathrm{mod}(\alpha)\le1`$, $`2\le\Lambda<\infty`$, and $`\mathrm{mod}(\alpha^j)^{-1}\le\Lambda^j`$ for every $`j`$. More generally $`0<\mathrm{mod}(u)<\infty`$ for every $`u\in A^\times`$.

*Proof.* The modulus is a multiplicative monoid homomorphism into $`[0,\infty]`$ ([place structure](../definitions/grh_place_2.md)). Hence $`\mathrm{mod}(u)\mathrm{mod}(u^{-1})=\mathrm{mod}(1)=1`$, which forces $`0<\mathrm{mod}(u)<\infty`$ for $`u\in A^\times`$. The ring $`R`$ is [adelic](../definitions/grh_is_adelic.md) (part of the [integral place](../definitions/grh_integral_place.md) structure), and $`\alpha\in R\cap A^\times`$. So [the index of an integral unit is at least one](grh_one_le_gen_index.md): $`\mathrm{ind}_A(\alpha)\ge1`$ for the [generalised index](../definitions/grh_gen_index_2.md). By requirement 3 of an [integral place](../definitions/grh_integral_place.md), $`\mathrm{mod}(\alpha)=\max(\mathrm{ind}_A(\alpha),0)^{-1}\le1`$. Since $`0<\mathrm{mod}(\alpha)\le1`$, we get $`2\le\Lambda<\infty`$. Finally $`\mathrm{mod}(\alpha^j)^{-1}=\mathrm{mod}(\alpha)^{-j}\le(2/\mathrm{mod}(\alpha))^j=\Lambda^j`$. $`\square`$

*Claim 0(b).* For $`u\in A^\times`$, $`\mathrm{vol}\{x\in A:ux\in R\}=\mathrm{mod}(u)^{-1}`$. If $`S\subseteq A`$ is any set with $`ur\in S`$ for all $`r\in R`$, then $`\mathrm{mod}(u)\le\mathrm{vol}(S)`$ (outer measure).

*Proof.* Apply the place axiom on linear maps to the $`1\times1`$ matrix $`(u)`$, whose determinant $`u`$ is a unit. It says that $`x\mapsto ux`$ pushes $`\mathrm{vol}`$ forward to $`\mathrm{mod}(u)^{-1}\mathrm{vol}`$. Now $`R`$ is compact, hence closed and Borel, and $`\mathrm{vol}(R)=1`$ ([semilocal field](../definitions/grh_semilocal_field.md)). So $`\mathrm{vol}\{x:ux\in R\}=\mathrm{mod}(u)^{-1}\mathrm{vol}(R)=\mathrm{mod}(u)^{-1}`$. For the second part, $`uR=\{x:u^{-1}x\in R\}\subseteq S`$. So $`\mathrm{vol}(S)\ge\mathrm{mod}(u^{-1})^{-1}=\mathrm{mod}(u)`$ by the first part and Claim 0(a). $`\square`$

*Claim 0(c).* $`\zeta_R(m)\le2`$.

*Proof.* Suppose $`\zeta_R(m)>2`$. Since $`n\ge1`$ and $`\zeta_R(m)\ge1`$, we get $`\zeta_R(m)^n\ge\zeta_R(m)>2\ge1+2^{-n}`$, which contradicts the zeta inequality. $`\square`$

*Claim 0(d) (integrality).* By the lattice-level conditions:
- $`J\in\mathrm{GL}_I(R)`$, so $`J`$ and $`J^{-1}`$ have entries in $`R`$;
- the basis matrix $`B_F`$ has entries in $`R`$;
- $`g\in R`$ and $`\bar g=g`$;
- $`B_{\mathrm{box}}=\Gamma_J(1)=G\cap\mathrm{GL}_I(R)`$;
- the ball is $`\mathcal B=R^I`$;
- the positions are $`C_{\mathrm{pos}}=\{y^{-1}uyk:y\in G,\ u\in\mathsf U,\ k\in\Gamma_J(g)\}`$.

By requirement 1 of an [integral place](../definitions/grh_integral_place.md), $`\tau,\delta^{-1}\in R`$ and $`c(A)=1`$. Also, $`R`$ is stable under the involution. The [orthonormal part](../definitions/grh_orthonormal_part.md) $`\mathsf O`$ has entries that are $`0`$ or entries of $`B_F`$, so it has entries in $`R`$. Since $`\alpha\in R`$, we have $`\alpha^j\in R`$, so $`R\subseteq B_j`$ for all $`j`$. Finally, if $`v,w\in R^I`$, then $`\bar v\cdot(Jw)=\sum_{i,l}\bar v_iJ_{il}w_l\in R`$.

*Claim 0(e).* If $`j,e,K\in\mathbb N`$ satisfy $`je+1\le K`$, then $`\zeta_R(m)\mathrm{mod}(\alpha^j)^{-e}\le\Lambda^K`$.

*Proof.* By Claims 0(c) and 0(a), $`\zeta_R(m)\le2\le\Lambda`$ and $`\mathrm{mod}(\alpha^j)^{-e}\le\Lambda^{je}`$. So the product is at most $`\Lambda^{je+1}\le\Lambda^K`$, because $`\Lambda\ge1`$. $`\square`$

*Claim 0(f) (counting).* We have $`3n+1+(m+1)=3\varrho+m+5\le 3n+9n+1\le13n\le|\iota|`$, using $`m+1\le9n`$. Hence $`s_F=|\iota|-3\varrho-m-5`$. With $`d_0=s_F+m+5`$ this gives $`|\iota|=3\varrho+d_0`$.

**Step 1 (size axioms).** Let $`x\in B_i`$ and $`y\in B_j`$. Then $`\alpha^{i+j}xy=(\alpha^ix)(\alpha^jy)\in R`$. If $`f(a)\in B_i`$ for all $`a`$ in a finite set $`N`$, then $`\alpha^{i+1}\sum_af(a)=\sum_a\alpha\cdot\alpha^if(a)\in R`$ because $`\alpha\in R`$. This holds for every finite $`N`$, in particular for $`|N|\le r+1`$. Next, $`\alpha^i(-x)=-\alpha^ix`$, and $`\alpha^i\bar x=\overline{\alpha^ix}`$ because $`\bar\alpha=\alpha`$. Since $`R`$ is closed under negation and under the involution, and the involution is involutive, we get $`-x\in B_i\iff x\in B_i\iff\bar x\in B_i`$. Further, $`0\in B_i`$, and $`1\in B_i`$ because $`\alpha^i\in R`$. By Claim 0(d) the entries of $`J`$ and $`J^{-1}`$ lie in $`R\subseteq B_1`$. So $`(B_j)_j`$ is a size for $`T`$.

**Step 2 (elementary gauge axioms).**
- *Compactness.* $`B_j`$ is the preimage of the compact set $`R`$ under the homeomorphism $`x\mapsto\alpha^jx`$ of $`A`$, whose inverse is $`x\mapsto\alpha^{-j}x`$. So $`B_j`$ is compact.
- *Numbers.* $`2\le\Lambda`$ and $`\Lambda\ne\infty`$ by Claim 0(a); $`m+1\le9n`$ since $`m<9n`$; $`1\le c(A)=1`$.
- *Data of size 1.* By Claim 0(d), $`g\in R\subseteq B_1`$, $`B_F`$ has entries in $`R\subseteq B_1`$, and $`\tau\delta^{-1}\in R\subseteq B_1`$. Every $`x\in B_{\mathrm{box}}=\Gamma_J(1)`$ has $`M(x)`$ with entries in $`R\subseteq B_1`$. Finally $`\mathcal B=R^I\subseteq B_1^I`$ (the [vectors of size 1](../definitions/grh_vecs_of_size.md)).
- *Moduli.* Let $`u\in A^\times`$ with $`u\in B_j`$, that is, $`\alpha^ju\in R`$. Since $`\alpha^ju`$ is an integral unit, Claim 0(a) applied to it gives $`\mathrm{mod}(\alpha^j)\mathrm{mod}(u)=\mathrm{mod}(\alpha^ju)\le1`$. Hence $`\mathrm{mod}(u)\le\mathrm{mod}(\alpha^j)^{-1}\le\Lambda^j`$, where the division is legitimate because $`0<\mathrm{mod}(\alpha^j)<\infty`$.
- *Volumes.* By Claim 0(b), $`\mathrm{vol}(B_j)=\mathrm{mod}(\alpha^j)^{-1}\le\Lambda^j\le\Lambda^{j+1}`$.

**Step 3 (quadric axiom).** Let $`\sigma`$ be a finite set with $`m+1\le|\sigma|\le m+1+\varrho`$, and let $`j\in\mathbb N`$. Let $`H_\sigma`$ be the hyperbolic Gram matrix on $`K_\sigma=\sigma\sqcup\varnothing\sqcup\sigma`$. The set $`B_j^{\{0,1\}\sqcup K_\sigma}`$ is $`\{v:\alpha^jv_l\in R\text{ for all }l\}`$. Since $`\zeta_R(m)\le2`$ (Claim 0(c)) and $`m+1\le|\sigma|`$, [the quadric cone bound](grh_quadric_measure_cone_le.md) with $`\mu=m`$ and $`\beta=\alpha^j`$ gives

```math
\delta_{H_\sigma,0}\bigl(B_j^{\{0,1\}\sqcup K_\sigma}\bigr)\le\zeta_R(m)\mathrm{mod}(\alpha^j)^{-(2|\sigma|+1)}.
```

Here $`\delta_{H_\sigma,0}`$ is the [quadric measure](../definitions/grh_quadric_measure.md). Since $`|\sigma|\le m+1+\varrho\le(9n-1)+1+(n-1)<10n`$, we have $`j(2|\sigma|+1)+1\le 20nj+1\le99n(j+1)`$. Claim 0(e) bounds the right side by $`\Lambda^{99n(j+1)}`$.

**Step 4 (volume axiom).** Let $`x\in B_{\mathrm{box}}=\Gamma_J(1)`$ and let $`p\in C_{\mathrm{pos}}`$. Write $`p=y^{-1}uyk`$ with $`y\in G`$, $`u\in\mathsf U`$ (the [block unitriangular subgroup](../definitions/grh_bessel_u.md)) and $`k\in\Gamma_J(g)`$. Let $`v\in A^{\{0,\ldots,\varrho-1\}\times\iota}`$. By Claim 0(d), the [close pairs](../definitions/grh_close_pairs.md) are $`\mathcal B^{(2)}=\{(z_1,z_2):z_1\in R^I,\ g^{-1}(z_1-z_2)\in R^I\}`$, and

```math
W=\{w\in A^\iota:\ vw=0,\ (M(x^{-1})\mathsf Ow,\ M((xp)^{-1})\mathsf Ow)\in\mathcal B^{(2)}\}.
```

Put $`N=M(yx^{-1})\,\mathsf O\in A^{I\times\iota}`$. Write $`\mathrm{inl}(a)`$ for the first-block index $`a`$ of $`I`$ and $`e^*_a`$ for the [last-block index](../definitions/grh_e_star.md) $`a`$.

*(a) Clearing columns.* Let $`n_0=\{1,2,3\}\times\{0,\ldots,\varrho-1\}`$, so $`|n_0|=3\varrho`$. Let $`M'\in A^{n_0\times\iota}`$ have rows $`M'_{(1,a)}=v_{a}`$ (row $`a`$ of $`v`$), $`M'_{(2,a)}=N_{e^*_a}`$ (row $`e^*_a`$ of $`N`$), and $`M'_{(3,a)}=((M(u^{-1})-1)N)_{\mathrm{inl}(a)}`$. Let $`\kappa_0=\{0,\ldots,d_0-1\}`$. By Claim 0(f), $`|n_0|+|\kappa_0|=|\iota|`$, so there is a bijection $`\sigma\colon n_0\sqcup\kappa_0\to\iota`$; put $`\iota'=\sigma|_{n_0}`$.

*Claim 1.* There is $`V\in\mathrm{GL}_\iota(R)`$ with $`(M'V)_{c,\sigma(l)}=0`$ for all $`c\in n_0`$ and $`l\in\kappa_0`$.

*Proof.* The integral subring $`R`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md) in $`A`$ (semilocal field). Apply the [Hermite normal form](grh_gap_hermite.md) to the injection $`\iota'\colon n_0\to\iota`$ and to $`M'^{\mathsf T}\in A^{\iota\times n_0}`$. It gives $`U\in\mathrm{GL}_\iota(R)`$ and $`D`$ with $`M'^{\mathsf T}=U_{\iota'}D`$, where $`U_{\iota'}`$ consists of the columns of $`U`$ at $`\iota'(n_0)`$. Put $`V=(U^{-1})^{\mathsf T}\in\mathrm{GL}_\iota(R)`$. Then $`(M'V)^{\mathsf T}=U^{-1}M'^{\mathsf T}=(U^{-1}U_{\iota'})D`$. Now $`U^{-1}U_{\iota'}`$ consists of the columns of the identity at $`\iota'(n_0)`$, so its rows outside $`\iota'(n_0)`$ vanish. The indices $`\sigma(l)`$, $`l\in\kappa_0`$, lie outside $`\iota'(n_0)`$. $`\square`$

Let $`Y\in A^{\iota\times\kappa_0}`$ be the matrix of the columns $`\sigma(l)`$, $`l\in\kappa_0`$, of $`V`$. Then $`Y`$ has entries in $`R`$. By Claim 1, the three families of rows of $`M'`$ give

```math
vY=0,\qquad (NY)_{e^*_a,\cdot}=0,\qquad ((M(u^{-1})-1)NY)_{\mathrm{inl}(a),\cdot}=0\qquad(0\le a<\varrho).
```

*(b) Claim 2.* For every $`t\in R^{\kappa_0}`$, $`Yt\in W`$.

*Proof.* First, $`(M(u^{-1})-1)NY=0`$. The rows $`\mathrm{inl}(a)`$ vanish by (a). For a row $`\mathrm{inr}(i)`$, $`i`$ in the middle or last block: $`u^{-1}\in\mathsf U`$ because $`\mathsf U`$ is a subgroup. By [the lemma on rows of unitriangular elements](grh_apply_inr_of_mem_bessel_u.md), $`M(u^{-1})_{\mathrm{inr}(i),j}=\delta_{\mathrm{inr}(i),j}`$ for every $`j`$ not of the form $`e^*_a`$. So the row $`\mathrm{inr}(i)`$ of $`M(u^{-1})-1`$ is supported on the columns $`e^*_a`$, and

```math
((M(u^{-1})-1)NY)_{\mathrm{inr}(i),l}=\sum_a(M(u^{-1})-1)_{\mathrm{inr}(i),e^*_a}(NY)_{e^*_a,l}=0.
```

By the definition of $`N`$, this means $`M(u^{-1})M(y)M(x^{-1})\mathsf OY=M(y)M(x^{-1})\mathsf OY`$.

Now let $`t\in R^{\kappa_0}`$, $`w=Yt`$ and $`q=M(x^{-1})\mathsf OYt`$. Then $`vw=0`$. Since $`x\in\Gamma_J(1)\subseteq\mathrm{GL}_I(R)`$, $`M(x^{-1})=M(x)^{-1}`$ has entries in $`R`$. So does $`\mathsf OY`$, hence $`q\in R^I=\mathcal B`$. Next, $`(xp)^{-1}=k^{-1}y^{-1}u^{-1}yx^{-1}`$. By the identity just proved,

```math
M((xp)^{-1})\mathsf Ow=M(k^{-1})M(y^{-1})\,M(u^{-1})M(y)M(x^{-1})\mathsf OYt=M(k^{-1})q.
```

Then $`g^{-1}(q-M(k)^{-1}q)=M(k)^{-1}\cdot g^{-1}(M(k)-1)\cdot q`$. This lies in $`R^I`$, because $`M(k)^{-1}`$ has entries in $`R`$ ($`k\in\mathrm{GL}_I(R)`$), $`g^{-1}(M(k)-1)`$ has entries in $`R`$ ($`k\in\Gamma_J(g)`$), and $`q\in R^I`$. So $`(q,M(k^{-1})q)\in\mathcal B^{(2)}`$ and $`w\in W`$. $`\square`$

*(c) Claim 3 (content).* Let $`L`$ be finite, $`p\in A^L`$ and $`i\in L`$ with $`p_i\in A^\times`$. Then there are $`t\in A^\times`$ and $`\rho\in R^L`$ with $`\rho\cdot p=t`$ such that, for every $`c\in A`$: $`cp_l\in R`$ for all $`l`$ if and only if $`tc\in R`$.

*Proof.* Apply the [Hermite normal form](grh_gap_hermite.md) to the injection $`\{*\}\to L`$, $`*\mapsto i`$, and to the column $`p\in A^{L\times\{*\}}`$. It gives $`U\in\mathrm{GL}_L(R)`$ and $`D\in A`$ with $`p_l=U_{li}D`$ for all $`l`$ and $`\sum_l(U^{-1})_{il}p_l=D`$. Since $`p_i=U_{ii}D`$ is a unit in the commutative ring $`A`$, $`D`$ is a unit. Put $`t=D`$ and $`\rho_l=(U^{-1})_{il}\in R`$. If all $`cp_l\in R`$, then $`tc=\sum_l\rho_l(cp_l)\in R`$. Conversely, if $`tc\in R`$, then $`cp_l=U_{li}(tc)\in R`$. $`\square`$

*(d) The majorant.* For $`L`$ finite, $`i\in L`$ and $`p\in A^L`$, let $`\mathrm{ci}_i(p)=\mathrm{vol}\{c:cp_l\in R\ \forall l\}`$ if $`p_i\in A^\times`$ and $`\mathrm{ci}_i(p)=\infty`$ otherwise. Define

```math
\phi(u)=\mathrm{ci}_0\bigl(Y^*u\bigr)\qquad(u\in A^\iota),\qquad\text{so } (Y^*u)_l=\sum_i\overline{Y_{il}}\,u_i .
```

*Claim 4.* $`\phi`$ is measurable.

*Proof.* The map $`u\mapsto Y^*u`$ is continuous. The set $`C=\{(p,c)\in A^{\kappa_0}\times A:cp_l\in R\ \forall l\}`$ is closed, because $`R`$ is closed and multiplication is continuous. Haar measure on the locally compact Polish group $`A`$ is $`\sigma`$-finite. Hence $`p\mapsto\mathrm{vol}(C_p)`$ is Borel measurable, by the measurability of section measures in Tonelli's theorem (Folland, *Real Analysis*, Thm. 2.36). The set $`A^\times`$ is Borel. Indeed, it is the image of the closed set $`\{(a,b):ab=1\}\subseteq A\times A`$ under the first projection, which is injective on that set, so the Lusin–Souslin theorem applies (Kechris, *Classical Descriptive Set Theory*, Thm. 15.1). Therefore $`\mathrm{ci}_0(p)=\mathbf 1_{A^\times}(p_0)\mathrm{vol}(C_p)+\infty\cdot\mathbf 1_{A\setminus A^\times}(p_0)`$ is measurable in $`p`$, and so is $`\phi`$. $`\square`$

Fix $`u\in A^\iota`$ and put $`p=Y^*u\in A^{\kappa_0}`$. If $`p_0\notin A^\times`$, then $`\phi(u)=\infty`$ and both bounds (e), (f) below are trivial. So assume that $`p_0\in A^\times`$, and take $`t,\rho`$ as in Claim 3 (with $`L=\kappa_0`$, $`i=0`$). Then

```math
\phi(u)=\mathrm{vol}\{c:tc\in R\}=\mathrm{mod}(t)^{-1}
```

by Claim 0(b).

*(e) Inverse volume bound.* Let $`S=\{\bar u\cdot w:w\in W\}`$. For $`r_0\in R`$, let $`\bar\rho`$ be the entrywise conjugate of $`\rho`$ and put $`w=Y(r_0\bar\rho)`$. Then $`w\in W`$ by Claim 2, since $`r_0\bar\rho\in R^{\kappa_0}`$ ($`R`$ is stable under the involution). Moreover

```math
\bar u\cdot w=r_0\sum_l\bar\rho_l\sum_iY_{il}\bar u_i=r_0\sum_l\bar\rho_l\,\overline{p_l}=r_0\,\overline{\rho\cdot p}=\bar t\,r_0 .
```

So $`\bar tR\subseteq S`$, and Claim 0(b) gives $`\mathrm{mod}(t)=\mathrm{mod}(\bar t)\le\mathrm{vol}(S)`$. Therefore $`\mathrm{vol}(S)^{-1}\le\mathrm{mod}(t)^{-1}=\phi(u)`$.

*(f) Bound on $`E_u`$.* Let $`c\in E_u`$ and $`l\in\kappa_0`$. Take $`w=Ye_l`$, where $`e_l\in R^{\kappa_0}`$ is the coordinate vector; $`w\in W`$ by Claim 2. Membership of $`c`$ in $`E_u`$ gives $`(z_1,z_2),(z_1',z_2')\in\mathcal B^{(2)}`$ with $`\overline{cu}\cdot w=g^{-1}(\bar z_1\cdot Jz_1'-\bar z_2\cdot Jz_2')`$. Write $`b=g^{-1}(z_1-z_2)`$ and $`b'=g^{-1}(z_1'-z_2')`$; then $`z_1,z_1',b,b'\in R^I`$, $`z_2=z_1-gb`$ and $`z_2'=z_1'-gb'`$. Using $`\bar g=g`$,

```math
\bar z_2\cdot Jz_2'=\bar z_1\cdot Jz_1'-g\bigl(\bar z_1\cdot Jb'+\bar b\cdot Jz_1'-g\,\bar b\cdot Jb'\bigr),
```

so

```math
\overline{cu}\cdot w=\bar z_1\cdot Jb'+\bar b\cdot Jz_1'-g\,\bar b\cdot Jb'\in R
```

by Claim 0(d) ($`g\in R`$). On the other hand, $`\overline{cu}\cdot w=\bar c\sum_i\bar u_iY_{il}=\bar c\,\overline{p_l}`$. Hence $`\overline{cp_l}\in R`$, and so $`cp_l\in R`$. Thus $`E_u\subseteq\{c:cp_l\in R\ \forall l\}`$, and $`\mathrm{vol}(E_u)\le\phi(u)`$.

*(g) The integral bound.* Let $`j\in\mathbb N`$. Then $`B_j^\iota=\{w:\alpha^jw_l\in R\ \forall l\}`$. For $`w\in A^\iota`$ and $`l\in\kappa_0`$, $`(Y^*w)_l=(V^*w)_{\sigma(l)}`$. Apply [the content-index integral bound](grh_lintegral_content_index_pow_le.md) with $`\mu=m`$, the bijection $`\sigma\colon n_0\sqcup\kappa_0\to\iota`$, $`i=0`$, $`V\in\mathrm{GL}_\iota(R)`$ and $`\beta=\alpha^j`$. Take $`s=s_F`$, $`k=m+5`$ and $`d=3\varrho+m+5`$. Its hypotheses hold: $`\zeta_R(m)\le2`$ (Claim 0(c)), $`|n_0|+k=d`$, $`|\kappa_0|=d_0=s_F+k`$, and $`m\le k`$. It gives

```math
\int_{B_j^\iota}\phi(u)^{s_F}\,du\le\zeta_R(m)\mathrm{mod}(\alpha^j)^{-d}.
```

Since $`d=3\varrho+m+5\le3n+9n+1\le13n`$, we have $`jd+1\le99n(j+1)`$. Claim 0(e) bounds the right side by $`\Lambda^{99n(j+1)}`$.

Thus for every $`x\in B_{\mathrm{box}}`$, $`p\in C_{\mathrm{pos}}`$ and $`v`$, the measurable $`\phi`$ satisfies all three requirements of the volume axiom.

**Conclusion.** Steps 1 to 4 verify every condition in the definition of a gauge for $`F`$, for the size $`(B_j)_{j\in\mathbb N}`$ and the constant $`\Lambda=2/\mathrm{mod}_A(\alpha)`$. This is the claimed gauge $`\Gamma`$. For $`\alpha=1`$, the hypotheses $`1\in R`$ and $`\bar1=1`$ hold trivially. $`\blacksquare`$

## Formalization

```lean
@[simp] noncomputable def gauge (α : Aˣ := 1) (hα : α.1 ∈ R := by simp)
    (sα : star α.1 = α := by simp [*] <;> ring) : Gauge F :=
```
