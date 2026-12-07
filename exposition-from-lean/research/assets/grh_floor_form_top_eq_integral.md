---
type: lemma
title: "The top floor form of the finite Bessel vector unfolds to an integral of correlations"
status: draft
source:
  kind: note
depends_on: [grh_is_std_level_gauge, grh_is_cut_bessel_vector, grh_is_pairing_kernel_self, grh_has_mat_size_of_is_head, grh_of_floor_group_mul, grh_mem_unitri_group_of_mem_bessel_u, grh_unipotent_below_eq_bessel_u, grh_ae_stack_measure_mem, grh_ae_floor_measure_mem, grh_desc_conv_add, grh_stack_measure_mconv_dirac, grh_frame_gram_diag_mul, grh_weyl_elem_mul_left_comm, grh_unitri_group_inf_floor_group_last, grh_is_mul_right_invariant_group_measure, grh_group_measure_box_set_le]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_floor_form, grh_form_frame_gram, grh_shape_top, grh_stack_measure, grh_head_density, grh_weyl_elem, grh_bessel_correlation, grh_place_2, grh_shape_n, grh_weyl_ratio, grh_gauge, grh_size_2, grh_is_head, grh_has_mat_size, grh_is_bessel, grh_bessel_u, grh_is_near, grh_is_pairing_kernel, grh_upper_measure, grh_upper_pairing, grh_translate_pairing, grh_form_integrand_one, grh_floor_measure, grh_heisenberg_measure, grh_desc_conv]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.floorForm_top_eq_integral"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "513-556"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and additive character $`\psi`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$. Let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, and $`W_Z(y)_c=\chi_g(ya_c^{-1})`$ with $`\chi_g`$ the [Bessel phase](../definitions/grh_integral_place_phase.md).

For $`p\colon\mathbb N\to A^\times`$ and $`l\in G`$, the correlation of $`W_Z`$ at $`(p,l)`$ is

```math
\mathcal J(p,l)=\kappa_\varrho(p,1)\;\mathcal C_{\mathsf M}\bigl(W_Z,\;w_{T,\varrho}(p)\,l^{-1}\bigr)\in\mathbb C^{\mathcal C_Z\times\mathcal C_Z},
```

where $`\kappa_\varrho(p,1)`$ is the [head density](../definitions/grh_head_density.md) of $`F`$ of length $`\varrho`$ for the sequences $`p`$ and $`1`$ (the constant sequence), read as a real number, $`w_{T,\varrho}(p)`$ is the [Weyl element](../definitions/grh_weyl_elem.md) of length $`\varrho`$, and $`\mathcal C_{\mathsf M}`$ is the [Bessel correlation](../definitions/grh_bessel_correlation.md) for the measure $`\mathsf M`$. The space $`\mathbb C^{\mathcal C_Z\times\mathcal C_Z}`$ carries the standard Hermitian inner product $`\langle u,u'\rangle=\sum\overline{u_i}\,u'_i`$.

Let $`\xi\in A`$ and $`p,q\colon\mathbb N\to A^\times`$. Put $`\varphi(x)=\psi\bigl(\xi\,Z_T(x)_{\varrho\varrho}\bigr)`$ for $`x\in G`$, where $`Z_T(x)`$ is the [frame Gram matrix](../definitions/grh_form_frame_gram.md) of the matrix of $`x`$ and $`\varrho`$ is the [top index](../definitions/grh_shape_top.md) of the frame, and put

```math
f(l)=\varphi(l^{-1})\,\bigl\langle\mathcal J(p,l),\mathcal J(q,l)\bigr\rangle\qquad(l\in G).
```

Then $`f`$ is integrable for the [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{\varrho,2}`$ of $`F`$, and

```math
\mathcal Q_\varrho(p,q;W_Z,\varphi)=\int_G f(l)\,d\mathsf m_{\varrho,2}(l),
```

where $`\mathcal Q_\varrho`$ is the [floor form](../definitions/grh_floor_form.md) of $`F`$ at floor $`\varrho`$.

## Proof

Throughout, $`J=J_T`$, $`n=\varrho+1`$ (the [frame length](../definitions/grh_shape_n.md)), $`W=W_Z`$, and $`M(x)`$ is the matrix of $`x\in G`$. For $`l\in\mathbb N`$, $`H_l\le G`$ is the subgroup fixing every basis vector of floor below $`l`$ and $`Q_l\le G`$ is the subgroup unitriangular on the first $`l`$ frame vectors. Write $`\mathsf H=H_{\varrho+1}`$ and let $`\mathsf U`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md). Put $`w_p=w_{T,\varrho}(p)`$ and $`w_q=w_{T,\varrho}(q)`$, and let $`d=w_q^{-1}w_p`$ be the [Weyl ratio](../definitions/grh_weyl_ratio.md). Write $`\theta_l`$ for the [floor measures](../definitions/grh_floor_measure.md), $`\eta_l`$ for the [Heisenberg measures](../definitions/grh_heisenberg_measure.md) and $`\theta_{\ge l}`$ for the [upper measures](../definitions/grh_upper_measure.md). Put $`\theta=\theta_\varrho`$ (the measure $`\theta`$ of the level), $`\mathsf m=\mathsf m_{\varrho,2}`$ and $`\mathsf m'=\mathsf m_{0,\varrho}`$. For $`a\in[0,\infty]`$, $`a^{\mathbb R}`$ is its real value, with $`\infty^{\mathbb R}=0`$. Complex integrals are total Bochner integrals, with value $`0`$ for a nonintegrable integrand. Hence constant factors and complex conjugation commute with them unconditionally.

**Step 0 (standing facts).**

(a) *Topology.* $`G`$ is topologized as a subgroup of $`\mathrm{GL}_I(A)`$, that is, by the pairs $`(M(x),M(x^{-1}))`$. The involution is continuous (a requirement of the [integral place](../definitions/grh_integral_place.md)). Hence $`M(x^{-1})=J^{-1}M(x)^*J`$ is a continuous function of $`M(x)`$. So $`x\mapsto M(x)`$ is a homeomorphism of $`G`$ onto $`\{X\in\mathrm{Mat}_I(A):X^*JX=J\}`$. This set is closed, and each of its elements is invertible, with inverse $`J^{-1}X^*J`$. Since $`A`$ is locally compact Polish, $`G`$ is locally compact and second countable. In particular the Borel $`\sigma`$-algebra of $`G\times G`$ is the product $`\sigma`$-algebra, so maps built from group operations, $`W`$ and $`\varphi`$ are jointly measurable. For a [gauge](../definitions/grh_gauge.md) with [size](../definitions/grh_size_2.md) sets $`B_j`$, put $`S_j=\{y\in G: M(y)\text{ has size }j\}`$. Every $`B_j`$ is compact, so $`S_j`$ is homeomorphic to the intersection of the closed set above with the compact set $`B_j^{I\times I}`$. Hence $`S_j`$ is compact. Next, $`F`$ is a lattice level, so $`J\in\mathrm{GL}_I(R)`$ and $`R`$ is stable under the involution. Thus $`M(x)\in\mathrm{Mat}_I(R)`$ implies $`M(x^{-1})=J^{-1}M(x)^*J\in\mathrm{Mat}_I(R)`$. So $`\Gamma_J(1)=\{x\in G:M(x)\in\mathrm{Mat}_I(R)\}`$. As $`R`$ is compact and open, $`\Gamma_J(1)`$ is an open and compact subgroup of $`G`$, and it is nonempty.

(b) *Measures.* The measures $`\theta,\mu_H`$ of the level are s-finite. The Heisenberg measures and Weyl laws are pushforwards of Haar volumes with densities. Convolution (the pushforward of the product under multiplication) preserves s-finiteness. Hence all floor, upper and stack measures are s-finite, and so are all finite products of them. So Tonelli's theorem holds for them, and Fubini's theorem holds for integrable functions. The factors of a product of s-finite measures may be permuted and regrouped. For Borel $`\Psi\ge0`$ the convolution formula reads $`\int\Psi\,d(\mu*\mu')=\int\!\int\Psi(ab)\,d\mu(a)\,d\mu'(b)`$, and $`\delta_1`$ is a two-sided unit for $`*`$.

(c) *The functions.* By [the cut property of the finite Bessel vector](grh_is_cut_bessel_vector.md), $`W`$ is a cut [Bessel function](../definitions/grh_is_bessel.md) for $`F`$. So $`W`$ is measurable and bounded, say $`\|W(y)\|\le C`$ for all $`y`$. Moreover, whenever $`W(x)\ne0`$ there is $`u\in\mathsf U`$ with $`ux\in B_{\mathrm{box}}`$. The entry $`Z_T(x)_{\varrho\varrho}`$ is a linear combination of entries of $`M(x)`$, and $`\psi`$ is continuous with $`|\psi|=1`$. So $`\varphi`$ is continuous and $`|\varphi|=1`$.

(d) *Group facts.* $`\mathsf H\subseteq H_\varrho`$, since $`H_{\varrho+1}`$ fixes more basis vectors. By [the intersection lemma](grh_unitri_group_inf_floor_group_last.md), $`Q_{\varrho+1}\cap H_\varrho=H_n=\mathsf H`$.
- (I1) Let $`s\in H_\varrho`$ and $`w\in\{w_p,w_q\}`$. [The commutation lemma](grh_weyl_elem_mul_left_comm.md) with $`l=\varrho`$ and $`g=1`$ gives $`ws=sw`$ and $`w^{-1}s=sw^{-1}`$.
- (I2) Let $`h,k\in\mathsf H`$ and $`y\in G`$. Then $`\varphi(hyk)=\varphi(y)`$, by [the invariance of the diagonal frame Gram entry](grh_frame_gram_diag_mul.md) with $`b=\varrho`$ (the [top index](../definitions/grh_shape_top.md)) and elements of $`Q_{\varrho+1}\cap H_\varrho=\mathsf H`$, applied on the left and on the right.

(e) *Supports.* $`\theta`$-a.e. $`\sigma`$ lies in $`H_\varrho`$ ([support of floor measures](grh_ae_floor_measure_mem.md), $`l=\varrho`$). $`\mu_H`$-a.e. $`h`$ lies in $`\mathsf H`$ (the [level](../definitions/grh_level_2.md) axioms). $`\mathsf m`$-a.e. $`l`$ lies in $`H_\varrho`$ ([support of stack measures](grh_ae_stack_measure_mem.md), $`l=\varrho`$, $`i=2`$).

(f) *Measure identities.* $`\eta_a=\delta_1`$ for $`a\ge\varrho`$, and $`\theta_{\varrho+1}=\mu_H`$. Unwinding the recursions in the [stack measure](../definitions/grh_stack_measure.md) and [descending convolution](../definitions/grh_desc_conv.md) definitions gives

```math
\mathsf m=(\delta_1*(\delta_1*\mu_H))*(\delta_1*\theta)=\mu_H*\theta,\qquad\theta_{\ge\varrho}=(\delta_1*\mu_H)*\theta=\mathsf m,\qquad\theta_{\ge\varrho+1}=\delta_1*\mu_H=\mu_H.
```

By [the splitting of descending convolutions](grh_desc_conv_add.md) with $`a=0`$, $`i=\varrho`$, $`j=2`$ (the factors $`\eta_a*\theta_a`$ are s-finite), $`\mathsf M=\mathsf m_{0,\varrho+2}=\mathsf m*\mathsf m'`$. By [right translation invariance of the top stack measure](grh_stack_measure_mconv_dirac.md) with $`l=\varrho`$, $`i=2`$, we have $`\mathsf m*\delta_s=\mathsf m`$ for $`s\in H_\varrho`$. That is, $`\int\Psi(l)\,d\mathsf m(l)=\int\Psi(ls)\,d\mathsf m(l)`$ for Borel $`\Psi\ge0`$.

**Claim 1 ($`\mathsf M`$ is a finite multiple of a Haar measure).** There are $`d_0\in[0,\infty)`$ and a left Haar measure $`\nu`$ on $`G`$ with $`\mathsf M=d_0\nu`$. Consequently $`\mathsf M`$ is left invariant and finite on compact sets.

*Proof.* As a [standard level](../definitions/grh_is_std_level.md), $`F`$ provides a left Haar measure $`\nu`$ that is also right invariant. It is finite on compacts and positive on nonempty open sets, and it is $`\sigma`$-finite because $`G`$ is $`\sigma`$-compact. By [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md), $`\int\Psi(yx)\,d\mathsf M(y)=\int\Psi\,d\mathsf M`$ for every $`x\in G`$ and Borel $`\Psi\ge0`$. Let $`\lambda`$ be either $`\mathsf M`$ or $`\nu`$; both are s-finite and right invariant. For Borel $`f,g\ge0`$ on $`G`$, Tonelli's theorem gives

```math
\int f\,d\lambda\int g\,d\nu=\int_x f(x)\int_y g(xy)\,d\nu(y)\,d\lambda(x)=\int_y\int_x f(xy^{-1})g(x)\,d\lambda(x)\,d\nu(y)=\int g\,d\lambda\int f(y^{-1})\,d\nu(y).\qquad\text{(★)}
```

The first equality is left invariance of $`\nu`$. In the second, Tonelli's theorem is followed by right invariance of $`\lambda`$ under $`x\mapsto xy^{-1}`$. In the third, Tonelli's theorem is followed by right invariance of $`\nu`$: substituting $`y\mapsto yx`$ turns $`f(xy^{-1})`$ into $`f(y^{-1})`$. Let $`K=\Gamma_J(1)`$; by Step 0(a), $`0<\nu(K)<\infty`$. Put $`g=\mathbf 1_K`$ and $`f=\mathbf 1_E`$ for a Borel set $`E`$. With $`\lambda=\nu`$, (★) gives $`\nu(E)\nu(K)=\nu(K)\nu(E^{-1})`$, so $`\nu(E^{-1})=\nu(E)`$. With $`\lambda=\mathsf M`$, (★) gives $`\mathsf M(E)\nu(K)=\mathsf M(K)\nu(E^{-1})=\mathsf M(K)\nu(E)`$. Hence $`\mathsf M=d_0\nu`$ with $`d_0=\mathsf M(K)/\nu(K)`$. The standard level has $`B_{\mathrm{box}}=\Gamma_J(1)=K`$, so [the box bound](grh_group_measure_box_set_le.md) gives $`\mathsf M(K)\le1+2^{-n}`$, whence $`d_0<\infty`$. $`\square`$

**Claim 2 (a common gauge).** There is a gauge $`\Gamma`$ for $`F`$ such that $`p`$ and $`q`$ are both [heads of length](../definitions/grh_is_head.md) $`\varrho`$ for its size.

*Proof.* Let $`C_0\subseteq A`$ be the finite set of elements $`(\prod_{a< l}p_a)^{-1}`$ and $`(\prod_{a< l}q_a)^{-1}`$ for $`0\le l\le\varrho`$; it contains $`1`$ (case $`l=0`$). The map $`\alpha\mapsto(\bar\alpha\alpha c)_{c\in C_0}`$ from $`A`$ to $`A^{C_0}`$ is continuous and sends $`0`$ into the open set $`R^{C_0}`$. So there is an open neighbourhood $`V`$ of $`0`$ with $`\bar\alpha\alpha c\in R`$ for all $`\alpha\in V`$ and $`c\in C_0`$. The nonunits form a $`\mathrm{vol}_A`$-null set ([integral place](../definitions/grh_integral_place.md) axioms), and the Haar measure $`\mathrm{vol}_A`$ charges every nonempty open set. Hence $`V`$ contains a unit $`\alpha`$. Then $`\beta=\bar\alpha\alpha`$ is a unit, $`\bar\beta=\beta`$, and $`\beta=\beta\cdot1\in R`$. By [the gauge of a standard level](grh_is_std_level_gauge.md) there is a gauge $`\Gamma`$ whose size has $`B_1=\{x\in A:\beta x\in R\}`$. Every $`c\in C_0`$ lies in $`B_1`$, which says exactly that $`p`$ and $`q`$ are heads of length $`\varrho`$. $`\square`$

Fix this $`\Gamma`$ from now on, and put $`S=S_{60n^2}`$, a compact set by Step 0(a), with $`\mathsf M(S)<\infty`$ by Claim 1.

**Claim 3 (matrix size bound).** Let $`p'`$ be a head of length $`\varrho`$ for $`\Gamma`$, let $`x\in H_\varrho`$, and let $`y\in G`$ with $`W(y)\ne0`$ and $`W((w_{T,\varrho}(p')x)^{-1}y)\ne0`$. Then $`y\in S`$.

*Proof.* Write $`w=w_{T,\varrho}(p')`$. By Step 0(c) there is $`u\in\mathsf U`$ with $`uy\in B_{\mathrm{box}}`$. There is also $`u'\in\mathsf U`$ with $`u'x^{-1}(w^{-1}y)\in B_{\mathrm{box}}`$. Since $`\mathsf U\subseteq Q_\varrho`$ ([unipotent elements are unitriangular](grh_mem_unitri_group_of_mem_bessel_u.md)), $`x^{-1}(w^{-1}y)`$ is [near](../definitions/grh_is_near.md) at $`\varrho`$. As $`x^{-1}\in H_\varrho`$, [removing a floor-group factor](grh_of_floor_group_mul.md) (with $`i=j=\varrho`$) shows that $`w^{-1}y`$ is near at $`\varrho`$: there is $`\eta\in Q_\varrho`$ with $`\eta w^{-1}y\in B_{\mathrm{box}}`$. Now apply [the size bound from a head](grh_has_mat_size_of_is_head.md) with $`j=\varrho`$, $`K=B_{\mathrm{box}}`$, $`g=y`$ and $`s=u`$. Its hypotheses hold: every element of $`B_{\mathrm{box}}`$ has size $`1`$ (gauge axiom); $`\varrho\le\varrho`$; the element $`\eta`$ just found; $`u\in Q_\varrho`$ with $`uy\in B_{\mathrm{box}}`$; $`J`$ is a Hermitian unit; $`p'`$ is a head of length $`\varrho`$; and $`u\in\mathsf U=\mathcal N_{<\varrho}`$ ([equality of unipotent subgroups](grh_unipotent_below_eq_bessel_u.md), $`\varrho\le\varrho`$). It gives that $`M(y)`$ has size $`60n^2`$. $`\square`$

**Claim 4 (inner product of correlations).** For $`l\in H_\varrho`$,

```math
\bigl\langle\mathcal C_{\mathsf M}(W,w_pl^{-1}),\mathcal C_{\mathsf M}(W,w_ql^{-1})\bigr\rangle=\int_{G\times G}\langle W(x),W(y)\rangle\,\bigl\langle W(lw_q^{-1}y),W(lw_p^{-1}x)\bigr\rangle\,d(\mathsf M\otimes\mathsf M)(x,y).
```

*Proof.* Put $`\gamma_p=w_pl^{-1}`$ and $`\gamma_q=w_ql^{-1}`$, so that $`\gamma_p^{-1}=lw_p^{-1}`$ and $`\gamma_q^{-1}=lw_q^{-1}`$. By the [Bessel correlation](../definitions/grh_bessel_correlation.md) definition, the $`(i,j)`$ coordinate of $`\mathcal C_{\mathsf M}(W,\gamma_p)`$ is $`\int a_{ij}\,d\mathsf M`$ with $`a_{ij}(y)=W_i(y)\overline{W_j(\gamma_p^{-1}y)}`$. The function $`a_{ij}`$ is measurable and bounded by $`C^2`$. If $`a_{ij}(y)\ne0`$, then $`W(y)\ne0`$ and $`W((w_pl^{-1})^{-1}y)\ne0`$, so $`y\in S`$ by Claim 3 (head $`p`$, element $`l^{-1}\in H_\varrho`$). Thus $`a_{ij}`$ vanishes off $`S`$ and is $`\mathsf M`$-integrable. The same holds for $`b_{ij}(y)=W_i(y)\overline{W_j(\gamma_q^{-1}y)}`$, using the head $`q`$. Hence

```math
\overline{\textstyle\int a_{ij}}\,\textstyle\int b_{ij}=\displaystyle\int_{G\times G}\overline{W_i(x)}W_j(\gamma_p^{-1}x)\,W_i(y)\overline{W_j(\gamma_q^{-1}y)}\,d(\mathsf M\otimes\mathsf M)(x,y),
```

with an integrable integrand. Summing over the finitely many $`(i,j)`$ gives the claim, because

```math
\sum_{i,j}\overline{W_i(x)}W_i(y)\,W_j(\gamma_p^{-1}x)\overline{W_j(\gamma_q^{-1}y)}=\langle W(x),W(y)\rangle\,\langle W(\gamma_q^{-1}y),W(\gamma_p^{-1}x)\rangle.\qquad\square
```

**Step 1 (the pointwise formula for $`f`$).** Write $`\kappa(r,r')=\kappa_\varrho(r,r')`$ for the [head density](../definitions/grh_head_density.md). Since $`\mathrm{mod}_A`$ is a multiplicative monoid homomorphism, $`\mathrm{mod}_A(p_aq_a)=\mathrm{mod}_A(p_a\cdot1)\mathrm{mod}_A(q_a\cdot1)`$. Moreover $`(uv)^{1/2}=u^{1/2}v^{1/2}`$ for all $`u,v\in[0,\infty]`$. Hence, factor by factor, $`\kappa(p,q)=\kappa(p,1)\kappa(q,1)`$ in $`[0,\infty]`$, and $`\kappa(p,q)^{\mathbb R}=\kappa(p,1)^{\mathbb R}\kappa(q,1)^{\mathbb R}`$. The scalars $`\kappa(\cdot,1)^{\mathbb R}`$ are real, so $`\langle\mathcal J(p,l),\mathcal J(q,l)\rangle=\kappa(p,q)^{\mathbb R}\langle\mathcal C_{\mathsf M}(W,w_pl^{-1}),\mathcal C_{\mathsf M}(W,w_ql^{-1})\rangle`$. Define, on $`G^3`$,

```math
\Phi_1(l,x,y)=\varphi(l^{-1})\,\langle W(x),W(y)\rangle\,\bigl\langle W(lw_q^{-1}y),W(lw_p^{-1}x)\bigr\rangle.
```

By Claim 4, for every $`l\in H_\varrho`$,

```math
f(l)=\kappa(p,q)^{\mathbb R}\,F_1(l),\qquad F_1(l)=\int_{G\times G}\Phi_1(l,x,y)\,d(\mathsf M\otimes\mathsf M)(x,y).\qquad\text{(1)}
```

By Step 0(e), (1) holds for $`\mathsf m`$-a.e. $`l`$.

**Step 2 (integrability of $`\Phi_1`$).** $`\Phi_1`$ is measurable by Step 0(a),(c). By Tonelli's theorem, $`\int|\Phi_1|\,d(\mathsf m\otimes\mathsf M\otimes\mathsf M)=\int N\,d(\mathsf M\otimes\mathsf M)`$, where $`N(x,y)=\int|\Phi_1(l,x,y)|\,d\mathsf m(l)`$.

- *Support.* Suppose $`N(x,y)\ne0`$. Then $`\Phi_1(l,x,y)\ne0`$ on a set of positive $`\mathsf m`$-measure, hence by Step 0(e) for some $`l\in H_\varrho`$. Then $`W(x)`$, $`W(y)`$, $`W((w_pl^{-1})^{-1}x)`$ and $`W((w_ql^{-1})^{-1}y)`$ are all nonzero. Claim 3 with the element $`l^{-1}\in H_\varrho`$ and the heads $`p`$ and $`q`$ gives $`x,y\in S`$. So $`N=0`$ off $`S\times S`$.
- *Bound.* By [the self-pairing lemma](grh_is_pairing_kernel_self.md) (with $`j=0`$ and the gauge $`\Gamma`$), $`k(a,b)=\langle W(a),W(b)\rangle`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md). Its condition 4 at $`\ell=\varrho`$ gives $`e<\infty`$ with $`\int\|k(lg,lb)\|\,d\theta_{\ge\varrho}(l)\le e`$ for all $`g,b\in G`$. Since $`\theta_{\ge\varrho}=\mathsf m`$ (Step 0(f)) and $`|\varphi|=1`$, taking $`g=w_q^{-1}y`$ and $`b=w_p^{-1}x`$ gives $`N(x,y)\le|\langle W(x),W(y)\rangle|\,e\le C^2e`$.

Hence $`\int|\Phi_1|\le C^2e\,\mathsf M(S)^2<\infty`$, and $`\Phi_1`$ is integrable for $`\mathsf m\otimes\mathsf M\otimes\mathsf M`$.

**Step 3 (integrability of $`f`$ and the first reading).** By Fubini's theorem and Step 2, $`F_1`$ is $`\mathsf m`$-integrable and $`\int F_1\,d\mathsf m=\int\Phi_1\,d(\mathsf m\otimes\mathsf M\otimes\mathsf M)`$. By (1), $`f`$ agrees $`\mathsf m`$-a.e. with the integrable function $`\kappa(p,q)^{\mathbb R}F_1`$. Hence $`f`$ is integrable for $`\mathsf m=\mathsf m_{\varrho,2}`$, and

```math
\int f\,d\mathsf m_{\varrho,2}=\kappa(p,q)^{\mathbb R}\int\Phi_1\,d(\mathsf m\otimes\mathsf M\otimes\mathsf M).\qquad\text{(2)}
```

This proves the integrability assertion.

**Claim 5 (equal laws).** On $`G^6`$ with the measure $`\mathbb P_2=\mu_H\otimes\theta\otimes\mu_H\otimes\theta\otimes\mathsf M\otimes\mathsf m'`$ in the variables $`(k,\tau,h,\sigma,x,y)`$, put $`z=k\tau w_p^{-1}y`$ and

```math
\Phi_2(k,\tau,h,\sigma,x,y)=\varphi(\sigma\tau^{-1})\,\langle W(h\sigma y),W(h\sigma yx)\rangle\,\langle W(dzx),W(z)\rangle.
```

Then for every Borel $`\Psi\colon\mathbb C\to[0,\infty]`$, $`\int\Psi\circ\Phi_1\,d(\mathsf m\otimes\mathsf M\otimes\mathsf M)=\int\Psi\circ\Phi_2\,d\mathbb P_2`$.

*Proof.* $`\Phi_2`$ is measurable by Step 0(a),(c). We transform the left side.

*Shear.* For Borel $`\Xi\ge0`$ on $`G\times G`$, left invariance of $`\mathsf M`$ (Claim 1) and Tonelli's theorem give $`\int\!\int\Xi(x,y)\,d\mathsf M(x)\,d\mathsf M(y)=\int\!\int\Xi(y,yx)\,d\mathsf M(x)\,d\mathsf M(y)`$. Indeed, for fixed $`y`$, $`x\mapsto yx`$ preserves $`\mathsf M`$. Hence the left side equals

```math
\int_l\int_y\int_x\Psi\bigl(\varphi(l^{-1})\langle W(y),W(yx)\rangle\langle W(lw_q^{-1}yx),W(lw_p^{-1}y)\rangle\bigr)\,d\mathsf M(x)\,d\mathsf M(y)\,d\mathsf m(l).
```

*Expanding $`y`$.* By Step 0(f), $`\mathsf M=(\mu_H*\theta)*\mathsf m'`$. The convolution formula, applied twice, replaces $`y\sim\mathsf M`$ by $`h\sigma y`$ with $`h\sim\mu_H`$, $`\sigma\sim\theta`$ and $`y\sim\mathsf m'`$. After reordering by Tonelli's theorem, the left side equals $`\int_x\int_y\int_\sigma\int_h I(x,y,\sigma,h)\,d\mu_H(h)\,d\theta(\sigma)\,d\mathsf m'(y)\,d\mathsf M(x)`$, where

```math
I=\int\Psi\bigl(\varphi(l^{-1})\,a\,\langle W(lw_q^{-1}h\sigma yx),W(lw_p^{-1}h\sigma y)\rangle\bigr)\,d\mathsf m(l),\qquad a=\langle W(h\sigma y),W(h\sigma yx)\rangle.
```

*The $`l`$-integral.* By Step 0(e), it suffices to treat $`\sigma\in H_\varrho`$ and $`h\in\mathsf H`$. Then $`s=h\sigma\in H_\varrho`$ by Step 0(d). By (I1), $`w^{-1}s=sw^{-1}`$ for $`w=w_p,w_q`$, so the arguments of $`W`$ are $`lsw_q^{-1}yx`$ and $`lsw_p^{-1}y`$. Step 0(f) with the element $`s^{-1}\in H_\varrho`$ replaces $`l`$ by $`ls^{-1}`$:

```math
I=\int\Psi\bigl(\varphi(sl^{-1})\,a\,\langle W(lw_q^{-1}yx),W(lw_p^{-1}y)\rangle\bigr)\,d\mathsf m(l).
```

Now expand $`\mathsf m=\mu_H*\theta`$, that is, $`l=k\tau`$ with $`k\sim\mu_H`$ and $`\tau\sim\theta`$. For $`\mu_H`$-a.e. $`k`$ and $`\theta`$-a.e. $`\tau`$ we have $`k\in\mathsf H`$ and $`\tau\in H_\varrho`$, so $`k\tau\in H_\varrho`$. Then:
- $`\varphi(s(k\tau)^{-1})=\varphi(h\cdot\sigma\tau^{-1}\cdot k^{-1})=\varphi(\sigma\tau^{-1})`$ by (I2);
- with $`z=k\tau w_p^{-1}y`$, (I1) gives $`k\tau w_q^{-1}=w_q^{-1}k\tau`$ and $`w_pk\tau w_p^{-1}=k\tau`$. Hence $`dz=w_q^{-1}(w_pk\tau w_p^{-1})y=w_q^{-1}k\tau y`$, so $`k\tau w_q^{-1}yx=dzx`$, while $`k\tau w_p^{-1}y=z`$.

Therefore $`I=\int_\tau\int_k\Psi(\Phi_2(k,\tau,h,\sigma,x,y))\,d\mu_H(k)\,d\theta(\tau)`$ for $`\theta`$-a.e. $`\sigma`$ and $`\mu_H`$-a.e. $`h`$. Integrating over $`(h,\sigma,y,x)`$ and reordering by Tonelli's theorem gives $`\int\Psi\circ\Phi_2\,d\mathbb P_2`$. $`\square`$

**Step 4 (the second reading).** By Claim 5, the pushforwards of $`\mathsf m\otimes\mathsf M\otimes\mathsf M`$ by $`\Phi_1`$ and of $`\mathbb P_2`$ by $`\Phi_2`$ coincide. Taking $`\Psi=|\cdot|`$ shows that $`\Phi_2`$ is $`\mathbb P_2`$-integrable. By the change of variables for this common law $`\Lambda`$ on $`\mathbb C`$, $`\int\Phi_1=\int z\,d\Lambda(z)=\int\Phi_2\,d\mathbb P_2`$. Now apply Fubini's theorem to the integrable $`\Phi_2`$, after regrouping $`\mathbb P_2`$ as $`(\mathsf M\otimes\mathsf m')\otimes(\theta\otimes\theta\otimes\mu_H\otimes\mu_H)`$ in the order $`(x,y),\sigma,\tau,h,k`$. This gives

```math
\int\Phi_2\,d\mathbb P_2=\int_{G\times G}\int_\sigma\int_\tau\int_h\int_k\Phi_2\,d\mu_H(k)\,d\mu_H(h)\,d\theta(\tau)\,d\theta(\sigma)\,d(\mathsf M\otimes\mathsf m')(x,y).
```

Here the iterated inner integrals agree with the integrals of the integrable sections outside a null set of the outer variables. For $`b\in\{1,d\}`$ let $`K_b(u,v)=\int\langle W(hu),W(bhv)\rangle\,d\theta_{\ge\varrho+1}(h)=\int\langle W(hu),W(bhv)\rangle\,d\mu_H(h)`$ (Step 0(f)). These are the kernels $`\mathrm{av}_{\ge\varrho+1}\langle W,W\rangle_b`$ of the floor form at $`j=\varrho`$ (the [upper averages](../definitions/grh_upper_pairing.md) of the [translate pairings](../definitions/grh_translate_pairing.md), as in the [form integrand](../definitions/grh_form_integrand_one.md)). Put $`v=\tau w_p^{-1}y`$, so $`z=kv`$. Then $`\langle W(dzx),W(z)\rangle=\overline{\langle W(kv),W(dkvx)\rangle}`$. Pulling out constant factors and conjugation, for all $`(\sigma,\tau,x,y)`$,

```math
\int_h\int_k\Phi_2\,d\mu_H(k)\,d\mu_H(h)=\varphi(\sigma\tau^{-1})\,K_1(\sigma y,\sigma yx)\,\overline{K_d(\tau w_p^{-1}y,\tau w_p^{-1}yx)}.
```

This is exactly the integrand of the [floor form](../definitions/grh_floor_form.md) $`\mathcal Q_\varrho`$ at the point $`x`$ and the variable $`g=y`$, with $`(\sigma w_p\tau^{-1})^{-1}\sigma y=\tau w_p^{-1}y`$ and $`\mathsf m_\varrho=\mathsf m'`$. The outer integral is against $`\mathsf M\otimes\mathsf m_\varrho`$, with $`x\sim\mathsf M`$ and $`g\sim\mathsf m_\varrho`$. Hence

```math
\kappa(p,q)^{\mathbb R}\int\Phi_2\,d\mathbb P_2=\mathcal Q_\varrho(p,q;W_Z,\varphi).
```

**Step 5 (conclusion).** Combine (2), $`\int\Phi_1=\int\Phi_2`$ (Step 4) and the last display:

```math
\int_Gf(l)\,d\mathsf m_{\varrho,2}(l)=\kappa(p,q)^{\mathbb R}\int\Phi_1=\kappa(p,q)^{\mathbb R}\int\Phi_2\,d\mathbb P_2=\mathcal Q_\varrho(p,q;W_Z,\varphi).
```

Together with the integrability from Step 3, this proves the statement. $`\blacksquare`$

## Formalization

```lean
lemma floorForm_top_eq_integral ξ : let φ x := P.ψ (ξ * T.frameGram x.1 𝔰.top 𝔰.top)
  let f l := φ l⁻¹ * ⟪correlation Z p l, correlation Z q l⟫_ℂ; Integrable f (F.stackMeasure 𝔰.ϱ 2) ∧
  F.floorForm 𝔰.ϱ p q Z.besselVector φ = ∫ l, f l ∂F.stackMeasure 𝔰.ϱ 2 :=
```
