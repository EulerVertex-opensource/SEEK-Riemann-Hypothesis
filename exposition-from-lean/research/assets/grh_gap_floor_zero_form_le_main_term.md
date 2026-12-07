---
type: lemma
title: "Main-term bound for the floor-zero integral of an intermediate group"
status: draft
source:
  kind: note
depends_on: [grh_enorm_integral_phase_eq_upper_pairing, grh_is_pairing_kernel_self, grh_is_std_level_gauge, grh_lintegral_shells_le, grh_pivot_modulus_sq_le_of_capped, grh_gap_has_mat_size_sub_one_of_floor_values, grh_gap_exists_is_primitive_matrix_mul]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_integral_place_int_units, grh_shape_n, grh_shape_k, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_floor_zero_form, grh_group_measure, grh_integral_place_phase, grh_upper_pairing, grh_upper_measure, grh_translate_pairing, grh_floor_modulus, grh_pivot_modulus, grh_is_pairing_kernel, grh_gauge, grh_size_2, grh_has_mat_size, grh_is_head, grh_head_density, grh_form_majorant, grh_weyl_elem, grh_stack_measure, grh_self_norm_product, grh_self_norm, grh_weighted_square_sum, grh_floor_weight, grh_floor_values, grh_volume_exponent, grh_is_near, grh_gen_index_2, grh_bessel_u, grh_simple_root_sum, grh_is_bessel, grh_e_star, grh_fi_level, grh_is_valuation_pair]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.floorZeroForm_le_main_term"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "387-415"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$ and [integral units](../definitions/grh_integral_place_int_units.md) $`R^\times`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape with $`n=\varrho+1`$ ([frame length](../definitions/grh_shape_n.md)) and $`k=|\kappa|`$ ([number of indices](../definitions/grh_shape_k.md)), and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and principal congruence subgroup $`K_F(g)`$. Let $`Z`$ be a subgroup of $`U(J_T)`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$, where $`\Gamma_{J_T}(1)`$ is the integral unitary group (the principal congruence subgroup modulo $`1`$). Let $`t\in\mathbb N`$ with $`t+10^{10}n^4\le k`$. Then

```math
\mathcal Q^0_F(Z)\le\mathsf M(Z)\,\mathsf M\bigl(K_F(g)\bigr)\Bigl(\mathsf M(Z)+\mathrm{vol}(R\setminus R^\times)^{t+1}\,(1/2)^{n}\Bigr)
```

in $`[0,\infty]`$, where $`\mathcal Q^0_F`$ is the [floor-zero integral](../definitions/grh_floor_zero_form.md) and $`\mathsf M`$ is the [group measure](../definitions/grh_group_measure.md) of $`F`$.

## Proof

Throughout, $`G=U(J_T)`$, $`K=K_F(g)`$, $`\mathrm{vol}`$ is the Haar volume of $`A`$, and arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$. Put

```math
\Phi(x)=\Bigl|\int_Z\chi_g\bigl(yxy^{-1}\bigr)\,d\mathsf M(y)\Bigr|,\qquad e=\min\bigl(\mathrm{vol}(R\setminus R^\times),1/2\bigr),\qquad v=\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g),
```

where $`\chi_g`$ is the [Bessel phase](../definitions/grh_integral_place_phase.md) and $`\mathrm{mod}^{(l)}`$ the [floor modulus](../definitions/grh_floor_modulus.md). By definition of the [floor-zero integral](../definitions/grh_floor_zero_form.md), $`\mathcal Q^0_F(Z)=\int_G^-\Phi^2\,d\mathsf M`$.

**Step 0 (standing facts).**

(a) *Moduli of units.* For $`u\in A^\times`$ we have $`0<\mathrm{mod}_A(u)<\infty`$. Indeed, the [integral place](../definitions/grh_integral_place.md) structure gives $`\mathrm{mod}_A(u)=\max(\mathrm{ind}_A(u),0)^{-1}`$, and the [generalised index](../definitions/grh_gen_index_2.md) of a unit is the inverse of its Haar scaling factor, a positive real number. Since $`\mathrm{mod}_A`$ is a monoid homomorphism, $`\mathrm{mod}_A(1)=1`$ and $`\mathrm{mod}_A(u)\mathrm{mod}_A(u^{-1})=1`$. In particular each $`\mathrm{mod}^{(l)}(g)`$, a product of a natural power and the square root of $`\mathrm{mod}_A(g)`$, lies in $`(0,\infty)`$, and so does $`v`$. Hence $`v^2\cdot v^{-2}=1`$.

(b) *Scaling.* Let $`u\in A^\times`$. The [place structure](../definitions/grh_integral_place.md) axiom for $`1\times1`$ matrices says that $`x\mapsto ux`$ pushes $`\mathrm{vol}`$ forward to $`\mathrm{mod}_A(u)^{-1}\mathrm{vol}`$. So $`\mathrm{vol}(\{x:ux\in S\})=\mathrm{mod}_A(u)^{-1}\mathrm{vol}(S)`$ for Borel $`S`$. With $`S=R`$ and $`u^{-1}`$ in place of $`u`$, using $`\mathrm{vol}(R)=1`$, this gives

```math
\mathrm{vol}(cR)=\mathrm{vol}(\{x:c^{-1}x\in R\})=\mathrm{mod}_A(c^{-1})^{-1}=\mathrm{mod}_A(c)\qquad(c\in A^\times).
```

(c) *Lemma A.* If $`c\in A^\times`$, $`c\in R`$ and $`c^{-1}\notin R`$, then $`\mathrm{mod}_A(c)\le e`$.

First, $`cR\subseteq R\setminus R^\times`$. For $`r\in R`$ we have $`cr\in R`$. If $`cr`$ were in $`R^\times`$ [↗](../definitions/grh_integral_place_int_units.md), then $`(cr)^{-1}\in R`$ and $`c^{-1}=r\,(cr)^{-1}\in R`$, which is false. By (b) and monotonicity, $`\mathrm{mod}_A(c)=\mathrm{vol}(cR)\le\mathrm{vol}(R\setminus R^\times)`$.

Second, $`cR`$ is an additive subgroup of $`R`$, and it is open in $`A`$ as the image of the open set $`R`$ under the homeomorphism $`x\mapsto cx`$. The cosets $`r+cR`$ ($`r\in R`$) form a cover of the compact set $`R`$ by pairwise disjoint open sets, so there are finitely many, say $`N`$. By translation invariance each has volume $`\mathrm{vol}(cR)=\mathrm{mod}_A(c)`$, so $`1=\mathrm{vol}(R)=N\mathrm{mod}_A(c)`$. Since $`c^{-1}\notin R`$, we have $`1\notin cR`$, so $`cR\ne R`$ and $`N\ge2`$. Thus $`\mathrm{mod}_A(c)=1/N\le1/2`$. Together, $`\mathrm{mod}_A(c)\le e`$.

(d) *Lemma B.* If $`x\in G`$ and every entry of $`g^{-1}(x-1)`$ lies in $`R`$, then $`x\in K`$.

Since $`F`$ is a [standard level](../definitions/grh_is_std_level.md), $`g\in R`$ and $`J=J_T\in\mathrm{GL}_I(R)`$, that is, $`J`$ and $`J^{-1}`$ have entries in $`R`$. Write $`x=1+g\cdot g^{-1}(x-1)`$. Its entries lie in $`R`$. The integral subring $`R`$ is stable under the involution (adelic condition of the [integral place](../definitions/grh_integral_place.md)), so $`x^*`$ has entries in $`R`$. From $`x^*Jx=J`$ we get $`x^{-1}=J^{-1}x^*J`$, which has entries in $`R`$. Hence $`x\in G\cap\mathrm{GL}_I(R)`$ and $`g^{-1}(x-1)`$ is integral, which is the definition of $`x\in\Gamma_{J_T}(g)=K`$.

(e) *The gauge of depth $`1`$.* Since $`1\in R`$ and $`\bar1=1`$, [the gauge lemma for standard levels](grh_is_std_level_gauge.md) gives a [gauge](../definitions/grh_gauge.md) $`\Gamma`$ for $`F`$ with [size](../definitions/grh_size_2.md) sets $`B_i=\{x:1^ix\in R\}=R`$ for every $`i`$ and constant $`\Lambda=2/\mathrm{mod}_A(1)=2`$.

(f) *The kernel.* Let $`W=W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$, defined in Step 0(h) below. By Claim 3 of Step 0(h), $`W`$ is a cut Bessel function for $`F`$. Define $`k(u,w)=\langle W(u),W(w)\rangle`$, which is the [translate pairing](../definitions/grh_translate_pairing.md) $`\langle W,W\rangle_1`$. By [the self-pairing lemma](grh_is_pairing_kernel_self.md), applied with the gauge $`\Gamma`$, $`k`$ is a [pairing kernel](../definitions/grh_is_pairing_kernel.md) for $`(0,1_G)`$. Write $`\mathrm{av}_{\ge l}k`$ for its [averages over the upper floors](../definitions/grh_upper_pairing.md). Write $`P(x)=\lvert k\rvert_0(1,x)=\int^-\lvert(\mathrm{av}_{\ge1}k)(\sigma,\sigma x)\rvert\,d\theta_0(\sigma)`$ for its [pivot modulus](../definitions/grh_pivot_modulus.md) at $`(1,x)`$.

(g) *Measure-theoretic conventions.* The floor measures $`\theta_l`$, their convolutions $`\theta_{\ge l}`$ (the [upper measures](../definitions/grh_upper_measure.md)) and $`\mathsf M`$ are s-finite. They are built from the s-finite measures $`\theta,\mu_H`$ of the level, Dirac masses, and pushforwards of Haar volumes with densities, using products, pushforwards and convolutions, all of which preserve s-finiteness. The group $`G`$ carries the Borel structure of a Hausdorff topological group, so singletons are measurable. Hence $`\int^-\varphi\,d\delta_1=\varphi(1)`$ for every $`\varphi\colon G\to[0,\infty]`$.

(h) *The Bessel phase and the finite Bessel vector.* Let $`\mathsf U\le G`$ be the [block unitriangular subgroup](../definitions/grh_bessel_u.md) for the [level function](../definitions/grh_fi_level.md) $`\mathrm{lev}`$: $`u\in\mathsf U`$ means $`u_{ab}=\delta_{ab}`$ whenever $`\mathrm{lev}(a)\ge\mathrm{lev}(b)`$. Let $`(f_0,\ldots,f_\varrho)`$ be the Bessel frame (the indices $`0,\ldots,\varrho-1`$ of the first block, then the middle index $`*`$), so $`\mathrm{lev}(f_a)=a`$ for $`0\le a\le\varrho`$, and let $`\sigma_T(u)=\sum_{a<\varrho}u_{f_a,f_{a+1}}`$ be the [simple-root sum](../definitions/grh_simple_root_sum.md). For $`y\in G`$ put $`S_y=\{u\in\mathsf U:u^{-1}y\in K\}`$. By definition of the [Bessel phase](../definitions/grh_integral_place_phase.md), $`\chi_g(y)=\psi(g^{-1}\sigma_T(u_y))`$ for a chosen $`u_y\in S_y`$ if $`S_y\ne\varnothing`$, and $`\chi_g(y)=0`$ otherwise. Since $`|\psi|=1`$, $`|\chi_g|\le1`$.

By the argument at the start of Step 1, $`K`$ is an open subgroup of $`G`$. The box $`B_{\mathrm{box}}=\Gamma_{J_T}(1)`$ is compact (level data and standard level). The left cosets of $`K`$ in $`\Gamma_{J_T}(1)`$ cover it by pairwise disjoint open sets, so there are finitely many; hence the set $`\mathcal C_Z`$ of right cosets $`Ka`$ ($`a\in Z`$) is finite. Also $`Z=\bigcup_{z\in Z}zK`$ is open, hence measurable. Fix for each $`c\in\mathcal C_Z`$ a representative $`a_c\in Z`$. The finite Bessel vector is $`W(y)=(\chi_g(ya_c^{-1}))_{c\in\mathcal C_Z}\in\mathbb C^{\mathcal C_Z}`$, with the standard Hermitian inner product $`\langle p,q\rangle=\sum_c\overline{p_c}\,q_c`$.

*Claim 1 (normality).* If $`h\in\Gamma_{J_T}(1)`$ and $`s\in K`$, then $`h^{-1}sh\in K`$. Indeed $`h^{\pm1}`$ and $`s^{\pm1}`$ have entries in $`R`$, so $`h^{-1}sh\in G`$ and its inverse $`h^{-1}s^{-1}h`$ have entries in $`R`$. Moreover $`g^{-1}(h^{-1}sh-1)=h^{-1}\bigl(g^{-1}(s-1)\bigr)h`$ has entries in $`R`$.

*Claim 2 (the phase).* (a) If $`y\in G`$, $`u\in\mathsf U`$ and $`u^{-1}y\in K`$, then $`\chi_g(y)=\psi(g^{-1}\sigma_T(u))`$. (b) $`\chi_g(uy)=\psi(g^{-1}\sigma_T(u))\chi_g(y)`$ for $`u\in\mathsf U`$, $`y\in G`$. (c) $`\chi_g(ys)=\chi_g(y)`$ for $`y\in G`$, $`s\in K`$.

First, $`\sigma_T(uw)=\sigma_T(u)+\sigma_T(w)`$ for $`u,w\in\mathsf U`$. Fix $`a<\varrho`$; then $`(uw)_{f_a,f_{a+1}}=\sum_c u_{f_a,c}w_{c,f_{a+1}}`$. If $`\mathrm{lev}(c)\le a`$, then $`u_{f_a,c}=\delta_{f_a,c}`$. If $`\mathrm{lev}(c)\ge a+1`$, then $`w_{c,f_{a+1}}=\delta_{c,f_{a+1}}`$. Every $`c`$ falls in exactly one of the two cases, and $`\mathrm{lev}(f_a)=a`$, $`\mathrm{lev}(f_{a+1})=a+1`$. So the sum equals $`w_{f_a,f_{a+1}}+u_{f_a,f_{a+1}}`$. Summing over $`a`$ gives the additivity.

(a) Here $`u\in S_y`$, so $`S_y\ne\varnothing`$ and $`\chi_g(y)=\psi(g^{-1}\sigma_T(u'))`$ with $`u'=u_y`$. Put $`w=u'^{-1}u\in\mathsf U`$. Then $`w=(u'^{-1}y)(u^{-1}y)^{-1}\in K`$. Since $`f_a\ne f_{a+1}`$, each $`w_{f_a,f_{a+1}}`$ is an entry of $`w-1`$, so $`g^{-1}\sigma_T(w)\in R`$. By requirement 2 of the [integral place](../definitions/grh_integral_place.md) (with $`r=1`$), $`\psi`$ is $`1`$ on $`R`$. By additivity, $`g^{-1}\sigma_T(u)=g^{-1}\sigma_T(u')+g^{-1}\sigma_T(w)`$, so $`\psi(g^{-1}\sigma_T(u))=\psi(g^{-1}\sigma_T(u'))=\chi_g(y)`$.

(b) If $`S_y\ne\varnothing`$, take $`w\in S_y`$. Then $`uw\in\mathsf U`$ and $`(uw)^{-1}uy=w^{-1}y\in K`$. By (a) and additivity, $`\chi_g(uy)=\psi(g^{-1}\sigma_T(u))\psi(g^{-1}\sigma_T(w))=\psi(g^{-1}\sigma_T(u))\chi_g(y)`$. If $`S_y=\varnothing`$, then $`S_{uy}=\varnothing`$: if $`w\in\mathsf U`$ and $`w^{-1}uy\in K`$, then $`u^{-1}w\in S_y`$. So both sides are $`0`$.

(c) Since $`K`$ is a group, $`w^{-1}ys\in K`$ if and only if $`w^{-1}y\in K`$, so $`S_{ys}=S_y`$. If this set is empty, both sides are $`0`$. Otherwise, for $`w\in S_y`$, (a) gives $`\chi_g(ys)=\psi(g^{-1}\sigma_T(w))=\chi_g(y)`$.

*Claim 3 ($`W`$ is a cut Bessel function for $`F`$).* By Claim 2(c), $`\chi_g`$ is constant on each coset $`yK`$, which is open. So $`\chi_g`$ is locally constant, hence continuous, and so is $`W`$. A continuous map into the finite-dimensional space $`\mathbb C^{\mathcal C_Z}`$ is Borel measurable with separable range, hence strongly measurable. Also $`\|W(y)\|^2=\sum_c|\chi_g(ya_c^{-1})|^2\le|\mathcal C_Z|`$. By Claim 2(b), $`W(uy)_c=\chi_g(uya_c^{-1})=\psi(g^{-1}\sigma_T(u))W(y)_c`$ for $`u\in\mathsf U`$. So $`W`$ is a [Bessel function of frequency](../definitions/grh_is_bessel.md) $`g^{-1}`$. Finally, if $`W(y)\ne0`$, then $`\langle W(y),W(y)\rangle=\|W(y)\|^2\ne0`$, and Claim 4(i) below with $`x_1=x_2=y`$ gives $`u\in\mathsf U`$ with $`uy\in\Gamma_{J_T}(1)=B_{\mathrm{box}}`$.

*Claim 4 (close boxed translates).* Let $`x_1,x_2\in G`$ with $`\langle W(x_1),W(x_2)\rangle\ne0`$. (i) There are $`u_1,u_2\in\mathsf U`$ with $`u_1x_1\in\Gamma_{J_T}(1)`$ and $`(u_1x_1)^{-1}(u_2x_2)\in K`$. (ii) For every gauge $`\Gamma`$ of $`F`$, with size sets $`B_i`$, we have $`u_1x_1,u_2x_2\in B_{\mathrm{box}}`$, and $`g^{-1}(u_2x_2-u_1x_1)`$ [has size](../definitions/grh_has_mat_size.md) $`2`$ for $`\Gamma`$.

(i) The inner product is $`\sum_c\overline{\chi_g(x_1a_c^{-1})}\,\chi_g(x_2a_c^{-1})\ne0`$. So for some $`c`$ both $`\chi_g(x_1a_c^{-1})`$ and $`\chi_g(x_2a_c^{-1})`$ are nonzero, and there are $`u_1',u_2'\in\mathsf U`$ with $`s_i=u_i'^{-1}x_ia_c^{-1}\in K`$. Put $`u_i=u_i'^{-1}`$. Then $`u_1x_1=s_1a_c\in K Z\subseteq\Gamma_{J_T}(1)`$. Also $`(u_1x_1)^{-1}(u_2x_2)=a_c^{-1}(s_1^{-1}s_2)a_c\in K`$ by Claim 1, since $`a_c\in Z\le\Gamma_{J_T}(1)`$.

(ii) Put $`s=(u_1x_1)^{-1}(u_2x_2)\in K`$. Then $`u_2x_2=(u_1x_1)s\in\Gamma_{J_T}(1)=B_{\mathrm{box}}`$, as is $`u_1x_1`$. Further, $`g^{-1}(u_2x_2-u_1x_1)=(u_1x_1)\cdot g^{-1}(s-1)`$. Both factors have entries in $`R`$, so every column of the product lies in $`R^I=\mathcal B`$ (standard level). The gauge axiom $`\mathcal B\subseteq B_1^I`$ puts every entry in $`B_1`$. Finally $`B_1\subseteq B_2`$, since $`y\in B_1`$ and $`1\in B_1`$ give $`y=y\cdot1\in B_2`$.

*Claim 5 (an integral unit among the floor values).* Let $`\sigma,x\in G`$ with $`\langle W(\sigma),W(\sigma x)\rangle\ne0`$ and $`0\le a<\varrho`$. Then there is $`c\in A^\times`$ with $`c\in R`$, $`c\in\mathfrak g_a(\sigma,\sigma x)`$ and $`\mathrm{vol}(\mathfrak g_a(\sigma,\sigma x))\le\mathrm{mod}_A(c)`$.

By Claim 4(i) there is $`u\in\mathsf U`$ with $`u\sigma\in\Gamma_{J_T}(1)`$. Let $`X`$ be the $`(I\sqcup I)\times I`$ matrix with upper block $`\sigma^{-1}`$ and lower block $`g^{-1}(\sigma^{-1}-(\sigma x)^{-1})`$. It has the left inverse $`(\sigma\ \ 0)`$ over $`A`$. The subring $`R\subseteq A`$ is a [valuation pair](../definitions/grh_is_valuation_pair.md) (semilocal field axiom). So [the block triangular primitivity lemma](grh_gap_exists_is_primitive_matrix_mul.md), with weight $`\mathrm{lev}`$, gives $`Y\in\mathrm{GL}_I(A)`$ with $`Y_{ij}=0`$ whenever $`\mathrm{lev}(j)<\mathrm{lev}(i)`$, such that $`XY`$ has entries in $`R`$ and some $`L\in\mathrm{Mat}_{I\times(I\sqcup I)}(R)`$ satisfies $`L(XY)=1`$.

The matrices $`M`$ with $`M_{ij}=0`$ whenever $`\mathrm{lev}(j)<\mathrm{lev}(i)`$ are closed under sums and products and contain $`1`$. A product term $`M_{il}M'_{lj}`$ with $`\mathrm{lev}(j)<\mathrm{lev}(i)`$ needs $`\mathrm{lev}(i)\le\mathrm{lev}(l)\le\mathrm{lev}(j)`$, which is impossible. By Cayley–Hamilton, $`Y\,q(Y)=\pm\det(Y)\cdot1`$ for a polynomial $`q`$, and $`\det Y\in A^\times`$. So $`Y^{-1}=\pm\det(Y)^{-1}q(Y)`$ is again of this form.

Let $`i=e^*_a`$ be the [index](../definitions/grh_e_star.md) of $`a`$ in the last block, so $`\mathrm{lev}(i)=2\varrho-a`$, and let $`w\in A^I`$ satisfy $`w(e^*_b)=0`$ for all $`b< a`$. Two facts follow.

- $`(uw)_i=w_i`$. In $`\sum_j u_{ij}w_j`$, we have $`u_{ij}=\delta_{ij}`$ when $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$. The remaining $`j`$ with $`\mathrm{lev}(j)>2\varrho-a`$ are the $`e^*_b`$ with $`b< a`$, where $`w_j=0`$.
- $`(Y^{-1}w)_i=(Y^{-1})_{ii}w_i`$. In $`\sum_j(Y^{-1})_{ij}w_j`$, the terms with $`\mathrm{lev}(j)<\mathrm{lev}(i)`$ vanish. The $`j\ne i`$ with $`\mathrm{lev}(j)\ge2\varrho-a`$ are the $`e^*_b`$ with $`b< a`$, where $`w_j=0`$.

The column $`\omega=Ye_i`$ satisfies $`\omega(e^*_b)=Y_{e^*_b,i}=0`$ for $`b< a`$, since $`\mathrm{lev}(e^*_b)=2\varrho-b>\mathrm{lev}(i)`$. The second fact with $`w=\omega`$ gives $`1=(Y^{-1}Y)_{ii}=(Y^{-1})_{ii}Y_{ii}`$. So $`\gamma=(Y^{-1})_{ii}`$ is a unit with inverse $`c=Y_{ii}`$. Now check the three properties of $`c`$.

- $`c\in R`$. The matrix $`uY=(u\sigma)(\sigma^{-1}Y)`$ has entries in $`R`$, because $`u\sigma\in\Gamma_{J_T}(1)`$ and $`\sigma^{-1}Y`$ is the upper block of $`XY`$. By the first fact, $`c=\omega_i=(u\omega)_i=(uY)_{ii}\in R`$.
- $`c\in\mathfrak g_a(\sigma,\sigma x)`$. The vector $`\sigma^{-1}\omega`$ is column $`i`$ of the upper block of $`XY`$, and $`g^{-1}(\sigma^{-1}\omega-(\sigma x)^{-1}\omega)`$ is column $`i`$ of its lower block. Both lie in $`R^I=\mathcal B`$. Since $`\omega(e^*_b)=0`$ for $`b< a`$, the definition of the [floor values](../definitions/grh_floor_values.md) gives $`c=\omega(e^*_a)\in\mathfrak g_a(\sigma,\sigma x)`$.
- The volume bound. Let $`w`$ be any vector in the defining set of $`\mathfrak g_a(\sigma,\sigma x)`$. Then $`Xw\in R^{I\sqcup I}`$, so $`Y^{-1}w=L(XY)Y^{-1}w=LXw\in R^I`$. By the second fact, $`\gamma\,w(e^*_a)=(Y^{-1}w)_i\in R`$. So $`\mathfrak g_a(\sigma,\sigma x)\subseteq\{t\in A:\gamma t\in R\}`$. By monotonicity of the measure and Step 0(b) (with $`\mathrm{vol}(R)=1`$), $`\mathrm{vol}(\mathfrak g_a(\sigma,\sigma x))\le\mathrm{mod}_A(\gamma)^{-1}`$. By Step 0(a), $`\mathrm{mod}_A(\gamma)^{-1}=\mathrm{mod}_A(\gamma^{-1})=\mathrm{mod}_A(c)`$.

*Claim 6 (the integrand on $`K`$).* $`\int_K^-\Phi^2\,d\mathsf M\le\mathsf M(Z)^2\,\mathsf M(K)`$. Let $`x\in K`$ and $`y\in Z`$. By Claim 1 with $`h=y^{-1}\in\Gamma_{J_T}(1)`$, $`yxy^{-1}\in K`$. Claim 2(a) with $`u=1`$ gives $`\chi_g(yxy^{-1})=\psi(g^{-1}\sigma_T(1))=\psi(0)=1`$, because the off-diagonal entries of $`1`$ vanish. Since $`Z`$ is measurable, $`\int_Z\chi_g(yxy^{-1})\,d\mathsf M(y)`$ is the Bochner integral of the constant $`1`$ against $`\mathsf M\restriction_Z`$. This is the real number $`\mathsf M(Z)`$ if $`\mathsf M(Z)<\infty`$, and $`0`$ otherwise. In both cases $`\Phi(x)\le\mathsf M(Z)`$, so $`\int_K^-\Phi^2\,d\mathsf M\le\mathsf M(Z)^2\mathsf M(K)`$.

**Step 1 (splitting off $`K`$).** The set $`K`$ is open in $`G`$: it is defined by the conditions that the entries of $`x`$, of $`x^{-1}=J^{-1}x^*J`$ and of $`g^{-1}(x-1)`$ lie in the open set $`R`$, and these entries are continuous functions of $`x`$ (the involution is continuous). So $`K`$ is measurable. Since $`\mathsf M=\mathsf M\restriction_K+\mathsf M\restriction_{G\setminus K}`$ and the lower integral is additive in the measure,

```math
\mathcal Q^0_F(Z)=\int_K^-\Phi^2\,d\mathsf M+\int_{G\setminus K}^-\Phi^2\,d\mathsf M.
```

By Claim 6 of Step 0(h), the first term is at most $`\mathsf M(Z)^2\mathsf M(K)`$.

**Step 2 (bounding $`\Phi`$ by the pivot modulus).** By [the phase integral as an averaged kernel](grh_enorm_integral_phase_eq_upper_pairing.md), for every $`x\in G`$,

```math
\Phi(x)=\bigl|(\mathrm{av}_{\ge0}k)(1,x)\bigr|\cdot v .
```

We show $`|(\mathrm{av}_{\ge0}k)(1,x)|\le P(x)`$. By conditions 1 and 4 of a pairing kernel, $`t\mapsto k(t,tx)`$ is measurable and $`\int\|k(t,tx)\|\,d\theta_{\ge0}(t)\le c<\infty`$, so it is $`\theta_{\ge0}`$-integrable. By the definition of the upper measure, $`\theta_{\ge0}=\theta_{\ge1}*\theta_0`$ is the pushforward of $`\theta_{\ge1}\otimes\theta_0`$ under $`(\tau,\sigma)\mapsto\tau\sigma`$. Therefore $`(\tau,\sigma)\mapsto k(\tau\sigma,\tau\sigma x)`$ is integrable for $`\theta_{\ge1}\otimes\theta_0`$. The change of variables and Fubini's theorem for s-finite measures (Step 0(g)) give

```math
(\mathrm{av}_{\ge0}k)(1,x)=\int_G\Bigl(\int_G k(\tau\sigma,\tau\sigma x)\,d\theta_{\ge1}(\tau)\Bigr)d\theta_0(\sigma)=\int_G(\mathrm{av}_{\ge1}k)(\sigma,\sigma x)\,d\theta_0(\sigma).
```

Here the inner Bochner integral is $`(\mathrm{av}_{\ge1}k)(\sigma,\sigma x)`$ by definition, including the convention that it is $`0`$ when not integrable. The modulus of a Bochner integral is at most the lower integral of the modulus, which gives the claim. Consequently $`\Phi(x)^2\le P(x)^2v^2`$ for all $`x`$. Put $`f=1_{G\setminus K}\cdot P^2\colon G\to[0,\infty]`$. Since $`K`$ is measurable and $`v^2<\infty`$,

```math
\int_{G\setminus K}^-\Phi^2\,d\mathsf M\le\int_{G\setminus K}^-P^2v^2\,d\mathsf M=v^2\int_G^-f\,d\mathsf M .
```

**Step 3 (the shell bound and its first hypotheses).** Put $`n=\varrho+1`$, $`N=10^9n^4`$ and $`t'=t+1+n+N`$. We apply [the shell bound](grh_lintegral_shells_le.md) with $`j=0`$, $`t'`$ in place of $`t`$, depth $`\alpha=1`$ (so the gauge is $`\Gamma`$ of Step 0(e)), the constant sequences $`p=q=1`$, the function $`f`$, and the number $`e`$. Its hypotheses are checked as follows.

- $`j=0\le\varrho`$.
- $`t'+10^8n^4\le t+10^{10}n^4\le |\kappa|`$. Since $`n\ge1`$ we have $`1+n\le2n^4`$, so $`1+n+N+10^8n^4\le(2+1.1\cdot10^9)n^4\le10^{10}n^4`$. The last inequality $`t+10^{10}n^4\le |\kappa|`$ is the hypothesis of the statement.
- $`p=q=1`$ are [heads of length](../definitions/grh_is_head.md) $`0`$: the only condition, $`\ell=0`$, asks that the empty product $`1`$ have inverse in $`B_1=R`$, which holds. The condition for $`j\ne0`$ is vacuous.
- $`f\le\mathcal Q^+_0`$. At $`j=0`$ the [Weyl elements](../definitions/grh_weyl_elem.md) $`w_{T,0}(p)`$ and $`w_{T,0}(q)`$ are the identity (there is no pair with index $`a<0`$), so $`d=1`$. Hence the two kernels of the [form majorant](../definitions/grh_form_majorant.md) (with $`W=W'=W_Z`$) both equal $`k`$. The [stack measure](../definitions/grh_stack_measure.md) $`\mathsf m_{0,0}`$ is $`\delta_1`$. By Step 0(g), $`\mathcal Q^+_0(x)=\lvert k\rvert_0(1,x)\,\lvert k\rvert_0(1,x)=P(x)^2\ge f(x)`$.

**Step 4 (the position hypothesis).** Note $`e\le1/2<1`$. Let $`x\in C_{\mathrm{pos}}`$; we show $`f(x)^2\le(e^{s_F})^2\mathsf D_0(1,1,W,W;x)`$, where $`s_F`$ is the [volume exponent](../definitions/grh_volume_exponent.md) and $`\mathsf D_0`$ is the [self-norm product](../definitions/grh_self_norm_product.md) for $`\Gamma`$. If $`x\in K`$, then $`f(x)=0`$ and there is nothing to prove. Let $`x\notin K`$, so $`f(x)=P(x)^2`$.

*Cap hypothesis.* For $`\sigma\in G`$ and $`0\le a<\varrho`$ put $`V_a(\sigma)=\mathrm{vol}(\mathfrak g_a(\sigma,\sigma x))`$, with $`\mathfrak g_a`$ the set of [floor values](../definitions/grh_floor_values.md). We claim the following: for every $`\sigma\in G`$ (in particular every $`\sigma\in H_0`$) with $`k(\sigma,\sigma x)\ne0`$, there is $`a`$ with $`0\le a<\varrho`$ and $`V_a(\sigma)\le e`$. Suppose instead that $`k(\sigma,\sigma x)=\langle W(\sigma),W(\sigma x)\rangle\ne0`$ and $`V_a(\sigma)>e`$ for all $`a<\varrho`$. We apply [the size bound from floor values](grh_gap_has_mat_size_sub_one_of_floor_values.md) with both gauges equal to $`\Gamma`$, $`j=0`$, $`p=q=1`$, and with its points $`(x,y)`$ equal to $`(\sigma,x)`$, so that its $`xy`$ is $`\sigma x`$. Its hypotheses hold:

- $`p,q`$ are heads of length $`0`$ for $`\Gamma`$, as in Step 3, and the condition for $`j\ne0`$ is vacuous.
- Condition 1: Claim 4 of Step 0(h) (close boxed translates), applied to the points $`x_1=\sigma`$, $`x_2=\sigma x`$ and the gauge $`\Gamma`$, gives $`u,v'\in\mathsf U`$ with $`u\sigma\in B_{\mathrm{box}}`$, $`v'(\sigma x)\in B_{\mathrm{box}}`$, and $`g^{-1}(v'(\sigma x)-u\sigma)`$ of size $`2`$.
- Condition 2: $`w_{T,0}(1)^{-1}\sigma=\sigma`$ and $`w_{T,0}(1)^{-1}\sigma x=\sigma x`$ are [near](../definitions/grh_is_near.md) at $`0`$. The defining condition of $`Q_0`$ can restrict an entry only if the maximum of its column index's floor and level is negative or $`\varrho+1<0`$, neither of which can hold, so $`Q_0=G`$. For any $`h\in G`$, $`\xi=h^{-1}\in Q_0`$ and $`\xi h=1\in\Gamma_{J_T}(1)=B_{\mathrm{box}}`$ (standard level).
- Condition 3: let $`0\le a<\varrho`$. By Claim 5 of Step 0(h) (an integral unit among the floor values), applied with index $`a`$ to the points $`\sigma,x`$ (using $`\langle W(\sigma),W(\sigma x)\rangle\ne0`$), there is $`c\in A^\times`$ with $`c\in R`$, $`c\in\mathfrak g_a(\sigma,\sigma x)`$ and $`V_a(\sigma)\le\mathrm{mod}_A(c)`$. If $`c^{-1}\notin R`$, Lemma A gives $`V_a(\sigma)\le\mathrm{mod}_A(c)\le e`$, contrary to the assumption. So $`c^{-1}\in R=B_1`$.

The conclusion is that $`g^{-1}(x-1)`$ [has size](../definitions/grh_has_mat_size.md) $`99n`$ for $`\Gamma`$, that is, all its entries lie in $`B_{99n}=R`$. By Lemma B, $`x\in K`$, a contradiction. This proves the claim.

*Capped pivot estimate.* Since $`k`$ is a pairing kernel for $`(0,1_G)`$ and $`x\in C_{\mathrm{pos}}`$, [the capped pivot estimate](grh_pivot_modulus_sq_le_of_capped.md) applies with $`l=0`$, base point $`g=1`$, $`\varepsilon=e`$ and the gauge $`\Gamma`$, whose cap hypothesis is the claim just proved. With $`C=\Lambda^{10^4n}=2^{10^4n}`$ it gives

```math
P(x)^2=\Bigl(\int_G\bigl|(\mathrm{av}_{\ge1}k)(\sigma,\sigma x)\bigr|\,d\theta_0(\sigma)\Bigr)^2\le e^{s_F}\,2^{10^4n\varrho}\,\frac{\mathsf b_0(1)}{\wp_0(1,x)}=e^{s_F}\,2^{10^4n\varrho}\,\mathsf b_0(1).
```

Here $`\mathsf b_0=\mathsf b_0(k,x;\cdot)`$ is the [weighted square sum](../definitions/grh_weighted_square_sum.md), and the [floor weight](../definitions/grh_floor_weight.md) $`\wp_0`$ is an empty product, equal to $`1`$.

*The self-norm product at $`j=0`$.* With $`j=0`$ and $`p=q=1`$, the product of floor moduli in $`\mathsf D_0`$ is empty. The ratio $`d=w_{T,0}(1)^{-1}w_{T,0}(1)`$ is $`1`$, so both kernels of $`\mathsf D_0`$ equal $`k`$. The [self-norm](../definitions/grh_self_norm.md) is $`\mathsf Z_0(k;x)=\int^-\mathsf b_0\,d\nu_{0,0}=\mathsf b_0(1)`$, since $`\nu_{0,0}=\delta_1`$ (Step 0(g)). Hence $`\mathsf D_0(1,1,W,W;x)=2^{3\cdot10^6n^3}\mathsf b_0(1)^2`$. Squaring the capped estimate, and using $`\varrho< n`$ and $`2\cdot10^4n\varrho\le2\cdot10^4n^2\le3\cdot10^6n^3`$,

```math
f(x)^2=\bigl(P(x)^2\bigr)^2\le\bigl(e^{s_F}\bigr)^2\,2^{2\cdot10^4n\varrho}\,\mathsf b_0(1)^2\le\bigl(e^{s_F}\bigr)^2\,2^{3\cdot10^6n^3}\,\mathsf b_0(1)^2=\bigl(e^{s_F}\bigr)^2\,\mathsf D_0(1,1,W,W;x).
```

**Step 5 (applying the shell bound).** The [head density](../definitions/grh_head_density.md) $`\kappa_0(1,1)`$ is an empty product, equal to $`1`$. By Steps 3 and 4 the shell bound gives

```math
\int_G^-f\,d\mathsf M\le\min(1,e)^{t'}\cdot\frac{\mathsf M(Z)\,\mathsf M(K)}{v^2}\cdot2^{N}=e^{t'}\,\mathsf M(Z)\,\mathsf M(K)\,v^{-2}\,2^N,
```

using $`\min(1,e)=e`$.

**Step 6 (conclusion).** By Steps 1, 2 and 5 and $`v^2v^{-2}=1`$ (Step 0(a)),

```math
\mathcal Q^0_F(Z)\le\mathsf M(Z)^2\mathsf M(K)+e^{t'}\,2^N\,\mathsf M(Z)\,\mathsf M(K).
```

Now $`e^{t'}=e^{t+1}e^{n}e^{N}`$, with $`e\le\mathrm{vol}(R\setminus R^\times)`$ in the first factor and $`e\le1/2`$ in the other two. So $`e^{t'}2^N\le\mathrm{vol}(R\setminus R^\times)^{t+1}(1/2)^n(1/2)^N2^N=\mathrm{vol}(R\setminus R^\times)^{t+1}(1/2)^n`$. Therefore

```math
\mathcal Q^0_F(Z)\le\mathsf M(Z)\,\mathsf M(K)\Bigl(\mathsf M(Z)+\mathrm{vol}(R\setminus R^\times)^{t+1}(1/2)^n\Bigr),
```

which is the statement, since $`K=K_F(g)`$. $`\blacksquare`$

## Formalization

```lean
lemma floorZeroForm_le_main_term : F.floorZeroForm Z ≤ F.groupMeasure Z * F.groupMeasure
  F.congGroup * (F.groupMeasure Z + volume (P.R \ P.intUnits) ^ (t + 1) * 2⁻¹ ^ 𝔰.n) :=
```
