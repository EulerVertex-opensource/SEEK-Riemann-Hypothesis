---
type: lemma
title: "The conjugation phase integral over an intermediate group is an averaged kernel"
status: draft
source:
  kind: note
depends_on: [grh_stack_measure_zero_eq, grh_asc_conv_unitary_level, grh_asc_conv_heisenberg_measure_invariant, grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_eq_bessel_u, grh_mem_unitri_group_of_mem_bessel_u, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_group_measure_ne_top, lib_tonelli_nonnegative]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_floor_modulus, grh_upper_pairing, grh_translate_pairing, grh_is_lattice_level, grh_place_2, grh_bessel_u, grh_simple_root_sum, grh_asc_conv, grh_heisenberg_measure, grh_upper_measure, grh_desc_conv, grh_floor_measure, grh_stack_measure, grh_weyl_law]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.enorm_integral_phase_eq_upperPairing"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "199-205"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md), and let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, and $`W_Z(y)_c=\chi_g(ya_c^{-1})`$. Let $`K_{0,1}`$ be the [average over the upper floors](../definitions/grh_upper_pairing.md), from floor $`0`$ on, of the [translate pairing](../definitions/grh_translate_pairing.md) $`(x,y)\mapsto\langle W_Z(x),W_Z(1\cdot y)\rangle`$, and let $`v=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g)\in[0,\infty]`$ be the product of the [floor moduli](../definitions/grh_floor_modulus.md). Then for every $`x\in G`$

```math
\Bigl|\int_Z\chi_g\bigl(yxy^{-1}\bigr)\,d\mathsf M(y)\Bigr|=\bigl|K_{0,1}(1,x)\bigr|\cdot v
```

in $`[0,\infty]`$. The left side is the complex Bochner integral against the restriction of $`\mathsf M`$ to $`Z`$.

## Proof

The idea: write $`\mathsf M=\alpha*\theta`$ with $`\alpha`$ the ascending convolution of the Heisenberg measures and $`\theta`$ the upper measure from floor $`0`$, apply Fubini, and compute the inner $`\alpha`$-integral pointwise. For fixed $`\sigma`$, the integral of $`u\mapsto\mathbf 1_Z(u\sigma)\chi_g(u\sigma x(u\sigma)^{-1})`$ against $`\alpha`$ equals $`v\,\langle W_Z(\sigma),W_Z(\sigma x)\rangle`$. Integrating this over $`\theta`$ gives $`v\,K_{0,1}(1,x)`$.

**Step 0 (notation and standing facts).** Write $`J=J_T`$, $`I`$ for the index set of $`J`$, $`\Gamma(a)=\Gamma_{J}(a)`$, $`K=\Gamma(g)=K_F(g)`$, $`\chi=\chi_g`$, $`W=W_Z`$, and $`\mathsf U`$ for the [block unitriangular subgroup](../definitions/grh_bessel_u.md); $`\sigma_T`$ is the [simple-root sum](../definitions/grh_simple_root_sum.md). For $`y\in G`$ put $`S_{g,y}=\{u\in\mathsf U:u^{-1}y\in K\}`$, so by the definition of the [Bessel phase](../definitions/grh_integral_place_phase.md) $`\chi(y)=\psi(g^{-1}\sigma_T(u_{g,y}))`$ for the chosen $`u_{g,y}\in S_{g,y}`$ when $`S_{g,y}\ne\varnothing`$, and $`\chi(y)=0`$ otherwise. For a coset $`c\in\mathcal C_Z`$ we have $`c=Ka_c`$ with $`a_c\in Z`$. The inner product on $`\mathbb C^{\mathcal C_Z}`$ is $`\langle w,w'\rangle=\sum_c\overline{w_c}\,w'_c`$. Convolution is $`\mu*\nu=m_*(\mu\otimes\nu)`$ with $`m(x,y)=xy`$.

(0a) *Integrality and the number $`v`$.* A standard level is a [lattice level](../definitions/grh_is_lattice_level.md), so $`g\in R`$ and $`\bar g=g`$. By the [integral place](../definitions/grh_integral_place.md) structure, $`R`$ is a compact open subring, $`\psi`$ is an additive character with $`|\psi|=1`$, and for $`a\in A`$ we have $`a\in R`$ if and only if $`\psi(ra)=1`$ for all $`r\in R`$. The modulus $`\mathrm{mod}_A`$ is a multiplicative monoid homomorphism into $`[0,\infty]`$ ([place structure](../definitions/grh_place_2.md)); from $`\mathrm{mod}_A(g)\mathrm{mod}_A(g^{-1})=\mathrm{mod}_A(1)=1`$ we get $`0<\mathrm{mod}_A(g)<\infty`$. Write $`N_l=|\kappa|+1+2\max\{\varrho-(l+1),0\}`$. Hence each [floor modulus](../definitions/grh_floor_modulus.md) $`\mathrm{mod}^{(l)}(g)=\mathrm{mod}_A(g)^{N_l}\mathrm{mod}_A(g)^{1/2}`$ lies in $`(0,\infty)`$, and so does $`v=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g)`$.

(0b) *Topology.* $`G`$ carries the topology of a subgroup of $`\mathrm{GL}_I(A)`$: the maps $`y\mapsto y_{pq}`$ and $`y\mapsto(y^{-1})_{pq}`$ are continuous, $`G`$ is a topological group, and since $`A`$ is Polish, $`G`$ is second countable. Hence the Borel $`\sigma`$-algebra of $`G\times G`$ is the product of the Borel $`\sigma`$-algebras, and multiplication, inversion and translations are continuous, hence Borel. The set $`K`$ consists of the $`y\in G`$ such that the entries of $`y`$, of $`y^{-1}`$ and of $`g^{-1}(y-1)`$ lie in $`R`$. This is a finite intersection of preimages of the open set $`R`$ under continuous maps, so $`K`$ is open. It is a subgroup: if $`y,y'\in K`$, then $`yy'`$ and $`(yy')^{-1}=y'^{-1}y^{-1}`$ have entries in $`R`$, $`g^{-1}(yy'-1)=g^{-1}(y-1)y'+g^{-1}(y'-1)`$, and $`g^{-1}(y^{-1}-1)=-y^{-1}\,g^{-1}(y-1)`$. Since $`K\le Z`$, $`Z=\bigcup_{z\in Z}Kz`$ is a union of open sets, so $`Z`$ is open and Borel.

(0c) *The measures.* Let $`\alpha=\alpha_{\varrho+2}=\eta_0*\cdots*\eta_{\varrho+1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md). Let $`\theta=\theta_{\ge0}`$ be the [upper measure](../definitions/grh_upper_measure.md) from floor $`0`$. By definition, $`\theta=D(0,\varrho+2)`$ is the [descending convolution](../definitions/grh_desc_conv.md) $`\theta_{\varrho+1}*\cdots*\theta_0`$ of the [floor measures](../definitions/grh_floor_measure.md). By [the factorization of the stack measure](grh_stack_measure_zero_eq.md) with $`j=\varrho+2`$, the [group measure](../definitions/grh_group_measure.md) is

```math
\mathsf M=\mathsf m_{0,\varrho+2}=\alpha*\theta .
```

All these measures are s-finite, that is, countable sums of finite measures. The Haar measures $`\mathrm{vol}_A`$ and $`\mathrm{vol}_{A^-}`$ on the locally compact Polish groups $`A`$ and $`A^-`$ are $`\sigma`$-finite. So are their finite products. A measure with a $`[0,\infty]`$-valued density with respect to a $`\sigma`$-finite measure is s-finite. In particular, the measure $`\mathrm{mod}_A(c)^{d_l}\,dc`$ defining the [Weyl law](../definitions/grh_weyl_law.md) is s-finite. The measures $`\theta_{\varrho}`$ and $`\mu_H`$ of the [level](../definitions/grh_level_2.md) are s-finite by definition, and $`\delta_1`$ is finite. Pushforwards of s-finite measures are s-finite (a non-measurable map gives the zero measure by convention), and products of s-finite measures are s-finite. Hence every $`\eta_l`$, every $`\omega_l`$, every floor measure, every convolution of these, and so $`\alpha`$, $`\theta`$ and $`\mathsf M`$, is s-finite.

(0d) *The subgroup $`\mathsf U`$.* $`\mathsf U`$ is a subgroup of $`G`$. By [unitriangularity of the Bessel unipotent group](grh_mem_unitri_group_of_mem_bessel_u.md), $`\mathsf U\subseteq Q_{\varrho+1}`$. Hence [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma_T(hu)=\sigma_T(h)+\sigma_T(u)`$ for $`h,u\in\mathsf U`$. By [the floor description of the Bessel unipotent group](grh_unipotent_below_eq_bessel_u.md) with $`l=\varrho+2\ge\varrho`$, $`\mathcal N_{<\varrho+2}=\mathsf U`$. Therefore [almost-everywhere membership](grh_ae_asc_conv_mem_unipotent_below.md) with $`j=\varrho+2`$ says that $`\alpha`$-almost every $`u`$ lies in $`\mathsf U`$, i.e. $`\alpha(G\setminus\mathsf U)=0`$. Also [invariance of the ascending convolution](grh_asc_conv_heisenberg_measure_invariant.md) with $`j=\varrho+2`$ gives $`\alpha*\delta_s=\alpha`$ for every $`s\in\mathsf U`$.

**Claim 1 (Tonelli and Fubini for s-finite measures).** Let $`\mu=\sum_i\mu_i`$ and $`\nu=\sum_j\nu_j`$ be countable sums of finite Borel measures on $`G`$, and let $`\lambda=\mu\otimes\nu=\sum_{i,j}\mu_i\otimes\nu_j`$ be their product measure on $`G\times G`$. Equivalently, $`\lambda(E)=\int\nu(E_x)\,d\mu(x)`$.

(a) If $`\Phi\colon G\times G\to[0,\infty]`$ is Borel (equivalently, measurable for the product $`\sigma`$-algebra, by (0b)), then $`x\mapsto\int\Phi(x,y)\,d\nu(y)`$ and $`y\mapsto\int\Phi(x,y)\,d\mu(x)`$ are Borel, and

```math
\int_G\int_G\Phi\,d\nu\,d\mu=\int\Phi\,d\lambda=\int_G\int_G\Phi\,d\mu\,d\nu .
```

(b) If $`F\colon G\times G\to\mathbb C`$ is Borel and $`\int|F|\,d\lambda<\infty`$, then for $`\nu`$-almost every $`y`$ the function $`x\mapsto F(x,y)`$ is $`\mu`$-integrable. The function $`y\mapsto\int F(x,y)\,d\mu(x)`$ (Bochner integral, set to $`0`$ where it is not integrable) is $`\nu`$-integrable, and $`\int_G\int_GF(x,y)\,d\mu(x)\,d\nu(y)=\int F\,d\lambda`$.

*Proof.* (a) For finite $`\mu_i,\nu_j`$, [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) gives measurability of $`y\mapsto\int\Phi(x,y)\,d\mu_i(x)`$ and $`x\mapsto\int\Phi(x,y)\,d\nu_j(y)`$, and both iterated integrals equal $`\int\Phi\,d(\mu_i\otimes\nu_j)`$. For nonnegative Borel functions, integration against a countable sum of measures is the sum of the integrals (monotone convergence). Hence $`\int\Phi(x,y)\,d\mu(x)=\sum_i\int\Phi(x,y)\,d\mu_i(x)`$ is Borel in $`y`$, as a countable sum of Borel functions; likewise in $`x`$. Interchanging sums of nonnegative terms with integrals,

```math
\int\Phi\,d\lambda=\sum_{i,j}\int\Phi\,d(\mu_i\otimes\nu_j)=\sum_j\int_G\sum_i\int_G\Phi\,d\mu_i\,d\nu_j=\int_G\int_G\Phi\,d\mu\,d\nu,
```

and symmetrically for the other order.

(b) Write $`F=F_0-F_1+\mathrm i(F_2-F_3)`$ with $`F_k`$ the positive and negative parts of $`\mathrm{Re}F`$ and $`\mathrm{Im}F`$. These are Borel with $`0\le F_k\le|F|`$. Put $`I_\Phi(y)=\int\Phi(x,y)\,d\mu(x)`$ for $`\Phi\ge0`$; it is Borel by (a). By (a), $`\int I_{|F|}\,d\nu=\int|F|\,d\lambda<\infty`$. So the Borel set $`N=\{y:I_{|F|}(y)=\infty\}`$ is $`\nu`$-null. For $`y\notin N`$ the section $`x\mapsto F(x,y)`$ (Borel, as a section of a Borel function) is $`\mu`$-integrable, and $`\int F(x,y)\,d\mu(x)=I_{F_0}(y)-I_{F_1}(y)+\mathrm i(I_{F_2}(y)-I_{F_3}(y))`$. Each $`\mathbf 1_{G\setminus N}I_{F_k}`$ is Borel, finite, and bounded by $`I_{|F|}`$. By (a) it is $`\nu`$-integrable with integral $`\int F_k\,d\lambda<\infty`$. So $`y\mapsto\int F(x,y)\,d\mu(x)`$ agrees $`\nu`$-almost everywhere with the integrable function $`\mathbf 1_{G\setminus N}\bigl(I_{F_0}-I_{F_1}+\mathrm i(I_{F_2}-I_{F_3})\bigr)`$. So it is $`\nu`$-integrable, and its integral is $`\int F_0\,d\lambda-\int F_1\,d\lambda+\mathrm i(\int F_2\,d\lambda-\int F_3\,d\lambda)=\int F\,d\lambda`$, by linearity of the integral for the $`\lambda`$-integrable functions $`F_k`$. $`\square`$

**Claim 2 (the Bessel phase).** (a) If $`u\in\mathsf U`$ and $`u^{-1}y\in K`$, then $`\chi(y)=\psi(g^{-1}\sigma_T(u))`$. (b) $`\chi(yk)=\chi(y)`$ for $`y\in G`$, $`k\in K`$. (c) $`\chi(uy)=\psi(g^{-1}\sigma_T(u))\,\chi(y)`$ for $`u\in\mathsf U`$, $`y\in G`$. (d) $`|\chi|\le1`$, and $`\chi`$ is continuous, hence Borel.

*Proof.* (a) Then $`S_{g,y}\ne\varnothing`$. Put $`w=u_{g,y}`$, so $`w\in\mathsf U`$ and $`w^{-1}y\in K`$, and $`\chi(y)=\psi(g^{-1}\sigma_T(w))`$. Let $`h=w^{-1}u\in\mathsf U`$. Then $`h=(w^{-1}y)(u^{-1}y)^{-1}\in K`$. So the entries of $`h`$ and $`h^{-1}`$ lie in $`R`$ and those of $`g^{-1}(h-1)`$ lie in $`R`$. By [integrality of the normalized simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (ring $`A`$, subring $`Q=R`$), $`g^{-1}\sigma_T(h)\in R`$. By (0a) with $`r=1`$, $`\psi(g^{-1}\sigma_T(h))=1`$. By (0d), $`\sigma_T(u)=\sigma_T(wh)=\sigma_T(w)+\sigma_T(h)`$. Since $`\psi`$ is additive,

```math
\psi(g^{-1}\sigma_T(u))=\psi(g^{-1}\sigma_T(w))\,\psi(g^{-1}\sigma_T(h))=\chi(y).
```

(b) Since $`K`$ is a group, $`u^{-1}yk\in K`$ if and only if $`u^{-1}y\in K`$, so $`S_{g,yk}=S_{g,y}`$. If this set is empty, both values are $`0`$. Otherwise, for any $`u`$ in it, (a) gives $`\chi(yk)=\psi(g^{-1}\sigma_T(u))=\chi(y)`$.

(c) If $`S_{g,y}\ne\varnothing`$, let $`w=u_{g,y}`$. Then $`uw\in\mathsf U`$ and $`(uw)^{-1}(uy)=w^{-1}y\in K`$. By (a) and (0d),

```math
\chi(uy)=\psi(g^{-1}\sigma_T(uw))=\psi(g^{-1}\sigma_T(u))\,\psi(g^{-1}\sigma_T(w))=\psi(g^{-1}\sigma_T(u))\,\chi(y).
```

If $`S_{g,y}=\varnothing`$, then $`\chi(y)=0`$, and also $`S_{g,uy}=\varnothing`$. Indeed, if $`u'\in\mathsf U`$ and $`u'^{-1}uy\in K`$, then $`u^{-1}u'\in\mathsf U`$ and $`(u^{-1}u')^{-1}y=u'^{-1}uy\in K`$, a contradiction. So $`\chi(uy)=0`$.

(d) The values of $`\chi`$ are $`0`$ or values of $`\psi`$, which have modulus $`1`$. By (b), $`\chi`$ is constant on each set $`yK`$, which is open (0b). So $`\chi`$ is locally constant, hence continuous. $`\square`$

**Claim 3 (mass of a translate of $`K`$).** For every $`c\in G`$,

```math
\alpha(\{u\in G:uc\in K\})=\begin{cases}v,&\text{if there is }\xi\in\mathsf U\text{ with }\xi c\in K,\\ 0,&\text{otherwise.}\end{cases}
```

*Proof.* The set $`E_c=\{u:uc\in K\}`$ is open, being the preimage of $`K`$ under the continuous right translation by $`c`$. For $`s\in G`$ and Borel $`E\subseteq G`$, Claim 1(a) applied to $`\alpha\otimes\delta_s`$ and $`\Phi=\mathbf 1_{m^{-1}(E)}`$ gives $`(\alpha*\delta_s)(E)=\int\delta_s(\{y:xy\in E\})\,d\alpha(x)=\alpha(\{x:xs\in E\})`$. In particular $`\alpha*\delta_1=\alpha`$.

First, $`\alpha(K)=v`$. For $`l\ge\varrho`$ the Heisenberg measure is $`\eta_l=\delta_1`$. So $`\alpha_{\varrho+1}=\alpha_\varrho*\delta_1=\alpha_\varrho`$ and $`\alpha=\alpha_{\varrho+2}=\alpha_{\varrho+1}*\delta_1=\alpha_\varrho`$. By [the Heisenberg mass of the congruence subgroup](grh_asc_conv_unitary_level.md) with $`a=g`$ (a unit in $`R`$ with $`\bar g=g`$, by (0a)) and $`j=\varrho`$, we get $`\alpha_\varrho(K)=\prod_{l<\varrho}\mathrm{mod}^{(l)}(g)=v`$.

If $`\xi\in\mathsf U`$ and $`\xi c\in K`$, then $`uc=(u\xi^{-1})(\xi c)`$, so $`uc\in K`$ if and only if $`u\xi^{-1}\in K`$. As $`\xi^{-1}\in\mathsf U`$, (0d) gives

```math
\alpha(E_c)=\alpha(\{u:u\xi^{-1}\in K\})=(\alpha*\delta_{\xi^{-1}})(K)=\alpha(K)=v.
```

Otherwise no $`u\in\mathsf U`$ satisfies $`uc\in K`$. Then $`E_c\subseteq G\setminus\mathsf U`$, which is $`\alpha`$-null by (0d). $`\square`$

**Claim 4 (pointwise identity).** Put $`f(z)=\mathbf 1_Z(z)\,\chi(zxz^{-1})`$ for $`z\in G`$. For all $`u\in\mathsf U`$ and $`y\in G`$,

```math
f(uy)=\sum_{c\in\mathcal C_Z}\mathbf 1_K(uya_c^{-1})\,W(yx)_c\,\overline{W(y)_c}.
```

*Proof.* Suppose $`uy\notin Z`$. Then $`f(uy)=0`$. If $`uya_c^{-1}\in K\subseteq Z`$ for some $`c`$, then $`uy=(uya_c^{-1})a_c\in Z`$ because $`a_c\in Z`$, a contradiction. So every term on the right vanishes.

Suppose $`uy\in Z`$, and let $`d=K(uy)\in\mathcal C_Z`$. For $`c\in\mathcal C_Z`$ we have $`uya_c^{-1}\in K`$ if and only if $`K\,uy=Ka_c`$, that is, $`c=d`$. So the right side is $`W(yx)_d\overline{W(y)_d}`$. Put $`k=uya_d^{-1}\in K`$, $`h=uyx(uy)^{-1}`$ and $`\varepsilon=\psi(g^{-1}\sigma_T(u^{-1}))`$, so $`|\varepsilon|=1`$. Since $`u^{-1}\in\mathsf U`$ and $`(u^{-1})^{-1}(ya_d^{-1})=k\in K`$, Claim 2(a) gives $`W(y)_d=\chi(ya_d^{-1})=\varepsilon`$. Next, $`yxa_d^{-1}=u^{-1}\,h\,k`$, as one checks by expanding: $`u^{-1}\cdot uyxy^{-1}u^{-1}\cdot uya_d^{-1}=yxa_d^{-1}`$. By Claim 2(c) and then 2(b),

```math
W(yx)_d=\chi(u^{-1}hk)=\varepsilon\,\chi(hk)=\varepsilon\,\chi(h).
```

Hence the right side equals $`\varepsilon\chi(h)\bar\varepsilon=|\varepsilon|^2\chi(h)=\chi(uyx(uy)^{-1})=f(uy)`$. $`\square`$

**Claim 5 (the inner integral).** For every $`y\in G`$, the function $`u\mapsto f(uy)`$ is $`\alpha`$-integrable and

```math
\int_Gf(uy)\,d\alpha(u)=v\,\langle W(y),W(yx)\rangle .
```

*Proof.* The function $`f`$ is Borel: $`Z`$ is Borel by (0b), $`\chi`$ is Borel by Claim 2(d), and $`z\mapsto zxz^{-1}`$ is continuous. So $`u\mapsto f(uy)`$ is Borel. For $`c\in\mathcal C_Z`$ let $`E_c=\{u:u(ya_c^{-1})\in K\}`$, an open set, and $`h_c(u)=\mathbf 1_{E_c}(u)\,W(yx)_c\overline{W(y)_c}`$. By Claim 3, $`\alpha(E_c)\le v<\infty`$, so $`h_c`$ is $`\alpha`$-integrable with $`\int h_c\,d\alpha=\alpha(E_c)\,W(yx)_c\overline{W(y)_c}`$. We claim this equals $`v\,W(yx)_c\overline{W(y)_c}`$. This is clear if $`W(y)_c=0`$. If $`W(y)_c=\chi(ya_c^{-1})\ne0`$, then $`S_{g,ya_c^{-1}}\ne\varnothing`$. So there is $`u'\in\mathsf U`$ with $`u'^{-1}(ya_c^{-1})\in K`$. Then $`\xi=u'^{-1}\in\mathsf U`$ satisfies $`\xi(ya_c^{-1})\in K`$, and Claim 3 gives $`\alpha(E_c)=v`$.

The finite sum $`H=\sum_ch_c`$ is therefore $`\alpha`$-integrable, with $`\int H\,d\alpha=v\sum_c\overline{W(y)_c}\,W(yx)_c=v\langle W(y),W(yx)\rangle`$. By Claim 4, $`f(uy)=H(u)`$ for every $`u\in\mathsf U`$, hence for $`\alpha`$-almost every $`u`$ by (0d). A Borel function that agrees almost everywhere with an integrable one is integrable with the same integral. $`\square`$

**Step 6 (conclusion).** By Claim 2(d), $`|f|\le\mathbf 1_Z`$. Since $`Z`$ is a subgroup with $`Z\le\Gamma(1)`$, [finiteness of the group measure on integral subgroups](grh_group_measure_ne_top.md) gives $`\mathsf M(Z)<\infty`$. So $`f`$ is a Borel, $`\mathsf M`$-integrable function, and since $`Z`$ is Borel,

```math
\int_Z\chi(yxy^{-1})\,d\mathsf M(y)=\int_Gf\,d\mathsf M .
```

Let $`\lambda=\alpha\otimes\theta`$, so $`\mathsf M=m_*\lambda`$ by (0c). For a pushforward, $`\int\Phi\,d(m_*\lambda)=\int\Phi\circ m\,d\lambda`$ for Borel $`\Phi\ge0`$. This holds for indicators by definition, then for simple functions by linearity and for all $`\Phi`$ by monotone convergence. Applying it to $`|f|`$ and to the four nonnegative parts of $`f`$ shows that $`f\circ m`$ is $`\lambda`$-integrable with $`\int f\,d\mathsf M=\int f\circ m\,d\lambda`$. The function $`f\circ m`$ is Borel on $`G\times G`$, hence measurable for the product $`\sigma`$-algebra by (0b). By (0c), $`\alpha`$ and $`\theta`$ are s-finite. Claim 1(b) with $`\mu=\alpha`$, $`\nu=\theta`$ and $`F(u,\sigma)=f(u\sigma)`$, together with Claim 5 for every $`\sigma`$, gives

```math
\int_Gf\,d\mathsf M=\int_G\Bigl(\int_Gf(u\sigma)\,d\alpha(u)\Bigr)d\theta(\sigma)=\int_Gv\,\langle W(\sigma),W(\sigma x)\rangle\,d\theta(\sigma)=v\int_G\langle W(\sigma\cdot1),W(1\cdot\sigma x)\rangle\,d\theta_{\ge0}(\sigma).
```

The integrand of the last integral is the [translate pairing](../definitions/grh_translate_pairing.md) $`k(a,b)=\langle W(a),W(1\cdot b)\rangle`$ evaluated at $`(\sigma\cdot1,\sigma x)`$. By the definition of the [average over the upper floors](../definitions/grh_upper_pairing.md), the last integral is $`K_{0,1}(1,x)=\int k(\sigma\cdot1,\sigma x)\,d\theta_{\ge0}(\sigma)`$. Hence $`\int_Z\chi(yxy^{-1})\,d\mathsf M(y)=v\,K_{0,1}(1,x)`$ with $`v`$ a real number in $`(0,\infty)`$ by (0a). Taking absolute values in $`[0,\infty]`$,

```math
\Bigl|\int_Z\chi_g(yxy^{-1})\,d\mathsf M(y)\Bigr|=v\,\bigl|K_{0,1}(1,x)\bigr|=\bigl|K_{0,1}(1,x)\bigr|\cdot v .
```

$`\blacksquare`$

## Formalization

```lean
lemma enorm_integral_phase_eq_upperPairing : ‖∫ y in Z, phase F.g (y * x * y⁻¹) ∂F.groupMeasure‖ₑ =
  ‖F.upperPairing 0 (translatePairing Z.besselVector Z.besselVector 1) 1 x‖ₑ * F.unipotentMass :=
```
