---
type: lemma
title: "The discrete-series projector turns the Casimir into its value"
status: draft
source:
  kind: note
depends_on: [grh_exists_integration_by_parts, grh_has_gap_neg, grh_ds_coeff_eq_flensted_jensen, grh_is_accretive_block_diag_part_inv_mul, grh_two_mul_param_add_rho, lib_differentiation_under_integral]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_unitary_rep_2, grh_exp_u_2, grh_ds_kernel, grh_casimir_value, grh_haar_u, grh_hc_param_has_gap, grh_haar_k, grh_ds_module, grh_ds_action, grh_ds_generator, grh_ds_coeff, grh_ds_coeff_smooth, grh_smooth_u, grh_flensted_jensen, grh_weight_minors, grh_lowest_k_type, grh_k_type_norm_sq]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "integratedRep_dsKernel_casimir"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "95-99"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ with a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Let $`X`$ be a complex Banach space with a bounded sesquilinear form $`B`$, and let $`\pi\colon U(J_\varepsilon)\to\mathcal L(X)`$ be a monoid homomorphism that is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`A`$. Let $`M`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$, that is, a $`\mathbb C`$-linear map $`\rho\colon\mathrm{Mat}_{n\times n}(\mathbb C)\to\mathrm{End}_{\mathbb C}(M)`$ with $`\rho(YZ-ZY)=\rho(Y)\rho(Z)-\rho(Z)\rho(Y)`$, and let $`\iota\colon M\to X`$ be $`\mathbb C`$-linear. Assume that $`\rho`$ is the derivative of $`\pi`$ along $`\iota`$: for every $`Y`$ with $`Y^*J_\varepsilon+J_\varepsilon Y=0`$ and every $`u\in M`$, the map $`t\mapsto\pi(\exp(tY))\iota(u)`$, $`t\in\mathbb R`$, with $`\exp`$ the [exponential](../definitions/grh_exp_u_2.md) into $`U(J_\varepsilon)`$, is differentiable at $`t=0`$ with derivative $`\iota(\rho(Y)u)`$. Put

```math
\Omega=\sum_{a\in n}\sum_{b\in n}\rho(E_{ab})\,\rho(E_{ba}),
```

with $`E_{ab}`$ the matrix units. Then for every $`u\in M`$,

```math
\pi(e_\lambda)\,\iota(\Omega u)=\mathrm{cas}(l)\,\pi(e_\lambda)\,\iota(u),
```

where $`e_\lambda`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md), $`\mathrm{cas}(l)`$ is the [Casimir value](../definitions/grh_casimir_value.md), and $`\pi(e_\lambda)`$ is the integrated operator: the bounded operator $`x\mapsto\int_{U(J_\varepsilon)}e_\lambda(g)\,\pi(g)x\,dg`$ (Bochner integral for the [Haar measure](../definitions/grh_haar_u.md)) when this map is a bounded operator.

## Proof

Write $`G=U(J_\varepsilon)`$, $`\mathrm{Mat}=\mathrm{Mat}_{n\times n}(\mathbb C)`$, $`K=K_\varepsilon=\{k\in G:k^*k=1\}`$ with its [Haar probability measure](../definitions/grh_haar_k.md) $`dk`$, and $`E_{ab}`$ for the matrix units. On $`C^\infty(G,\mathbb C)`$ (the [smooth functions](../definitions/grh_smooth_u.md)), $`dR`$ is the complexified right-derivative action of the [definition](../definitions/grh_ds_action.md). For $`Y\in\mathfrak u(J_\varepsilon)`$ it is $`(dR(Y)f)(g)=\frac{d}{dt}f(g\exp tY)|_{t=0}`$, and $`dR(Y_1+\mathrm iY_2)=dR(Y_1)+\mathrm i\,dR(Y_2)`$ for $`Y_1,Y_2\in\mathfrak u(J_\varepsilon)`$. Put $`\Omega_{dR}=\sum_{a,b}dR(E_{ab})dR(E_{ba})`$.

For an open set $`V\subseteq\mathrm{Mat}`$, a function $`F\colon V\to\mathbb C`$ is *holomorphic* if it is complex Fréchet differentiable at every point of $`V`$; its derivative $`DF(x)`$ is then $`\mathbb C`$-linear. For such $`F`$ and $`X\in\mathrm{Mat}`$, put

```math
(R_XF)(x)=DF(x)[xX]\qquad(x\in V),\qquad \Omega^{\rm hol}=\sum_{a,b}R_{E_{ab}}R_{E_{ba}},
```

whenever the iterated derivatives exist. $`R_XF`$ is $`\mathbb C`$-linear in $`X`$ and in $`F`$.

Fix in Claims 1–7 an integer vector $`\ell\colon n\to\mathbb Z`$ that [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$ for some real $`h`$. Let $`r_i=2\rho_\top(i)=\#\{j:\ell_j<\ell_i\}-\#\{j:\ell_i<\ell_j\}`$ and let $`\mu=\lambda+\rho`$ be its rounded shift. By [exact division by two](grh_two_mul_param_add_rho.md), $`2\mu_i=\ell_i+r_i`$ for every $`i`$. Let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`\ell`$ and $`m_w`$ the [weight minors](../definitions/grh_weight_minors.md).

**Claim 1 (Borel equivariance of the minor).** (i) $`\mu`$ is strictly increasing in $`\ell`$: if $`\ell_i<\ell_j`$ then $`\mu_i<\mu_j`$. (ii) Call $`b\in\mathrm{Mat}`$ *$`\ell`$-triangular* if $`b`$ is invertible and $`b_{pq}=0`$ whenever $`\ell_q<\ell_p`$. Then for every invertible $`Z`$ and every $`\ell`$-triangular $`b`$,

```math
m_{-\mu}(Zb)=m_{-\mu}(Z)\prod_{i}b_{ii}^{-\mu_i},\qquad b_{ii}\neq0 .
```

(iii) For every integer vector $`w`$ there is a finite interval $`T_w\subset\mathbb Z`$ with $`m_w(y)=\prod_{t\in T_w}\det(y_{S_t})/\det(y)^{[t\le0]}`$ for every invertible $`y`$. Here $`S_t=\{i:w_i\ge t\}`$ and $`[t\le0]`$ is $`1`$ or $`0`$.

*Proof.* (iii) Take $`T_w=[t_-,t_+]`$ with $`t_-=\min(0,\min_iw_i)`$ and $`t_+=\max(0,\max_iw_i)`$. For $`t< t_-`$ we have $`S_t=n`$ and $`t\le0`$, so the factor is $`\det y/\det y=1`$. For $`t>t_+`$ we have $`S_t=\emptyset`$ and $`t>0`$, so the factor is $`1`$. Hence the finite product of the definition is the product over $`T_w`$; factors equal to $`1`$ inside $`T_w`$ do not matter.

(i) If $`\ell_i<\ell_j`$, then $`\{p:\ell_p<\ell_i\}\subsetneq\{p:\ell_p<\ell_j\}`$ (it misses $`i`$) and $`\{p:\ell_j<\ell_p\}\subsetneq\{p:\ell_i<\ell_p\}`$ (the latter contains $`j`$). So $`r_i< r_j`$, and $`2\mu_i=\ell_i+r_i<\ell_j+r_j=2\mu_j`$.

(ii) Let $`b`$ be $`\ell`$-triangular. Order the indices by increasing $`\ell`$; this is a total order because $`\ell`$ is injective. Then $`b`$ is upper triangular, so $`\det b=\prod_ib_{ii}\ne0`$ and every $`b_{ii}\neq0`$. Let $`w=-\mu`$ and $`S=S_t=\{i:\mu_i\le-t\}`$. By (i), $`S`$ is a down-set for $`\ell`$: if $`q\in S`$ and $`\ell_p<\ell_q`$, then $`p\in S`$. Hence if $`p\notin S`$ and $`q\in S`$, then $`\ell_q<\ell_p`$, so $`b_{pq}=0`$. Consequently $`(Zb)_{S,S}=\sum_pZ_{S,p}b_{p,S}=Z_{S,S}b_{S,S}`$. Also $`b_{S,S}`$ is upper triangular in the induced order, so $`\det b_{S,S}=\prod_{i\in S}b_{ii}`$. Both $`Z`$ and $`Zb`$ are invertible, so (iii) gives

```math
m_w(Zb)=\prod_{t\in T_w}\frac{\det Z_{S_t,S_t}\prod_{i\in S_t}b_{ii}}{(\det Z\prod_ib_{ii})^{[t\le0]}}=m_w(Z)\prod_ib_{ii}^{e_i}.
```

Here $`e_i=\#\{t\in T_w:t\le w_i\}-\#\{t\in T_w:t\le0\}=(w_i-t_-+1)-(-t_-+1)=w_i`$, since $`t_-\le\min(0,w_i)`$ and $`t_+\ge\max(0,w_i)`$. $`\square`$

**Claim 2 ($`\phi=1/m_{-\mu}`$ on accretive matrices).** Let $`\mathcal A=\{Z\in\mathrm{Mat}:Z+Z^*\text{ positive definite}\}`$. Then $`\mathcal A`$ is open, and $`\phi(Z)=1/m_{-\mu}(Z)`$ is a holomorphic function on $`\mathcal A`$, given by a rational expression in the entries with nonvanishing denominators. In particular, all its complex derivatives $`D^j\phi`$ exist and are continuous on $`\mathcal A\times\mathrm{Mat}^j`$. Moreover, for all $`i,j`$ with $`\ell_i\le\ell_j`$,

```math
R_{E_{ij}}\phi=\delta_{ij}\,\mu_i\,\phi\qquad\text{on }\mathcal A .
```

*Proof.* $`Z\mapsto\min_{|v|=1}v^*(Z+Z^*)v`$ is continuous (minimum over a compact set of a jointly continuous function), so $`\mathcal A`$ is open. If $`Z\in\mathcal A`$ and $`S\neq\emptyset`$, then $`Z_{S,S}+Z_{S,S}^*`$ is a principal submatrix of a positive definite matrix, hence positive definite. If $`Z_{S,S}v=0`$ then $`v^*(Z_{S,S}+Z_{S,S}^*)v=0`$, so $`v=0`$. Thus every principal minor $`\det Z_{S,S}`$ and $`\det Z`$ are nonzero on $`\mathcal A`$. By Claim 1(iii), $`m_{-\mu}`$ is on $`\mathcal A`$ a finite product of nonvanishing polynomials and their inverses, over a fixed index set. So $`m_{-\mu}`$ and $`\phi`$ are rational with nonvanishing denominators, hence holomorphic with continuous derivatives of all orders.

Let $`Z\in\mathcal A`$ and $`\ell_i\le\ell_j`$. For complex $`t`$ with $`|t|<1`$, the matrix $`b_t=1+tE_{ij}`$ is $`\ell`$-triangular. It is invertible, and its only possible nonzero off-diagonal entry is at $`(i,j)`$ with $`i\ne j`$, where $`\ell_i<\ell_j`$ (injectivity). For $`|t|`$ small, $`Zb_t\in\mathcal A`$ since $`\mathcal A`$ is open. Claim 1(ii), inverted (both minors are nonzero on $`\mathcal A`$), gives $`\phi(Zb_t)=\prod_k(b_t)_{kk}^{\mu_k}\phi(Z)=(1+t)^{\delta_{ij}\mu_i}\phi(Z)`$. Differentiating at $`t=0`$, the left side gives $`D\phi(Z)[ZE_{ij}]=(R_{E_{ij}}\phi)(Z)`$ by the chain rule, and the right side gives $`\delta_{ij}\mu_i\phi(Z)`$. $`\square`$

**Claim 3 (Casimir on $`\phi`$).** On $`\mathcal A`$, $`\Omega^{\rm hol}\phi=\mathrm{cas}(\ell)\,\phi`$, where $`\mathrm{cas}`$ is the [Casimir value](../definitions/grh_casimir_value.md).

*Proof.* First, for $`f`$ holomorphic on an open set with continuous second derivative,

```math
R_XR_Yf(Z)=D\bigl(Z'\mapsto Df(Z')[Z'Y]\bigr)(Z)[ZX]=D^2f(Z)[ZX,ZY]+Df(Z)[ZXY].
```

The second derivative is symmetric, so $`[R_X,R_Y]f=R_{XY-YX}f`$. This applies to $`\phi`$ and to $`R_Y\phi`$, by Claim 2.

The diagonal terms give $`R_{E_{aa}}R_{E_{aa}}\phi=\mu_a^2\phi`$ by Claim 2 twice. The off-diagonal pairs $`a\ne b`$ have $`\ell_a<\ell_b`$ or $`\ell_b<\ell_a`$. Group them into unordered pairs $`\{a,b\}`$ with $`\ell_a<\ell_b`$. Claim 2 gives $`R_{E_{ab}}\phi=0`$ identically on $`\mathcal A`$, so $`R_{E_{ba}}R_{E_{ab}}\phi=0`$. Then

```math
R_{E_{ab}}R_{E_{ba}}\phi=R_{E_{ba}}R_{E_{ab}}\phi+R_{E_{aa}-E_{bb}}\phi=(\mu_a-\mu_b)\phi .
```

Hence

```math
\Omega^{\rm hol}\phi=\Bigl(\sum_a\mu_a^2+\sum_{\ell_a<\ell_b}(\mu_a-\mu_b)\Bigr)\phi
=\sum_a\mu_a\bigl(\mu_a+\#\{b:\ell_a<\ell_b\}-\#\{b:\ell_b<\ell_a\}\bigr)\phi=\sum_a\mu_a(\mu_a-r_a)\phi .
```

With $`2\mu_a=\ell_a+r_a`$, each term is $`\mu_a(\mu_a-r_a)=\frac14(\ell_a+r_a)(\ell_a-r_a)=\frac14(\ell_a^2-r_a^2)`$. The sum is $`\mathrm{cas}(\ell)`$. $`\square`$

**Claim 4 (translation).** Let $`a\in\mathrm{Mat}`$ be invertible, $`k\in K`$, $`V_a=\{x:a^{-1}x\in\mathcal A\}`$ (open), and $`\tau(x)=k^*a^{-1}xk`$. Then $`\tau(V_a)\subseteq\mathcal A`$, and on $`V_a`$,

```math
\Omega^{\rm hol}(\phi\circ\tau)=\mathrm{cas}(\ell)\,\phi\circ\tau .
```

*Proof.* Since $`k^*k=1`$, $`\tau(x)+\tau(x)^*=k^*(a^{-1}x+(a^{-1}x)^*)k`$ is positive definite for $`x\in V_a`$. Let $`\theta`$ be holomorphic on $`\mathcal A`$. The map $`\tau`$ is $`\mathbb C`$-linear, so $`D(\theta\circ\tau)(x)[xX]=D\theta(\tau(x))[k^*a^{-1}xXk]`$. Moreover $`k^*a^{-1}xXk=\tau(x)\,(k^{-1}Xk)`$. Hence $`R_X(\theta\circ\tau)=(R_{k^{-1}Xk}\theta)\circ\tau`$. Applying this twice gives $`R_XR_{X'}(\phi\circ\tau)=(R_{k^{-1}Xk}R_{k^{-1}X'k}\phi)\circ\tau`$. The map $`\beta(X,X')=R_XR_{X'}\phi`$ is $`\mathbb C`$-bilinear. For an invertible $`P`$ (here $`P=k^{-1}`$), $`PE_{ab}P^{-1}=\sum_{c,d}P_{ca}(P^{-1})_{bd}E_{cd}`$. So

```math
\sum_{a,b}\beta(PE_{ab}P^{-1},PE_{ba}P^{-1})=\sum_{c,d,e,f}\Bigl(\sum_a(P^{-1})_{af}P_{ca}\Bigr)\Bigl(\sum_bP_{eb}(P^{-1})_{bd}\Bigr)\beta(E_{cd},E_{ef})=\sum_{c,d}\beta(E_{cd},E_{dc}).
```

Therefore $`\Omega^{\rm hol}(\phi\circ\tau)=(\Omega^{\rm hol}\phi)\circ\tau=\mathrm{cas}(\ell)\,\phi\circ\tau`$ by Claim 3. $`\square`$

**Claim 5 (parameter integrals).** Let $`V\subseteq\mathrm{Mat}`$ be open. Let $`\mathcal H_V`$ be the class of $`F\colon V\times K\to\mathbb C`$ such that each $`F(\cdot,k)`$ has complex derivatives $`D^j_xF(x,k)`$ of all orders on $`V`$, and each map $`(x,k,v_1,\dots,v_j)\mapsto D_x^jF(x,k)[v_1,\dots,v_j]`$ ($`j\ge0`$) is continuous on $`V\times K\times\mathrm{Mat}^j`$. For $`F\in\mathcal H_V`$:

(a) $`I(x)=\int_KF(x,k)\,dk`$ is holomorphic on $`V`$, with $`DI(x)[v]=\int_KD_xF(x,k)[v]\,dk`$;

(b) $`(R_XF)(x,k)=D_xF(x,k)[xX]`$ lies in $`\mathcal H_V`$, and $`R_XI=\int_K(R_XF)(\cdot,k)\,dk`$.

*Proof.* (a) Fix $`x\in V`$ and $`\delta>0`$ with the closed ball $`\bar B=\bar B(x,2\delta)\subseteq V`$. For $`y\in\bar B`$, the function $`k\mapsto F(y,k)`$ is continuous on the compact space $`K`$, hence bounded and Borel, so it is integrable for the probability measure $`dk`$. Let $`v\in\mathrm{Mat}`$ with $`|v|\le\delta`$, and put $`f(k,t)=F(x+tv,k)`$ for $`t\in[-1,1]`$. By the chain rule, $`\partial_tf(k,t)=D_xF(x+tv,k)[v]`$. Its modulus is bounded by the maximum of $`|D_xF(y,k)[w]|`$ over the compact set $`\bar B\times K\times\{|w|\le\delta\}`$, a constant, which is integrable. [Differentiation under the integral sign](../library/folland_real_analysis/assets/lib_differentiation_under_integral.md) gives that $`t\mapsto I(x+tv)`$ is differentiable at $`0`$ with derivative $`L_x(v)=\int_KD_xF(x,k)[v]\,dk`$. By scaling, this holds for every $`v`$. $`L_x`$ is $`\mathbb C`$-linear in $`v`$. It is continuous in $`x`$: $`D_xF(\cdot,\cdot)[v]`$ is uniformly continuous on the compact set $`\bar B\times K`$, so $`D_xF(y,k)[v]\to D_xF(x,k)[v]`$ uniformly in $`k`$ as $`y\to x`$, and $`dk`$ is finite. So in real coordinates on $`\mathrm{Mat}\cong\mathbb R^{2n^2}`$, the partial derivatives of $`I`$ exist and are continuous on $`V`$. By the standard criterion, $`I`$ is real differentiable with derivative $`L_x`$. Since $`L_x`$ is $`\mathbb C`$-linear, $`I`$ is holomorphic with $`DI(x)=L_x`$.

(b) For fixed $`k`$, $`x\mapsto D_xF(x,k)[xX]`$ has derivatives of all orders. By the Leibniz rule,

```math
D^j_x(R_XF)(x,k)[v_1,\dots,v_j]=D^{j+1}_xF(x,k)[xX,v_1,\dots,v_j]+\sum_{i=1}^jD^j_xF(x,k)[v_iX,v_1,\dots,\widehat{v_i},\dots,v_j].
```

This is jointly continuous, so $`R_XF\in\mathcal H_V`$. By (a), $`(R_XI)(x)=DI(x)[xX]=\int_KD_xF(x,k)[xX]\,dk`$. $`\square`$

**Claim 6 (bridge between $`dR`$ and $`R_X`$).** Let $`f\in C^\infty(G,\mathbb C)`$, let $`V\subseteq\mathrm{Mat}`$ be open, and let $`\Psi`$ be holomorphic on $`V`$ with $`f=\Psi`$ on $`G\cap V`$. Then $`dR(X)f=R_X\Psi`$ on $`G\cap V`$ for every $`X\in\mathrm{Mat}`$.

*Proof.* Let $`y\in G\cap V`$ and $`Y\in\mathfrak u(J_\varepsilon)`$. The curve $`t\mapsto y\exp(tY)`$ lies in $`G`$ ([exponential](../definitions/grh_exp_u_2.md)) and is continuous, so for $`|t|`$ small it lies in $`V`$, where $`f=\Psi`$. Its derivative at $`0`$ is $`yY`$. By the chain rule, $`(dR(Y)f)(y)=D\Psi(y)[yY]`$. Write $`X=Y_1+\mathrm iY_2`$ with $`Y_1,Y_2\in\mathfrak u(J_\varepsilon)`$. By the definition of $`dR`$ and $`\mathbb C`$-linearity of $`D\Psi(y)`$, $`(dR(X)f)(y)=D\Psi(y)[yY_1]+\mathrm iD\Psi(y)[yY_2]=D\Psi(y)[yX]`$. $`\square`$

**Claim 7 (Casimir eigenvalue of the coefficient).** Let $`\psi_\ell\in C^\infty(G,\mathbb C)`$ be the [smooth Flensted–Jensen coefficient](../definitions/grh_ds_coeff_smooth.md) of $`\ell`$. Then $`\Omega_{dR}\psi_\ell=\mathrm{cas}(\ell)\,\psi_\ell`$.

*Proof.* Fix $`g\in G`$ and let $`a=\mathrm{pr}_{\mathfrak k_{\mathbb C}}(g)`$ be its block-diagonal part. By [accretivity of the block-diagonal splitting](grh_is_accretive_block_diag_part_inv_mul.md), $`a`$ is invertible and $`a^{-1}g\in\mathcal A`$, so $`g\in V:=V_a`$. Also $`aJ_\varepsilon=J_\varepsilon a`$, since $`a_{ij}=0`$ unless $`\varepsilon_i=\varepsilon_j`$. For $`x\in G\cap V`$, the [Flensted–Jensen formula for accretive splittings](grh_ds_coeff_eq_flensted_jensen.md) gives

```math
\psi_\ell(x)=\mathrm{FJ}_\ell(a,a^{-1}x)=c\int_KH(x,k)\,dk,\qquad H(x,k)=N(k)\,\phi(k^*a^{-1}xk),\quad N(k)=m_\Lambda(ak)\,\overline{m_\Lambda(k)}.
```

Here $`c=\|m_\Lambda\|^{-2}_{L^2(K)}`$, with $`c=0`$ under the convention $`u/0=0`$ if the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm vanishes; see the [Flensted–Jensen integral](../definitions/grh_flensted_jensen.md). The integrand of $`\mathrm{FJ}_\ell`$ is exactly $`H(x,k)`$, because $`m_{-\mu}(k^*a^{-1}xk)\neq0`$ by Claim 2.

$`N`$ is continuous on $`K`$: $`ak`$ and $`k`$ are invertible, and by Claim 1(iii) $`m_\Lambda`$ is continuous on invertible matrices. Since $`\tau_k(x)=k^*a^{-1}xk`$ is linear in $`x`$, $`D^j_xH(x,k)[v_1,\dots,v_j]=N(k)\,D^j\phi(\tau_k(x))[\tau_k(v_1),\dots,\tau_k(v_j)]`$. This is jointly continuous by Claims 2 and 4, so $`H\in\mathcal H_V`$.

Put $`\Psi(x)=c\int_KH(x,k)\,dk`$ on $`V`$. By Claim 5, applied twice, $`\Psi`$ and $`R_{E_{ba}}\Psi`$ are holomorphic, and $`R_{E_{ab}}R_{E_{ba}}\Psi=c\int_KR_{E_{ab}}R_{E_{ba}}H(\cdot,k)\,dk`$. By Claim 4 and linearity in $`N(k)`$,

```math
\Omega^{\rm hol}\Psi(x)=c\int_KN(k)\,\Omega^{\rm hol}(\phi\circ\tau_k)(x)\,dk=\mathrm{cas}(\ell)\Psi(x)\qquad(x\in V).
```

Now $`\psi_\ell=\Psi`$ on $`G\cap V`$. Claim 6 gives $`dR(E_{ba})\psi_\ell=R_{E_{ba}}\Psi`$ on $`G\cap V`$. Claim 6 applied again to $`f=dR(E_{ba})\psi_\ell\in C^\infty(G,\mathbb C)`$ and the holomorphic $`R_{E_{ba}}\Psi`$ gives $`dR(E_{ab})dR(E_{ba})\psi_\ell=R_{E_{ab}}R_{E_{ba}}\Psi`$ on $`G\cap V`$. Summing and evaluating at $`g`$: $`(\Omega_{dR}\psi_\ell)(g)=\Omega^{\rm hol}\Psi(g)=\mathrm{cas}(\ell)\Psi(g)=\mathrm{cas}(\ell)\psi_\ell(g)`$. Since $`g`$ was arbitrary, the claim follows. $`\square`$

**The main computation.** Let $`D=D_{-\lambda}`$ be the [module generated](../definitions/grh_ds_module.md) by the coefficient of $`-l`$, with the [action](../definitions/grh_ds_action.md) $`dR`$, which is the restriction of $`dR`$ on $`C^\infty(G,\mathbb C)`$. Let $`\psi_{-\lambda}\in D`$ be its [generator](../definitions/grh_ds_generator.md). [Integration by parts](grh_exists_integration_by_parts.md) applies under exactly the hypotheses of the statement. It gives a $`\mathbb C`$-linear $`\mathcal P\colon D\to\mathcal L_{\mathbb C}(X,X)`$ with $`\mathcal P(\psi_{-\lambda})=\pi(e_\lambda)`$ (the integrated operator of the statement), and with $`\mathcal P(f)\iota(\rho(Y)w)=-\mathcal P(dR(Y)f)\iota(w)`$ for all $`Y\in\mathrm{Mat}`$, $`f\in D`$, $`w\in M`$.

Let $`u\in M`$. Since $`\iota`$ and $`\pi(e_\lambda)`$ are linear, applying integration by parts with $`w=\rho(E_{ba})u`$ and then with $`w=u`$ gives

```math
\pi(e_\lambda)\iota(\Omega u)=\sum_{a,b}\mathcal P(\psi_{-\lambda})\iota\bigl(\rho(E_{ab})\rho(E_{ba})u\bigr)
=-\sum_{a,b}\mathcal P\bigl(dR(E_{ab})\psi_{-\lambda}\bigr)\iota\bigl(\rho(E_{ba})u\bigr)
=\sum_{a,b}\mathcal P\bigl(dR(E_{ba})dR(E_{ab})\psi_{-\lambda}\bigr)\iota(u).
```

By linearity of $`\mathcal P`$, and after exchanging the names $`a,b`$, this is $`\mathcal P(\Omega_{dR}\psi_{-\lambda})\iota(u)`$, with $`\Omega_{dR}\psi_{-\lambda}`$ computed in $`D`$, that is, in $`C^\infty(G,\mathbb C)`$.

By [negation preserves gaps](grh_has_gap_neg.md), $`\ell=-l`$ has gap $`500|n|^3+A`$. Its smooth coefficient is the function underlying $`\psi_{-\lambda}`$. So Claim 7 gives $`\Omega_{dR}\psi_{-\lambda}=\mathrm{cas}(-l)\psi_{-\lambda}`$, as elements of $`D`$. Finally, $`2\rho_\top`$ for $`-l`$ is $`\#\{j:l_i< l_j\}-\#\{j:l_j< l_i\}=-2\rho_\top(i)`$ for $`l`$, and $`(-l_i)^2=l_i^2`$. So $`\mathrm{cas}(-l)=\mathrm{cas}(l)`$, and

```math
\pi(e_\lambda)\iota(\Omega u)=\mathrm{cas}(l)\,\mathcal P(\psi_{-\lambda})\iota(u)=\mathrm{cas}(l)\,\pi(e_\lambda)\iota(u).\qquad\blacksquare
```

## Formalization

```lean
lemma integratedRep_dsKernel_casimir : integratedRep π l.dsKernel (ι (ρ.casimirK 1 v)) =
  ofReal l.casimirValue • integratedRep π l.dsKernel (ι v) := by
```
