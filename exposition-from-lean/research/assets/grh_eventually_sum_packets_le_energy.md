---
type: lemma
title: "Packet sums are bounded by the energy near a common orbit point"
status: draft
source:
  kind: note
depends_on: [grh_weyl_elem_mul_left_comm, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_bessel_s_le_normalizer_bessel_u, grh_mem_unitri_group_of_mem_floor_group, grh_mem_unitri_group_of_mem_bessel_u, grh_is_cut_bessel_vector, grh_of_floor_group_mul, grh_has_mat_size_of_is_head, grh_unipotent_below_eq_bessel_u, grh_is_std_level_gauge, grh_is_mul_right_invariant_group_measure]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_level_2, grh_is_std_level, grh_group_measure, grh_bessel_correlation, grh_head_density, grh_weyl_elem, grh_integral_place_phase, grh_orbit_point, grh_shape_top, grh_split_gram, grh_place_2, grh_integral_place_r, grh_bessel_index, grh_floor_of, grh_shape_n, grh_gauge, grh_size_2, grh_is_head, grh_has_mat_size, grh_bessel_u, grh_simple_root_sum, grh_is_near]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.eventually_sum_packets_le_energy"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "474-508"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with a ring involution and an [integral place structure](../definitions/grh_integral_place.md) $`P`$, let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape with Bessel index set $`I`$, let $`\iota`$ be a finite index set, let $`T`$ be a middle Gram matrix over $`A`$ whose [split Gram matrix](../definitions/grh_split_gram.md) is Hermitian and invertible, with unitary group $`G`$, let $`m\in\mathbb N`$, and let $`F`$ be a [level](../definitions/grh_level_2.md) for $`(\iota,T,m+1)`$ that is a [standard level](../definitions/grh_is_std_level.md) at $`P`$, with principal congruence subgroup $`K(g)`$, integral unitary group $`K`$, measure $`\mu_H`$, [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$, Bessel middle subgroup $`\mathsf H`$, and subgroup $`H_\varrho`$ of elements fixing all $`e_a,e_a^*`$. Let $`Z`$ be a group with $`K(g)\le Z\le K`$, with finite set $`\mathrm{Cos}(Z)`$ of right cosets $`K(g)a`$, $`a\in Z`$, and finite Bessel vector $`W_Z(y)_c=\chi_g(y\,(c^\circ)^{-1})`$ ($`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md), $`c^\circ`$ the chosen representative), and let
```math
\mathcal J_Z(q,l)=\kappa_\varrho(q,1)\,\mathcal C_{\mathsf M}\bigl(W_Z,w_\varrho(q)\,l^{-1}\bigr)\in\mathbb C^{\mathrm{Cos}(Z)\times\mathrm{Cos}(Z)}
```
be the correlation, with $`\kappa_\varrho`$ the [head density](../definitions/grh_head_density.md) (as a real number), $`\mathcal C_{\mathsf M}`$ the [Bessel correlation](../definitions/grh_bessel_correlation.md) and $`w_\varrho`$ the [Weyl element](../definitions/grh_weyl_elem.md). Let $`j`$ be a finite index set, $`R`$ a complex $`j\times j`$ matrix, $`\omega\colon j\to(\mathbb N\to A^\times)`$, and $`e\in A^I`$. For $`y\in A^I`$ define the energy
```math
\mathcal E(y)=\inf_{\substack{l\in H_\varrho\\ l^{-1}f_\varrho=y}}\int_G\sum_{x\in\mathrm{Cos}(Z)^2}\max\bigl\{\mathrm{Re}(v^*Rv),0\bigr\}\,d\mu_H(h),\qquad v_p=\mathcal J_Z(\omega_p,hl)_x,
```
in $`[0,\infty]`$ (the infimum of the empty set is $`\infty`$), where $`l^{-1}f_\varrho`$ is the [moved frame vector](../definitions/grh_orbit_point.md) at the [top index](../definitions/grh_shape_top.md).

Assume that the units of $`A`$ form an open set and that inversion is continuous at $`1`$. Let $`\Theta`$ be a finite set with an element $`\theta_0`$, let $`l\colon\Theta\to G`$ with $`l_\theta\in H_\varrho`$ and $`l_\theta^{-1}f_\varrho=e`$ for every $`\theta`$, and let $`n\colon\Theta\to\mathrm{Cos}(Z)^2`$ be such that $`l_\theta l_{\theta'}^{-1}\in K(g)`$ and $`n_\theta=n_{\theta'}`$ imply $`\theta=\theta'`$. Put $`v_\theta(p)=\mathcal J_Z(\omega_p,l_\theta)_{n_\theta}`$. Then for all $`x\in A^I`$ in some neighbourhood of $`e`$, all $`k\in\mathsf H\cap K(g)`$ and all $`y\in A^I`$ with $`ky=x`$,
```math
\mu_H\bigl(K(g)\bigr)\sum_{\theta\in\Theta}\max\bigl\{\mathrm{Re}\bigl(v_\theta^*Rv_\theta\bigr),0\bigr\}\le\mathcal E(y).
```

## Proof

The idea. Every $`l`$ in the infimum defining $`\mathcal E(y)`$ is linked to every $`l_\theta`$ by an element $`b_\theta`$ of the Bessel middle subgroup $`\mathsf H`$. On the part of $`\mathsf H`$ where $`hb_\theta\in K(g)`$, the correlation $`\mathcal J_Z(\cdot,hl)`$ equals $`\mathcal J_Z(\cdot,l_\theta)`$. Right invariance of $`\mu_H`$ under $`b_\theta`$ turns the factor $`\mu_H(K(g))`$ into the mass of that part, and the hypothesis on $`n`$ makes the parts of different $`\theta`$ contribute to different coordinates $`x\in\mathrm{Cos}(Z)^2`$. Building $`b_\theta`$ needs an element $`m\in H_\varrho`$ close to $`1`$ with $`mx=e`$, which is an Eichler isometry. Replacing $`l_\theta`$ by $`l_\theta m`$ does not change the correlation, by a uniform local constancy (Claim 7). Claims 1 to 9 collect the ingredients; Steps 10 to 13 carry out the argument.

**Step 0 (notation and conventions).**

(a) *Indices and the form.* Write $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md), with this meaning through Claim 7), $`J=J_T`$, and $`I`$ for the [Bessel index set](../definitions/grh_bessel_index.md). For $`i\in I`$ let $`\epsilon_i\in A^I`$ be the coordinate vector. Write $`\mathrm{fl}`$ for the [floor](../definitions/grh_floor_of.md): $`\mathrm{fl}(i)=a`$ for both indices $`i`$ of the $`a`$-th hyperbolic pair ($`a<\varrho`$, the outer indices), $`\mathrm{fl}(z)=\varrho`$ for the index $`z`$ of the middle block, and $`\mathrm{fl}=\varrho+1`$ on $`\kappa`$. For an outer index $`i`$ let $`i'`$ be its partner in the other outer copy; then $`\mathrm{fl}(i')=\mathrm{fl}(i)`$, and by the definition of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_{i'k}=\delta_{ki}`$ and $`J_{ki'}=\delta_{ki}`$ for every $`k\in I`$. The top frame index ([top index](../definitions/grh_shape_top.md)) is $`z`$, and $`f:=f_\varrho=\epsilon_z`$, so $`l^{-1}f_\varrho`$ is the [moved frame vector](../definitions/grh_orbit_point.md). Put $`h(x,y)=x^*Jy`$ for $`x,y\in A^I`$ (conjugate-linear in $`x`$). Since $`J`$ is Hermitian, $`h(y,x)=\overline{h(x,y)}`$, and $`h(Xx,Xy)=h(x,y)`$ for $`X\in G`$.

(b) *Subgroups.* For $`\ell\in\mathbb N`$ let $`H_\ell=\{x\in G:x_{ij}=\delta_{ij}\text{ whenever }\mathrm{fl}(j)<\ell\}`$, the elements fixing every $`\epsilon_j`$ with $`\mathrm{fl}(j)<\ell`$. Then $`H_\varrho`$ is the subgroup of the statement, $`\mathsf H=H_{\varrho+1}`$ is the Bessel middle subgroup (see the [level](../definitions/grh_level_2.md) definition), and $`H_{\varrho+1}\subseteq H_\varrho`$. The indices of floor $`<\varrho+1`$ are the outer indices and $`z`$. Hence

```math
b\in\mathsf H\iff b\in H_\varrho\text{ and }bf=f. \qquad\text{(0.1)}
```

For $`a\in A^\times`$ let $`\Gamma(a)=\Gamma_J(a)`$ be the principal congruence subgroup: $`x\in G`$ with $`x`$, $`x^{-1}`$ and $`a^{-1}(x-1)`$ having entries in $`R`$, which denotes the [integral subring](../definitions/grh_integral_place_r.md) from here through Claim 4. So $`K(g)=\Gamma(g)`$ and $`K=\Gamma(1)`$. Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), $`B_{\mathrm{box}}=\Gamma(1)`$, and it is compact (level data). Let $`Q_\ell`$ be the subgroups of the definition of [near elements](../definitions/grh_is_near.md), $`\mathsf U`$ the [block unitriangular subgroup](../definitions/grh_bessel_u.md), and $`\sigma`$ the [simple-root sum](../definitions/grh_simple_root_sum.md).

(c) *Bessel vector and correlation.* Write $`W=W_Z`$ and $`a_c=c^\circ\in Z`$ for the representative of $`c\in\mathrm{Cos}(Z)`$, so $`W(y)_c=\chi_g(ya_c^{-1})`$ with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md). For $`q\colon\mathbb N\to A^\times`$ write $`w(q)=w_\varrho(q)`$ (the [Weyl element](../definitions/grh_weyl_elem.md)). With $`\gamma=w(q)\lambda^{-1}`$ we have $`\gamma^{-1}s=\lambda w(q)^{-1}s`$, so by the definition of the [Bessel correlation](../definitions/grh_bessel_correlation.md)

```math
\mathcal J_Z(q,\lambda)_{(c,c')}=\kappa_\varrho(q,1)^{\mathbb R}\int_GW_c(s)\,\overline{W_{c'}\bigl(\lambda\,w(q)^{-1}s\bigr)}\,d\mathsf M(s), \qquad\text{(0.2)}
```

where $`\kappa_\varrho(q,1)^{\mathbb R}`$ is the [head density](../definitions/grh_head_density.md) read as a real number. A coordinate integral whose integrand is not integrable is $`0`$.

(d) *The ring $`A`$.* By the [place structure](../definitions/grh_place_2.md) underlying the [integral place](../definitions/grh_integral_place.md) on the [semilocal field](../definitions/grh_semilocal_field.md) $`A`$: $`A`$ is a locally compact Polish topological ring, the involution is continuous, $`R`$ is a compact open subring stable under the involution, $`\mathrm{vol}_A`$ is an additive Haar measure with $`\mathrm{vol}_A(R)=1`$, the nonunits form a $`\mathrm{vol}_A`$-null set, and the trace-one element $`\tau`$ satisfies $`\tau+\bar\tau=1`$. Let $`\mathrm{inv}\colon A\to A`$ be $`a\mapsto a^{-1}`$ on units and $`0`$ on nonunits. The hypothesis "inversion is continuous at $`1`$" says that $`\mathrm{inv}`$ is continuous at $`1`$.

(e) *Topology on $`G`$.* We give $`G`$ the topology induced by its matrix $`x\mapsto x\in A^{I\times I}`$. This is an auxiliary device; the statement only uses the topology of $`A^I`$. Matrix multiplication is continuous. For $`x\in G`$, $`x^*Jx=J`$ gives $`x^{-1}=J^{-1}x^*J`$, which is continuous in $`x`$ because the involution is continuous. So $`G`$ is a topological group. If $`X^*JX=J`$, then $`\overline{\det X}\det X\det J=\det J`$ with $`\det J`$ a unit, so $`X`$ is invertible. Hence $`G=\{X:X^*JX=J\}`$ is closed in $`A^{I\times I}`$, and $`G`$ is a locally compact second countable group; its measurable structure is the Borel one. Every open subset of $`G`$ has the form $`G\cap\widetilde O`$ with $`\widetilde O`$ open in $`A^{I\times I}`$.

(f) *Lower integrals.* The integral in $`\mathcal E(y)`$ is the lower Lebesgue integral $`\int^-`$ of a $`[0,\infty]`$-valued function (the supremum of the integrals of measurable simple functions below it). It equals the Lebesgue integral for measurable functions, and it is monotone: if $`\varphi\le\psi`$ almost everywhere then $`\int^-\varphi\le\int^-\psi`$.

**Claim R (rows of $`H_\varrho`$).** If $`x\in H_\varrho`$ and $`\mathrm{fl}(i)<\varrho`$, then $`x_{ij}=\delta_{ij}`$ for every $`j`$.

*Proof.* From $`x^*Jx=J`$ we get $`Jx=(x^{-1})^*J`$. Take the entry $`(i',j)`$. On the left, $`(Jx)_{i'j}=\sum_kJ_{i'k}x_{kj}=x_{ij}`$. On the right, $`x^{-1}\in H_\varrho`$ and $`\mathrm{fl}(i')<\varrho`$ give $`(x^{-1})_{ki'}=\delta_{ki'}`$, so $`((x^{-1})^*J)_{i'j}=\sum_k\overline{(x^{-1})_{ki'}}J_{kj}=J_{i'j}=\delta_{ij}`$. $`\square`$

**Claim 1 (the congruence subgroup and the phase).** (a) $`\Gamma(a)`$ is open in $`G`$ for every $`a\in A^\times`$. (b) If $`a\in\Gamma(1)`$ and $`k\in\Gamma(g)`$, then $`aka^{-1}\in\Gamma(g)`$. (c) If $`u\in\mathsf U`$ and $`u^{-1}x\in\Gamma(g)`$, then $`\chi_g(x)=\psi(g^{-1}\sigma(u))`$. (d) $`\chi_g(xk)=\chi_g(x)`$ and $`W(xk)=W(x)`$ for all $`x\in G`$ and $`k\in\Gamma(g)`$.

*Proof.* (a) $`\Gamma(a)`$ is the set of $`x\in G`$ for which $`x`$, $`x^{-1}`$ and $`a^{-1}(x-1)`$ lie in $`R^{I\times I}`$. These three maps are continuous on $`G`$ by Step 0(e), and $`R^{I\times I}`$ is open.

(b) The matrices $`aka^{-1}`$ and $`ak^{-1}a^{-1}`$ are products of matrices with entries in $`R`$. Also $`g^{-1}(aka^{-1}-1)=a\bigl(g^{-1}(k-1)\bigr)a^{-1}`$ has entries in $`R`$.

(c) Let $`S_{g,x}=\{u\in\mathsf U:u^{-1}x\in\Gamma(g)\}`$. By hypothesis $`u\in S_{g,x}`$, so $`\chi_g(x)=\psi(g^{-1}\sigma(u'))`$ for the chosen witness $`u'=u_{g,x}\in S_{g,x}`$. Put $`v=u^{-1}u'\in\mathsf U`$. Then $`v=(u^{-1}x)(u'^{-1}x)^{-1}\in\Gamma(g)`$. Since $`u,v\in\mathsf U\subseteq Q_{\varrho+1}`$ ([the Bessel unipotent subgroup lies in every](grh_mem_unitri_group_of_mem_bessel_u.md) $`Q_l`$), [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma(u')=\sigma(uv)=\sigma(u)+\sigma(v)`$. As $`v\in\mathrm{GL}_I(R)`$ and $`g^{-1}(v-1)`$ has entries in $`R`$, [integrality of the normalized simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (with $`Q=R`$) gives $`g^{-1}\sigma(v)\in R`$. Requirement 2 of an [integral place](../definitions/grh_integral_place.md), with $`r=1`$, gives $`\psi(g^{-1}\sigma(v))=1`$. Since $`\psi`$ is additive, $`\psi(g^{-1}\sigma(u'))=\psi(g^{-1}\sigma(u))`$.

(d) Since $`\Gamma(g)`$ is a group, $`S_{g,xk}=S_{g,x}`$. If this set is empty, both phases are $`0`$. Otherwise both equal $`\psi(g^{-1}\sigma(u))`$ for any $`u`$ in it, by (c). For $`W`$: $`W(xk)_c=\chi_g(xa_c^{-1}\cdot a_cka_c^{-1})=\chi_g(xa_c^{-1})=W(x)_c`$, by (b) (as $`a_c\in Z\le\Gamma(1)`$) and the first part. $`\square`$

**Claim 2 (left invariance under $`\mathsf H\cap K(g)`$).** If $`k\in\mathsf H\cap K(g)`$ and $`X\in G`$, then $`\chi_g(kX)=\chi_g(X)`$ and $`W(kX)=W(X)`$.

*Proof.* $`k\in H_n`$, so $`k\in Q_n`$ by [the inclusion of the floor group](grh_mem_unitri_group_of_mem_floor_group.md) in $`Q_l`$ with $`l=n`$. By [the Bessel subgroup normalizes](grh_bessel_s_le_normalizer_bessel_u.md) $`\mathsf U`$, $`kuk^{-1}\in\mathsf U`$ for every $`u\in\mathsf U`$. Let $`u\in\mathsf U`$ with $`u^{-1}X\in\Gamma(g)`$, and put $`u_1=kuk^{-1}\in\mathsf U`$. Then $`u_1^{-1}kX=k\,(u^{-1}X)\in\Gamma(g)`$, so $`\chi_g(kX)=\psi(g^{-1}\sigma(u_1))`$ by Claim 1(c). The elements $`k`$, $`u`$, $`k^{-1}`$ and $`uk^{-1}`$ lie in the group $`Q_n`$ (for $`u`$ by [the inclusion of the Bessel unipotent subgroup in every floor unitriangular subgroup](grh_mem_unitri_group_of_mem_bessel_u.md)). So additivity gives $`\sigma(u_1)=\sigma(k)+\sigma(u)+\sigma(k^{-1})`$. Since $`k^{\pm1}\in\mathsf H`$, [the simple-root sum vanishes](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md) on $`\mathsf H`$, so $`\sigma(u_1)=\sigma(u)`$. By Claim 1(c) again, $`\chi_g(kX)=\psi(g^{-1}\sigma(u))=\chi_g(X)`$.

If there is no such $`u`$, then $`\chi_g(X)=0`$. There is also no $`u_1\in\mathsf U`$ with $`u_1^{-1}kX\in\Gamma(g)`$: otherwise the argument just given, applied to $`k^{-1}\in\mathsf H\cap K(g)`$ and $`kX`$, would produce the witness $`k^{-1}u_1k`$ for $`X`$. So $`\chi_g(kX)=0`$ as well. Finally $`W(kX)_c=\chi_g(k\,Xa_c^{-1})=\chi_g(Xa_c^{-1})=W(X)_c`$. $`\square`$

**Claim 3 (compactness).** Let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with [size](../definitions/grh_size_2.md) sets $`B_j`$, and let $`N\in\mathbb N`$. Then $`S_N=\{s\in G:s\text{ has size }N\}`$ is compact.

Here "has size" is meant in the sense of [having matrix size](../definitions/grh_has_mat_size.md).

*Proof.* $`B_N`$ is compact by the gauge axioms, so $`B_N^{I\times I}`$ is compact. Then $`S_N=G\cap B_N^{I\times I}`$ is a closed subset of a compact set by Step 0(e). $`\square`$

**Claim 4 (heads).** For every $`q\colon\mathbb N\to A^\times`$ there is a gauge $`\Gamma`$ for $`F`$ for whose size $`q`$ is a [head of length](../definitions/grh_is_head.md) $`\varrho`$.

*Proof.* For $`\ell\le\varrho`$ the map $`\Psi_\ell(t)=\bar tt\bigl(\prod_{a<\ell}q(a)\bigr)^{-1}`$ is continuous on $`A`$ (Step 0(d)), and $`\Psi_\ell(0)=0\in R`$ with $`R`$ open. So $`U=\bigcap_{\ell\le\varrho}\Psi_\ell^{-1}(R)`$ is an open neighbourhood of $`0`$. It contains a unit. Otherwise $`U`$ lies in the null set of nonunits. The compact set $`R`$ is covered by finitely many translates $`a+U`$, each of measure $`\mathrm{vol}_A(U)=0`$, so $`\mathrm{vol}_A(R)=0`$, contradicting $`\mathrm{vol}_A(R)=1`$. Pick a unit $`\alpha\in U`$ and put $`\beta=\bar\alpha\alpha`$. Then $`\beta\in A^\times`$, $`\bar\beta=\beta`$, and $`\beta=\Psi_0(\alpha)\in R`$. By [the gauge of a standard level](grh_is_std_level_gauge.md) there is a gauge $`\Gamma`$ with size sets $`B_j=\{t:\beta^jt\in R\}`$. For $`\ell\le\varrho`$, $`\beta\bigl(\prod_{a<\ell}q(a)\bigr)^{-1}=\Psi_\ell(\alpha)\in R`$, that is, $`\bigl(\prod_{a<\ell}q(a)\bigr)^{-1}\in B_1`$. $`\square`$

**Claim 5 (support).** Let $`\Gamma`$ be a gauge for $`F`$, $`q`$ a head of length $`\varrho`$ for its size, $`\lambda\in H_\varrho`$ and $`s\in G`$. If $`W(s)\ne0`$ and $`W(\lambda w(q)^{-1}s)\ne0`$, then $`s\in S_{60n^2}`$.

*Proof.* By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W(s)\ne0`$ gives $`u\in\mathsf U`$ with $`us\in B_{\mathrm{box}}`$. Likewise $`W(\lambda w(q)^{-1}s)\ne0`$ gives $`u'\in\mathsf U`$ with $`u'\lambda(w(q)^{-1}s)\in B_{\mathrm{box}}`$. Since $`u'\in Q_\varrho`$ (by [the inclusion of the Bessel unipotent subgroup in every floor unitriangular subgroup](grh_mem_unitri_group_of_mem_bessel_u.md)), $`\lambda(w(q)^{-1}s)`$ is near at $`\varrho`$. Since $`\lambda\in H_\varrho`$, [removing a floor-group factor](grh_of_floor_group_mul.md) (with $`x=\lambda`$, $`g=w(q)^{-1}s`$, $`i=j=\varrho`$) gives $`\eta\in Q_\varrho`$ with $`\eta(w(q)^{-1}s)\in B_{\mathrm{box}}`$. Now apply [the size bound from a head](grh_has_mat_size_of_is_head.md) with $`j=\varrho`$, $`K=B_{\mathrm{box}}`$, $`s=u`$, $`g=s`$, the head $`q`$ and the size of $`\Gamma`$. Its hypotheses hold: (1) elements of $`B_{\mathrm{box}}`$ have size $`1`$ (gauge axiom); (2) $`\varrho\le\varrho`$; (3) $`\eta`$ as above; (4) $`u\in Q_\varrho`$ and $`us\in K`$; (5) $`J`$ is Hermitian and invertible; (6) $`q`$ is a head of length $`\varrho`$; (7) $`u\in\mathsf U=\mathcal N_{<\varrho}`$ by [the equality of the unipotent subgroups](grh_unipotent_below_eq_bessel_u.md) with $`l=\varrho`$. So $`s`$ has size $`60n^2`$. $`\square`$

**Claim 6 (tube lemma).** Let $`X,Y`$ be topological spaces, $`P\subseteq X\times Y`$ open, $`C\subseteq Y`$ compact and $`x_0\in X`$ with $`\{x_0\}\times C\subseteq P`$. Then there is an open $`V\ni x_0`$ with $`V\times C\subseteq P`$.

*Proof.* For each $`y\in C`$ choose open $`V_y\ni x_0`$ and $`U_y\ni y`$ with $`V_y\times U_y\subseteq P`$. Finitely many $`U_{y_1},\ldots,U_{y_t}`$ cover $`C`$. Put $`V=\bigcap_iV_{y_i}`$ ($`V=X`$ if $`C=\varnothing`$). $`\square`$

**Claim 7 (local constancy along $`H_\varrho`$, uniform in the base point).** For every $`q\colon\mathbb N\to A^\times`$ there is an open neighbourhood $`O_q`$ of $`1`$ in $`G`$ such that $`\mathcal J_Z(q,\lambda l')=\mathcal J_Z(q,\lambda)`$ for all $`l'\in O_q\cap H_\varrho`$ and all $`\lambda\in H_\varrho`$.

*Proof.* Take $`\Gamma`$ from Claim 4 and $`S=S_{60n^2}`$, compact by Claim 3. Write $`w=w(q)`$ and let $`\Phi(l',s)=s^{-1}wl'w^{-1}s`$, a continuous map $`G\times G\to G`$. The set $`P=\Phi^{-1}(\Gamma(g))`$ is open by Claim 1(a), and $`\{1\}\times S\subseteq P`$ because $`\Phi(1,s)=1`$. Claim 6 gives an open $`O_q\ni1`$ with $`\Phi(l',s)\in\Gamma(g)`$ for $`l'\in O_q`$, $`s\in S`$. Fix $`l'\in O_q\cap H_\varrho`$ and $`\lambda\in H_\varrho`$; then $`\lambda l'\in H_\varrho`$. By (0.2) the head density factors agree, and it suffices to show that the integrands $`W_c(s)\overline{W_{c'}(\lambda l'w^{-1}s)}`$ and $`W_c(s)\overline{W_{c'}(\lambda w^{-1}s)}`$ agree at every $`s`$; then all coordinates agree, including the convention for non-integrable coordinates. If $`W(s)=0`$, both vanish. Let $`W(s)\ne0`$, and suppose $`W(\lambda l'w^{-1}s)\ne W(\lambda w^{-1}s)`$. Then one of them is nonzero, and Claim 5 (with $`\lambda l'`$ or with $`\lambda`$) gives $`s\in S`$, so $`k_1=\Phi(l',s)\in\Gamma(g)`$. But

```math
\lambda w^{-1}s\cdot k_1=\lambda w^{-1}s\,s^{-1}wl'w^{-1}s=\lambda l'w^{-1}s,
```

so Claim 1(d) gives $`W(\lambda l'w^{-1}s)=W(\lambda w^{-1}s)`$, a contradiction. $`\square`$

**Claim 8 (left invariance of $`\mathsf M`$).** For every $`a\in G`$ the image of the [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ under $`s\mapsto as`$ is $`\mathsf M`$. Consequently $`\int_G\varphi(as)\,d\mathsf M(s)=\int_G\varphi(s)\,d\mathsf M(s)`$ for every measurable $`\varphi\colon G\to\mathbb C`$, with the convention that a non-integrable function has integral $`0`$.

*Proof.* The standard level provides a left Haar measure $`\nu`$ on $`G`$ that is also right invariant. It is $`\sigma`$-finite because $`G`$ is locally compact and second countable (Step 0(e)). By [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md), $`\mathsf M(Ey)=\mathsf M(E)`$ for every Borel $`E`$ and $`y\in G`$. Also $`\mathsf M`$ is s-finite, as an iterated convolution of s-finite measures: $`\theta`$ and $`\mu_H`$ are s-finite by the level axioms, and the Heisenberg and Weyl-law factors are images of measures with densities with respect to $`\sigma`$-finite Haar measures. Let $`K_0=\Gamma(1)`$. It is compact (Step 0(b)), open (Claim 1(a)) and contains $`1`$, so $`0<\nu(K_0)<\infty`$. For a Borel set $`E\subseteq G`$ evaluate

```math
\Phi_E=\int_G\int_G\mathbf 1_E(x)\,\mathbf 1_{K_0}(xy)\,d\nu(y)\,d\mathsf M(x)
```

in two ways by Tonelli. The integrand is Borel on $`G\times G`$, since multiplication is continuous and $`G`$ is second countable. The inner integral is $`\nu(x^{-1}K_0)=\nu(K_0)`$, so $`\Phi_E=\mathsf M(E)\nu(K_0)`$. In the other order, for fixed $`y`$, right invariance gives $`\mathsf M(E\cap K_0y^{-1})=\mathsf M(Ey\cap K_0)=\int\mathbf 1_{K_0}(x)\mathbf 1_E(xy^{-1})\,d\mathsf M(x)`$. Hence $`\Phi_E=\int\mathbf 1_{K_0}(x)\,\nu(E^{-1}x)\,d\mathsf M(x)=\mathsf M(K_0)\nu(E^{-1})`$, using $`\{y:xy^{-1}\in E\}=E^{-1}x`$ and right invariance of $`\nu`$. So $`\mathsf M(E)\nu(K_0)=\mathsf M(K_0)\nu(E^{-1})`$ for every Borel $`E`$. For $`a\in G`$, this gives $`\mathsf M(aE)\nu(K_0)=\mathsf M(K_0)\nu(E^{-1}a^{-1})=\mathsf M(K_0)\nu(E^{-1})=\mathsf M(E)\nu(K_0)`$, and dividing by $`\nu(K_0)\in(0,\infty)`$ gives $`\mathsf M(aE)=\mathsf M(E)`$. Thus the image of $`\mathsf M`$ under the homeomorphism $`s\mapsto as`$ is $`\mathsf M`$. The change of variables formula for the image of a measure under a measurable equivalence holds for every measurable $`\varphi`$: integrability is transported, and both sides are $`0`$ in the non-integrable case. $`\square`$

**Claim 9 (Eichler isometry).** The standard level provides $`u_0\in A^I`$ with $`u_0^*J=f^{\mathsf T}`$ and $`(u_0)_z=0`$. For $`e'\in A^I`$ put $`\beta=e'_z`$, $`c=\mathrm{inv}(\beta)`$, $`d=e'-f`$, $`\varsigma=h(d,e')-\tau\bigl(h(e',e')-h(f,f)\bigr)`$, $`d'=d+\varsigma u_0`$, and

```math
M_{e'}=1+c\bigl(\beta\,u_0\,(d^*J)-d'\,(u_0^*J)\bigr)\in A^{I\times I}.
```

Then: (1) $`M_{e'}\in G`$; (2) if $`e'_i=0`$ whenever $`\mathrm{fl}(i)<\varrho`$, then $`M_{e'}\in H_\varrho`$; (3) if $`h(e',e')=h(f,f)`$ and $`\beta`$ is a unit, then $`M_{e'}e'=f`$; (4) $`e'\mapsto M_{e'}`$ is continuous at $`e'=f`$, and $`M_f=1`$.

*Proof.* Write $`\Lambda(x)=h(u_0,x)=u_0^*Jx=x_z`$ and $`\alpha(x)=h(d,x)`$, so $`M_{e'}x=x+c\beta\,\alpha(x)u_0-c\Lambda(x)d'`$. We have $`h(x,u_0)=\overline{x_z}`$, $`h(u_0,u_0)=(u_0)_z=0`$, and $`h(e',e')`$, $`h(f,f)`$ are self-adjoint. If $`\beta`$ is not a unit, then $`c=0`$ and $`M_{e'}=1`$, so (1) and (2) hold and (3) is vacuous. Let $`\beta`$ be a unit, so $`c\beta=1`$.

(1) We have $`h(u_0,d)=d_z=\beta-1`$, $`h(u_0,d')=\beta-1`$, $`h(d',u_0)=\bar\beta-1`$, $`h(x,d')=\overline{\alpha(x)}+\varsigma\overline{\Lambda(x)}`$, $`h(d',y)=\alpha(y)+\bar\varsigma\Lambda(y)`$ and $`h(d',d')=h(d,d)+\varsigma(\bar\beta-1)+\bar\varsigma(\beta-1)`$. Expand $`h(M_{e'}x,M_{e'}y)`$ sesquilinearly, using $`h(u_0,u_0)=0`$. Besides $`h(x,y)`$, the terms are:
- coefficient of $`\overline{\Lambda(x)}\alpha(y)`$: $`1-\bar c-\bar c(\bar\beta-1)=1-\overline{c\beta}=0`$;
- coefficient of $`\overline{\alpha(x)}\Lambda(y)`$: $`1-c-c(\beta-1)=1-c\beta=0`$;
- coefficient of $`\overline{\Lambda(x)}\Lambda(y)`$: $`-c\varsigma-\bar c\bar\varsigma+\bar cc\,h(d',d')=\bar cc\bigl(h(d,d)-\varsigma-\bar\varsigma\bigr)`$, using $`\bar cc\varsigma\bar\beta=c\varsigma`$ and $`\bar cc\bar\varsigma\beta=\bar c\bar\varsigma`$.

With $`D=h(e',e')-h(f,f)=\bar D`$ and $`\tau+\bar\tau=1`$, $`\varsigma+\bar\varsigma=h(d,e')+h(e',d)-D`$. Substituting $`e'=d+f`$ gives $`h(d,e')+h(e',d)=2h(d,d)+h(d,f)+h(f,d)`$ and $`D=h(d,d)+h(d,f)+h(f,d)`$. So $`\varsigma+\bar\varsigma=h(d,d)`$, and the third coefficient vanishes. Hence $`M_{e'}^*JM_{e'}=J`$. Then $`(J^{-1}M_{e'}^*J)M_{e'}=1`$, and a square matrix over a commutative ring with a left inverse is invertible. So $`M_{e'}\in G`$.

(2) Let $`\mathrm{fl}(j)<\varrho`$. Column $`j`$ is $`M_{e'}\epsilon_j=\epsilon_j+c\beta\alpha(\epsilon_j)u_0-c\Lambda(\epsilon_j)d'`$. Here $`\Lambda(\epsilon_j)=\delta_{jz}=0`$, and $`\alpha(\epsilon_j)=\sum_i\bar d_iJ_{ij}=\bar d_{j'}=\overline{e'_{j'}}-\overline{f_{j'}}=0`$, using the hypothesis and $`j'\ne z`$. So $`M_{e'}\epsilon_j=\epsilon_j`$.

(3) $`\Lambda(e')=\beta`$ and $`c\beta=1`$ give $`M_{e'}e'=e'+h(d,e')u_0-d-\varsigma u_0=f+\tau Du_0=f`$.

(4) The entries of $`M_{e'}`$ are sums of products of constants (entries of $`u_0`$ and $`J`$, $`\tau`$, $`1`$), coordinates of $`e'`$, their conjugates, and $`\mathrm{inv}(e'_z)`$. The involution is continuous, and $`\mathrm{inv}(e'_z)`$ is continuous at $`e'=f`$ because $`f_z=1`$ and $`\mathrm{inv}`$ is continuous at $`1`$. At $`e'=f`$ we have $`d=0`$ and $`\varsigma=0`$, so $`M_f=1`$. $`\square`$

**Step 10 (the neighbourhood of $`e`$).** Put $`l_0=l_{\theta_0}`$. From $`l_0^{-1}f=e`$ we get $`l_0e=f`$. Let $`O=\bigcap_{p\in j}O_{\omega_p}`$ with $`O_{\omega_p}`$ from Claim 7 ($`O=G`$ if $`j=\varnothing`$). It is an open neighbourhood of $`1`$ in $`G`$, so $`O=G\cap\widetilde O`$ with $`\widetilde O`$ open in $`A^{I\times I}`$ (Step 0(e)). Define $`\widetilde m(x)=l_0^{-1}M_{l_0x}\,l_0\in A^{I\times I}`$ for $`x\in A^I`$. Let

```math
N_1=\{x\in A^I:(l_0x)_z\in A^\times\},\qquad N_2=\{x\in A^I:\widetilde m(x)\in\widetilde O\}.
```

$`N_1`$ is open, because the units form an open set and $`x\mapsto(l_0x)_z`$ is continuous, and $`e\in N_1`$ since $`(l_0e)_z=f_z=1`$. The map $`\widetilde m`$ is continuous at $`e`$, by Claim 9(4) composed with the continuous map $`x\mapsto l_0x`$ (value $`f`$ at $`e`$) and conjugation by $`l_0`$, and $`\widetilde m(e)=l_0^{-1}l_0=1\in\widetilde O`$. So $`N_2`$ is a neighbourhood of $`e`$, and $`N=N_1\cap N_2`$ is a neighbourhood of $`e`$. We show the inequality for every $`x\in N`$.

**Step 11 (the elements $`m`$, $`t_\theta`$, $`b_\theta`$).** Fix $`x\in N`$, $`k\in\mathsf H\cap K(g)`$ and $`y\in A^I`$ with $`ky=x`$. If no $`l\in H_\varrho`$ satisfies $`l^{-1}f=y`$, then $`\mathcal E(y)=\infty`$ and there is nothing to prove. Otherwise fix such an $`l`$; we prove that $`\mu_H(K(g))\sum_\theta c_\theta`$ is at most the integral in $`\mathcal E(y)`$ for this $`l`$, where $`c_\theta=\max\{\mathrm{Re}(v_\theta^*Rv_\theta),0\}`$. Taking the infimum over $`l`$ then gives the statement.

Put $`\pi=l_0kl^{-1}\in H_\varrho`$ (as $`k\in\mathsf H\subseteq H_\varrho`$) and $`w_0=l_0x=l_0kl^{-1}f=\pi f`$. Then:
- $`(w_0)_i=\pi_{iz}=\delta_{iz}=0`$ whenever $`\mathrm{fl}(i)<\varrho`$, by Claim R;
- $`h(w_0,w_0)=h(\pi f,\pi f)=h(f,f)`$;
- $`(w_0)_z`$ is a unit, since $`x\in N_1`$.

By Claim 9, $`E_0:=M_{w_0}\in G\cap H_\varrho`$ and $`E_0w_0=f`$. Put $`m=l_0^{-1}E_0l_0\in H_\varrho`$. Its matrix is $`\widetilde m(x)\in\widetilde O`$ because $`x\in N_2`$, so $`m\in O\cap H_\varrho`$. Moreover $`mx=l_0^{-1}E_0w_0=l_0^{-1}f=e`$.

For $`\theta\in\Theta`$ put $`t_\theta=l_\theta mk\in H_\varrho`$ and $`b_\theta=lt_\theta^{-1}\in H_\varrho`$. Then $`t_\theta^{-1}f=k^{-1}m^{-1}l_\theta^{-1}f=k^{-1}m^{-1}e=k^{-1}x=y=l^{-1}f`$, so $`b_\theta f=l\,t_\theta^{-1}f=f`$. By (0.1), $`b_\theta\in\mathsf H`$. Also $`l=b_\theta t_\theta=b_\theta l_\theta mk`$.

**Step 12 (the packets on $`\mathsf H`$).** Let $`h\in\mathsf H`$.

(a) *If $`hb_\theta\in K(g)`$, then $`\mathcal J_Z(\omega_p,hl)=\mathcal J_Z(\omega_p,l_\theta)`$ for every $`p\in j`$.* Write $`q=\omega_p`$ and $`w=w(q)`$. Since $`m\in O_q\cap H_\varrho`$ and $`l_\theta\in H_\varrho`$, Claim 7 gives $`\mathcal J_Z(q,l_\theta)=\mathcal J_Z(q,l_\theta m)`$. By (0.2) and Claim 8 with $`a=k`$, the $`(c,c')`$ integral of $`\mathcal J_Z(q,l_\theta m)`$ is

```math
\int_GW_c(s)\overline{W_{c'}(l_\theta mw^{-1}s)}\,d\mathsf M(s)=\int_GW_c(ks)\overline{W_{c'}(l_\theta mw^{-1}ks)}\,d\mathsf M(s)=\int_GW_c(s)\overline{W_{c'}(t_\theta w^{-1}s)}\,d\mathsf M(s).
```

For the second equality we used $`W(ks)=W(s)`$ (Claim 2, $`k\in\mathsf H\cap K(g)`$) and $`w^{-1}ks=kw^{-1}s`$ ([Weyl elements commute with the floor subgroup](grh_weyl_elem_mul_left_comm.md), with $`l=\varrho`$ and $`k\in H_\varrho`$), so that $`l_\theta mw^{-1}ks=t_\theta w^{-1}s`$. On the other hand $`hl\,w^{-1}s=(hb_\theta)\,t_\theta w^{-1}s`$, and $`hb_\theta\in\mathsf H\cap K(g)`$ since $`h,b_\theta\in\mathsf H`$. So Claim 2 gives $`W(hlw^{-1}s)=W(t_\theta w^{-1}s)`$ for every $`s`$. Hence the $`(c,c')`$ integrand of $`\mathcal J_Z(q,hl)`$ in (0.2) is the last integrand above, at every point. With the same factor $`\kappa_\varrho(q,1)^{\mathbb R}`$, $`\mathcal J_Z(q,hl)=\mathcal J_Z(q,l_\theta m)=\mathcal J_Z(q,l_\theta)`$.

(b) *Injectivity.* Let $`\Theta_h=\{\theta:hb_\theta\in K(g)\}`$. If $`\theta,\theta'\in\Theta_h`$ and $`n_\theta=n_{\theta'}`$, then $`(hb_\theta)^{-1}(hb_{\theta'})=b_\theta^{-1}b_{\theta'}=t_\theta l^{-1}lt_{\theta'}^{-1}=l_\theta mkk^{-1}m^{-1}l_{\theta'}^{-1}=l_\theta l_{\theta'}^{-1}`$ lies in $`K(g)`$. By hypothesis $`\theta=\theta'`$. So $`\theta\mapsto n_\theta`$ is injective on $`\Theta_h`$.

(c) *Pointwise bound.* For $`\xi\in\mathrm{Cos}(Z)^2`$ let $`V_h(\xi)\in\mathbb C^j`$ be $`V_h(\xi)_p=\mathcal J_Z(\omega_p,hl)_\xi`$, and $`\Phi_h(\xi)=\max\{\mathrm{Re}(V_h(\xi)^*RV_h(\xi)),0\}\ge0`$. The integrand of $`\mathcal E(y)`$ at $`l`$ is $`h\mapsto\sum_\xi\Phi_h(\xi)`$. For $`\theta\in\Theta_h`$, (a) gives $`v_\theta=V_h(n_\theta)`$, hence $`c_\theta=\Phi_h(n_\theta)`$. By (b) and $`\Phi_h\ge0`$,

```math
\sum_{\theta\in\Theta}\mathbf 1_{K(g)}(hb_\theta)\,c_\theta=\sum_{\theta\in\Theta_h}\Phi_h(n_\theta)=\sum_{\xi\in n(\Theta_h)}\Phi_h(\xi)\le\sum_{\xi\in\mathrm{Cos}(Z)^2}\Phi_h(\xi).
```

**Step 13 (integration).** Fix $`\theta`$. Since $`b_\theta\in\mathsf H`$, the level axioms give $`\mu_H*\delta_{b_\theta}=\mu_H`$. The left side is the image of $`\mu_H`$ under $`h\mapsto hb_\theta`$, and $`K(g)`$ is Borel (open, Claim 1(a)). So

```math
\mu_H(K(g))\,c_\theta=c_\theta\,\mu_H\bigl(\{h:hb_\theta\in K(g)\}\bigr)=\int_G\mathbf 1_{K(g)}(hb_\theta)\,c_\theta\,d\mu_H(h).
```

Summing over the finite set $`\Theta`$ and using additivity of the integral for measurable nonnegative functions,

```math
\mu_H(K(g))\sum_{\theta\in\Theta}c_\theta=\int_G\sum_{\theta\in\Theta}\mathbf 1_{K(g)}(hb_\theta)\,c_\theta\,d\mu_H(h).
```

By the level axioms, $`\mu_H`$-almost every $`h`$ lies in $`\mathsf H`$, and there Step 12(c) bounds the integrand by $`\sum_\xi\Phi_h(\xi)`$. By monotonicity of the lower integral (Step 0(f)),

```math
\mu_H(K(g))\sum_{\theta\in\Theta}\max\bigl\{\mathrm{Re}(v_\theta^*Rv_\theta),0\bigr\}\le\int^-_G\sum_{\xi\in\mathrm{Cos}(Z)^2}\Phi_h(\xi)\,d\mu_H(h).
```

The right side is the quantity inside the infimum defining $`\mathcal E(y)`$ at $`l`$. As $`l\in H_\varrho`$ with $`l^{-1}f_\varrho=y`$ was arbitrary, the left side is at most $`\mathcal E(y)`$. This holds for every $`x\in N`$, every $`k\in\mathsf H\cap K(g)`$ and every $`y`$ with $`ky=x`$, which proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma eventually_sum_packets_le_energy (hi : IsOpen {x : A | IsUnit x}) (hc :
  ContinuousAt Ring.inverse (1 : A)) {i} [Fintype i] {l : i → _} (o : i) (hl : ∀ θ, l θ ∈ GT 𝔰.ϱ ∧
  orbitPoint 𝔰.top (l θ) = e) {n : i → _} (hn : ∀ θ θ', l θ * (l θ')⁻¹ ∈ F.congGroup → n θ = n θ' →
  θ = θ') : let v θ p := correlation Z (ω p) (l θ) (n θ)
  ∀ᶠ x in nhds e, ∀ k ∈ besselH ⊓ F.congGroup, ∀ y, k *ᵥ y = x →
            F.measureH F.congGroup * ∑ θ, .ofReal (star (v θ) ⬝ᵥ R *ᵥ v θ).re ≤ energy Z R ω y
```
