---
type: lemma
title: "Squared pairing integral of a finite Bessel vector times the floor volumes is at most the mass ratio"
status: draft
source:
  kind: note
depends_on: [grh_stack_measure_zero_eq, grh_asc_conv_unitary_level, grh_asc_conv_heisenberg_measure_invariant, grh_ae_asc_conv_mem_unipotent_below, grh_unipotent_below_eq_bessel_u, grh_mem_unitri_group_of_mem_bessel_u, grh_simple_root_sum_mul, grh_inv_mul_simple_root_sum_mem, grh_is_mul_right_invariant_group_measure, lib_tonelli_nonnegative]
uses_definitions: [grh_semilocal_field, grh_integral_place, grh_integral_place_r, grh_shape_form, grh_split_gram, grh_level_2, grh_is_std_level, grh_integral_place_phase, grh_group_measure, grh_pairing_norm, grh_upper_measure, grh_floor_modulus, grh_place_2, grh_is_lattice_level, grh_bessel_u, grh_simple_root_sum, grh_asc_conv, grh_heisenberg_measure, grh_desc_conv, grh_floor_measure, grh_stack_measure]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IntegralPlace.IsStdLevel.pairingNorm_mul_le_massRatio"
  module: "New.Filling.TopFloor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/TopFloor.lean"
  lines: "175-198"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with an involution and an [integral place](../definitions/grh_integral_place.md) structure $`P`$, with [integral subring](../definitions/grh_integral_place_r.md) $`R`$. Let $`\iota`$ be a finite index set, $`m\in\mathbb N`$, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, and $`T\in\mathrm{Mat}_{\kappa\sqcup\{*\}}(A)`$ a [square matrix](../definitions/grh_shape_form.md) whose [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ is a Hermitian unit; write $`G=U(J_T)`$. Let $`F\in\mathcal L(\iota,T,m+1)`$ be a [level](../definitions/grh_level_2.md) that is a [standard level](../definitions/grh_is_std_level.md), with unit $`g`$ and [group measure](../definitions/grh_group_measure.md) $`\mathsf M`$. For $`a\in A^\times`$ let $`\Gamma_{J_T}(a)`$ be the principal congruence subgroup of the $`x\in G`$ whose matrix lies in $`\mathrm{GL}(R)`$ and for which every entry of $`a^{-1}(x-1)`$ lies in $`R`$. Write $`K_F(g)=\Gamma_{J_T}(g)`$, and let $`Z`$ be a subgroup of $`G`$ with $`K_F(g)\le Z\le\Gamma_{J_T}(1)`$.

Let $`\chi_g`$ be the [Bessel phase](../definitions/grh_integral_place_phase.md), and let $`W_Z\colon G\to\mathbb C^{\mathcal C_Z}`$ be the finite Bessel vector of $`Z`$: $`\mathcal C_Z`$ is the finite set of right cosets $`K_F(g)a`$ with $`a\in Z`$, each coset $`c`$ has a fixed representative $`a_c\in Z`$, $`W_Z(y)_c=\chi_g(ya_c^{-1})`$, and $`\mathbb C^{\mathcal C_Z}`$ carries the standard Hermitian inner product. Put

```math
v=\prod_{l=0}^{\varrho-1}\mathrm{mod}^{(l)}(g)\in[0,\infty],
```

the product of the [floor moduli](../definitions/grh_floor_modulus.md) at $`g`$. Then, with $`\mathcal N_F`$ the [squared pairing integral](../definitions/grh_pairing_norm.md) (taken against the [upper measure](../definitions/grh_upper_measure.md) $`\theta_{\ge0}`$ in both variables),

```math
\mathcal N_F(W_Z,W_Z)\cdot v\le\frac{\mathsf M(Z)\,\mathsf M\bigl(K_F(g)\bigr)}{v^2}
```

in $`[0,\infty]`$, where $`a/b=a\cdot b^{-1}`$.

## Proof

The idea: write $`\mathsf M=\alpha*\theta`$ with $`\alpha`$ the ascending convolution of the Heisenberg measures and $`\theta=\theta_{\ge0}`$. Two pointwise facts drive the proof. First, $`v\,|\langle W_Z(x),W_Z(y)\rangle|\le\alpha(\{u:ux\in Z\})\le1`$. Second, for fixed $`x`$ the pairing vanishes unless $`y`$ lies in a set $`D_x`$ with $`v\,\theta(D_x)=\mathsf M(K_F(g))`$. Integrating first in $`y`$ and then in $`x`$ gives $`v^3\mathcal N_F\le\mathsf M(Z)\,\mathsf M(K_F(g))`$.

**Step 0 (notation and standing facts).** Write $`J=J_T`$, $`I`$ for the index set of $`J`$, $`\Gamma(a)=\Gamma_J(a)`$, $`K=\Gamma(g)=K_F(g)`$, $`\chi=\chi_g`$, $`W=W_Z`$, and $`\mathsf U`$ for the [block unitriangular subgroup](../definitions/grh_bessel_u.md); $`\sigma_T`$ is the [simple-root sum](../definitions/grh_simple_root_sum.md). For $`y\in G`$ put $`S_{g,y}=\{u\in\mathsf U:u^{-1}y\in K\}`$. By the definition of the [Bessel phase](../definitions/grh_integral_place_phase.md), $`\chi(y)=\psi(g^{-1}\sigma_T(u_{g,y}))`$ for the chosen $`u_{g,y}\in S_{g,y}`$ when $`S_{g,y}\ne\varnothing`$, and $`\chi(y)=0`$ otherwise. For $`c\in\mathcal C_Z`$ we have $`c=Ka_c`$ with $`a_c\in Z`$. The inner product on $`\mathbb C^{\mathcal C_Z}`$ is $`\langle w,w'\rangle=\sum_c\overline{w_c}\,w'_c`$. Convolution is $`\mu*\nu=m_*(\mu\otimes\nu)`$ with $`m(x,y)=xy`$.

(0a) *Integrality and the number $`v`$.* A standard level is a [lattice level](../definitions/grh_is_lattice_level.md), so $`g\in R`$ and $`\bar g=g`$. By the [integral place](../definitions/grh_integral_place.md) structure, $`R`$ is a compact open subring and $`\psi`$ is a continuous additive character with $`|\psi|=1`$. Moreover, for $`a\in A`$ we have $`a\in R`$ if and only if $`\psi(ra)=1`$ for all $`r\in R`$. The modulus $`\mathrm{mod}_A`$ is a multiplicative monoid homomorphism into $`[0,\infty]`$ ([place structure](../definitions/grh_place_2.md)). For a unit $`a`$, $`\mathrm{mod}_A(a)\mathrm{mod}_A(a^{-1})=\mathrm{mod}_A(1)=1`$ gives $`0<\mathrm{mod}_A(a)<\infty`$. Hence each [floor modulus](../definitions/grh_floor_modulus.md) $`\mathrm{mod}^{(l)}(a)=\mathrm{mod}_A(a)^{N_l}\mathrm{mod}_A(a)^{1/2}`$ lies in $`(0,\infty)`$, where $`N_l=|\kappa|+1+2\max\{\varrho-(l+1),0\}`$. Put $`v_a=\prod_{l<\varrho}\mathrm{mod}^{(l)}(a)\in(0,\infty)`$. Then $`v=v_g`$, and $`v_1=1`$ because $`\mathrm{mod}_A(1)=1`$ and $`1^{N_l}\cdot1^{1/2}=1`$.

(0b) *Topology.* $`G`$ carries the topology of a subgroup of $`\mathrm{GL}_I(A)`$: the maps $`y\mapsto y_{pq}`$ and $`y\mapsto(y^{-1})_{pq}`$ are continuous, and $`G`$ is a topological group. Since $`A`$ is Polish ([semilocal field](../definitions/grh_semilocal_field.md)), $`G`$ is second countable. Hence the Borel $`\sigma`$-algebra of $`G\times G`$ is the product of the Borel $`\sigma`$-algebras, and multiplication, inversion and translations are continuous, hence Borel. For $`a\in A^\times`$, $`\Gamma(a)`$ consists of the $`y\in G`$ such that the entries of $`y`$, of $`y^{-1}`$ and of $`a^{-1}(y-1)`$ lie in $`R`$. This is a finite intersection of preimages of the open set $`R`$ under continuous maps, so $`\Gamma(a)`$ is open. It is a subgroup: if $`y,y'\in\Gamma(a)`$, then $`yy'`$ and $`(yy')^{-1}=y'^{-1}y^{-1}`$ have entries in $`R`$. Also $`a^{-1}(yy'-1)=a^{-1}(y-1)y'+a^{-1}(y'-1)`$ and $`a^{-1}(y^{-1}-1)=-y^{-1}\,a^{-1}(y-1)`$. For $`a=1`$ the last condition is automatic, so $`K\le\Gamma(1)`$. Since $`K\le Z`$, $`Z=\bigcup_{z\in Z}Kz`$ is a union of open sets, so $`Z`$ is open and Borel. For $`a\in A^\times`$ and $`c\in G`$, the set $`\{y\in G:\exists u\in\mathsf U,\ uyc\in\Gamma(a)\}=\bigcup_{u\in\mathsf U}u^{-1}\Gamma(a)c^{-1}`$ is a union of translates of an open set, hence open.

(0c) *The measures.* Let $`\alpha=\alpha_{\varrho+2}=\eta_0*\cdots*\eta_{\varrho+1}`$ be the [ascending convolution](../definitions/grh_asc_conv.md) of the [Heisenberg measures](../definitions/grh_heisenberg_measure.md). Let $`\theta=\theta_{\ge0}`$ be the [upper measure](../definitions/grh_upper_measure.md) from floor $`0`$. By definition, $`\theta=D(0,\varrho+2)`$ is the [descending convolution](../definitions/grh_desc_conv.md) $`\theta_{\varrho+1}*\cdots*\theta_0`$ of the [floor measures](../definitions/grh_floor_measure.md). By [the factorization of the stack measure](grh_stack_measure_zero_eq.md) with $`j=\varrho+2`$, the [group measure](../definitions/grh_group_measure.md) is

```math
\mathsf M=\mathsf m_{0,\varrho+2}=\alpha*\theta .
```

All these measures are s-finite, that is, countable sums of finite measures. The Haar measures $`\mathrm{vol}_A`$ and $`\mathrm{vol}_{A^-}`$ on the locally compact Polish groups $`A`$ and $`A^-`$ are $`\sigma`$-finite, and so are their finite products. A measure with a $`[0,\infty]`$-valued density with respect to a $`\sigma`$-finite measure is s-finite; this covers the density measures defining the Weyl laws. The [level](../definitions/grh_level_2.md) supplies the measures $`\theta_{\varrho}`$ and $`\mu_H`$, both s-finite by definition, and $`\delta_1`$ is finite. Pushforwards of s-finite measures are s-finite (a non-measurable map gives the zero measure by convention), and products of s-finite measures are s-finite. Hence every $`\eta_l`$, every floor measure, every convolution of these, and so $`\alpha`$, $`\theta`$ and $`\mathsf M`$, is s-finite.

(0d) *The subgroup $`\mathsf U`$.* $`\mathsf U`$ is a subgroup of $`G`$. By [unitriangularity of the Bessel unipotent group](grh_mem_unitri_group_of_mem_bessel_u.md), $`\mathsf U\subseteq Q_{\varrho+1}`$. Hence [additivity of the simple-root sum](grh_simple_root_sum_mul.md) gives $`\sigma_T(hu)=\sigma_T(h)+\sigma_T(u)`$ for $`h,u\in\mathsf U`$. By [the floor description of the Bessel unipotent group](grh_unipotent_below_eq_bessel_u.md) with $`l=\varrho+2\ge\varrho`$, $`\mathcal N_{<\varrho+2}=\mathsf U`$. Therefore [almost-everywhere membership](grh_ae_asc_conv_mem_unipotent_below.md) with $`j=\varrho+2`$ says that $`\alpha(G\setminus\mathsf U)=0`$. Also [invariance of the ascending convolution](grh_asc_conv_heisenberg_measure_invariant.md) with $`j=\varrho+2`$ gives $`\alpha*\delta_s=\alpha`$ for every $`s\in\mathsf U`$.

**Claim 1 (Tonelli for s-finite measures, and the convolution formula).** Let $`\mu=\sum_i\mu_i`$ and $`\nu=\sum_j\nu_j`$ be countable sums of finite Borel measures on $`G`$, with product $`\lambda=\mu\otimes\nu=\sum_{i,j}\mu_i\otimes\nu_j`$ on $`G\times G`$.

(a) If $`\Phi\colon G\times G\to[0,\infty]`$ is Borel, then $`x\mapsto\int\Phi(x,y)\,d\nu(y)`$ and $`y\mapsto\int\Phi(x,y)\,d\mu(x)`$ are Borel, and

```math
\int_G\int_G\Phi\,d\nu\,d\mu=\int\Phi\,d\lambda=\int_G\int_G\Phi\,d\mu\,d\nu .
```

(b) For every Borel set $`E\subseteq G`$, $`(\mu*\nu)(E)=\int_G\mu(\{x:xy\in E\})\,d\nu(y)`$, and $`y\mapsto\mu(\{x:xy\in E\})`$ is Borel. In particular $`(\mu*\delta_s)(E)=\mu(\{x:xs\in E\})`$ for $`s\in G`$.

*Proof.* (a) By (0b), $`\Phi`$ is measurable for the product $`\sigma`$-algebra. For the finite measures $`\mu_i,\nu_j`$, [Tonelli's theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) gives measurability of $`y\mapsto\int\Phi(x,y)\,d\mu_i(x)`$ and $`x\mapsto\int\Phi(x,y)\,d\nu_j(y)`$, and both iterated integrals equal $`\int\Phi\,d(\mu_i\otimes\nu_j)`$. For nonnegative Borel functions, integration against a countable sum of measures is the sum of the integrals (monotone convergence). So $`\int\Phi(x,y)\,d\mu(x)=\sum_i\int\Phi(x,y)\,d\mu_i(x)`$ is Borel in $`y`$, as a countable sum of Borel functions; likewise in $`x`$. Interchanging sums of nonnegative terms with integrals,

```math
\int\Phi\,d\lambda=\sum_{i,j}\int\Phi\,d(\mu_i\otimes\nu_j)=\sum_j\int_G\sum_i\int_G\Phi\,d\mu_i\,d\nu_j=\int_G\int_G\Phi\,d\mu\,d\nu,
```

and symmetrically for the other order.

(b) Since $`m`$ is Borel by (0b), $`(\mu*\nu)(E)=\lambda(m^{-1}(E))=\int\mathbf 1_{m^{-1}(E)}\,d\lambda`$. Apply (a) to $`\Phi=\mathbf 1_{m^{-1}(E)}`$, whose $`x`$-integral at fixed $`y`$ is $`\mu(\{x:xy\in E\})`$. For $`\nu=\delta_s`$ the outer integral is evaluation at $`s`$. $`\square`$

**Claim 2 (the Bessel phase).** (a) If $`u\in\mathsf U`$ and $`u^{-1}y\in K`$, then $`\chi(y)=\psi(g^{-1}\sigma_T(u))`$. (b) $`\chi(yk)=\chi(y)`$ for $`y\in G`$, $`k\in K`$. (c) $`\chi(uy)=\psi(g^{-1}\sigma_T(u))\,\chi(y)`$ for $`u\in\mathsf U`$, $`y\in G`$. (d) $`|\chi|\le1`$, and $`\chi`$ is continuous, hence Borel. (e) If $`\chi(y)\ne0`$, there is $`p\in\mathsf U`$ with $`p^{-1}y\in K`$.

*Proof.* (a) Then $`S_{g,y}\ne\varnothing`$. Put $`w=u_{g,y}`$, so $`w\in\mathsf U`$, $`w^{-1}y\in K`$ and $`\chi(y)=\psi(g^{-1}\sigma_T(w))`$. Let $`h=w^{-1}u\in\mathsf U`$. Then $`h=(w^{-1}y)(u^{-1}y)^{-1}\in K`$. So the entries of $`h`$ and $`h^{-1}`$ lie in $`R`$, and those of $`g^{-1}(h-1)`$ lie in $`R`$. By [integrality of the normalized simple-root sum](grh_inv_mul_simple_root_sum_mem.md) (ring $`A`$, subring $`Q=R`$), $`g^{-1}\sigma_T(h)\in R`$. By (0a) with $`r=1`$, $`\psi(g^{-1}\sigma_T(h))=1`$. By (0d), $`\sigma_T(u)=\sigma_T(wh)=\sigma_T(w)+\sigma_T(h)`$. Since $`\psi`$ is additive, $`\psi(g^{-1}\sigma_T(u))=\psi(g^{-1}\sigma_T(w))\,\psi(g^{-1}\sigma_T(h))=\chi(y)`$.

(b) Since $`K`$ is a group, $`u^{-1}yk\in K`$ if and only if $`u^{-1}y\in K`$, so $`S_{g,yk}=S_{g,y}`$. If this set is empty, both values are $`0`$. Otherwise, for any $`u`$ in it, (a) gives $`\chi(yk)=\psi(g^{-1}\sigma_T(u))=\chi(y)`$.

(c) If $`S_{g,y}\ne\varnothing`$, let $`w=u_{g,y}`$. Then $`uw\in\mathsf U`$ and $`(uw)^{-1}(uy)=w^{-1}y\in K`$. By (a) and (0d), $`\chi(uy)=\psi(g^{-1}\sigma_T(uw))=\psi(g^{-1}\sigma_T(u))\,\psi(g^{-1}\sigma_T(w))=\psi(g^{-1}\sigma_T(u))\,\chi(y)`$. If $`S_{g,y}=\varnothing`$, then $`\chi(y)=0`$, and also $`S_{g,uy}=\varnothing`$. Indeed, if $`u'\in\mathsf U`$ and $`u'^{-1}uy\in K`$, then $`u^{-1}u'\in\mathsf U`$ and $`(u^{-1}u')^{-1}y=u'^{-1}uy\in K`$, a contradiction. So $`\chi(uy)=0`$.

(d) The values of $`\chi`$ are $`0`$ or values of $`\psi`$, which have modulus $`1`$. By (b), $`\chi`$ is constant on each set $`yK`$, which is open by (0b). So $`\chi`$ is locally constant, hence continuous.

(e) If $`S_{g,y}=\varnothing`$ then $`\chi(y)=0`$ by definition; take $`p=u_{g,y}`$. $`\square`$

**Claim 3 (mass of a translate of a congruence subgroup).** Let $`a\in\{g,1\}`$ and $`c\in G`$. Then

```math
\alpha(\{u\in G:uc\in\Gamma(a)\})=\begin{cases}v_a,&\text{if there is }\xi\in\mathsf U\text{ with }\xi c\in\Gamma(a),\\ 0,&\text{otherwise.}\end{cases}
```

*Proof.* Both $`a=g`$ and $`a=1`$ are units of $`A`$ lying in $`R`$ with $`\bar a=a`$, by (0a). The set $`E_c=\{u:uc\in\Gamma(a)\}`$ is open, being the preimage of $`\Gamma(a)`$ under right translation by $`c`$.

First, $`\alpha(\Gamma(a))=v_a`$. For $`l\ge\varrho`$ the Heisenberg measure is $`\eta_l=\delta_1`$, and $`\mu*\delta_1=\mu`$ by Claim 1(b). So $`\alpha=\alpha_{\varrho+2}=\alpha_{\varrho+1}*\delta_1=\alpha_{\varrho+1}=\alpha_\varrho*\delta_1=\alpha_\varrho`$. By [the Heisenberg mass of the congruence subgroup](grh_asc_conv_unitary_level.md) with this $`a`$ and $`j=\varrho`$, $`\alpha_\varrho(\Gamma(a))=\prod_{l<\varrho}\mathrm{mod}^{(l)}(a)=v_a`$.

If $`\xi\in\mathsf U`$ and $`\xi c\in\Gamma(a)`$, then $`uc=(u\xi^{-1})(\xi c)`$, so $`uc\in\Gamma(a)`$ if and only if $`u\xi^{-1}\in\Gamma(a)`$. As $`\xi^{-1}\in\mathsf U`$, Claim 1(b) and (0d) give

```math
\alpha(E_c)=\alpha(\{u:u\xi^{-1}\in\Gamma(a)\})=(\alpha*\delta_{\xi^{-1}})(\Gamma(a))=\alpha(\Gamma(a))=v_a.
```

Otherwise no $`u\in\mathsf U`$ satisfies $`uc\in\Gamma(a)`$. Then $`E_c\subseteq G\setminus\mathsf U`$, which is $`\alpha`$-null by (0d). $`\square`$

**Claim 4 (pointwise identity).** Fix $`t\in G`$ and put $`f_t(z)=\mathbf 1_Z(z)\,\chi(ztz^{-1})`$ for $`z\in G`$. For all $`u\in\mathsf U`$ and $`x\in G`$,

```math
f_t(ux)=\sum_{c\in\mathcal C_Z}\mathbf 1_K(uxa_c^{-1})\,W(xt)_c\,\overline{W(x)_c}.
```

*Proof.* Suppose $`ux\notin Z`$. Then $`f_t(ux)=0`$. If $`uxa_c^{-1}\in K\subseteq Z`$ for some $`c`$, then $`ux=(uxa_c^{-1})a_c\in Z`$ because $`a_c\in Z`$, a contradiction. So every term on the right vanishes.

Suppose $`ux\in Z`$, and let $`d=K(ux)\in\mathcal C_Z`$. For $`c\in\mathcal C_Z`$ we have $`uxa_c^{-1}\in K`$ if and only if $`K\,ux=Ka_c`$, that is, $`c=d`$. So the right side is $`W(xt)_d\overline{W(x)_d}`$. Put $`k=uxa_d^{-1}\in K`$, $`h=uxt(ux)^{-1}`$ and $`\varepsilon=\psi(g^{-1}\sigma_T(u^{-1}))`$, so $`|\varepsilon|=1`$. Since $`u^{-1}\in\mathsf U`$ and $`(u^{-1})^{-1}(xa_d^{-1})=k\in K`$, Claim 2(a) gives $`W(x)_d=\chi(xa_d^{-1})=\varepsilon`$. Next, $`xta_d^{-1}=u^{-1}\,h\,k`$; expanding, $`u^{-1}\cdot uxtx^{-1}u^{-1}\cdot uxa_d^{-1}=xta_d^{-1}`$. By Claim 2(c) and then 2(b), $`W(xt)_d=\chi(u^{-1}hk)=\varepsilon\,\chi(hk)=\varepsilon\,\chi(h)`$. Hence the right side equals $`\varepsilon\chi(h)\bar\varepsilon=|\varepsilon|^2\chi(h)=\chi(uxt(ux)^{-1})=f_t(ux)`$. $`\square`$

**Claim 5 (the inner $`\alpha`$-integral).** For all $`x,t\in G`$, the function $`u\mapsto f_t(ux)`$ is $`\alpha`$-integrable and

```math
\int_Gf_t(ux)\,d\alpha(u)=v\,\langle W(x),W(xt)\rangle .
```

*Proof.* The function $`f_t`$ is Borel: $`Z`$ is Borel by (0b), $`\chi`$ is Borel by Claim 2(d), and $`z\mapsto ztz^{-1}`$ is continuous. So $`u\mapsto f_t(ux)`$ is Borel. For $`c\in\mathcal C_Z`$ let $`E_c=\{u:u(xa_c^{-1})\in K\}`$, an open set, and $`h_c(u)=\mathbf 1_{E_c}(u)\,W(xt)_c\overline{W(x)_c}`$. By Claim 3 with $`a=g`$, $`\alpha(E_c)\le v<\infty`$, so $`h_c`$ is $`\alpha`$-integrable with $`\int h_c\,d\alpha=\alpha(E_c)\,W(xt)_c\overline{W(x)_c}`$. This equals $`v\,W(xt)_c\overline{W(x)_c}`$. That is clear if $`W(x)_c=0`$. If $`W(x)_c=\chi(xa_c^{-1})\ne0`$, Claim 2(e) gives $`p\in\mathsf U`$ with $`p^{-1}(xa_c^{-1})\in K`$; then $`\xi=p^{-1}\in\mathsf U`$ satisfies $`\xi(xa_c^{-1})\in K`$, and Claim 3 gives $`\alpha(E_c)=v`$.

The finite sum $`H=\sum_ch_c`$ is therefore $`\alpha`$-integrable, with $`\int H\,d\alpha=v\sum_c\overline{W(x)_c}\,W(xt)_c=v\langle W(x),W(xt)\rangle`$. By Claim 4, $`f_t(ux)=H(u)`$ for every $`u\in\mathsf U`$, hence for $`\alpha`$-almost every $`u`$ by (0d). A Borel function that agrees almost everywhere with an integrable one is integrable with the same integral. $`\square`$

**Claim 6 ($`\Gamma(1)`$ normalizes $`K`$).** If $`b\in\Gamma(1)`$ and $`k\in K`$, then $`bkb^{-1}\in K`$.

*Proof.* The matrices $`b`$, $`b^{-1}`$, $`k`$, $`k^{-1}`$ have entries in $`R`$, so $`bkb^{-1}`$ and $`(bkb^{-1})^{-1}=bk^{-1}b^{-1}`$ have entries in $`R`$. Moreover $`g^{-1}(bkb^{-1}-1)=b\,\bigl(g^{-1}(k-1)\bigr)\,b^{-1}`$ is a product of matrices with entries in $`R`$. Finally $`bkb^{-1}\in G`$ because $`G`$ is a group. $`\square`$

**Claim 7 (support of the pairing).** If $`\langle W(x),W(y)\rangle\ne0`$, there are $`u,u'\in\mathsf U`$ with $`(ux)^{-1}(u'y)\in K`$.

*Proof.* Since $`\langle W(x),W(y)\rangle=\sum_c\overline{W(x)_c}W(y)_c\ne0`$, some $`c`$ has $`\chi(xa_c^{-1})\ne0`$ and $`\chi(ya_c^{-1})\ne0`$. By Claim 2(e) there are $`p,q\in\mathsf U`$ with $`k_1=p^{-1}xa_c^{-1}\in K`$ and $`k_2=q^{-1}ya_c^{-1}\in K`$. Put $`u=p^{-1}`$ and $`u'=q^{-1}`$. Then

```math
(ux)^{-1}(u'y)=x^{-1}pq^{-1}y=a_c^{-1}\,(k_1^{-1}k_2)\,a_c .
```

Here $`k_1^{-1}k_2\in K`$ and $`a_c^{-1}\in Z\le\Gamma(1)`$, so Claim 6 with $`b=a_c^{-1}`$ gives $`(ux)^{-1}(u'y)\in K`$. $`\square`$

**Step A (pointwise bound).** For $`x\in G`$ put $`E_x=\{u\in G:ux\in Z\}`$, an open set. For all $`x,y\in G`$,

```math
v\,\bigl|\langle W(x),W(y)\rangle\bigr|\le\alpha(E_x)\le1 .
```

Indeed, apply Claim 5 with $`t=x^{-1}y`$, so that $`xt=y`$. Since $`|f_t(z)|\le\mathbf 1_Z(z)`$ by Claim 2(d),

```math
v\,|\langle W(x),W(y)\rangle|=\Bigl|\int f_t(ux)\,d\alpha(u)\Bigr|\le\int|f_t(ux)|\,d\alpha(u)\le\int\mathbf 1_Z(ux)\,d\alpha(u)=\alpha(E_x).
```

For the second inequality, $`Z\le\Gamma(1)`$ gives $`E_x\subseteq\{u:ux\in\Gamma(1)\}`$, which has $`\alpha`$-measure $`v_1=1`$ or $`0`$ by Claim 3 with $`a=1`$, $`c=x`$.

**Step B (the set $`D_x`$).** Fix $`x\in G`$ with $`W(x)\ne0`$. Choose $`c_0\in\mathcal C_Z`$ with $`\chi(xa_{c_0}^{-1})\ne0`$ and, by Claim 2(e), $`p\in\mathsf U`$ with $`p^{-1}xa_{c_0}^{-1}\in K`$. Put $`u_0=p^{-1}\in\mathsf U`$ and $`b=u_0x=(p^{-1}xa_{c_0}^{-1})\,a_{c_0}\in KZ=Z\le\Gamma(1)`$. Let

```math
D_x=\{y\in G:\exists u\in\mathsf U,\ uyb^{-1}\in K\},
```

which is open by (0b), with $`c=b^{-1}`$.

(B1) $`\mathsf M(K)=v\,\theta(D_x)`$. By [right invariance of the group measure](grh_is_mul_right_invariant_group_measure.md), the pushforward of $`\mathsf M`$ under $`y\mapsto yb^{-1}`$ is $`\mathsf M`$. So $`\mathsf M(K)=\mathsf M(\{y:yb^{-1}\in K\})`$. By (0c) and Claim 1(b) applied to the open set $`\{y:yb^{-1}\in K\}`$,

```math
\mathsf M(K)=(\alpha*\theta)(\{y:yb^{-1}\in K\})=\int_G\alpha(\{u:u(yb^{-1})\in K\})\,d\theta(y).
```

By Claim 3 with $`a=g`$ and $`c=yb^{-1}`$, the integrand equals $`v\,\mathbf 1_{D_x}(y)`$. Hence $`\mathsf M(K)=v\,\theta(D_x)`$.

(B2) If $`y\notin D_x`$, then $`\langle W(x),W(y)\rangle=0`$. Suppose instead $`\langle W(x),W(y)\rangle\ne0`$. Claim 7 gives $`u,u'\in\mathsf U`$ with $`k=(ux)^{-1}(u'y)\in K`$. Put $`w=u_0u^{-1}u'\in\mathsf U`$. Then

```math
wyb^{-1}=u_0u^{-1}u'y\,x^{-1}u_0^{-1}=(u_0x)\bigl(x^{-1}u^{-1}u'y\bigr)(u_0x)^{-1}=b\,k\,b^{-1}.
```

This lies in $`K`$ by Claim 6, since $`b\in\Gamma(1)`$. So $`y\in D_x`$, a contradiction.

**Step C (the inner integral).** Put $`\Phi(x,y)=|\langle W(x),W(y)\rangle|^2`$. By Claim 2(d), each coordinate $`y\mapsto W(y)_c=\chi(ya_c^{-1})`$ is continuous, so $`\Phi`$ is continuous on $`G\times G`$, hence Borel. Therefore the lower integrals in the definition of the [squared pairing integral](../definitions/grh_pairing_norm.md) are ordinary integrals: the inner one is the integral of the Borel function $`\Phi(x,\cdot)`$, and by Claim 1(a) the function $`x\mapsto\int\Phi(x,y)\,d\theta(y)`$ is Borel. So

```math
\mathcal N_F(W,W)=\int_G\Bigl(\int_G\Phi(x,y)\,d\theta(y)\Bigr)d\theta(x).
```

We show that for every $`x\in G`$,

```math
v^3\int_G\Phi(x,y)\,d\theta(y)\le\alpha(E_x)\,\mathsf M(K).
```

If $`W(x)=0`$, then $`\Phi(x,\cdot)=0`$ and the left side is $`0`$. Otherwise take $`D_x`$ from Step B. We claim $`v^3\Phi(x,y)\le v\,\alpha(E_x)\,\mathbf 1_{D_x}(y)`$ for every $`y`$. If $`y\notin D_x`$, the left side is $`0`$ by (B2). If $`y\in D_x`$, Step A gives $`v^2\Phi(x,y)=(v|\langle W(x),W(y)\rangle|)^2\le\alpha(E_x)^2\le\alpha(E_x)`$, where the last inequality uses $`\alpha(E_x)\le1`$; multiply by $`v`$. Integrating over $`y`$ and using (B1),

```math
v^3\int_G\Phi(x,y)\,d\theta(y)\le v\,\alpha(E_x)\,\theta(D_x)=\alpha(E_x)\,\mathsf M(K).
```

**Step D (the outer integral).** By Claim 1(b) with $`E=Z`$, the function $`x\mapsto\alpha(E_x)=\alpha(\{u:ux\in Z\})`$ is Borel and $`\int_G\alpha(E_x)\,d\theta(x)=(\alpha*\theta)(Z)=\mathsf M(Z)`$. Constants in $`[0,\infty]`$ pull out of integrals of nonnegative Borel functions (by monotone convergence from simple functions). Integrating Step C over $`x`$ against $`\theta`$,

```math
v^3\,\mathcal N_F(W,W)=\int_G v^3\int_G\Phi(x,y)\,d\theta(y)\,d\theta(x)\le\mathsf M(K)\int_G\alpha(E_x)\,d\theta(x)=\mathsf M(Z)\,\mathsf M(K).
```

**Step E (conclusion).** By (0a), $`v^2\in(0,\infty)`$, so multiplication by $`v^2`$ and by $`(v^2)^{-1}`$ are mutually inverse order-preserving bijections of $`[0,\infty]`$. Hence $`\mathcal N_F(W,W)\cdot v\cdot v^2\le\mathsf M(Z)\,\mathsf M(K)`$ is equivalent to

```math
\mathcal N_F(W_Z,W_Z)\cdot v\le\mathsf M(Z)\,\mathsf M\bigl(K_F(g)\bigr)\cdot(v^2)^{-1}=\frac{\mathsf M(Z)\,\mathsf M\bigl(K_F(g)\bigr)}{v^2}.
```

$`\blacksquare`$

## Formalization

```lean
lemma pairingNorm_mul_le_massRatio : F.pairingNorm Z.besselVector Z.besselVector * F.unipotentMass ≤
  Z.massRatio :=
```
