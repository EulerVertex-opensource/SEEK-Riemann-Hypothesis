---
type: lemma
title: "The top kernel of the finite system is jointly continuous"
status: draft
source:
  kind: note
depends_on: [grh_ae_stack_measure_mem, grh_is_std_level_gauge, grh_has_mat_size_of_is_head, grh_is_cut_bessel_vector, grh_of_floor_group_mul, grh_unipotent_below_eq_bessel_u, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_one_le_gen_index]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_form_frame_gram, grh_shape_top, grh_stack_measure, grh_head_density, grh_weyl_elem, grh_bessel_correlation, grh_place_2, grh_is_adelic, grh_gen_index_2, grh_bessel_index, grh_gauge, grh_size_2, grh_is_head, grh_has_mat_size, grh_bessel_u, grh_simple_root_sum, grh_is_near, grh_shape_n, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.continuous_topKernel"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "586-592"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$. Let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, and $`W_Z(y)_c=\chi_g(ya_c^{-1})`$ with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md).

For $`p\colon\mathbb N\to A^\times`$ and $`l\in G`$ let $`\mathcal J(p,l)=\kappa_\varrho(p,1)\,\mathcal C_{\mathsf M}(W_Z,w_{T,\varrho}(p)\,l^{-1})`$ be the correlation of $`W_Z`$, where $`\kappa_\varrho(p,1)`$ is the [head density](../definitions/grh_head_density.md) of length $`\varrho`$ for $`p`$ and the constant sequence $`1`$, converted to a real number by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md), $`w_{T,\varrho}(p)`$ is the [Weyl element](../definitions/grh_weyl_elem.md) of length $`\varrho`$, and $`\mathcal C_{\mathsf M}`$ is the [Bessel correlation](../definitions/grh_bessel_correlation.md). For an open additive subgroup $`L\le A`$ and $`p,q\colon\mathbb N\to A^\times`$, the top kernel is

```math
\mathcal K_L(p,q)=\int_{\{l\in G\,:\,Z_T(l^{-1})_{\varrho\varrho}-p_\varrho\in L\}}\bigl\langle\mathcal J(p,l),\mathcal J(q,l)\bigr\rangle\,d\mathsf m_{\varrho,2}(l),
```

a complex Bochner integral against the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{\varrho,2}`$ restricted to the displayed set, with the convention of item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), where $`Z_T`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md), $`\varrho`$ is the [top index](../definitions/grh_shape_top.md) of the frame, and $`\langle u,u'\rangle=\sum\overline{u_i}u'_i`$.

Then for every open additive subgroup $`L\le A`$ the map $`(p,q)\mapsto\mathcal K_L(p,q)`$ is continuous on $`(A^\times)^{\mathbb N}\times(A^\times)^{\mathbb N}`$, where $`(A^\times)^{\mathbb N}`$ has the product topology of the topology of the unit group $`A^\times`$.

## Proof

We show that $`\mathcal K_L`$ is locally constant on $`(A^\times)^{\mathbb N}\times(A^\times)^{\mathbb N}`$. The main point is Claim 7: the correlation $`\mathcal J(r,l)`$ is locally constant in $`r`$, uniformly in $`l\in H_\varrho`$.

**Step 0 (notation and topologies).** Write $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), $`J=J_T`$, $`I`$ for the [Bessel index set](../definitions/grh_bessel_index.md), and $`M(y)\in A^{I\times I}`$ for the matrix of $`y\in G`$. Write $`\Gamma(a)=\Gamma_{J}(a)`$ for $`a\in A^\times`$, so $`K_F(g)=\Gamma(g)`$; membership of $`x\in G`$ in $`\Gamma(a)`$ means that $`M(x)`$ and $`M(x)^{-1}`$ have entries in $`R`$ and that $`a^{-1}(M(x)-1)`$ has entries in $`R`$. Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), its box is $`B_{\mathrm{box}}=\Gamma(1)`$. Write $`W=W_Z`$, and put $`w(r)=w_{T,\varrho}(r)`$ for $`r\colon\mathbb N\to A^\times`$. Let $`H_\varrho\le G`$ be the subgroup fixing every basis vector of floor $`<\varrho`$. For $`j\in\mathbb N`$ let $`Q_j\le G`$ be the subgroup of the definition of [near elements](../definitions/grh_is_near.md), and $`\mathsf U`$ the [block unitriangular subgroup](../definitions/grh_bessel_u.md).

(a) *$`\mathsf U\subseteq Q_j`$ for every $`j`$.* An element of $`Q_j`$ must have identity entries in the positions $`(a,b)`$ with $`\mathrm{lev}(b)\le\mathrm{lev}(a)`$ that satisfy an additional condition. An element of $`\mathsf U`$ has identity entries in all positions with $`\mathrm{lev}(b)\le\mathrm{lev}(a)`$. So the defining conditions of $`Q_j`$ are among those of $`\mathsf U`$.

(b) *The field $`A`$.* By the [semilocal field](../definitions/grh_semilocal_field.md) and [integral place](../definitions/grh_integral_place.md) structures, $`A`$ is a Hausdorff (Polish) topological ring, the involution is continuous, $`R`$ is a compact open subring, and $`\mathrm{vol}_A`$ is a translation invariant (Haar) measure with $`\mathrm{vol}_A(R)=1`$ for which the set of nonunits is null. The unit group $`A^\times`$ carries its group topology, for which $`u\mapsto u`$ and $`u\mapsto u^{-1}`$ are continuous maps $`A^\times\to A`$ and multiplication is continuous. On $`(A^\times)^{\mathbb N}`$ we use the product topology, so every evaluation $`r\mapsto r(a)`$ is continuous.

(c) *Topology on $`G`$.* We give $`G`$ the topology induced by $`y\mapsto M(y)\in A^{I\times I}`$ (product topology); this is an auxiliary device and the statement does not depend on it. Matrix multiplication is continuous because $`A`$ is a topological ring. For $`y\in G`$, $`y^*Jy=J`$ gives $`M(y)^{-1}=J^{-1}M(y)^*J`$, which is continuous in $`M(y)`$ because the involution is continuous. So $`G`$ is a topological group. Moreover $`M(G)=\{X\in A^{I\times I}:X^*JX=J\}`$. Indeed, if $`X^*JX=J`$ then $`\overline{\det X}\,\det X\,\det J=\det J`$, and $`\det J`$ is a unit, so $`\det X`$ is a unit and $`X`$ is invertible. Since $`X\mapsto X^*JX`$ is continuous and $`A^{I\times I}`$ is Hausdorff, $`M(G)`$ is closed in $`A^{I\times I}`$.

(d) *Continuity of the Weyl element.* By the definition of the [Weyl element](../definitions/grh_weyl_elem.md), the entries of $`M(w(r))`$ are constants $`0,1`$, the values $`r(a)`$, and the values $`\overline{r(a)}^{-1}=\overline{r(a)^{-1}}`$ for $`a<\varrho`$. Each is a continuous function of $`r\in(A^\times)^{\mathbb N}`$ by (b). So $`r\mapsto w(r)\in G`$ is continuous.

**Claim 1 (compactness).** Let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with [size](../definitions/grh_size_2.md) sets $`B_j`$, and let $`N\in\mathbb N`$. Then $`S_N=\{y\in G: M(y)\text{ has size }N\}`$ is compact.

Here "has size" is meant in the sense of [having matrix size](../definitions/grh_has_mat_size.md).

*Proof.* The set $`B_N`$ is compact by the gauge axioms, so $`B_N^{I\times I}`$ is compact (a finite product of compact sets). Then $`M(S_N)=M(G)\cap B_N^{I\times I}`$ is a closed subset of a compact set by Step 0(c), hence compact. Since $`M`$ is a homeomorphism of $`G`$ onto $`M(G)`$ by the definition of the topology, $`S_N`$ is compact. $`\square`$

**Claim 2 (heads near a point).** For every $`p\colon\mathbb N\to A^\times`$ there are a gauge $`\Gamma`$ for $`F`$ and an open neighbourhood $`V`$ of $`p`$ in $`(A^\times)^{\mathbb N}`$ such that every $`r\in V`$ is a [head of length](../definitions/grh_is_head.md) $`\varrho`$ for the size of $`\Gamma`$.

*Proof.* For $`\ell\in\{0,\ldots,\varrho\}`$ define $`\Psi_\ell\colon A\times(A^\times)^{\mathbb N}\to A`$ by $`\Psi_\ell(z,r)=\bar z z\,\bigl(\prod_{a<\ell}r(a)\bigr)^{-1}`$. It is continuous by Step 0(b), since only finitely many coordinates of $`r`$ enter. Also $`\Psi_\ell(0,p)=0\in R`$, and $`R`$ is open. So there are open sets $`U_\ell\ni0`$ in $`A`$ and $`V_\ell\ni p`$ in $`(A^\times)^{\mathbb N}`$ with $`\Psi_\ell(U_\ell\times V_\ell)\subseteq R`$. Put $`U=\bigcap_{\ell\le\varrho}U_\ell`$ and $`V=\bigcap_{\ell\le\varrho}V_\ell`$; these are finite intersections, hence open neighbourhoods of $`0`$ and $`p`$.

The set $`U`$ contains a unit. Otherwise $`U`$ lies in the null set of nonunits, so $`\mathrm{vol}_A(U)=0`$. The compact set $`R`$ is covered by the open sets $`a+U`$ with $`a\in R`$ (as $`0\in U`$), hence by finitely many of them. Each has measure $`\mathrm{vol}_A(U)=0`$ by translation invariance, so $`\mathrm{vol}_A(R)=0`$, contradicting $`\mathrm{vol}_A(R)=1`$.

Pick a unit $`\alpha\in U`$ and put $`\beta=\bar\alpha\alpha`$. Then $`\beta\in A^\times`$, since $`\bar\alpha`$ is a unit with inverse $`\overline{\alpha^{-1}}`$. Also $`\bar\beta=\bar\alpha\alpha=\beta`$, and $`\beta=\Psi_0(\alpha,p)\in R`$. By [the gauge of a standard level](grh_is_std_level_gauge.md) applied to $`\beta`$, there is a gauge $`\Gamma`$ for $`F`$ whose size sets are $`B_j=\{x\in A:\beta^jx\in R\}`$. For $`r\in V`$ and $`\ell\le\varrho`$ we have $`\beta\bigl(\prod_{a<\ell}r(a)\bigr)^{-1}=\Psi_\ell(\alpha,r)\in R`$, that is, $`\bigl(\prod_{a<\ell}r(a)\bigr)^{-1}\in B_1`$. So $`r`$ is a head of length $`\varrho`$. $`\square`$

**Claim 3 (support).** Let $`\Gamma`$ be a gauge for $`F`$, let $`r\colon\mathbb N\to A^\times`$ be a head of length $`\varrho`$ for its size, and let $`l\in H_\varrho`$ and $`y\in G`$. If $`W(y)\ne0`$ and $`W(l\,w(r)^{-1}y)\ne0`$, then $`y\in S_{60n^2}`$.

*Proof.* By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W(y)\ne0`$ gives $`u\in\mathsf U`$ with $`uy\in B_{\mathrm{box}}`$. In the same way, $`W(l\,w(r)^{-1}y)\ne0`$ gives $`u'\in\mathsf U`$ with $`u'\,l\,(w(r)^{-1}y)\in B_{\mathrm{box}}`$. Since $`u'\in Q_\varrho`$ by Step 0(a), the element $`l\,(w(r)^{-1}y)`$ is near at $`\varrho`$. Since $`l\in H_\varrho`$, [removing a floor-group factor from a near element](grh_of_floor_group_mul.md) (with $`x=l`$, $`g=w(r)^{-1}y`$, $`i=j=\varrho`$) shows that $`w(r)^{-1}y`$ is near at $`\varrho`$: there is $`\eta\in Q_\varrho`$ with $`\eta\,(w(r)^{-1}y)\in B_{\mathrm{box}}`$.

Now apply [the size bound from a head](grh_has_mat_size_of_is_head.md) with $`j=\varrho`$, $`K=B_{\mathrm{box}}`$, $`s=u`$, $`g=y`$, the head $`r`$ and the size $`S`$ of $`\Gamma`$. We check its hypotheses. (1) Every element of $`B_{\mathrm{box}}`$ has matrix of size $`1`$, by the gauge axioms. (2) $`\varrho\le\varrho`$. (3) $`\eta\in Q_\varrho`$ and $`\eta\,(w(r)^{-1}y)\in K`$. (4) $`u\in Q_\varrho`$ by Step 0(a), and $`uy\in K`$. (5) $`J`$ is Hermitian and invertible. (6) $`r`$ is a head of length $`\varrho`$. (7) $`u\in\mathsf U=\mathcal N_{<\varrho}`$ by [the equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) with $`l=\varrho`$. The conclusion gives that $`M(y)`$ has size $`60n^2`$, that is, $`y\in S_{60n^2}`$. $`\square`$

**Claim 4 (the congruence subgroup and the phase).**
(a) $`\Gamma(g)`$ is open in $`G`$. (b) If $`a\in\Gamma(1)`$ and $`k\in\Gamma(g)`$ then $`aka^{-1}\in\Gamma(g)`$. (c) $`\chi_g(xk)=\chi_g(x)`$ for all $`x\in G`$ and $`k\in\Gamma(g)`$. (d) $`W(yk)=W(y)`$ for all $`y\in G`$ and $`k\in\Gamma(g)`$.

*Proof.* (a) $`\Gamma(g)`$ is the set of $`x\in G`$ for which $`M(x)`$, $`M(x^{-1})`$ and $`g^{-1}(M(x)-1)`$ lie in $`R^{I\times I}`$. Each of these three maps is continuous on $`G`$ by Step 0(c), and $`R^{I\times I}`$ is open (a finite product of open sets). So $`\Gamma(g)`$ is a finite intersection of open sets. The open right cosets of $`\Gamma(g)`$ cover the compact box $`\Gamma(1)`$, so only finitely many occur there and hence only finitely many occur in $`Z`$.

(b) The element $`aka^{-1}`$ lies in the group $`G`$. Its matrix $`M(a)M(k)M(a)^{-1}`$ and the inverse $`M(a)M(k)^{-1}M(a)^{-1}`$ are products of matrices with entries in $`R`$, so they have entries in $`R`$. Finally $`g^{-1}(M(aka^{-1})-1)=M(a)\,\bigl(g^{-1}(M(k)-1)\bigr)\,M(a)^{-1}`$ has entries in $`R`$ for the same reason.

(c) Recall the [Bessel phase](../definitions/grh_integral_place_phase.md): $`S_{g,x}=\{u\in\mathsf U:u^{-1}x\in\Gamma(g)\}`$, and $`\chi_g(x)=\psi(g^{-1}\sigma(u_{g,x}))`$ for a chosen $`u_{g,x}\in S_{g,x}`$ when $`S_{g,x}\ne\varnothing`$, and $`\chi_g(x)=0`$ otherwise. Here $`\sigma`$ is the [simple-root sum](../definitions/grh_simple_root_sum.md). We first show that the value does not depend on the witness: if $`u\in S_{g,x}`$, then $`\chi_g(x)=\psi(g^{-1}\sigma(u))`$. Put $`u'=u_{g,x}`$ and $`v=u^{-1}u'\in\mathsf U`$. Then $`v=(u^{-1}x)(u'^{-1}x)^{-1}\in\Gamma(g)`$. Since $`u,v\in\mathsf U\subseteq Q_{\varrho+1}`$ (Step 0(a)), [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma(u')=\sigma(uv)=\sigma(u)+\sigma(v)`$. Since $`M(v)\in\mathrm{GL}_I(R)`$ and $`g^{-1}(M(v)-1)`$ has entries in $`R`$, [integrality of the normalized simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (with the ring $`A`$ and the subring $`Q=R`$) gives $`g^{-1}\sigma(v)\in R`$. By requirement 2 of an [integral place](../definitions/grh_integral_place.md), applied to $`a=g^{-1}\sigma(v)\in R`$ with $`r=1`$, $`\psi(g^{-1}\sigma(v))=1`$. Since $`\psi`$ is an additive character,
```math
\psi(g^{-1}\sigma(u'))=\psi(g^{-1}\sigma(u))\,\psi(g^{-1}\sigma(v))=\psi(g^{-1}\sigma(u)).
```
Now let $`k\in\Gamma(g)`$. Since $`\Gamma(g)`$ is a group, $`u^{-1}xk\in\Gamma(g)`$ if and only if $`u^{-1}x\in\Gamma(g)`$, so $`S_{g,xk}=S_{g,x}`$. If this set is empty, both phases are $`0`$. Otherwise, for any $`u`$ in it, both phases equal $`\psi(g^{-1}\sigma(u))`$ by the witness independence just shown.

(d) For $`c\in\mathcal C_Z`$, $`W(yk)_c=\chi_g(yka_c^{-1})=\chi_g\bigl(ya_c^{-1}\cdot a_cka_c^{-1}\bigr)`$. Since $`a_c\in Z\le\Gamma(1)`$, (b) gives $`a_cka_c^{-1}\in\Gamma(g)`$, and (c) gives $`W(yk)_c=\chi_g(ya_c^{-1})=W(y)_c`$. $`\square`$

**Claim 5 (modulus of integral units).** Put $`R^\times=\{u\in A^\times:u\in R,\ u^{-1}\in R\}`$. Then $`R^\times`$ is open in $`A^\times`$, and $`\mathrm{mod}_A(u)=1`$ for $`u\in R^\times`$.

*Proof.* $`R^\times`$ is the preimage of $`R\times R`$ under the continuous map $`u\mapsto(u,u^{-1})`$, and $`R`$ is open. Let $`u\in R^\times`$. The ring $`R`$ is [adelic](../definitions/grh_is_adelic.md) as part of the [integral place](../definitions/grh_integral_place.md) structure, and $`u,u^{-1}`$ are units of $`A`$ lying in $`R`$. So [the index of an integral unit is at least one](grh_one_le_gen_index.md) gives $`\mathrm{ind}_A(u)\ge1`$ and $`\mathrm{ind}_A(u^{-1})\ge1`$ for the [generalised index](../definitions/grh_gen_index_2.md). By requirement 3 of an [integral place](../definitions/grh_integral_place.md), $`\mathrm{mod}_A(u)=\max(\mathrm{ind}_A(u),0)^{-1}\le1`$, and likewise $`\mathrm{mod}_A(u^{-1})\le1`$. The modulus is a multiplicative monoid homomorphism ([place structure](../definitions/grh_place_2.md)), so $`\mathrm{mod}_A(u)\mathrm{mod}_A(u^{-1})=\mathrm{mod}_A(1)=1`$. Two elements of $`[0,1]`$ with product $`1`$ are both $`1`$. $`\square`$

**Claim 6 (tube lemma).** Let $`X,Y`$ be topological spaces, $`P\subseteq X\times Y`$ open, $`K\subseteq Y`$ compact and $`x_0\in X`$ with $`\{x_0\}\times K\subseteq P`$. Then there is an open $`V\ni x_0`$ with $`V\times K\subseteq P`$.

*Proof.* For each $`y\in K`$ choose open sets $`V_y\ni x_0`$ and $`U_y\ni y`$ with $`V_y\times U_y\subseteq P`$. Finitely many $`U_{y_1},\ldots,U_{y_t}`$ cover $`K`$. Put $`V=V_{y_1}\cap\cdots\cap V_{y_t}`$, or $`V=X`$ if $`K=\varnothing`$. Then $`V\times K\subseteq P`$. $`\square`$

**Claim 7 (uniform local constancy of the correlation).** For every $`p\colon\mathbb N\to A^\times`$ there is an open neighbourhood $`V`$ of $`p`$ in $`(A^\times)^{\mathbb N}`$ such that $`\mathcal J(r,l)=\mathcal J(p,l)`$ for all $`r\in V`$ and all $`l\in H_\varrho`$.

*Proof.* Take $`\mathcal D`$ and $`V_1`$ from Claim 2, so every $`r\in V_1`$, including $`r=p`$, is a head of length $`\varrho`$ for $`\mathcal D`$. Let $`S=S_{60n^2}`$ for $`\mathcal D`$; it is compact by Claim 1. Define
```math
\Phi\colon(A^\times)^{\mathbb N}\times G\to G,\qquad \Phi(r,y)=y^{-1}\,w(p)\,w(r)^{-1}\,y .
```
It is continuous by Step 0(c),(d). The set $`P=\Phi^{-1}(\Gamma(g))`$ is open by Claim 4(a), and $`\{p\}\times S\subseteq P`$ because $`\Phi(p,y)=1`$. Claim 6 gives an open $`V_2\ni p`$ with $`\Phi(r,y)\in\Gamma(g)`$ for all $`r\in V_2`$ and $`y\in S`$. Let $`V_3=\bigcap_{a<\varrho}\{r: r(a)p(a)^{-1}\in R^\times\}`$. This set is open by Claim 5 and Step 0(b), and it contains $`p`$. Put $`V=V_1\cap V_2\cap V_3`$, and fix $`r\in V`$ and $`l\in H_\varrho`$.

*Head density.* For $`a<\varrho`$, multiplicativity and Claim 5 give $`\mathrm{mod}_A(r(a))=\mathrm{mod}_A(p(a))\mathrm{mod}_A(r(a)p(a)^{-1})=\mathrm{mod}_A(p(a))`$. The [head density](../definitions/grh_head_density.md) $`\kappa_\varrho(r,1)=\prod_{a<\varrho}\bigl(\mathrm{mod}_A(r(a)\cdot1)^{1/2}\bigr)^{k+1+2(\varrho-(a+1))}`$ with $`k=|\kappa|`$ involves only these modulus values, so $`\kappa_\varrho(r,1)=\kappa_\varrho(p,1)`$ in $`[0,\infty]`$, and the real numbers agree.

*Correlation.* By the definition of the [Bessel correlation](../definitions/grh_bessel_correlation.md), with $`\gamma_r=w(r)l^{-1}`$ and $`\gamma_r^{-1}y=l\,w(r)^{-1}y`$,
```math
\bigl[\mathcal C_{\mathsf M}(W,\gamma_r)\bigr]_{(c,c')}=\int_G W_c(y)\,\overline{W_{c'}(l\,w(r)^{-1}y)}\,d\mathsf M(y),
```
and similarly for $`p`$. We claim that the integrands for $`r`$ and for $`p`$ agree at every $`y\in G`$. If $`W(y)=0`$, both vanish. Let $`W(y)\ne0`$. It suffices to show $`W(l\,w(r)^{-1}y)=W(l\,w(p)^{-1}y)`$. Suppose they differ; then one of them is nonzero. If $`W(l\,w(r)^{-1}y)\ne0`$, Claim 3 with the head $`r`$ gives $`y\in S`$; if $`W(l\,w(p)^{-1}y)\ne0`$, Claim 3 with the head $`p`$ gives $`y\in S`$. In either case $`k=\Phi(r,y)\in\Gamma(g)`$ since $`r\in V_2`$. Now
```math
l\,w(p)^{-1}y\cdot k=l\,w(p)^{-1}y\,y^{-1}w(p)\,w(r)^{-1}y=l\,w(r)^{-1}y,
```
so Claim 4(d) gives $`W(l\,w(r)^{-1}y)=W(l\,w(p)^{-1}y)`$, a contradiction. Hence the two integrands are the same function, so every coordinate integral agrees under item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Thus $`\mathcal C_{\mathsf M}(W,\gamma_r)=\mathcal C_{\mathsf M}(W,\gamma_p)`$. Together with the head density, $`\mathcal J(r,l)=\mathcal J(p,l)`$. $`\square`$

**Step 8 (conclusion).** Fix $`(p_0,q_0)\in(A^\times)^{\mathbb N}\times(A^\times)^{\mathbb N}`$ and an open additive subgroup $`L\le A`$. Let $`V_p`$ and $`V_q`$ be the neighbourhoods given by Claim 7 for $`p_0`$ and $`q_0`$. Let $`V_L=\{r:p_0(\varrho)-r(\varrho)\in L\}`$; it is open because $`L`$ is open and $`r\mapsto p_0(\varrho)-r(\varrho)\in A`$ is continuous, and it contains $`p_0`$ because $`0\in L`$. Then $`\mathcal N=(V_p\cap V_L)\times V_q`$ is an open neighbourhood of $`(p_0,q_0)`$. Let $`(r,s)\in\mathcal N`$.

*The domain does not move.* For $`l\in G`$ put $`t(l)=Z_T(l^{-1})_{\varrho\varrho}`$, with $`Z_T`$ the [frame Gram matrix](../definitions/grh_form_frame_gram.md). Then $`t(l)-p_0(\varrho)=\bigl(t(l)-r(\varrho)\bigr)-\bigl(p_0(\varrho)-r(\varrho)\bigr)`$, and $`p_0(\varrho)-r(\varrho)\in L`$. Since $`L`$ is an additive subgroup, $`t(l)-r(\varrho)\in L`$ if and only if $`t(l)-p_0(\varrho)\in L`$. So the sets of integration $`E_r=\{l:t(l)-r(\varrho)\in L\}`$ and $`E_{p_0}`$ coincide. Their common set $`E`$ is open and hence Borel, since $`l\mapsto t(l)-p_0(\varrho)`$ is continuous by Step 0(c) and the frame Gram formula, and $`L`$ is open.

*The integrand does not move almost everywhere.* By Claim 7, $`\mathcal J(r,l)=\mathcal J(p_0,l)`$ and $`\mathcal J(s,l)=\mathcal J(q_0,l)`$ for every $`l\in H_\varrho`$. Hence $`\langle\mathcal J(r,l),\mathcal J(s,l)\rangle=\langle\mathcal J(p_0,l),\mathcal J(q_0,l)\rangle`$ for $`l\in H_\varrho`$. By [almost-everywhere membership for the stack measure](grh_ae_stack_measure_mem.md) (with $`l=\varrho`$ and $`i=2`$), $`\mathsf m_{\varrho,2}`$-almost every $`l`$ lies in $`H_\varrho`$. So the two integrands agree outside an $`\mathsf m_{\varrho,2}`$-null set. This set is also null for the restriction of $`\mathsf m_{\varrho,2}`$ to $`E`$.

The Bochner integral with the convention of item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md) is invariant under almost-everywhere equality for the restricted measure. Hence $`\mathcal K_L(r,s)=\mathcal K_L(p_0,q_0)`$ for all $`(r,s)\in\mathcal N`$. So $`\mathcal K_L`$ is constant on a neighbourhood of each point, and in particular it is continuous at each point. This proves that $`(p,q)\mapsto\mathcal K_L(p,q)`$ is continuous on $`(A^\times)^{\mathbb N}\times(A^\times)^{\mathbb N}`$. $`\blacksquare`$

## Formalization

```lean
lemma continuous_topKernel (L : OpenAddSubgroup A) : Continuous (topKernel L Z).uncurry :=
```
