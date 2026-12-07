---
type: lemma
title: "Derivative of the Fock-model Weil representation on polynomial vectors"
status: draft
source:
  kind: note
depends_on: [grh_dense_range_poly_vector, grh_poly_vector_one, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_differentiation_under_integral, lib_lebesgue_linear_change_of_variables, lib_integral_image_measure, grh_value_at_apply]
uses_definitions: [grh_real_weil, grh_poly_vector, grh_weil_deriv, grh_fock_space, grh_real_inner, grh_real_action, grh_real_multiplier, grh_principal_minor, grh_real_heis, grh_real_measure, grh_vac_vector, grh_hol_coord, grh_is_vacuum_heis_rep, grh_raise_op, grh_lower_op, grh_gl_op, grh_model_inner]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "hasDerivAt_realWeil"
  module: "Lib.Weil.Fock.OscillatorPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/OscillatorPair.lean"
  lines: "23-59"
---

## Statement

Let $`\iota`$ be a finite index set and $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ a sign function, with $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and $`U(J_\varepsilon)=\{u\in\mathrm{GL}_\iota(\mathbb C)\mid u^*J_\varepsilon u=J_\varepsilon\}`$. Let $`\omega^\infty_\varepsilon`$ be the [Weil representation](../definitions/grh_real_weil.md) on the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ with its $`L^1`$ norm, let $`v\colon P\mapsto v_P`$ be the [polynomial vector map](../definitions/grh_poly_vector.md) from $`\mathbb C[X_i\mid i\in\iota]`$ to $`\mathcal F_\varepsilon`$, and let $`d\omega_\varepsilon`$ be the [Weil derivative](../definitions/grh_weil_deriv.md).

Let $`\gamma\colon\mathbb R\to U(J_\varepsilon)`$ be a curve with $`\gamma(0)=1`$, and let $`Y\in\mathrm{Mat}_{\iota\times\iota}(\mathbb C)`$ be such that the curve of underlying complex matrices $`t\mapsto\gamma(t)`$ is differentiable at $`0`$ with derivative $`Y`$. Then for every polynomial $`P\in\mathbb C[X_i\mid i\in\iota]`$, the curve $`t\mapsto\omega^\infty_\varepsilon(\gamma(t))\,v_P`$, for real $`t`$, is differentiable at $`0`$ in the norm of $`\mathcal F_\varepsilon`$, and its derivative there is

```math
v_{d\omega_\varepsilon(Y)P}.
```

## Proof

**Notation.** Put $`W=\mathbb C^\iota`$, $`N=|\iota|`$, write $`|z|`$ for the Euclidean norm on $`W`$ and $`\|M\|`$ for the operator norm of a complex $`\iota\times\iota`$ matrix. All norms on the finite-dimensional space $`\mathrm{Mat}_{\iota\times\iota}(\mathbb C)`$ are equivalent, so the hypothesis says exactly that each entry $`G_{ij}(t)`$ of the matrix $`G(t)`$ of $`\gamma(t)`$ is differentiable at $`t=0`$ with derivative $`Y_{ij}`$. Let $`\mu=\mu_\iota=\pi^{-N}\mathrm{vol}`$ be the [normalized measure](../definitions/grh_real_measure.md), $`e(z)=\varphi^\circ_\infty(z)=\exp(-\tfrac12|z|^2)`$, $`J=J_\varepsilon`$, and $`\beta(x,y)=\exp\bigl((y^*Jx-x^*Jy)/2\bigr)`$ the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md). Put $`I_\pm=\{i:\varepsilon_i=\pm1\}`$. For $`g\in U(J)`$ let $`d_g=g|_{I_-\times I_-}`$, so that $`\overline{\det d_g}`$ is the [real multiplier](../definitions/grh_real_multiplier.md) and $`\det d_g`$ is the [principal minor](../definitions/grh_principal_minor.md) $`\Delta_{\varepsilon=-1}(g)`$ (empty determinant $`1`$). Write $`\omega=\omega^\infty_\varepsilon`$, $`\mathcal F=\mathcal F_\varepsilon`$ with norm $`\|c\|=\int_W|c|\,d\mu`$, $`\varphi^\circ=\varphi^\circ_\varepsilon`$ for the [vacuum vector](../definitions/grh_vac_vector.md), $`\varrho`$ for the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) on $`\mathcal F`$ (the vacuum model of $`\mathrm{Heis}_\varepsilon`$), and $`\langle c,c'\rangle=\int_W\overline{c}\,c'\,d\mu`$ for the [sesquilinear form](../definitions/grh_real_inner.md) of $`\mathcal F`$, which is conjugate-linear in $`c`$. Let $`R_i,L_i`$ be the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators: $`(R_i,L_i)=(X_i\cdot,\partial_i)`$ if $`\varepsilon_i=1`$ and $`(-\partial_i,X_i\cdot)`$ if $`\varepsilon_i=-1`$. Put $`D_Y=d\omega_\varepsilon(Y)=\sum_{a,b}Y_{ab}R_aL_b`$ ([Weil derivative](../definitions/grh_weil_deriv.md), built from the [composites](../definitions/grh_gl_op.md) $`R_aL_b`$). For $`x\in W`$ define the operator $`D_x`$ on polynomials by $`D_xP=\sum_i\bigl(x_iR_iP-\overline{x_i\varepsilon_i}\,L_iP\bigr)`$. Finally $`m(t)=\det d_{G(t)}`$.

**Standing facts.**

- (F1) The exponent of $`\beta(x,y)`$ is $`\tfrac12(y^*Jx-\overline{y^*Jx})=\mathrm i\mathrm{Im}(y^*Jx)`$, which is purely imaginary and $`\mathbb R`$-bilinear in $`(x,y)`$. Hence $`|\beta|=1`$, $`\beta`$ is multiplicative in each variable, $`\beta(x,x)=1`$ and $`\beta(x,0)=\beta(0,x)=1`$. It follows that $`\beta(-a,z)=\beta(a,z)^{-1}=\overline{\beta(a,z)}`$, and expanding $`1=\beta(a+z,a+z)`$ gives $`\beta(a,z)\beta(z,a)=1`$, so $`\overline{\beta(a,z)}=\beta(z,a)`$. For $`g\in U(J)`$, $`(gy)^*J(gx)=y^*g^*Jgx=y^*Jx`$, so $`\beta(gx,gy)=\beta(x,y)`$.
- (F2) $`e`$ is real, even, $`0< e\le1`$ and $`e(0)=1`$.
- (F3) $`\mu`$ is a constant multiple of Lebesgue measure on $`W\cong\mathbb R^{2N}`$, so it is translation invariant ([linear changes of variables](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md), part 2). For $`g\in U(J)`$ the map $`y\mapsto gy`$ is measurable and pushes $`\mu`$ forward to $`\mu`$ (item 2 of the [Gaussian multiplier action](../definitions/grh_real_action.md)). So by [integration with respect to an image measure](../library/halmos_measure_theory/assets/lib_integral_image_measure.md), for every $`\mu`$-integrable $`f`$ the function $`y\mapsto f(gy)`$ is integrable and $`\int_Wf(gy)\,d\mu(y)=\int_Wf\,d\mu`$.
- (F4) By the definition of the [polynomial vector map](../definitions/grh_poly_vector.md), $`v_P\in\mathcal F`$ has function $`v_P(z)=P(\zeta(z))e(z)`$, where $`\zeta`$ is given by the [holomorphic coordinates](../definitions/grh_hol_coord.md) ($`\zeta_i(z)=\overline{z_i}`$ on $`I_+`$, $`z_i`$ on $`I_-`$), and $`P\mapsto v_P`$ is complex linear. The map $`\zeta`$ is $`\mathbb R`$-linear with $`|\zeta(z)|=|z|`$. For every polynomial $`P`$ there are constants $`c,n`$ with $`|P(w)|\le c(1+|w|)^n`$ and $`|\partial_iP(w)|\le c(1+|w|)^n`$ for all $`i`$ and $`w`$. By [the constant polynomial gives the vacuum](grh_poly_vector_one.md), $`v_1=\varphi^\circ`$, whose function is $`e`$.
- (F5) For $`c\in\mathcal F`$ and $`x\in W`$, the reproducing identity together with (F1) and (F2) gives $`|c(x)|\le\int_W|c(y)|\,|\beta(y,x)|\,e(x-y)\,d\mu(y)\le\|c\|`$. Hence every evaluation $`\mathrm{ev}_x\colon c\mapsto c(x)`$ is a continuous linear functional on $`\mathcal F`$, and so is $`c'\mapsto\langle c,c'\rangle`$ for fixed $`c`$, since $`|\langle c,c'\rangle|\le\|c\|\|c'\|`$. The reproducing identity at $`x=0`$, with $`\beta(y,0)=1`$ and $`e`$ real and even, gives $`\langle\varphi^\circ,c\rangle=\int_We(y)c(y)\,d\mu(y)=c(0)`$.
- (F6) By the definition of the Heisenberg representation, $`\varrho(a)\varphi^\circ`$ has function $`z\mapsto\beta(a,z)e(z-a)`$ and norm $`\|\varphi^\circ\|`$, and $`a\mapsto\varrho(a)\varphi^\circ`$ is continuous from $`W`$ to $`\mathcal F`$.
- (F7) For $`n\ge0`$ and $`\kappa>0`$ the function $`(1+|y|)^n\exp(-\kappa|y|^2)`$ is $`\mu`$-integrable. Indeed $`(1+|y|)^n\exp(-\kappa|y|^2/2)`$ is continuous and tends to $`0`$ at infinity, so it is bounded. Moreover $`\exp(-\kappa|y|^2/2)=e(\sqrt\kappa\,y)`$ is integrable by part 2 of the change-of-variables result, because $`e`$ is integrable ($`\varphi^\circ\in\mathcal F`$).

**Claim 1 ($`\mathcal F`$ is complete).** Let $`(c_n)`$ be Cauchy in $`\mathcal F`$. By (F5), $`\sup_x|c_n(x)-c_k(x)|\le\|c_n-c_k\|`$, so $`c_n`$ converges uniformly to a function $`\tilde c`$. Since $`L^1(\mu)`$ is complete, $`c_n\to c`$ in $`L^1`$ for some integrable $`c`$, and a subsequence converges to $`c`$ almost everywhere. Hence $`\tilde c=c`$ a.e., $`\tilde c`$ is integrable and $`\|c_n-\tilde c\|\to0`$. For every $`x`$, $`\bigl|\int(c_n-\tilde c)(y)\beta(y,x)e(x-y)\,d\mu(y)\bigr|\le\|c_n-\tilde c\|\to0`$, so passing to the limit in the reproducing identity of $`c_n`$ at $`x`$ gives the reproducing identity of $`\tilde c`$. Thus $`\tilde c\in\mathcal F`$ is the limit. $`\square`$

In particular, Bochner integrals with values in $`\mathcal F`$ make sense. These are the integrals used in the definition of $`\omega`$.

**Claim 2 (matrix calculus at $`t=0`$).** (a) $`Y^*J+JY=0`$, that is, $`\overline{Y_{ij}}=-\varepsilon_i\varepsilon_jY_{ji}`$ for all $`i,j`$. (b) $`m(0)=1`$, and $`m`$ is differentiable at $`0`$ with $`m'(0)=\sum_{b\in I_-}Y_{bb}`$. (c) $`a(t)=G(t)^{-1}`$ is differentiable at $`0`$ with $`a(0)=1`$. In particular there is $`t_0>0`$ with $`\|a(t)-1\|<\tfrac12`$ for $`|t|< t_0`$.

*Proof.* (a) $`G(t)^*JG(t)=J`$ for all $`t`$. Conjugate transposition is $`\mathbb R`$-linear, so by the product rule the left side has derivative $`Y^*JG(0)+G(0)^*JY=Y^*J+JY`$ at $`0`$. The right side is constant, so $`Y^*J+JY=0`$. In entry $`(i,j)`$ this reads $`\overline{Y_{ji}}\varepsilon_j=-\varepsilon_iY_{ij}`$. Exchanging $`i`$ and $`j`$ and multiplying by $`\varepsilon_i`$ gives $`\overline{Y_{ij}}=-\varepsilon_i\varepsilon_jY_{ji}`$.

(b) By the Leibniz formula, $`m(t)=\sum_\sigma\mathrm{sgn}\sigma\prod_{i\in I_-}G_{\sigma(i)i}(t)`$ over permutations $`\sigma`$ of $`I_-`$. Since $`G(0)=1`$, $`m(0)=1`$. By the product rule the derivative at $`0`$ is $`\sum_\sigma\mathrm{sgn}\sigma\sum_{k\in I_-}Y_{\sigma(k)k}\prod_{i\ne k}\delta_{\sigma(i)i}`$. A term is nonzero only if $`\sigma`$ fixes every $`i\ne k`$, which forces $`\sigma=\mathrm{id}`$. So $`m'(0)=\sum_{k\in I_-}Y_{kk}`$. If $`I_-=\emptyset`$, then $`m\equiv1`$ and both sides are $`0`$.

(c) By Cramer's rule $`a(t)=\mathrm{adj}G(t)/\det G(t)`$. The entries of $`\mathrm{adj}G(t)`$ and $`\det G(t)`$ are polynomials in the entries of $`G(t)`$, hence differentiable at $`0`$. Since $`\det G(0)=1\ne0`$ and $`\det G(t)`$ is continuous at $`0`$, $`1/\det G(t)`$ is differentiable at $`0`$. So $`a`$ is differentiable, hence continuous, at $`0`$, and $`a(0)=1`$. $`\square`$

**Claim 3 (pairing against a Weil operator).** For $`g\in U(J)`$ and $`w,v\in\mathcal F`$, the function $`y\mapsto v(y)\overline{w(gy)}`$ is $`\mu`$-integrable and

```math
\langle w,\omega(g)v\rangle=\overline{\det d_g}\int_Wv(y)\,\overline{w(gy)}\,d\mu(y).
```

*Proof.* By the definition of the [Weil representation](../definitions/grh_real_weil.md), $`\omega(g)v=\overline{\det d_g}\int_Wv(y)\,\varrho(gy)\varphi^\circ\,d\mu(y)`$. The integrand is strongly measurable, being an integrable scalar function times a continuous $`\mathcal F`$-valued function (F6). Its norm is $`|v(y)|\,\|\varphi^\circ\|`$, which is integrable. So it is Bochner integrable by the [basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) (parts 1 and 2). By (F5) and [bounded operators commute with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md),

```math
\langle w,\omega(g)v\rangle=\overline{\det d_g}\int_Wv(y)\,\langle w,\varrho(gy)\varphi^\circ\rangle\,d\mu(y),
```

and the integrand is integrable. For $`a\in W`$, (F6), (F1), (F2) and the reproducing identity of $`w`$ at $`a`$ give

```math
\overline{\langle w,\varrho(a)\varphi^\circ\rangle}=\int_Ww(z)\,\overline{\beta(a,z)}\,e(z-a)\,d\mu(z)=\int_Ww(z)\,\beta(z,a)\,e(a-z)\,d\mu(z)=w(a).\qquad\square
```

**Claim 4 (vacuum coefficient).** For $`g\in U(J)`$ one has $`\det d_g\ne0`$ and $`\langle v_1,\omega(g)v_1\rangle=1/\det d_g`$.

*Proof.* Write $`\Delta(g)=\overline{\det d_g}`$. Apply item 7 of the [Gaussian multiplier action](../definitions/grh_real_action.md) to the pair $`(g,g^{-1})`$. Since $`gg^{-1}=1`$, $`\Delta(1)=1`$ (item 5) and $`\Delta(g^{-1})=\overline{\Delta(g)}`$ (item 6), it reads

```math
|\Delta(g)|^2\int_We(g^{-1}x)\Bigl(\int_We(y)\,\beta(x,y)\,e(x+y)\,d\mu(y)\Bigr)d\mu(x)=1 .
```

The reproducing identity of $`\varphi^\circ`$ at $`-x`$, with $`\beta(y,-x)=\beta(y,x)^{-1}=\beta(x,y)`$ (F1) and $`e`$ even, shows that the inner integral is $`e(-x)=e(x)`$. By (F3) applied to the substitution $`x=gy`$, the outer integral equals $`\int_We(y)e(gy)\,d\mu(y)`$. So $`|\Delta(g)|^2\int e(y)e(gy)\,d\mu(y)=1`$, and in particular $`\Delta(g)\ne0`$. By (F4), $`v_1=\varphi^\circ`$, so Claim 3 with $`e`$ real gives $`\langle v_1,\omega(g)v_1\rangle=\Delta(g)\int e(y)e(gy)\,d\mu(y)=\Delta(g)/|\Delta(g)|^2=1/\overline{\Delta(g)}=1/\det d_g`$. $`\square`$

**Claim 5 (translated polynomial vectors).** Fix a polynomial $`P`$ and $`a\in W`$, and put, for $`s\in\mathbb R`$ and $`z\in W`$,

```math
h(s,z)=\beta(sa,z)\,v_P(z-sa)=\beta(sa,z)\,P\bigl(\zeta(z)-s\zeta(a)\bigr)\,e(z-sa).
```

Then (a) $`h(0,z)=v_P(z)`$ and $`\partial_sh(0,z)=v_{D_aP}(z)`$; (b) there is a bounded $`\mu`$-integrable $`G_a\colon W\to[0,\infty)`$ with $`|h(s,z)|\le G_a(z)`$ and $`|\partial_sh(s,z)|\le G_a(z)`$ for all $`|s|\le1`$ and $`z\in W`$.

*Proof.* Put $`\kappa(z)=(z^*Ja-a^*Jz)/2`$, so that $`\beta(sa,z)=\exp(s\kappa(z))`$. Since $`|z-sa|^2=|z|^2-2s\mathrm{Re}(a^*z)+s^2|a|^2`$,

```math
\partial_sh(s,z)=\beta(sa,z)\,e(z-sa)\Bigl[\bigl(\kappa(z)+\mathrm{Re}(a^*(z-sa))\bigr)P(\zeta(z-sa))-\sum_i\zeta_i(a)\,(\partial_iP)(\zeta(z-sa))\Bigr].
```

(a) At $`s=0`$, $`\kappa(z)+\mathrm{Re}(a^*z)=\tfrac12\sum_i\bigl[(1+\varepsilon_i)\overline{z_i}a_i+(1-\varepsilon_i)\overline{a_i}z_i\bigr]`$. For $`i\in I_+`$ the summand is $`a_i\zeta_i(z)`$ and $`\zeta_i(a)=\overline{a_i}`$. For $`i\in I_-`$ it is $`\overline{a_i}\zeta_i(z)`$ and $`\zeta_i(a)=a_i`$. Hence $`\partial_sh(0,z)=v_S(z)`$ with

```math
S=\sum_{i\in I_+}\bigl(a_iX_iP-\overline{a_i}\,\partial_iP\bigr)+\sum_{i\in I_-}\bigl(\overline{a_i}X_iP-a_i\,\partial_iP\bigr).
```

This is $`D_aP`$. For $`i\in I_+`$, $`a_iR_iP-\overline{a_i}L_iP=a_iX_iP-\overline{a_i}\partial_iP`$. For $`i\in I_-`$, $`a_iR_iP-\overline{-a_i}\,L_iP=-a_i\partial_iP+\overline{a_i}X_iP`$.

(b) Let $`|s|\le1`$. We have $`|\kappa(z)|\le|a||z|`$, $`|\mathrm{Re}(a^*(z-sa))|\le|a|(|z|+|a|)`$ and $`|\zeta(z-sa)|\le|z|+|a|`$. By (F4) the bracket and $`P(\zeta(z-sa))`$ are bounded by $`c'(1+|z|)^{n'}`$ for constants depending on $`P`$ and $`a`$. Also $`e(z-sa)\le\exp(-\tfrac12|z|^2+|a||z|)\le \exp(|a|^2)\exp(-|z|^2/4)`$. So $`G_a(z)=c'\exp(|a|^2)(1+|z|)^{n'}\exp(-|z|^2/4)`$ works; it is bounded and integrable by (F7). $`\square`$

**Claim 6 (ladder identities).** Let $`g\in U(J)`$ and put $`C_g(Q,P)=\langle v_Q,\omega(g)v_P\rangle`$ for polynomials $`Q,P`$. This is conjugate-linear in $`Q`$ and linear in $`P`$. For every $`j\in\iota`$,

```math
\text{(L1)}\quad C_g(Q,R_jP)=\sum_ig_{ij}\,\varepsilon_i\,C_g(L_iQ,P),\qquad\text{(L2)}\quad\varepsilon_j\,C_g(Q,L_jP)=\sum_i\overline{g_{ij}}\,C_g(R_iQ,P).
```

*Proof.* Fix $`x\in W`$. Let $`h_P`$ be the function of Claim 5 for $`(P,x)`$ and $`h_Q`$ that for $`(Q,-gx)`$. For $`t\in[-1,1]`$ put

```math
I_1(t)=\int_Wh_P(t,y)\,\overline{v_Q(gy)}\,d\mu(y),\qquad I_2(t)=\int_Wv_P(y)\,\overline{h_Q(t,gy)}\,d\mu(y).
```

The integrands and their $`t`$-derivatives are bounded by $`G_x(y)\sup|v_Q|`$ and $`|v_P(y)|\sup G_{-gx}`$, which are integrable ($`v_Q`$ is bounded by (F5); $`y\mapsto G_{-gx}(gy)`$ is bounded). In $`I_1(t)=\int\beta(tx,y)v_P(y-tx)\overline{v_Q(gy)}\,d\mu(y)`$, substitute $`y\mapsto y+tx`$ (F3). Since $`\beta(tx,y+tx)=\beta(tx,y)`$, this gives $`\int\beta(tx,y)v_P(y)\overline{v_Q(gy+tgx)}\,d\mu(y)`$. On the other hand $`h_Q(t,gy)=\beta(-tgx,gy)v_Q(gy+tgx)`$, and $`\overline{\beta(-tgx,gy)}=\beta(tgx,gy)=\beta(tx,y)`$ by (F1). So $`I_1=I_2`$ on $`[-1,1]`$. By [differentiation under the integral sign](../library/folland_real_analysis/assets/lib_differentiation_under_integral.md), Claim 5(a) (conjugation commutes with the real derivative) and Claim 3,

```math
\overline{\det d_g}\,I_1'(0)=\overline{\det d_g}\int v_{D_xP}(y)\overline{v_Q(gy)}\,d\mu=C_g(Q,D_xP),\qquad \overline{\det d_g}\,I_2'(0)=C_g(D_{-gx}Q,P).
```

Hence $`C_g(Q,D_xP)=C_g(D_{-gx}Q,P)`$ for every $`x`$. Take $`x=c\,e_j`$ with $`c\in\mathbb C`$, so that $`(gx)_i=cg_{ij}`$. Then $`D_{ce_j}P=cR_jP-\bar c\,\varepsilon_jL_jP`$ and $`D_{-gx}Q=\sum_i\bigl(-cg_{ij}R_iQ+\overline{cg_{ij}}\,\varepsilon_iL_iQ\bigr)`$. By sesquilinearity,

```math
c\,\alpha-\bar c\,\alpha'=c\,\delta-\bar c\,\delta',\qquad\alpha=C_g(Q,R_jP),\ \alpha'=\varepsilon_jC_g(Q,L_jP),\ \delta=\sum_ig_{ij}\varepsilon_iC_g(L_iQ,P),\ \delta'=\sum_i\overline{g_{ij}}C_g(R_iQ,P).
```

Taking $`c=1`$ and $`c=\mathrm i`$ gives $`\alpha-\alpha'=\delta-\delta'`$ and $`\alpha+\alpha'=\delta+\delta'`$, so $`\alpha=\delta`$ and $`\alpha'=\delta'`$. $`\square`$

**Claim 7 (Gaussian domination).** Fix a polynomial $`P`$. Let $`U=\{a\in\mathrm{Mat}_{\iota\times\iota}(\mathbb C):\|a-1\|<\tfrac12\}`$, an open subset of a finite-dimensional real normed space, and put $`k(a,y)=v_P(ay)=P(\zeta(ay))\,e(ay)`$. For each $`y`$ the map $`a\mapsto k(a,y)`$ is continuously (real) differentiable on $`U`$, with

```math
D_ak(a,y)[H]=\Bigl(\sum_i(\partial_iP)(\zeta(ay))\,\zeta_i(Hy)-\mathrm{Re}\bigl((ay)^*Hy\bigr)P(\zeta(ay))\Bigr)e(ay).
```

There are $`\mu`$-integrable $`G_0,G`$ with $`|k(a,y)|\le G_0(y)`$ and $`|D_ak(a,y)[H]|\le\|H\|\,G(y)`$ for all $`a\in U`$, all $`H`$ and all $`y`$.

*Proof.* $`a\mapsto\zeta(ay)`$ is $`\mathbb R`$-linear with derivative $`H\mapsto\zeta(Hy)`$, the polynomial $`P`$ has complex derivative $`\sum_i\partial_iP(w)v_i`$ in the direction $`v`$, and $`a\mapsto|ay|^2`$ has derivative $`H\mapsto2\mathrm{Re}((ay)^*Hy)`$. The chain and product rules give the formula, which is continuous in $`a`$. For $`a\in U`$, $`\tfrac12|y|\le|ay|\le\tfrac32|y|`$, so $`e(ay)\le \exp(-|y|^2/8)`$ and $`|\zeta(ay)|\le2|y|`$. With $`c,n`$ from (F4), and using $`|\zeta_i(Hy)|\le\|H\||y|`$ and $`|\mathrm{Re}((ay)^*Hy)|\le\tfrac32\|H\||y|^2`$,

```math
|k(a,y)|\le c(1+2|y|)^n\exp(-|y|^2/8)=:G_0(y),\qquad |D_ak(a,y)[H]|\le\|H\|\,c(N+2)(1+2|y|)^{n+2}\exp(-|y|^2/8)=:\|H\|\,G(y).
```

Both are integrable by (F7). $`\square`$

For $`a\in U`$ define

```math
\Psi(a)=\int_Wk(a,y)\,\varrho(y)\varphi^\circ\,d\mu(y)\in\mathcal F .
```

The integrand is strongly measurable, since $`k(a,\cdot)`$ is continuous and $`y\mapsto\varrho(y)\varphi^\circ`$ is continuous (F6). Its norm is at most $`G_0(y)\|\varphi^\circ\|`$, so it is Bochner integrable (Bochner basics, parts 1 and 2).

**Claim 8 (integral representation).** If $`g\in U(J)`$ and $`g^{-1}\in U`$, then $`\omega(g)v_P=\overline{\det d_g}\,\Psi(g^{-1})`$.

*Proof.* Both sides lie in $`\mathcal F`$, so it suffices to compare their values at each $`x\in W`$. By (F5), (F6) and bounded operators commuting with the Bochner integral, applied to $`\mathrm{ev}_x`$,

```math
(\omega(g)v_P)(x)=\overline{\det d_g}\int_Wv_P(y)\,\beta(gy,x)\,e(x-gy)\,d\mu(y),\qquad \Psi(g^{-1})(x)=\int_Wv_P(g^{-1}y)\,\beta(y,x)\,e(x-y)\,d\mu(y).
```

The second integrand $`f(y)`$ is integrable (bounded by $`G_0`$), and $`f(gy)=v_P(y)\beta(gy,x)e(x-gy)`$. So (F3) shows that the two integrals agree. $`\square`$

**Claim 9 ($`\Psi`$ is differentiable at $`1`$).** The map $`L(H)=\int_WD_ak(1,y)[H]\,\varrho(y)\varphi^\circ\,d\mu(y)`$ is a bounded $`\mathbb R`$-linear map $`\mathrm{Mat}_{\iota\times\iota}(\mathbb C)\to\mathcal F`$, and $`\|\Psi(1+h)-\Psi(1)-L(h)\|=o(\|h\|)`$ as $`h\to0`$.

*Proof.* The integrand of $`L(H)`$ is Bochner integrable with norm at most $`\|H\|G(y)\|\varphi^\circ\|`$ (Claim 7). So $`L`$ is $`\mathbb R`$-linear by linearity of the integral, with $`\|L(H)\|\le\|H\|\,\|\varphi^\circ\|\int G\,d\mu`$. Let $`\|h\|<\tfrac12`$, so that $`1+sh\in U`$ for $`s\in[0,1]`$. By the fundamental theorem of calculus for the $`C^1`$ function $`s\mapsto k(1+sh,y)`$,

```math
k(1+h,y)-k(1,y)-D_ak(1,y)[h]=\int_0^1\bigl(D_ak(1+sh,y)-D_ak(1,y)\bigr)[h]\,ds .
```

Its modulus is at most $`\|h\|\rho_h(y)`$, where $`\rho_h(y)=\sup_{s\in[0,1]}\|D_ak(1+sh,y)-D_ak(1,y)\|`$. This supremum may be taken over rational $`s`$ by continuity, so $`\rho_h`$ is measurable. Moreover $`\rho_h\le2G`$ by Claim 7, and $`\rho_h(y)\to0`$ as $`h\to0`$ for each $`y`$, by continuity of $`a\mapsto D_ak(a,y)`$ at $`a=1`$. By linearity of the Bochner integral and the norm inequality,

```math
\|\Psi(1+h)-\Psi(1)-L(h)\|\le\|h\|\,\|\varphi^\circ\|\int_W\rho_h\,d\mu .
```

For any sequence $`h_n\to0`$, dominated convergence (Bochner basics, part 3, with values in $`\mathbb C`$ and dominating function $`2G`$) gives $`\int\rho_{h_n}\,d\mu\to0`$. Hence the right side is $`o(\|h\|)`$. $`\square`$

**Step 10 (existence and linearity of the derivative).** Fix $`P`$. By Claim 2(c), for $`|t|< t_0`$ we have $`a(t)=G(t)^{-1}=\gamma(t)^{-1}\in U`$, so Claim 8 gives

```math
\omega(\gamma(t))v_P=\overline{m(t)}\;\Psi(a(t))\qquad(|t|< t_0).
```

By Claim 9, $`\Psi`$ is Fréchet differentiable at $`a(0)=1`$, and $`a`$ is differentiable at $`0`$ (Claim 2(c)). By the chain rule, $`t\mapsto\Psi(a(t))`$ is differentiable at $`0`$ in the norm of $`\mathcal F`$. The scalar function $`t\mapsto\overline{m(t)}`$ is differentiable at $`0`$ (Claim 2(b), $`t`$ real). The product of a scalar function and an $`\mathcal F`$-valued function, both differentiable at $`0`$, is differentiable at $`0`$. Hence $`t\mapsto\omega(\gamma(t))v_P`$ is differentiable at $`0`$ in the norm of $`\mathcal F`$. Call its derivative $`w_P\in\mathcal F`$. Each $`\omega(\gamma(t))`$ is linear and $`P\mapsto v_P`$ is linear. By linearity of derivatives and uniqueness of the derivative, $`w_{\lambda P_1+P_2}=\lambda w_{P_1}+w_{P_2}`$.

**Step 11 (the defect form and its value at $`(1,1)`$).** For polynomials $`Q,P`$ put $`c_t(Q,P)=C_{\gamma(t)}(Q,P)`$ and $`C(Q,P)=\langle v_Q,v_P\rangle`$. Then $`c_0=C`$, because $`\omega(\gamma(0))=\omega(1)=\mathrm{id}`$. Define

```math
T(Q,P)=\langle v_Q,w_P\rangle,\qquad R(Q,P)=C(Q,D_YP),\qquad B=T-R .
```

By Step 10 and (F4), $`B`$ is conjugate-linear in $`Q`$ and linear in $`P`$. Since $`c'\mapsto\langle v_Q,c'\rangle`$ is a continuous linear functional (F5), $`T(Q,P)`$ is the derivative at $`0`$ of $`t\mapsto c_t(Q,P)`$.

By Claim 4, $`c_t(1,1)=1/\det d_{\gamma(t)}=1/m(t)`$, with $`m(t)\ne0`$. By Claim 2(b), its derivative at $`0`$ is $`-m'(0)/m(0)^2=-\sum_{b\in I_-}Y_{bb}`$. So $`T(1,1)=-\sum_{b\in I_-}Y_{bb}`$. On the other side, $`L_b1=0`$ if $`\varepsilon_b=1`$ and $`L_b1=X_b`$ if $`\varepsilon_b=-1`$. When $`\varepsilon_b=-1`$, $`R_aX_b=X_aX_b`$ if $`\varepsilon_a=1`$ and $`R_aX_b=-\delta_{ab}`$ if $`\varepsilon_a=-1`$. Hence

```math
D_Y1=\sum_{a\in I_+,\,b\in I_-}Y_{ab}X_aX_b-\sum_{b\in I_-}Y_{bb}.
```

By (F4) and (F5), $`R(1,1)=\langle\varphi^\circ,v_{D_Y1}\rangle=v_{D_Y1}(0)=(D_Y1)(0)=-\sum_{b\in I_-}Y_{bb}`$. Therefore $`B(1,1)=0`$.

**Step 12 (ladder relations for $`B`$).** *For $`T`$.* For each $`t`$, apply Claim 6 to $`g=\gamma(t)`$, whose entries are $`G_{ij}(t)`$:

```math
c_t(Q,R_jP)=\sum_iG_{ij}(t)\,\varepsilon_i\,c_t(L_iQ,P),\qquad\varepsilon_j\,c_t(Q,L_jP)=\sum_i\overline{G_{ij}(t)}\,c_t(R_iQ,P).
```

Every factor is differentiable at $`0`$: by Step 11 for the $`c_t`$, and by hypothesis for the $`G_{ij}`$, with derivative $`\overline{Y_{ij}}`$ for $`\overline{G_{ij}}`$ because $`t`$ is real. Differentiate at $`0`$ with the product rule, using $`G(0)=1`$ and $`c_0=C`$:

```math
T(Q,R_jP)-\varepsilon_jT(L_jQ,P)=\sum_iY_{ij}\varepsilon_iC(L_iQ,P),\qquad \varepsilon_jT(Q,L_jP)-T(R_jQ,P)=\sum_i\overline{Y_{ij}}\,C(R_iQ,P).
```

At $`t=0`$ the same identities read $`C(Q,R_jP)=\varepsilon_jC(L_jQ,P)`$ and $`\varepsilon_jC(Q,L_jP)=C(R_jQ,P)`$. Since $`\varepsilon_j^2=1`$, the latter also gives $`C(Q,L_jP)=\varepsilon_jC(R_jQ,P)`$.

*Commutators.* The operators satisfy $`[L_b,R_j]=\delta_{bj}`$, $`[R_a,R_j]=0`$ and $`[L_a,L_j]=0`$. Indeed $`R_a,L_a`$ are each either $`X_a\cdot`$ or $`\pm\partial_a`$; operators attached to different indices commute; multiplications commute with each other, and so do derivatives. For $`b=j`$ one has $`[\partial_j,X_j]=1`$ if $`\varepsilon_j=1`$, and $`[X_j,-\partial_j]=1`$ if $`\varepsilon_j=-1`$. Hence

```math
[D_Y,R_j]=\sum_{a,b}Y_{ab}R_a[L_b,R_j]=\sum_iY_{ij}R_i,\qquad [D_Y,L_j]=\sum_{a,b}Y_{ab}[R_a,L_j]L_b=-\sum_iY_{ji}L_i .
```

*For $`R`$.* Using the identities for $`C`$ with $`D_YP`$ in place of $`P`$,

```math
R(Q,R_jP)-\varepsilon_jR(L_jQ,P)=C(Q,D_YR_jP)-C(Q,R_jD_YP)=C(Q,[D_Y,R_j]P)=\sum_iY_{ij}C(Q,R_iP)=\sum_iY_{ij}\varepsilon_iC(L_iQ,P),
```

```math
\varepsilon_jR(Q,L_jP)-R(R_jQ,P)=\varepsilon_jC(Q,[D_Y,L_j]P)=-\sum_i\varepsilon_jY_{ji}C(Q,L_iP)=-\sum_i\varepsilon_j\varepsilon_iY_{ji}C(R_iQ,P)=\sum_i\overline{Y_{ij}}\,C(R_iQ,P),
```

where the last equality uses Claim 2(a). Subtracting these two identities from those for $`T`$ gives

```math
B(Q,R_jP)=\varepsilon_jB(L_jQ,P),\qquad\varepsilon_jB(Q,L_jP)=B(R_jQ,P).
```

If $`\varepsilon_j=1`$ these read $`B(Q,X_jP)=B(\partial_jQ,P)`$ and $`B(Q,\partial_jP)=B(X_jQ,P)`$. If $`\varepsilon_j=-1`$ they read $`-B(Q,\partial_jP)=-B(X_jQ,P)`$ and $`-B(Q,X_jP)=-B(\partial_jQ,P)`$. So in both cases, for all $`j`$, $`Q`$ and $`P`$,

```math
B(Q,X_jP)=B(\partial_jQ,P),\qquad B(X_jQ,P)=B(Q,\partial_jP).
```

**Step 13 ($`B\equiv0`$).** First, $`B(Q,1)=0`$ for every $`Q`$. For a monomial $`Q=X_jQ'`$ of positive degree, $`B(Q,1)=B(Q',\partial_j1)=0`$. For $`Q=1`$ this is Step 11. Conjugate-linearity in $`Q`$ gives the general case. Next we show, by induction on the degree $`d`$ of a monomial $`M`$, that $`B(Q,M)=0`$ for all $`Q`$. The case $`d=0`$ was just shown. If $`M=X_jM'`$ with $`\deg M'=d-1`$, then $`B(Q,M)=B(\partial_jQ,M')=0`$ by the induction hypothesis. Linearity in the second argument gives $`B(Q,P)=0`$ for all polynomials $`Q,P`$.

**Step 14 (conclusion).** Fix $`P`$ and put $`u=w_P-v_{D_YP}\in\mathcal F`$. By Step 13, $`\langle v_Q,u\rangle=B(Q,P)=0`$ for every polynomial $`Q`$. The map $`v\mapsto\langle v,u\rangle`$ is continuous on $`\mathcal F`$, since $`|\langle v,u\rangle|\le\|v\|\|u\|`$, and it vanishes on the set of vectors $`v_Q`$. That set is dense in $`\mathcal F`$ by [density of polynomial vectors](grh_dense_range_poly_vector.md). So the map vanishes on $`\mathcal F`$, and in particular $`\int_W|u|^2\,d\mu=\langle u,u\rangle=0`$. Hence $`u=0`$ $`\mu`$-almost everywhere. The reproducing identity then gives $`u(x)=\int_Wu(y)\beta(y,x)e(x-y)\,d\mu(y)=0`$ for every $`x`$, so $`u=0`$. Therefore $`w_P=v_{d\omega_\varepsilon(Y)P}`$. Together with Step 10, this shows that $`t\mapsto\omega^\infty_\varepsilon(\gamma(t))v_P`$ is differentiable at $`0`$ in the norm of $`\mathcal F_\varepsilon`$, with derivative $`v_{d\omega_\varepsilon(Y)P}`$. $`\blacksquare`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/OscillatorPair.lean#L23-L59)

```lean
lemma hasDerivAt_realWeil {ι : Type} [Fintype ι] {ε : ι → _} {γ : ℝ → _} {Y} (h0 : γ 0 = 1) (h :
    HasDerivAt (γ · |>.1.1) Y 0) P :
  HasDerivAt (fun t ↦ realWeil (γ t) (polyVector ε P)) (weilDeriv ε Y P) 0
```
