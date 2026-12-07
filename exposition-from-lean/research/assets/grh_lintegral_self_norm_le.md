---
type: lemma
title: "Integral of the self-norm over positions of size one"
status: draft
source:
  kind: note
depends_on: [grh_self_norm_eq_add_succ, grh_stack_measure_zero_eq, grh_desc_conv_succ, grh_asc_conv_heisenberg_measure_invariant, grh_asc_conv_heisenberg_measure_dirac_comm, grh_ae_asc_conv_mem_unipotent_below, grh_ae_floor_measure_mem, grh_parseval_heisenberg_measure_of_box, grh_simple_root_sum_eq_zero_of_mem_bessel_h, grh_unitri_group_anti, grh_exists_floor_group_mul_unipotent_below, grh_unipotent_below_le_unitri_group, grh_conj_mem_unipotent_below, grh_lintegral_floor_weight_le, grh_level_gauge_measure_sfinite_and_right_invariant, grh_big_cell_measurable_and_conv_sfinite, grh_measurable_floor_weyl, lib_tonelli_nonnegative, grh_measurable_weighted_square_sum, grh_unipotent_below_eq_bessel_u, grh_measurable_set_is_near]
uses_definitions: [grh_place_2, grh_gauge, grh_level_2, grh_group_measure, grh_is_pairing_kernel, grh_self_norm, grh_upper_measure, grh_floor_modulus, grh_has_mat_size, grh_shape_n, grh_split_gram, grh_floor_unipotent, grh_bessel_u, grh_floor_measure, grh_heisenberg_measure, grh_asc_conv, grh_desc_conv, grh_upper_pairing, grh_weighted_square, grh_floor_weight, grh_weighted_square_sum, grh_is_near, grh_simple_root_sum, grh_vecs_of_size, grh_pivot_modulus, grh_weyl_law]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Gauge.lintegral_selfNorm_le"
  module: "New.RealPlace.LocalTheorem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/LocalTheorem.lean"
  lines: "120-175"
---

## Statement

Let $`A`$ be a commutative ring with involution, a topology, a measure-space structure, and a [place structure](../definitions/grh_place_2.md) $`P`$, with modulus $`\mathrm{mod}_A`$ and Plancherel constant $`c(A)`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, and $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape; put $`n=\varrho+1`$, the [number of frame vectors](../definitions/grh_shape_n.md). Let $`T`$ be a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$ whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is Hermitian and invertible, and write $`G`$ for the unitary group of $`J_T`$. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md) with unit $`g\in A^\times`$ and positions $`C_{\mathrm{pos}}\subseteq G`$, and assume that its [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$ is a Haar measure on $`G`$. Let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) for $`F`$ with number $`\Lambda_\Gamma`$, and let

```math
C_1(\Gamma)=\{x\in C_{\mathrm{pos}}:\ g^{-1}(x-1)\text{ has size }1\text{ for the size underlying }\Gamma\}
```

(see [matrix size](../definitions/grh_has_mat_size.md)). Let $`j\in\mathbb N`$ with $`j\le\varrho`$, let $`k\colon G\times G\to\mathbb C`$ and $`d\in G`$, and assume that $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(j,d)`$. Let $`C\in[0,\infty]`$ be the number

```math
C=\Bigl(\prod_{0\le l<\varrho}\bigl(\mathrm{mod}^{(l)}(g)\,c(A)^{|\iota|}\,\Lambda_\Gamma^{4600n}\bigr)\Bigr)\int_G^-\int_G^-|k(x,y)|^2\,d\theta_{\ge0}(y)\,d\theta_{\ge0}(x),
```

where the empty product is $`1`$, $`\mathrm{mod}^{(l)}`$ is the [floor modulus](../definitions/grh_floor_modulus.md) and $`\theta_{\ge0}`$ is the [upper measure](../definitions/grh_upper_measure.md) of $`F`$ from floor $`0`$. Then, with $`\mathsf Z_j(k;x)`$ the [self-norm](../definitions/grh_self_norm.md) of $`F`$ for $`k`$ at the position $`x`$,

```math
\int^-_{C_1(\Gamma)}\mathsf Z_j(k;x)\,d\mathsf M(x)\le n\,C .
```

## Proof

Throughout, $`g\in A^\times`$ is the unit of $`F`$, and elements of $`G`$ are denoted $`h,y,\sigma,\nu,\mu,n,t,\dots`$. Arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$. We write $`C_1=C_1(\Gamma)`$ and $`\Lambda=\Lambda_\Gamma`$.

**Step 0 (notation and standing facts).** For $`r\in\mathbb N`$ we use the subgroups of $`G`$ from the cited lemmas. $`H_r`$ fixes every basis vector of floor $`< r`$. $`\mathcal N_{< r}`$ is the block unipotent subgroup below floor $`r`$, and $`\mathcal N_r=H_r\cap\mathcal N_{< r+1}`$ is the [floor unipotent subgroup](../definitions/grh_floor_unipotent.md). $`Q_r`$ is unitriangular on the first $`r`$ frame vectors, and $`\mathsf U`$ is the [block unitriangular subgroup](../definitions/grh_bessel_u.md). We write $`\theta_r`$ for the [floor measures](../definitions/grh_floor_measure.md) and $`\eta_r`$ for the [Heisenberg measures](../definitions/grh_heisenberg_measure.md); by definition $`\eta_r=\delta_1`$ for $`r\ge\varrho`$. Let $`\alpha_r=\eta_0*\cdots*\eta_{r-1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md), so $`\alpha_0=\delta_1`$ and $`\alpha_{r+1}=\alpha_r*\eta_r`$. Let $`D_r=\theta_{r-1}*\cdots*\theta_0`$ be the [descending convolution](../definitions/grh_desc_conv.md) $`D(0,r)`$. By the definition of the [upper measure](../definitions/grh_upper_measure.md), $`\theta_{\ge0}=D_{\varrho+2}`$, and, since every $`\theta_r`$ is s-finite by (a) below, [the descending-convolution recursion](grh_desc_conv_succ.md) gives $`D_{r+1}=\theta_r*D_r`$. Write $`k_r=\mathrm{av}_{\ge r}k`$ for the [averaged kernel](../definitions/grh_upper_pairing.md). For $`r>\varrho+1`$ we have $`\theta_{\ge r}=\delta_1`$, hence $`k_r(h,y)=k(h,y)`$.

The floor constants are $`K_a=\mathrm{mod}^{(a)}(g)\,c(A)^{|\iota|}\,\Lambda^{4600n}`$. Put $`\lambda_a=K_a`$ if $`a<\varrho`$ and $`\lambda_a=1`$ otherwise, and $`\Pi_r=\prod_{a< r}\lambda_a`$. Then $`\Pi_{r+1}=\Pi_r\lambda_r`$, $`\Pi_r=\prod_{a< r}K_a`$ for $`r\le\varrho`$, and $`\Pi_{\varrho+1}=\prod_{a<\varrho}K_a`$. So

```math
c=\Pi_{\varrho+1}\int_G^-\!\int_G^-|k(h,y)|^2\,d\theta_{\ge0}(y)\,d\theta_{\ge0}(h).
```

For a position $`x`$ write $`\mathsf A_r(h;x)=\wp_r(h,hx)\,|k_{r+1}(h,hx)|^2`$ for the [weighted square](../definitions/grh_weighted_square.md), where $`\wp_r`$ is the [floor weight](../definitions/grh_floor_weight.md). Write $`\mathsf b_r`$ for the [weighted square sum](../definitions/grh_weighted_square_sum.md) and $`\mathsf Z_r(x)=\mathsf Z_r(k;x)=\int^-\mathsf b_r\,dD_r`$. Note that $`\mathsf b_r=0`$ for $`r\ge n`$.

(a) *Measures and convolution.* Part 1 of [S-finiteness of the floor measures of a level](grh_level_gauge_measure_sfinite_and_right_invariant.md) applies to $`F`$ because $`A`$ has a place structure and $`J_T`$ is Hermitian and invertible. In particular, for $`r<\varrho`$ the floor measure is $`\theta_r=\omega_r*\eta_r`$. The [Weyl law](../definitions/grh_weyl_law.md) $`\omega_r`$ is the pushforward of $`w(c)\,dc`$ by the inverse single-floor Weyl map, where $`dc`$ is additive Haar volume and $`w(c)=\mathrm{mod}_A(c)^{|\kappa|+1+2(\varrho-r-1)}`$ is nonnegative and measurable by the place axiom for the modulus. The pushforward map is measurable by [measurability of the floor Weyl map](grh_measurable_floor_weyl.md) under the same place and form hypotheses, and by continuity of inversion.

Local compactness and second countability give a countable compact cover of $`A`$. Subtracting the preceding members of the cover from each member gives a measurable partition $`(E_i)_{i\ge1}`$ with $`dc(E_i)<\infty`$. For each $`i,q\ge1`$, the measure with density $`\mathbf 1_{E_i}(\min(w,q)-\min(w,q-1))`$ has mass at most $`dc(E_i)`$. On each $`E_i`$ the partial sums telescope to $`\min(w,q)`$, which increases to $`w`$ even where $`w=\infty`$. Thus the finite measures sum to $`w(c)\,dc`$ by monotone convergence, and their pushforwards are finite measures summing to $`\omega_r`$. The Heisenberg factor $`\eta_r`$ is s-finite by [part 3 of the Bruhat measure facts](grh_big_cell_measurable_and_conv_sfinite.md), again for the same place and Hermitian invertible form. Convolution preserves s-finiteness because the product of the two measures is the countable sum of the products of their finite summands, and each such product has finite pushforward under multiplication. This covers the lower-floor branch. At $`r=\varrho`$ and $`r=\varrho+1`$ the level supplies the s-finite measures $`\theta`$ and $`\mu_H`$, and above these floors the measure is $`\delta_1`$. These floor measures give the s-finite family for the descending-convolution recursion, and the Heisenberg measures give the s-finite family for the ascending convolution. By [parts 6 and 7 of the convolution facts](grh_big_cell_measurable_and_conv_sfinite.md), $`D_r`$ and every upper measure are s-finite by part 6, and $`\alpha_r`$ is s-finite by part 7. The convolution $`\mu*\mu'`$ is the pushforward of $`\mu\otimes\mu'`$ under multiplication. For s-finite $`\mu,\mu'`$ and measurable $`f\ge0`$, apply [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) to $`(t,t')\mapsto f(tt')`$ for each pair of finite summands of the measures and sum by monotone convergence to obtain

```math
\int f\,d(\mu*\mu')=\int\!\!\int f(tt')\,d\mu(t)\,d\mu'(t')=\int\!\!\int f(tt')\,d\mu'(t')\,d\mu(t).\qquad\text{(C)}
```

In particular $`\int f\,d(\delta_s*\mu)=\int f(st)\,d\mu(t)`$ and $`\int f\,d(\mu*\delta_s)=\int f(ts)\,d\mu(t)`$. Applying (C) twice to either grouping of a threefold convolution gives the same integral by associativity of group multiplication, so convolution is associative. Consequently:

(S) if $`\delta_s*\mu=\mu*\delta_t`$, then $`\int f\,d\mu=\int f(s^{-1}xt)\,d\mu(x)`$ for measurable $`f\ge0`$. To see this, apply (C) to $`x\mapsto f(s^{-1}x)`$ on both sides of $`\delta_s*\mu=\mu*\delta_t`$.

Since $`\mathsf M`$ is a Haar measure, $`\int f(h^{-1}x)\,d\mathsf M(x)=\int f\,d\mathsf M`$ for every $`h\in G`$ and measurable $`f\ge0`$. The group $`G`$ is a subspace of a matrix space over the Polish ring $`A`$ (see the [place structure](../definitions/grh_place_2.md)). So $`G`$ is a Hausdorff topological group with continuous operations (inversion is $`x\mapsto J_T^{-1}x^*J_T`$) and its Borel structure. Singletons are measurable, and $`\int f\,d\delta_1=f(1)`$.

(b) *Measurability.* (i) $`C_1`$ is measurable. Indeed, $`C_{\mathrm{pos}}`$ is measurable by the definition of a [level](../definitions/grh_level_2.md). The size set $`B_1`$ of the [gauge](../definitions/grh_gauge.md) is compact in the Hausdorff space $`A`$, hence closed. The entries of $`g^{-1}(x-1)`$ are continuous in $`x`$. The size-one condition is a finite intersection of the closed entry conditions. Its intersection with $`C_{\mathrm{pos}}`$ is $`C_1`$ and is measurable. (ii) The map $`(h,y)\mapsto k_r(h,y)`$ is jointly measurable. Apply [part 1 of the parameter-integral facts](grh_big_cell_measurable_and_conv_sfinite.md) with target $`\mathbb C`$, the s-finite measure $`\theta_{\ge r}`$, and the jointly measurable integrand $`(t,h,y)\mapsto k(th,ty)`$ (condition 1 of a [pairing kernel](../definitions/grh_is_pairing_kernel.md)). (iii) The map $`(h,x)\mapsto\wp_r(h,hx)`$ is measurable. For each $`a`$, work in the product of $`G\times G`$ with the coordinate subspace $`\{w:w_{e_b^*}=0\ (b< a)\}`$. In this product the conditions $`h^{-1}w\in\mathcal B`$ and $`g^{-1}(h^{-1}w-(hx)^{-1}w)\in\mathcal B`$ define an open set by continuity and openness of $`\mathcal B`$. Its image under the open coordinate projection $`(h,x,w)\mapsto(h,x,w_{e_a^*})`$ is the open set $`\{(h,x,c):c\in\mathfrak g_a(h,hx)\}`$. Second countability makes this open set measurable in the product $`\sigma`$-algebra. By Tonelli with the s-finite additive Haar volume, $`(h,x)\mapsto\mathrm{vol}(\mathfrak g_a(h,hx))`$ is measurable, and the finite product of the indicated powers is measurable. (iv) Hence $`(h,x)\mapsto\mathsf A_r(h;x)`$ is measurable, and so are the functions $`W_r,\Phi_r`$ of Step 1 (by Tonelli). The [weighted square sum is jointly measurable](grh_measurable_weighted_square_sum.md) for the pairing kernel $`k`$ over $`F`$. Integrating it against the s-finite $`D_r`$ gives a measurable $`\mathsf Z_r`$ by Tonelli. The lower integrals of $`\mathsf Z_r`$ over $`C_1`$ thus agree with the nonnegative Lebesgue integrals against $`\mathsf M|_{C_1}`$.

(c) *Phase invariance.* For $`r\in\mathbb N`$, $`n,n'\in\mathcal N_{< r}`$ and $`h,y\in G`$, condition 2 of a pairing kernel (with $`\ell=r`$) and $`|\psi|=1`$ give $`|k_{r+1}(nh,n'y)|=|k_{r+1}(h,y)|`$.

(d) *Three facts from the definitions.*

(d1) If $`j\le l`$, then $`H_l\subseteq H_j`$, since an element fixing all basis vectors of floor $`< l`$ fixes those of floor $`< j`$. Of the five conditions for a pairing kernel, only condition 3 involves $`j`$, and it involves $`j`$ only through $`H_j`$. So $`k`$ is also a pairing kernel for $`(l,d)`$.

(d2) $`\mathcal N_{< r}\subseteq\mathcal N_{< r+1}`$. For $`r\ge\varrho`$, both subgroups equal $`\mathsf U`$ by [equality of the floor-defined and Bessel unipotent subgroups](grh_unipotent_below_eq_bessel_u.md). For $`r<\varrho`$, let $`L_r(i)=\mathrm{lev}(i)`$ if $`\mathrm{fl}(i)< r`$ and $`L_r(i)=\varrho`$ otherwise. Define $`\phi_r(v)=v`$ if $`v< r`$ or $`v>2\varrho-r`$, and $`\phi_r(v)=\varrho`$ otherwise. Then $`L_r=\phi_r\circ L_{r+1}`$, case by case:
- For $`\mathrm{fl}(i)=a< r`$ the level is $`a< r`$ or $`2\varrho-a>2\varrho-r`$.
- For $`\mathrm{fl}(i)=r<\varrho`$ the levels are $`r`$ and $`2\varrho-r`$, and both are sent to $`\varrho`$.
- For middle indices, and for $`\mathrm{fl}(i)>r`$, the value $`\varrho`$ is sent to $`\varrho`$.

The map $`\phi_r`$ is monotone: values below $`r`$ are fixed, values in $`[r,2\varrho-r]`$ go to $`\varrho\in[r,2\varrho-r]`$ when this interval is nonempty, and values above $`2\varrho-r\ge\varrho`$ are fixed. Hence $`L_{r+1}(q)\le L_{r+1}(p)`$ implies $`L_r(q)\le L_r(p)`$. An element of $`\mathcal N_{< r}`$ has $`(p,q)`$ entry $`\delta_{pq}`$ whenever $`L_r(q)\le L_r(p)`$, so it also does whenever $`L_{r+1}(q)\le L_{r+1}(p)`$, that is, it lies in $`\mathcal N_{< r+1}`$.

(d3) $`Q_{\varrho+2}=\mathsf U`$. The clause "$`\max\{\mathrm{fl}(q),\mathrm{lev}(q)\}<\varrho+2`$ or $`\varrho+1<\varrho+2`$" always holds, so the defining condition of $`Q_{\varrho+2}`$ is $`\xi_{pq}=\delta_{pq}`$ whenever $`\mathrm{lev}(q)\le\mathrm{lev}(p)`$. That is the definition of $`\mathsf U`$.

(e) *Four auxiliary claims.*

*Claim 1 (left translation of the second factor).* Let $`r\in\mathbb N`$ and let $`\rho`$ be an s-finite measure on $`G`$ with $`\mathsf M=\alpha_r*\rho`$. Let $`s\in G`$ with $`\delta_s*\alpha_r=\alpha_r*\delta_s`$, and let $`\Phi\colon G\to[0,\infty]`$ be measurable and left $`\mathcal N_{< r}`$-invariant, that is, $`\Phi(ty)=\Phi(y)`$ for $`t\in\mathcal N_{< r}`$ and $`y\in G`$. Then $`\int\Phi(sy)\,d\rho(y)=\int\Phi\,d\rho`$.

*Proof.* We use two facts about $`\alpha_r`$: $`\alpha_r`$-a.e. $`t`$ lies in $`\mathcal N_{< r}`$ ([support lemma](grh_ae_asc_conv_mem_unipotent_below.md)), and $`\alpha_r*\delta_t=\alpha_r`$ for $`t\in\mathcal N_{< r}`$ ([invariance](grh_asc_conv_heisenberg_measure_invariant.md)).

First, $`\mathsf M`$ is $`\sigma`$-finite and nonzero. The set $`G=\{u:u^*J_Tu=J_T\}`$ is closed in the matrix space $`A^{I\times I}`$, as the preimage of a point under a continuous map into a Hausdorff space; a matrix with $`u^*J_Tu=J_T`$ is invertible because $`J_T`$ is. The ring $`A`$ is locally compact and Polish (see the [place structure](../definitions/grh_place_2.md)), hence so is $`A^{I\times I}`$, and so $`G`$ is a countable union of compact sets. A Haar measure is finite on compact sets, so $`\mathsf M`$ is $`\sigma`$-finite. A Haar measure is also positive on nonempty open sets, so $`\mathsf M(G)>0`$. Write $`G=\bigsqcup_{i\ge1}G_i`$ with $`G_i`$ measurable and $`\mathsf M(G_i)<\infty`$. Then $`f=\sum_i2^{-i}(1+\mathsf M(G_i))^{-1}\mathbf 1_{G_i}`$ is measurable, $`f(x)>0`$ for every $`x`$, and $`\int f\,d\mathsf M\le1`$. Put $`I(x)=\int f(tx)\,d\alpha_r(t)`$, which is measurable in $`x`$ by Tonelli. Since $`\mathsf M=\alpha_r*\rho`$ is nonzero, $`\alpha_r\ne0`$, and so $`I(x)>0`$ for every $`x`$.

Now let $`\rho'`$ be any s-finite measure with $`\mathsf M=\alpha_r*\rho'`$. We show
```math
\int_G\Phi(x)\,\frac{f(x)}{I(x)}\,d\mathsf M(x)=\int_G\Phi\,d\rho'.\qquad\text{(E)}
```
By (C), $`\int I\,d\rho'=\int f\,d\mathsf M<\infty`$, so $`I(x)<\infty`$ for $`\rho'`$-a.e. $`x`$. Also by (C), the left side of (E) equals $`\int\!\int\Phi(tx)f(tx)I(tx)^{-1}\,d\alpha_r(t)\,d\rho'(x)`$. Fix $`x`$ and let $`t\in\mathcal N_{< r}`$. Then $`\Phi(tx)=\Phi(x)`$. Applying (C) to $`t'\mapsto f(t'x)`$ and using $`\alpha_r*\delta_t=\alpha_r`$ gives $`I(tx)=\int f(t'tx)\,d\alpha_r(t')=I(x)`$. As $`\alpha_r`$-a.e. $`t`$ lies in $`\mathcal N_{< r}`$, the inner integral equals $`\Phi(x)I(x)^{-1}\int f(tx)\,d\alpha_r(t)=\Phi(x)`$ whenever $`0< I(x)<\infty`$, hence for $`\rho'`$-a.e. $`x`$. This proves (E).

The measure $`\delta_s*\rho`$ is s-finite. Left invariance of $`\mathsf M`$ gives $`\delta_s*\mathsf M=\mathsf M`$, and by associativity
```math
\alpha_r*(\delta_s*\rho)=(\alpha_r*\delta_s)*\rho=(\delta_s*\alpha_r)*\rho=\delta_s*\mathsf M=\mathsf M.
```
Applying (E) to $`\rho'=\delta_s*\rho`$ and to $`\rho'=\rho`$ gives $`\int\Phi\,d(\delta_s*\rho)=\int\Phi\,d\rho`$. By (C), the left side is $`\int\Phi(sy)\,d\rho(y)`$. $`\square`$

*Claim 2 (closeness).* Let $`b\in B_{\mathrm{box}}`$ and $`x_1,x_2\in C_1`$. Then the matrix $`g^{-1}\bigl(bx_1(bx_2)^{-1}-1\bigr)`$ has size $`14`$.

*Proof.* We use the axioms of the size $`(B_j)`$ of the [gauge](../definitions/grh_gauge.md), and write $`r=|I|`$ for the number of basis indices. Since $`0,1\in B_k`$ for every $`k`$, the product rule gives $`B_i\subseteq B_{i+k}`$. If $`a,a'\in B_i`$, then $`-a'\in B_i`$, and the sum of two elements of $`B_i`$ lies in $`B_{i+1}`$ because $`2\le r+1`$. So $`a-a'\in B_{i+1}`$. If $`X`$ has size $`i`$ and $`Y`$ has size $`i'`$, then each entry $`\sum_{q\in I}X_{pq}Y_{qp'}`$ of $`XY`$ is a sum of $`r`$ elements of $`B_{i+i'}`$, so $`XY`$ has size $`i+i'+1`$. If $`x\in G`$ has size $`i`$, then $`x^{-1}=J_T^{-1}x^*J_T`$. The entries of $`x^*`$ are conjugates of entries of $`x`$, so they lie in $`B_i`$; the entries of $`J_T`$ and $`J_T^{-1}`$ lie in $`B_1`$. Hence $`x^*J_T`$ has size $`i+2`$ and $`x^{-1}`$ has size $`i+4`$.

By the gauge axioms, $`b`$ has size $`1`$ and $`g\in B_1`$. By the definition of $`C_1`$, $`g^{-1}(x_1-1)`$ and $`g^{-1}(x_2-1)`$ have size $`1`$. So $`g^{-1}(x_1-x_2)=g^{-1}(x_1-1)-g^{-1}(x_2-1)`$ has size $`2`$. Each entry of $`x_2=1+g\cdot g^{-1}(x_2-1)`$ is $`\delta_{pq}+gc`$ with $`c\in B_1`$; here $`gc\in B_2`$ and $`\delta_{pq}\in B_2`$, so $`x_2`$ has size $`3`$. Hence $`bx_2`$ has size $`1+3+1=5`$ and $`(bx_2)^{-1}`$ has size $`9`$. Finally,
```math
bx_1(bx_2)^{-1}-1=bx_1(bx_2)^{-1}-bx_2(bx_2)^{-1}=b(x_1-x_2)(bx_2)^{-1}.
```
The scalar $`g^{-1}`$ commutes with matrices, so $`g^{-1}\bigl(bx_1(bx_2)^{-1}-1\bigr)=b\cdot g^{-1}(x_1-x_2)\cdot(bx_2)^{-1}`$. The factor $`b\cdot g^{-1}(x_1-x_2)`$ has size $`1+2+1=4`$, and the whole product has size $`4+9+1=14`$. $`\square`$

*Claim 3 (the top floor).* For all $`h,y\in G`$, $`k_{\varrho+1}(h,y)=\int_G k(\sigma h,\sigma y)\,d\theta_{\varrho+1}(\sigma)`$ (Bochner integral, with integrability given by conditions 1 and 4 of a pairing kernel), and $`k_{\varrho+2}=k`$.

*Proof.* By the definition of the [upper measure](../definitions/grh_upper_measure.md), $`\theta_{\ge\varrho+2}=D(\varrho+2,0)=\delta_1`$ and $`\theta_{\ge\varrho+1}=D(\varrho+1,1)=D(\varrho+2,0)*\theta_{\varrho+1}=\delta_1*\theta_{\varrho+1}=\theta_{\varrho+1}`$. The Bochner integral of $`x\mapsto k(xh',xy')`$ against $`\delta_1`$ is $`k(h',y')`$, so $`k_{\varrho+2}=k`$. The [averaged kernel](../definitions/grh_upper_pairing.md) $`k_{\varrho+1}`$ is then the displayed integral by definition. $`\square`$

*Claim 4 (Cauchy-Schwarz on the top floor).* For all $`h,y\in G`$,
```math
\Bigl(\int_G|k(\sigma h,\sigma y)|\,d\theta_{\varrho+1}(\sigma)\Bigr)^2\le\int_G|k(\sigma h,\sigma y)|^2\,d\theta_{\varrho+1}(\sigma).
```

*Proof.* Put $`f(\sigma)=|k(\sigma h,\sigma y)|`$. It is measurable, because $`k`$ is jointly measurable (condition 1 of a pairing kernel) and $`\sigma\mapsto(\sigma h,\sigma y)`$ is continuous. Let $`E=\{\sigma\in G:\sigma h\text{ is near at }\varrho+2\}`$. This is measurable by [measurability of the near set at a level](grh_measurable_set_is_near.md) for $`F`$ at $`\varrho+2`$ and continuity of right translation by $`h`$. If $`f(\sigma)\ne0`$, then $`k_{\varrho+2}(\sigma h,\sigma y)=k(\sigma h,\sigma y)\ne0`$ by Claim 3, so $`\sigma\in E`$ by condition 5 of a pairing kernel (with $`\ell=\varrho+2`$). Thus $`f`$ vanishes off $`E`$. By 0(d3), $`E=\{\sigma:\exists u\in\mathsf U,\ u(\sigma h)\in B_{\mathrm{box}}\}`$. Since $`\theta_{\varrho+1}=\mu_H`$, the level axioms give $`\theta_{\varrho+1}(E)\le1`$. Apply Cauchy-Schwarz on the restricted measure $`\theta_{\varrho+1}|_E`$, using that $`f`$ vanishes off $`E`$:

```math
\Bigl(\int_E f\,d\theta_{\varrho+1}\Bigr)^2\le\theta_{\varrho+1}(E)\int_E f^2\,d\theta_{\varrho+1}\le\int f^2\,d\theta_{\varrho+1}.\qquad\square
```

**Step 1 (two auxiliary functions).** For $`r\in\mathbb N`$ and $`h,y\in G`$ put

```math
W_r(h,y)=\int_G\mathbf 1_{C_1}(h^{-1}\nu y)\,d\alpha_r(\nu),\qquad \Phi_r(h,y)=\min\bigl(\infty\cdot W_r(h,y),\ |k_{r+1}(h,y)|^2\bigr).
```

Thus $`\Phi_r(h,y)=0`$ if $`W_r(h,y)=0`$, and $`\Phi_r(h,y)=|k_{r+1}(h,y)|^2`$ otherwise.

(W1) *For $`s\in\mathcal N_{< r}`$, $`W_r(h,sy)=W_r(h,y)`$.* By [right and left invariance](grh_asc_conv_heisenberg_measure_invariant.md) of $`\alpha_r`$, $`\alpha_r*\delta_s=\alpha_r`$. With $`f(\nu)=\mathbf 1_{C_1}(h^{-1}\nu y)`$, (C) gives $`W_r(h,sy)=\int f(\nu s)\,d\alpha_r=\int f\,d(\alpha_r*\delta_s)=\int f\,d\alpha_r=W_r(h,y)`$.

(W2) *For $`\sigma\in H_r`$, $`W_r(\sigma h,\sigma y)=W_r(h,y)`$.* By [the commutation lemma](grh_asc_conv_heisenberg_measure_dirac_comm.md), $`\delta_\sigma*\alpha_r=\alpha_r*\delta_\sigma`$. So (S) with $`s=t=\sigma`$ and the same $`f`$ gives $`W_r(h,y)=\int\mathbf 1_{C_1}(h^{-1}\sigma^{-1}\nu\sigma y)\,d\alpha_r(\nu)=W_r(\sigma h,\sigma y)`$.

(W3) *$`W_{r+1}(h,y)=\int W_r(h,ny)\,d\eta_r(n)`$.* This follows from $`\alpha_{r+1}=\alpha_r*\eta_r`$ and (C).

(W4) *If $`W_r(h,y)\ne0`$, there is $`\mu\in\mathcal N_{< r}`$ with $`h^{-1}\mu y\in C_1`$.* By [the support lemma](grh_ae_asc_conv_mem_unipotent_below.md), $`\alpha_r`$-a.e. $`\nu`$ lies in $`\mathcal N_{< r}`$. If no such $`\mu`$ existed, the integrand of $`W_r(h,y)`$ would vanish $`\alpha_r`$-a.e.

($`\Phi`$1) *For $`s\in\mathcal N_{< r+1}`$, $`\Phi_{r+1}(h,sy)=\Phi_{r+1}(h,y)`$.* By (W1) at $`r+1`$, $`W_{r+1}(h,sy)=W_{r+1}(h,y)`$. By 0(c) at $`r+1`$ with $`n=1`$, $`n'=s`$, $`|k_{r+2}(h,sy)|=|k_{r+2}(h,y)|`$.

**Step 2 (the induction statement).** For $`j\le l\le\varrho+1`$ let $`P(l)`$ be the assertion that there is an s-finite measure $`\rho`$ on $`G`$ with

```math
\text{(I}_l)\ \ l\,c+\int^-_{C_1}\mathsf Z_l\,d\mathsf M\le n\,c,\qquad \text{(II}_l)\ \ \mathsf M=\alpha_l*\rho,\qquad \text{(III}_l)\ \ \Pi_l\int_G\!\int_G\Phi_l(h,y)\,d\rho(y)\,dD_{l+1}(h)\le c.
```

Step 3 proves $`P(\varrho+1)`$. Steps 4 to 6 prove that $`P(l+1)`$ implies $`P(l)`$ for $`j\le l\le\varrho`$. Since $`j\le\varrho`$, finitely many steps give $`P(j)`$.

**Step 3 (base case $`l=\varrho+1`$).** Take $`\rho=\theta_{\ge0}=D_{\varrho+2}`$.
- (I): since $`\varrho+1=n`$, $`\mathsf b_{\varrho+1}=0`$, so $`\mathsf Z_{\varrho+1}(x)=0`$ for every $`x`$, and $`(\varrho+1)c=nc`$.
- (II): by [the factorization of the stack measure](grh_stack_measure_zero_eq.md) with $`j=\varrho+2`$, $`\mathsf M=\mathsf m_{0,\varrho+2}=\alpha_{\varrho+2}*D_{\varrho+2}`$, the [group measure](../definitions/grh_group_measure.md) being $`\mathsf m_{0,\varrho+2}`$. Moreover $`\alpha_{\varrho+2}=\alpha_{\varrho+1}*\eta_{\varrho+1}=\alpha_{\varrho+1}*\delta_1=\alpha_{\varrho+1}`$.
- (III): we have $`\Phi_{\varrho+1}(h,y)\le|k_{\varrho+2}(h,y)|^2=|k(h,y)|^2`$ and $`D_{\varrho+2}=\theta_{\ge0}`$. So the left side of (III) is at most $`\Pi_{\varrho+1}\int\!\int|k(h,y)|^2\,d\theta_{\ge0}(y)\,d\theta_{\ge0}(h)=c`$.

**Step 4 (inductive step: factorization).** Fix $`l`$ with $`j\le l\le\varrho`$ and a measure $`\rho`$ witnessing $`P(l+1)`$. Put $`\rho'=\eta_l*\rho`$, which is s-finite. By (II$`_{l+1}`$), $`\alpha_{l+1}=\alpha_l*\eta_l`$ and associativity, $`\mathsf M=(\alpha_l*\eta_l)*\rho=\alpha_l*\rho'`$. This is (II$`_l`$) for $`\rho'`$.

**Step 5 (inductive step: (III$`_l`$)).** Fix $`h\in G`$. We first show

```math
\int_G\Phi_l(h,y)\,d\rho'(y)\le\lambda_l\int_G\!\int_G\Phi_{l+1}(\sigma h,y)\,d\rho(y)\,d\theta_{l+1}(\sigma).\qquad\text{(5.1)}
```

(a) *Translating $`y`$.* Let $`\sigma\in H_{l+1}`$. Apply Claim 1 of 0(e) with $`r=l+1`$, the measure $`\rho`$, $`s=\sigma`$, and $`\Phi=\Phi_{l+1}(\sigma h,\cdot)`$. This $`\Phi`$ is measurable by 0(b). The hypotheses hold:
1. $`\mathsf M=\alpha_{l+1}*\rho`$ by (II$`_{l+1}`$).
2. $`\delta_\sigma*\alpha_{l+1}=\alpha_{l+1}*\delta_\sigma`$ ([commutation](grh_asc_conv_heisenberg_measure_dirac_comm.md), as $`\sigma\in H_{l+1}`$).
3. $`\Phi`$ is left $`\mathcal N_{< l+1}`$-invariant by ($`\Phi`$1).

Hence $`\int\Phi_{l+1}(\sigma h,\sigma y)\,d\rho(y)=\int\Phi_{l+1}(\sigma h,y)\,d\rho(y)`$ for every $`\sigma\in H_{l+1}`$. By [the floor-measure support lemma](grh_ae_floor_measure_mem.md), $`\theta_{l+1}`$-a.e. $`\sigma`$ lies in $`H_{l+1}`$. So, using Tonelli, the right side of (5.1) equals $`\lambda_l\int_G\int_G\Phi_{l+1}(\sigma h,\sigma y)\,d\theta_{l+1}(\sigma)\,d\rho(y)`$. By (C), the left side of (5.1) equals $`\int_G\int_G\Phi_l(h,ny)\,d\eta_l(n)\,d\rho(y)`$. So (5.1) follows once we show, for every $`y\in G`$,

```math
\int_G\Phi_l(h,ny)\,d\eta_l(n)\le\lambda_l\int_G\Phi_{l+1}(\sigma h,\sigma y)\,d\theta_{l+1}(\sigma).\qquad\text{(5.2)}
```

(b) *Case $`W_{l+1}(h,y)=0`$.* Since $`\Phi_l\le\infty\cdot W_l`$, (W3) gives that the left side of (5.2) is at most $`\int\infty\cdot W_l(h,ny)\,d\eta_l(n)=\infty\cdot W_{l+1}(h,y)=0`$.

(c) *Case $`W_{l+1}(h,y)\ne0`$.* For $`\sigma\in H_{l+1}`$, (W2) gives $`W_{l+1}(\sigma h,\sigma y)=W_{l+1}(h,y)\ne0`$, so $`\Phi_{l+1}(\sigma h,\sigma y)=|k_{l+2}(\sigma h,\sigma y)|^2`$. As $`\theta_{l+1}`$-a.e. $`\sigma`$ lies in $`H_{l+1}`$,

```math
\text{right side of (5.2)}=\lambda_l\int_G|k_{l+2}(\sigma h,\sigma y)|^2\,d\theta_{l+1}(\sigma).\qquad\text{(5.3)}
```

(d) *Subcase $`l<\varrho`$, so $`\lambda_l=K_l`$.* Apply [the Plancherel bound](grh_parseval_heisenberg_measure_of_box.md) on $`\mathcal N_a`$ with these data:
- $`a=l`$, $`\xi=g^{-1}`$, $`u=g`$, $`\varepsilon=0`$, $`C=1`$, size indices $`i=1`$ and $`14`$;
- the kernel $`k`$, which is a pairing kernel for $`(l+1,d)`$ by 0(d1) since $`j\le l+1`$;
- the points $`h`$ (as the lemma's $`x`$) and $`y`$, and the function $`\Phi(n)=\Phi_l(h,ny)`$;
- the set $`S=\{\mu\in\mathcal N_l:\ \exists\mu'\in\mathcal N_{< l}\text{ with }h^{-1}\mu'\mu y\in C_1,\text{ and }h\text{ is near at }l+1\}`$, with nearness in the sense of [near](../definitions/grh_is_near.md) at $`l+1`$.

*Hypothesis 1.* Let $`s\in\mathcal N_l`$. Then $`s\in H_l\subseteq H_j`$ by 0(d1), so $`dsd^{-1}=s`$ by condition 3 of a pairing kernel. Also $`s^0=1`$ lies in $`\mathsf H=H_{\varrho+1}`$, so $`\sigma_T(1)=0`$ by [the vanishing of the simple-root sum](grh_simple_root_sum_eq_zero_of_mem_bessel_h.md) on $`\mathsf H`$, with $`\sigma_T`$ the [simple-root sum](../definitions/grh_simple_root_sum.md). Hence $`g^{-1}(\sigma_T(dsd^{-1})-\sigma_T(s^0))=g^{-1}\sigma_T(s)=\xi\,\sigma_T(s)`$.

*Hypothesis 2.* Let $`\mu\in\mathcal N_l`$ with $`\Phi_l(h,\mu y)\ne0`$. Then $`W_l(h,\mu y)\ne0`$ and $`k_{l+1}(h,\mu y)\ne0`$. By (W4) there is $`\mu'\in\mathcal N_{< l}`$ with $`h^{-1}\mu'\mu y\in C_1`$. By condition 5 of a pairing kernel (with $`\ell=l+1`$), $`h`$ is near at $`l+1`$. So $`\mu\in S`$, and $`\Phi_l(h,\mu y)\le|k_{l+1}(h,\mu y)|^2=1\cdot|k_{a+1}(\mu^0h,\mu y)|^2`$.

*Hypothesis 3.* Let $`\mu_1\in S`$, with $`\mu_1'\in\mathcal N_{< l}`$ such that $`x_1=h^{-1}\mu_1'\mu_1y\in C_1`$, and with $`\xi_0\in Q_{l+1}`$ such that $`b=\xi_0h\in B_{\mathrm{box}}`$. The following choices give the required $`t`$ and $`q`$:
- By [antitonicity](grh_unitri_group_anti.md), $`\xi_0\in Q_l`$. So [the factorization lemma](grh_exists_floor_group_mul_unipotent_below.md) (with $`j=l`$) writes $`\xi_0=t\nu`$ with $`t\in H_l`$ and $`\nu\in\mathcal N_{< l}`$.
- Since $`\nu\in Q_{l+1}`$ by [the inclusion](grh_unipotent_below_le_unitri_group.md) $`\mathcal N_{< l}\subseteq Q_{l+1}`$, we get $`t=\xi_0\nu^{-1}\in Q_{l+1}\cap H_l`$.
- Put $`q=\nu`$, which lies in $`\mathcal N_{< l+1}`$ by 0(d2). Then $`tqh=b\in B_{\mathrm{box}}`$, so its matrix has size $`1`$ by the gauge axioms.

Now let $`\mu_2\in S`$, with $`\mu_2'\in\mathcal N_{< l}`$ such that $`x_2=h^{-1}\mu_2'\mu_2y\in C_1`$. Put $`m=\mu_1\mu_2^{-1}\in\mathcal N_l\subseteq H_l`$ and

```math
\nu'=t\,(\nu\mu_1')\,\bigl(m(\nu\mu_2')^{-1}m^{-1}\bigr)\,t^{-1}.
```

[Conjugation](grh_conj_mem_unipotent_below.md) by $`H_l`$ preserves $`\mathcal N_{< l}`$, so $`m(\nu\mu_2')^{-1}m^{-1}\in\mathcal N_{< l}`$. The product with $`\nu\mu_1'\in\mathcal N_{< l}`$ lies in $`\mathcal N_{< l}`$, and conjugating by $`t\in H_l`$ keeps it there. So $`\nu'\in\mathcal N_{< l}`$. Expanding,

```math
\nu'\,t\mu_1(t\mu_2)^{-1}=t\nu\mu_1'\mu_1\mu_2^{-1}\mu_2'^{-1}\nu^{-1}\mu_2\mu_1^{-1}\cdot\mu_1\mu_2^{-1}t^{-1}=\xi_0\,\mu_1'\mu_1\mu_2^{-1}\mu_2'^{-1}\,\xi_0^{-1}.
```

We also have

```math
b\,x_1(b\,x_2)^{-1}=\xi_0hh^{-1}\mu_1'\mu_1y\,y^{-1}\mu_2^{-1}\mu_2'^{-1}hh^{-1}\xi_0^{-1}=\xi_0\,\mu_1'\mu_1\mu_2^{-1}\mu_2'^{-1}\,\xi_0^{-1}.
```

So these two elements coincide. Since $`b\in B_{\mathrm{box}}`$ and $`x_1,x_2\in C_1`$, Claim 2 of 0(e) shows that $`g^{-1}(\nu't\mu_1(t\mu_2)^{-1}-1)`$ has size $`14`$. In particular its column $`e_l^*`$, which is $`u^{-1}\bigl((\nu't\mu_1(t\mu_2)^{-1}-1)e_l^*\bigr)`$, lies in the set $`B_{14}^I`$ of [vectors of size](../definitions/grh_vecs_of_size.md) $`14`$.

The lemma therefore gives

```math
\int\Phi_l(h,u_0y)\,d\eta_l(u_0)\le\Bigl(\frac{c(A)}{\mathrm{mod}_A(g^{-1}g)}\Bigr)^{|\iota|}\mathrm{mod}^{(l)}(g)\,\Lambda^{100n(1+14+31)}\int|k_{l+2}(\sigma h,\sigma y)|^2\,d\theta_{l+1}(\sigma).
```

Since $`\mathrm{mod}_A`$ is a monoid homomorphism, $`\mathrm{mod}_A(1)=1`$, and $`100\cdot46=4600`$. So the constant is $`K_l`$, and (5.3) gives (5.2).

(e) *Subcase $`l=\varrho`$, so $`\lambda_l=1`$ and $`\eta_\varrho=\delta_1`$.* The left side of (5.2) is $`\Phi_\varrho(h,y)\le|k_{\varrho+1}(h,y)|^2`$. By Claim 3 of 0(e), $`k_{\varrho+1}(h,y)=\int k(\sigma h,\sigma y)\,d\theta_{\varrho+1}(\sigma)`$ and $`k_{\varrho+2}=k`$. The triangle inequality for the Bochner integral bounds its modulus by the integral of the modulus, so $`|k_{\varrho+1}(h,y)|\le\int|k(\sigma h,\sigma y)|\,d\theta_{\varrho+1}(\sigma)`$; this is the [pivot modulus](../definitions/grh_pivot_modulus.md) $`|k|_{\varrho+1}(h,y)`$. By Claim 4 of 0(e), $`|k_{\varrho+1}(h,y)|^2\le\int|k(\sigma h,\sigma y)|^2\,d\theta_{\varrho+1}(\sigma)=\int|k_{\varrho+2}(\sigma h,\sigma y)|^2\,d\theta_{\varrho+1}(\sigma)`$, and (5.3) gives (5.2).

(f) *Integration.* Integrate (5.1) against $`D_{l+1}`$. Use $`D_{l+2}=\theta_{l+1}*D_{l+1}`$ ([the recursion](grh_desc_conv_succ.md) with $`i=l+1`$), and (C) for the measurable function $`h'\mapsto\int\Phi_{l+1}(h',y)\,d\rho(y)`$. Then

```math
\Pi_l\int\!\!\int\Phi_l(h,y)\,d\rho'(y)\,dD_{l+1}(h)\le\Pi_l\lambda_l\int\!\!\int\!\!\int\Phi_{l+1}(\sigma h,y)\,d\rho(y)\,d\theta_{l+1}(\sigma)\,dD_{l+1}(h)=\Pi_{l+1}\int\!\!\int\Phi_{l+1}(h',y)\,d\rho(y)\,dD_{l+2}(h'),
```

which is at most $`c`$ by (III$`_{l+1}`$). This is (III$`_l`$) for $`\rho'`$.

**Step 6 (inductive step: (I$`_l`$)).** Fix $`h\in G`$. We show

```math
\int_G\mathbf 1_{C_1}(x)\,\mathsf A_l(h;x)\,d\mathsf M(x)\le\Pi_l\int_G\Phi_l(h,y)\,d\rho'(y).\qquad\text{(6.1)}
```

By left invariance of $`\mathsf M`$, the left side equals $`\int\mathbf 1_{C_1}(h^{-1}x)\,\mathsf A_l(h;h^{-1}x)\,d\mathsf M(x)`$. Here $`\mathsf A_l(h;h^{-1}x)=\wp_l(h,x)\,|k_{l+1}(h,x)|^2`$, where $`\wp_l(h,x)`$ is the floor weight of the pair $`(h,h\cdot h^{-1}x)`$. By (II$`_l`$) (Step 4) and (C), the left side of (6.1) equals

```math
\int_G\!\int_G\mathbf 1_{C_1}(h^{-1}\nu y)\,\wp_l(h,\nu y)\,|k_{l+1}(h,\nu y)|^2\,d\alpha_l(\nu)\,d\rho'(y).
```

For $`\alpha_l`$-a.e. $`\nu`$ we have $`\nu\in\mathcal N_{< l}`$ ([support lemma](grh_ae_asc_conv_mem_unipotent_below.md)), and then $`|k_{l+1}(h,\nu y)|=|k_{l+1}(h,y)|`$ by 0(c) with $`n=1`$, $`n'=\nu`$. So the inner integral equals $`|k_{l+1}(h,y)|^2J(y)`$, where $`J(y)=\int\mathbf 1_{C_1}(h^{-1}\nu y)\,\wp_l(h,\nu y)\,d\alpha_l(\nu)`$. It therefore suffices to show $`|k_{l+1}(h,y)|^2J(y)\le\Pi_l\,\Phi_l(h,y)`$ for every $`y`$. This is clear if $`k_{l+1}(h,y)=0`$ or $`J(y)=0`$. Otherwise, two things hold:
- By condition 5 of a pairing kernel (with $`\ell=l+1`$), $`\xi h\in B_{\mathrm{box}}`$ for some $`\xi\in Q_{l+1}\subseteq Q_l`$ ([antitonicity](grh_unitri_group_anti.md)), so $`h`$ is near at $`l`$. As $`l\le\varrho`$, [the Heisenberg integral of the floor weight](grh_lintegral_floor_weight_le.md) gives $`J(y)\le\prod_{a< l}K_a=\Pi_l`$.
- $`J(y)\ne0`$ forces $`W_l(h,y)\ne0`$: if $`W_l(h,y)=0`$, then $`\mathbf 1_{C_1}(h^{-1}\nu y)=0`$ for $`\alpha_l`$-a.e. $`\nu`$ and $`J(y)=0`$. Hence $`\Phi_l(h,y)=|k_{l+1}(h,y)|^2`$.

Together, $`|k_{l+1}(h,y)|^2J(y)\le\Pi_l|k_{l+1}(h,y)|^2=\Pi_l\Phi_l(h,y)`$, which proves (6.1).

Since $`l\le\varrho`$, [the one-floor splitting of the self-norm](grh_self_norm_eq_add_succ.md) gives $`\mathsf Z_l(x)=\int\mathsf A_l(h;x)\,dD_{l+1}(h)+\mathsf Z_{l+1}(x)`$ for every $`x`$. Both summands are measurable by 0(b) and Tonelli, so the integral against $`\mathsf M|_{C_1}`$ is additive. Using Tonelli, (6.1), and (III$`_l`$) from Step 5,

```math
\int^-_{C_1}\mathsf Z_l\,d\mathsf M=\int_G\!\int_G\mathbf 1_{C_1}(x)\mathsf A_l(h;x)\,d\mathsf M(x)\,dD_{l+1}(h)+\int^-_{C_1}\mathsf Z_{l+1}\,d\mathsf M\le\Pi_l\int\!\!\int\Phi_l(h,y)\,d\rho'(y)\,dD_{l+1}(h)+\int^-_{C_1}\mathsf Z_{l+1}\,d\mathsf M\le c+\int^-_{C_1}\mathsf Z_{l+1}\,d\mathsf M.
```

Hence $`l\,c+\int^-_{C_1}\mathsf Z_l\,d\mathsf M\le(l+1)c+\int^-_{C_1}\mathsf Z_{l+1}\,d\mathsf M\le n\,c`$ by (I$`_{l+1}`$). This is (I$`_l`$), so $`P(l)`$ holds with the measure $`\rho'`$.

**Step 7 (conclusion).** By Steps 3 to 6 and descending induction from $`\varrho+1`$ to $`j`$, $`P(j)`$ holds. Its part (I$`_j`$) gives

```math
\int^-_{C_1(\Gamma)}\mathsf Z_j(k;x)\,d\mathsf M(x)\le j\,c+\int^-_{C_1(\Gamma)}\mathsf Z_j(k;x)\,d\mathsf M(x)\le n\,c.
```

$`\blacksquare`$

## Formalization

```lean
lemma Gauge.lintegral_selfNorm_le [F.groupMeasure.IsHaarMeasure] {k d c} (hK :
  F.IsPairingKernel j k d) (hj : j ≤ 𝔰.ϱ) (e : (∏ l ∈
  .range 𝔰.ϱ, Γ.floorConst l) * ∫⁻ g, ∫⁻ y, ‖k g y‖ₑ ^ 2 ∂F.upperMeasure 0 ∂F.upperMeasure 0 =
  c) : ∫⁻ x in Γ.positionsOfSize, F.selfNorm j k x ∂F.groupMeasure ≤ 𝔰.n * c
```
