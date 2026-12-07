---
type: lemma
title: "Lower bound for the top class size and upper bound for the open-cell masses of a near element"
status: draft
source:
  kind: note
depends_on: [grh_norm_frame_products_le, grh_map_term_disc_eq_norm, grh_gram_disc_real_real_frame_gram_rat_to_inf, grh_bessel_degree_pos, grh_open_cell_const_pos]
uses_definitions: [grh_cm_type_2, grh_filling_2, grh_filling_g_2, grh_filling_is_admissible, grh_filling_is_near, grh_term_disc_norm, grh_class_size, grh_shape_k, grh_rat_to_inf, grh_bessel_system, grh_box_size, grh_unip_covolume, grh_gram_disc_real, grh_real_frame_gram, grh_open_cell_const, grh_shape_n, grh_term_disc, grh_frame_products, grh_frame_scale_sq, grh_filling_kappa, grh_frame_scale_prod, grh_count_weight, grh_main_energy, grh_bessel_energy, grh_column_dim, grh_bessel_coord, grh_bessel_degree, grh_reduced_image, grh_filling_classes, grh_tail_scale, grh_filling_g, grh_packet_const, grh_siegel_const, grh_volud4]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Filling.IsNear.le_classSize_and_cellMass_le"
  module: "New.Filling.SchurTest"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/SchurTest.lean"
  lines: "72-99"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, and let $`S`$ be [filling data](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, with prime $`N`$. Assume that $`S`$ is [admissible](../definitions/grh_filling_is_admissible.md), with scale $`b`$, and let $`\gamma\in G_S(E)`$ (the [unitary group of the filling form](../definitions/grh_filling_g_2.md)) be [near](../definitions/grh_filling_is_near.md) for $`S`$ with

```math
x=\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v\ \ge\ 1,
```

the [product of the archimedean absolute values of the term discriminant](../definitions/grh_term_disc_norm.md). Write $`\mathrm{size}_{\varrho+1}`$ for the [class size](../definitions/grh_class_size.md) at the top level, $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)) and $`f=\#\mathrm{Inf}(E)`$ (number of infinite places). Then

```math
\bigl(b^{k^3f}\bigr)^{-1}\le\mathrm{size}_{\varrho+1}(x)
\qquad\text{and}\qquad
\prod_{v\mid\infty}\mathrm{cm}_v\le\Bigl(\frac{d_{\mathrm{unip}}(S)\,\mathrm{size}_{\varrho+1}(x)}{2}\Bigr)^{2},
```

where $`d_{\mathrm{unip}}(S)`$ is the [unipotent covolume](../definitions/grh_unip_covolume.md) and, for each infinite place $`v`$, the open-cell mass $`\mathrm{cm}_v`$ is defined as follows. Let $`y=(\gamma_\infty)_v`$ be the $`v`$-component of the [infinite-place image](../definitions/grh_rat_to_inf.md) of $`\gamma`$, let $`\delta_v`$ be the degree and $`I_v`$ the index set of the local [Bessel system](../definitions/grh_bessel_system.md) of $`S`$ at $`v`$, let $`\rho=b^{2n^2}`$ be the [box size](../definitions/grh_box_size.md) with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)), and let $`\mathfrak d=\mathfrak d_1(Z_{\mathfrak s}(y))`$ be the [real Gram discriminant](../definitions/grh_gram_disc_real.md) of the [frame Gram matrix](../definitions/grh_real_frame_gram.md) of $`y`$. Then

```math
\mathrm{cm}_v=\Bigl(\frac{\rho^{9n}}{\mathfrak d}\Bigr)^{10^5n^4}\cdot\frac{|I_v|^2}{\delta_v\,c_{G,\mathfrak s}\,(\mathfrak d/2)^{k-1}},
```

with $`c_{G,\mathfrak s}`$ the [open-cell constant](../definitions/grh_open_cell_const.md), the power $`(\mathfrak d/2)^{k-1}`$ having natural exponent $`k-1`$ (truncated), and division by zero read as zero.

## Proof

Unfold the [class size](../definitions/grh_class_size.md) at the top level, bound $`x`$ from above for the first claim, and for the second claim compare the product of the open-cell masses with the right side through the packet-constant condition of admissibility, reducing everything to an inequality between powers of $`b`$.

**Step 0 (notation and standing facts).** Write $`k=|\kappa|`$, $`f=\#\mathrm{Inf}(E)`$, $`n=\varrho+1`$, $`M=10^5n^4`$, $`g`$ for the [product of the level primes](../definitions/grh_filling_g.md), $`\tau=b^{kf/4}`$ for the [tail scale](../definitions/grh_tail_scale.md), $`|\overline{\mathsf S}|`$ for the order of the [reduced image](../definitions/grh_reduced_image.md) of the Bessel subgroup, $`C=|\mathcal C_S|`$ for the number of [classes](../definitions/grh_filling_classes.md), $`|I_S|=\prod_v|I_v|`$ for the number of [Bessel coordinate tuples](../definitions/grh_bessel_coord.md), $`\delta=\prod_v\delta_v`$ for the [Bessel degree](../definitions/grh_bessel_degree.md), $`c_G=c_{G,\mathfrak s}`$, $`V=\mathrm{vol}_{\widehat{\mathcal O}}(E)=2^{r_2}/\sqrt{|D_E|}`$ (the [volume constant](../definitions/grh_volud4.md)), $`\nu=d_{\mathrm{unip}}(S)`$, and $`\Lambda=\Lambda^{\mathrm{fr}}_S`$ for the [frame scale product](../definitions/grh_frame_scale_prod.md). For an infinite place $`v`$ and $`a\in\{0,\ldots,\varrho\}`$ let $`s_{v,a}=\kappa_v^{2(\varrho-a)}/N`$ be the [squared frame scale](../definitions/grh_frame_scale_sq.md), with $`\kappa_v`$ the [scalar at infinity](../definitions/grh_filling_kappa.md), and put $`P_v=\prod_{a=0}^{\varrho}s_{v,a}`$ and $`P=\prod_vP_v`$. Finally let $`t_v=|\Phi_v(\mathfrak d_S(\gamma))|`$, so that $`x=\prod_vt_v`$ by the definition of the [term discriminant norm](../definitions/grh_term_disc_norm.md).

We use the following facts.

- From the [filling data](../definitions/grh_filling_2.md): $`\varrho\ge10^5`$, so $`n>10^5`$; $`1000(2\varrho+2)^9\le k`$, that is $`k\ge 512000\,n^9`$; $`b\ge1000`$; $`(200fk\mathrm{rd}(E))^{1000}\le b`$, with $`\mathrm{rd}(E)=|D_E|^{1/[E:\mathbb Q]}>0`$ the root discriminant; $`g\le b^{23}`$; $`N\ge5`$ is prime. Also $`g\ge1`$ (a product of two primes), $`f\ge1`$ (a number field has an infinite place), and $`k\ge1`$ (as $`k_0\in\kappa`$).
- From [admissibility](../definitions/grh_filling_is_admissible.md): condition 4, $`|\kappa_v|\ge1`$ for every $`v`$; condition 6, $`N\le b^{60n}`$; condition 8, $`\tau^{44}d_1\le d_{\mathrm{main}}`$; condition 13, the packet-constant inequality

  $`\displaystyle a_*\le\frac{(1+b^{-9})\,d_{\mathrm{main}}\,\delta\,c_G^f}{V^n}\Bigl(\frac{\nu\Lambda}{|I_S|}\Bigr)^2 .`$

- Positivity. Each $`I_v`$ is a nonempty finite set (part of a [Bessel system](../definitions/grh_bessel_system.md)), so $`|I_S|\ge1`$. The group $`\overline{\mathsf S}`$ is a subgroup of a finite group, so $`|\overline{\mathsf S}|\ge1`$, and the double coset set is finite and nonempty, so $`C\ge1`$. We have $`\delta>0`$ by [positivity of the Bessel degree](grh_bessel_degree_pos.md), $`c_G>0`$ by [positivity of the open-cell constant](grh_open_cell_const_pos.md), and $`s_{v,a}>0`$ since $`\kappa_v\ne0`$ and $`N>0`$; hence $`P_v,P,\Lambda>0`$. The [Bessel energy](../definitions/grh_bessel_energy.md) is $`d_1=|\overline{\mathsf S}|\dim_{\mathrm{col}}S=|\overline{\mathsf S}|\,C\,|I_S|\ge0`$ (the [column dimension](../definitions/grh_column_dim.md) is $`C|I_S|`$), so condition 8 gives $`d_{\mathrm{main}}\ge0`$.
- Field facts. $`E`$ is a CM field, hence totally complex: $`r_1=0`$, $`r_2=f`$ and $`[E:\mathbb Q]=2f`$. So $`|D_E|=\mathrm{rd}(E)^{2f}`$, $`\sqrt{\sqrt{|D_E|}}=\mathrm{rd}(E)^{f/2}`$ and $`V=2^f\mathrm{rd}(E)^{-f}>0`$. Also, for a CM field every complex embedding intertwines the CM involution with complex conjugation: $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$ for all $`a\in E`$.
- Since $`b\ge1`$, the map $`e\mapsto b^e`$ is nondecreasing on $`\mathbb R`$, and $`\tau^m=b^{mkf/4}`$ for $`m\in\mathbb N`$.

**Step 1 (the top class size).** Let $`a=\mathrm{size}_{\varrho+1}(x)`$. At level $`j=\varrho+1`$ we have $`\varrho< j`$ and $`\min(\varrho,j)=\varrho`$. With the [counting weight](../definitions/grh_count_weight.md) $`M_0=|\overline{\mathsf S}|C/N^{kf}>0`$, this gives

```math
a=\tau^2\sqrt R,\qquad R=\frac{d_{\mathrm{main}}}{M_0\,g^{2\varrho kf}\,x^{k+1}}=\frac{d_{\mathrm{main}}\,N^{kf}}{|\overline{\mathsf S}|\,C\,g^{2\varrho kf}\,x^{k+1}}\ge0,
```

using $`x\ge1>0`$ and $`d_{\mathrm{main}}\ge0`$. Hence $`a\ge0`$ and $`a^2=\tau^4R`$.

**Step 2 (bound for $`t_v`$ and $`x`$).** Fix $`v`$ and write $`D_l`$ for the determinant of the upper-left $`l\times l`$ block of the [frame product matrix](../definitions/grh_frame_products.md) $`Z(\gamma)`$. By the definition of the [term discriminant](../definitions/grh_term_disc.md), $`\mathfrak d_S(\gamma)=D_n\overline{D_n}-N^2D_\varrho\overline{D_\varrho}`$. Applying $`\Phi_v`$ and using $`\Phi_v(\bar a)=\overline{\Phi_v(a)}`$ gives

```math
\Phi_v(\mathfrak d_S(\gamma))=|\Phi_v(D_n)|^2-N^2|\Phi_v(D_\varrho)|^2 .
```

By [the reality of the term discriminant at infinite places](grh_map_term_disc_eq_norm.md), the left side equals $`t_v`$. Therefore $`t_v\le|\Phi_v(D_n)|^2\le b^{11n^3}`$, the last step by Claim 2.1 below with $`l=n`$. Taking the product over the $`f`$ places, $`x\le b^{11n^3f}`$.

*Claim 2.1 (leading minors of a near element).* For every infinite place $`v`$ and every $`l\in\{0,1,\ldots,n\}`$, $`|\Phi_v(D_l)|^2\le b^{11n^3}`$.

*Proof of Claim 2.1.* Since $`S`$ is admissible and $`\gamma`$ is near, [the archimedean bound for frame products of near elements](grh_norm_frame_products_le.md) gives $`|\Phi_v(Z(\gamma)_{ij})|\le b^{5n^2}`$ for all $`i,j\in\{0,\ldots,\varrho\}`$. Since $`\Phi_v`$ is a ring homomorphism, $`\Phi_v(D_l)`$ is the determinant of the $`l\times l`$ complex matrix $`(\Phi_v(Z(\gamma)_{ij}))_{i,j< l}`$. By the Leibniz expansion this determinant is a signed sum of $`l!`$ products of $`l`$ entries, each product of absolute value at most $`(b^{5n^2})^l`$. Hence, using $`l!\le l^l`$ (each of the $`l`$ factors of $`l!`$ is at most $`l`$; for $`l=0`$ both sides are $`1`$),

```math
|\Phi_v(D_l)|\le l!\,b^{5n^2l}\le l^l\,b^{5n^2l}\le b^{l}\,b^{5n^2l}\le b^{n}\,b^{5n^3},
```

where the third step uses $`l\le n\le b`$ (the [filling data](../definitions/grh_filling_2.md) give $`\varrho+1\le b`$), and the last uses $`l\le n`$ and $`b\ge1`$. Squaring, $`|\Phi_v(D_l)|^2\le b^{2n+10n^3}\le b^{11n^3}`$, since $`2n\le n^3`$ (as $`n\ge2`$) and $`b\ge1`$. This proves the claim. Moreover $`t_v>0`$ for every $`v`$: otherwise $`x=0`$, contradicting $`x\ge1`$.

**Step 3 (first claim).** Condition 8 and $`d_1=|\overline{\mathsf S}|C|I_S|`$ give

```math
R\ge\frac{\tau^{44}\,|I_S|\,N^{kf}}{g^{2\varrho kf}\,x^{k+1}}\ge\frac{\tau^{44}}{b^{46\varrho kf}\,b^{11n^3f(k+1)}},
```

using $`|I_S|\ge1`$, $`N^{kf}\ge1`$, $`0< g\le b^{23}`$ and $`0< x\le b^{11n^3f}`$ (Step 2). Taking square roots and multiplying by $`\tau^2`$,

```math
a\ge\tau^{24}\,b^{-23\varrho kf-\frac{11}{2}n^3(k+1)f}=b^{\left(6k-23\varrho k-\frac{11}{2}n^3(k+1)\right)f}.
```

Since $`k\ge512000\,n^9`$, we have $`\varrho< n^3\le k`$ and $`k\ge34`$. Hence $`23\varrho k+\frac{11}{2}n^3(k+1)\le23k^2+\frac{11}{2}\cdot2k^2=34k^2\le k^3`$, and the exponent is at least $`-k^3f`$. So $`a\ge b^{-k^3f}=(b^{k^3f})^{-1}`$, which is the first claim.

**Step 4 (the open-cell masses).** Let $`\mathfrak d_v=\mathfrak d_1(Z_{\mathfrak s}((\gamma_\infty)_v))`$. By [the formula for the real Gram discriminant of the archimedean image](grh_gram_disc_real_real_frame_gram_rat_to_inf.md), $`\mathfrak d_v=P_v^2\,t_v`$, and this is $`>0`$ by Step 2. So no division by zero occurs in $`\mathrm{cm}_v`$, and with $`\rho=b^{2n^2}`$,

```math
\mathrm{cm}_v=\rho^{9nM}\,\mathfrak d_v^{-M}\cdot\frac{|I_v|^2\,2^{k-1}}{\delta_v\,c_G\,\mathfrak d_v^{k-1}} .
```

Since $`\prod_v\mathfrak d_v=P^2x`$, $`\prod_v|I_v|^2=|I_S|^2`$ and $`\prod_v\delta_v=\delta`$, we get

```math
\prod_v\mathrm{cm}_v=\frac{|I_S|^2}{\delta\,c_G^f}\,X,\qquad X=\rho^{9nMf}\,2^{(k-1)f}\,(P^2x)^{-(M+k-1)} .
```

**Step 5 (reduction through the packet constant).** Put

```math
Q=\frac{\tau^4N^{kf}}{4\,|\overline{\mathsf S}|\,C\,g^{2\varrho kf}\,x^{k+1}}>0 .
```

By Step 1, $`(\nu a/2)^2=\nu^2\tau^4R/4=d_{\mathrm{main}}\,\nu^2\,Q`$. Multiply condition 13 by the positive number $`QV^n|I_S|^2/((1+b^{-9})\,\delta\,c_G^f\,\Lambda^2)`$. This gives

```math
\Bigl(\frac{\nu a}{2}\Bigr)^2=d_{\mathrm{main}}\,\nu^2\,Q\ \ge\ \frac{|I_S|^2}{\delta\,c_G^f}\,Y,\qquad Y=\frac{a_*\,Q\,V^n}{(1+b^{-9})\,\Lambda^2}.
```

By Step 4 and $`|I_S|^2/(\delta c_G^f)\ge0`$, the second claim follows once we show $`X\le Y`$.

**Step 6 (simplifying $`Y`$).** By definition of the [packet constant](../definitions/grh_packet_const.md), $`a_*=|\overline{\mathsf S}|\,g^{f\varrho(2k+2\varrho+1)}\,C\,c_*`$. The [Siegel factor](../definitions/grh_siegel_const.md) satisfies $`c_*N^{kf}=(\pi^k/(k-1)!)^f\sqrt{\sqrt{|D_E|}}\,V^k`$. Cancelling $`|\overline{\mathsf S}|C`$ and using $`f\varrho(2k+2\varrho+1)-2\varrho kf=f\varrho(2\varrho+1)`$, we get

```math
Y=\frac{g^{f\varrho(2\varrho+1)}\,\pi^{kf}\,\sqrt{\sqrt{|D_E|}}\,V^{n+k}\,\tau^4}{4(1+b^{-9})\,((k-1)!)^f\,x^{k+1}\,\Lambda^2}
=\frac{g^{f\varrho(2\varrho+1)}\,\pi^{kf}\,2^{f(n+k)}\,\tau^4}{4(1+b^{-9})\,((k-1)!)^f\,\mathrm{rd}(E)^{f(k+\varrho+1/2)}\,x^{k+1}\,\Lambda^2}.
```

The second form uses the field facts of Step 0: $`\mathrm{rd}(E)^{f/2}\mathrm{rd}(E)^{-f(n+k)}=\mathrm{rd}(E)^{-f(k+\varrho+1/2)}`$. All factors are positive, so $`X\le Y`$ is equivalent to

```math
4(1+b^{-9})\cdot\rho^{9nMf}\cdot2^{(k-1)f}\cdot x^{k+1}(P^2x)^{-(M+k-1)}\Lambda^2\cdot((k-1)!)^f\mathrm{rd}(E)^{f(k+\varrho+1/2)}
\ \le\ g^{f\varrho(2\varrho+1)}\,\pi^{kf}\,2^{f(n+k)}\,\tau^4. \qquad(*)
```

**Step 7 (bounding the factors of $`(*)`$).**

1. $`4(1+b^{-9})\le8\le b`$, since $`b\ge1000`$.
2. $`\rho^{9nMf}=b^{2n^2\cdot9n\cdot10^5n^4f}=b^{18\cdot10^5n^7f}`$.
3. $`2^{(k-1)f}\le2^{f(n+k)}`$.
4. $`x^{k+1}(P^2x)^{-(M+k-1)}\Lambda^2=x^{-(M-2)}\cdot\Lambda^2P^{-2(M+k-1)}\le\Lambda^2P^{-2(M+k-1)}`$, since $`x\ge1`$ and $`M\ge2`$. By the definitions of $`\Lambda`$ and $`P`$,

   $`\displaystyle \Lambda^2P^{-2(M+k-1)}=\prod_v\prod_{a=0}^{\varrho}s_{v,a}^{\,2k+4(\varrho-a)-2(M+k-1)}=\prod_v\prod_{a=0}^{\varrho}s_{v,a}^{-m_a},\qquad m_a=2\bigl(M-1-2(\varrho-a)\bigr).`$

   Here $`m_a`$ is a natural number with $`m_a\le2M`$, since $`2\varrho+1\le M`$. As $`|\kappa_v|\ge1`$ and $`N\ge1`$, we get $`s_{v,a}^{-m_a}=N^{m_a}/|\kappa_v|^{2(\varrho-a)m_a}\le N^{m_a}\le N^{2M}`$. There are $`fn`$ pairs $`(v,a)`$, so with $`N\le b^{60n}`$,

   $`\displaystyle \Lambda^2P^{-2(M+k-1)}\le N^{2Mnf}\le b^{120Mn^2f}=b^{120\cdot10^5n^6f}.`$

5. $`(k-1)!\le k^{k-1}\le k^k\le k^{k+\varrho+1/2}`$ (each factor of $`(k-1)!`$ is at most $`k`$, and $`k\ge1`$). The filling bound gives $`0<200fk\mathrm{rd}(E)\le b^{1/1000}`$, and $`200f\ge1`$, so

   $`\displaystyle (k-1)!\,\mathrm{rd}(E)^{k+\varrho+1/2}\le(k\mathrm{rd}(E))^{k+\varrho+1/2}\le(200fk\mathrm{rd}(E))^{k+\varrho+1/2}\le b^{(k+\varrho+1/2)/1000}.`$

   Raising to the power $`f`$ bounds $`((k-1)!)^f\mathrm{rd}(E)^{f(k+\varrho+1/2)}`$ by $`b^{f(k+\varrho+1/2)/1000}`$.
6. On the right of $`(*)`$: $`g^{f\varrho(2\varrho+1)}\ge1`$ and $`\tau^4=b^{kf}`$.

Combining items 1 to 6, the left side of $`(*)`$ is at most $`\pi^{kf}2^{f(n+k)}b^{e_1}`$ and the right side is at least $`\pi^{kf}2^{f(n+k)}b^{kf}`$, where

```math
e_1=1+18\cdot10^5n^7f+120\cdot10^5n^6f+\frac{f(k+\varrho+1/2)}{1000}.
```

So $`(*)`$ follows from $`e_1\le kf`$.

**Step 8 (the exponent inequality).** Since $`f\ge1`$ and $`\varrho+1/2< n`$,

```math
e_1\le f\Bigl(1+\frac{n}{1000}+18\cdot10^5n^7+120\cdot10^5n^6+\frac{k}{1000}\Bigr).
```

As $`n>10^5`$, we have $`120\cdot10^5n^6\le120n^7`$ and $`1+n/1000\le n^7`$. So the bracket is at most $`2\cdot10^6n^7+k/1000`$. Since $`k\ge512000\,n^9\ge512000\cdot10^{10}n^7`$, we get $`2\cdot10^6n^7\le k/2`$, and the bracket is at most $`k/2+k/1000\le k`$. Hence $`e_1\le kf`$. This proves $`(*)`$, so $`X\le Y`$, and Step 5 gives

```math
\prod_v\mathrm{cm}_v\le\Bigl(\frac{d_{\mathrm{unip}}(S)\,\mathrm{size}_{\varrho+1}(x)}{2}\Bigr)^2 .
```

Together with Step 3, this proves the statement. $`\square`$

## Formalization

```lean
lemma IsNear.le_classSize_and_cellMass_le {S : Filling E 𝔰} {γ} [ok : S.IsAdmissible] (n :
  S.IsNear γ) (N : 1 ≤ S.termDiscNorm γ) : (S.b ^ (𝔰.k ^ 3 * numInfPlaces E))⁻¹ ≤ S.classSize ⊤
  (S.termDiscNorm γ) ∧ ∏ v, cellMass (S.ratToInf γ v) (S.besselSys v).deg S.boxSize (Fintype.card
  (S.besselSys v).I) ≤ (S.unipCovolume * S.classSize ⊤ (S.termDiscNorm γ) / 2) ^ 2 :=
```
