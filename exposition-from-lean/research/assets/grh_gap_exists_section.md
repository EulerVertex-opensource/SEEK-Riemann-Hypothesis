---
type: lemma
title: "Rapid vectors with prescribed slices in a mixed model"
status: draft
source:
  kind: note
depends_on: [grh_is_rapid_datum_integral, grh_weighted_norm_real_heis_op_le, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_mixed_model, grh_fock_space, grh_is_rapid_datum, grh_real_weil, grh_real_heis_op, grh_real_heis, grh_vac_vector, grh_weighted_norm, grh_real_measure, grh_real_multiplier, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "MixedModel.exists_section"
  module: "Lib.Weil.MixedModel.RapidSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/RapidSections.lean"
  lines: "15-75"
---

## Statement

Let $`\iota`$, $`\iota'`$ and $`p`$ be finite index sets, with sign maps $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Fix a [mixed Schrödinger–Fock model](../definitions/grh_mixed_model.md) $`h\in\mathrm{Mix}_p(\varepsilon',\varepsilon)`$, and write $`v\mapsto S_h(x)v`$ for the value at $`x\in\mathbb C^p`$ of its slice map from the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_{\varepsilon'}`$ to $`\mathcal F_\varepsilon`$. Let $`\tau\colon\mathbb C^p\to\mathbb C`$ be a real-$`C^\infty`$ function with compact support, let $`u\colon\mathbb C^p\to U(J_\varepsilon)`$ be a map into the indefinite unitary group whose matrix $`x\mapsto u(x)`$ is real-$`C^\infty`$, and let $`\xi\in\mathcal F_\varepsilon`$ be [rapid](../definitions/grh_is_rapid_datum.md). Then there is a rapid vector $`\Phi\in\mathcal F_{\varepsilon'}`$ such that

```math
S_h(x)\,\Phi=\tau(x)\,\omega^\infty_\varepsilon\bigl(u(x)\bigr)\xi\qquad\text{for every }x\in\mathbb C^p,
```

where $`\omega^\infty_\varepsilon`$ is the [Weil representation](../definitions/grh_real_weil.md) of $`U(J_\varepsilon)`$ on the Fock space.

## Proof

Throughout, $`\mathbb C^\iota`$ and $`\mathbb C^{\iota'}`$ carry the sup norm $`\|\cdot\|`$, as in the [weighted norm](../definitions/grh_weighted_norm.md), and the [normalized measures](../definitions/grh_real_measure.md) $`\mu_\iota`$ and $`\mu_{\iota'}`$. We identify $`\mathbb C^p`$ with the Euclidean space $`\mathbb R^{2p}`$: the inner product is $`\langle x,\eta\rangle=\mathrm{Re}(x^*\eta)`$, the norm is $`|\eta|=\langle\eta,\eta\rangle^{1/2}`$, and $`\lambda`$ is Lebesgue measure. For an integrable $`f\colon\mathbb C^p\to E`$ with values in a Banach space, the Fourier transform is $`\hat f(\eta)=\int e^{-2\pi i\langle x,\eta\rangle}f(x)\,d\lambda(x)`$, a Bochner integral. Write $`\varrho=\varrho_{\varepsilon'}`$ for the [Heisenberg operators](../definitions/grh_real_heis_op.md) on $`\mathcal F_{\varepsilon'}`$, and $`\varphi^\circ`$ for the [vacuum vectors](../definitions/grh_vac_vector.md). Let $`L,K,I`$ and $`(S_x)_{x\in\mathbb C^p}`$ be the data of $`h`$, with $`S_x=S_h(x)`$. Bochner integrals with values in a Fock space use item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md), as in the definition of $`\omega^\infty_\varepsilon`$.

**Step 0 (standing facts).**

(a) *Completeness, continuity of Fock vectors, and evaluation.* Both $`\mathcal F_\varepsilon`$ and $`\mathcal F_{\varepsilon'}`$ are Banach spaces under their $`L^1`$ norms: on the second-countable topological abelian group $`\mathbb C^\iota`$ (resp. $`\mathbb C^{\iota'}`$) with its Borel $`\sigma`$-algebra, each [Fock space](../definitions/grh_fock_space.md) is the vacuum model of the corresponding Heisenberg datum for the normalized Lebesgue measure $`\mu_\iota`$ (resp. $`\mu_{\iota'}`$) and the Gaussian vacuum $`\varphi^\circ_\infty`$, so completeness follows from [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md). Let $`v`$ lie in $`\mathcal F_\varepsilon`$ or $`\mathcal F_{\varepsilon'}`$, and write $`\beta`$ for the corresponding [Heisenberg bicharacter](../definitions/grh_real_heis.md). The reproducing identity gives $`v(z)=\int v(y)\beta(y,z)\varphi^\circ_\infty(z-y)\,d\mu(y)`$. The integrand is continuous in $`z`$ and bounded by $`|v(y)|`$, because $`|\beta|=1`$ and $`0<\varphi^\circ_\infty\le1`$. Dominated convergence therefore shows that $`v`$ is continuous, and the same identity gives $`|v(z)|\le\int|v|\,d\mu=\|v\|`$. So for each $`z`$ the evaluation $`\mathrm{ev}_z\colon v\mapsto v(z)`$ is a continuous linear functional of norm at most $`1`$, and it commutes with Bochner integrals.

(b) *Heisenberg translation.* We have $`(\varrho(a)v)(z)=\beta(a,z)v(z-a)`$. Since $`|\beta|=1`$ and $`\mu`$ is translation invariant, $`\varrho(a)`$ is an isometry. The map $`(a,v)\mapsto\varrho(a)v`$ is jointly continuous. Indeed, $`\|\varrho(a)v-\varrho(a_0)v_0\|\le\|v-v_0\|+\|\varrho(a)v_0-\varrho(a_0)v_0\|`$, and the last term is at most

```math
\int|v_0(z-a)-v_0(z-a_0)|\,d\mu(z)+\int|\beta(a,z)-\beta(a_0,z)|\,|v_0(z-a_0)|\,d\mu(z).
```

The first integral tends to $`0`$ as $`a\to a_0`$ by continuity of translation in $`L^1`$ (Folland, *Real Analysis*, 2nd ed., Prop. 8.5). The second tends to $`0`$ by dominated convergence, with bound $`2|v_0(z-a_0)|`$, since $`\beta`$ is continuous. In particular $`a\mapsto\varrho(a)\varphi^\circ`$ is continuous.

(c) *Two specialisations of the mixed-model axioms.* Recall $`\beta_{\mathbf 1}(x,y)=\exp((y^*x-x^*y)/2)`$ on $`\mathbb C^p`$, and $`\varrho_\varepsilon(0)=\mathrm{id}`$. Let $`x,b\in\mathbb C^p`$, $`w\in\mathbb C^\iota`$ and $`v\in\mathcal F_{\varepsilon'}`$. Axiom 2 of the [mixed model](../definitions/grh_mixed_model.md) with $`(a,a',w,b)=(x,0,0,b)`$, and with $`(a,a',w,b)=(x,0,w,0)`$, gives

```math
S_x\bigl(\varrho(Kb)v\bigr)=e^{\,b^*x-x^*b}\,S_xv,\qquad S_x\bigl(\varrho(Iw)v\bigr)=\varrho_\varepsilon(w)\,S_xv.
```

Axiom 3 gives $`S_x\varphi^\circ_{\varepsilon'}=e^{-x^*x}\varphi^\circ_\varepsilon`$. For $`b=-\pi i\eta`$ we have $`b^*=\pi i\eta^*`$, hence $`b^*x-x^*b=\pi i(\eta^*x+x^*\eta)=2\pi i\langle x,\eta\rangle`$, and so

```math
S_x\bigl(\varrho(-\pi iK\eta)v\bigr)=e^{2\pi i\langle x,\eta\rangle}\,S_xv.\qquad\text{(0.1)}
```

(d) *Integrable weights.* In positive dimension $`n`$, the function $`(1+|x|)^{-n-1}`$ is integrable on $`\mathbb R^n`$ by polar coordinates (Folland, Cor. 2.52). This gives the $`\eta`$-bound when $`p\ne\varnothing`$. When $`\iota'\ne\varnothing`$, the $`z`$-bound follows from $`1+\|z\|\ge(1+|z|)/\sqrt{|\iota'|}`$ and the constant normalization of $`\mu_{\iota'}`$. If $`p=\varnothing`$, then $`\mathbb C^p=\{0\}`$ has Lebesgue mass $`1`$ and the $`\eta`$-weight equals $`1`$. The Fourier kernel also equals $`1`$ there, so both the Fourier transform and its inverse act as the identity. If $`\iota'=\varnothing`$, then the $`z`$-weight is $`1`$ on the singleton $`\mathbb C^{\iota'}`$, whose Lebesgue mass is $`1`$ and whose normalization factor is $`\pi^0=1`$. Thus, with $`r'=2|p|+1`$ and $`r_1=2|\iota'|+1`$,

```math
\int_{\mathbb C^p}(1+|\eta|)^{-r'}\,d\lambda(\eta)<\infty,\qquad\int_{\mathbb C^{\iota'}}(1+\|z\|)^{-r_1}\,d\mu_{\iota'}(z)<\infty.
```

**Step 1 (construction).** Put

```math
d(x)=\tau(x)\,\overline{\det d_{u(x)}}\,e^{x^*x}\qquad(x\in\mathbb C^p),
```

where $`d_{u}`$ is the principal block of $`u`$ on $`\{i:\varepsilon_i=-1\}`$, so that $`\overline{\det d_u}`$ is the [real multiplier](../definitions/grh_real_multiplier.md) $`\Delta_\infty(u)`$. The function $`d`$ is real-$`C^\infty`$: $`\tau`$ and the entries of $`u`$ are smooth, the determinant is a polynomial, conjugation is real-linear, and $`x^*x`$ is a real polynomial. Its topological support $`\mathsf K=\mathrm{tsupport}d\subseteq\mathrm{tsupport}\tau`$ is compact. Put $`A(x)=Iu(x)\in\mathrm{Mat}_{\iota'\times\iota}(\mathbb C)`$. It is continuous in $`x`$, so there is $`B\ge0`$ with $`\|A(x)y\|\le B\|y\|`$ for all $`x\in\mathsf K`$ and $`y\in\mathbb C^\iota`$ (operator norm for the sup norms).

For $`y\in\mathbb C^\iota`$ and $`x\in\mathbb C^p`$ put

```math
G_y(x)=d(x)\,\xi(y)\,\varrho\bigl(A(x)y\bigr)\varphi^\circ_{\varepsilon'}\in\mathcal F_{\varepsilon'}.
```

By Step 0(b), $`x\mapsto G_y(x)`$ is continuous, and it vanishes off the compact set $`\mathsf K`$; since $`\mathcal F_{\varepsilon'}`$ is a Banach space (Step 0(a)), $`G_y`$ is Bochner integrable, and so is $`x\mapsto e^{-2\pi i\langle x,\eta\rangle}G_y(x)`$ for every $`\eta\in\mathbb C^p`$. Let $`k\colon\mathbb C^p\to\mathbb C^{\iota'}`$ be the linear map $`k(\eta)=-\pi iK\eta`$, with operator norm $`\|k\|`$ (Euclidean norm to sup norm), and put

```math
F(y,\eta)=\varrho\bigl(k(\eta)\bigr)\,\widehat{G_y}(\eta),\qquad \Phi=\int_{\mathbb C^\iota\times\mathbb C^p}F\,d(\mu_\iota\otimes\lambda).
```

*$`F`$ is continuous, hence strongly measurable.* The map $`(y,x)\mapsto d(x)\varrho(A(x)y)\varphi^\circ`$ is jointly continuous by Step 0(b) and vanishes for $`x\notin\mathsf K`$. So $`(y,\eta)\mapsto\int_{\mathsf K}e^{-2\pi i\langle x,\eta\rangle}d(x)\varrho(A(x)y)\varphi^\circ\,d\lambda(x)`$ is continuous: the integrand is uniformly continuous on (compact neighbourhood)$`\times\mathsf K`$, and $`\lambda(\mathsf K)<\infty`$. Multiplying by the continuous function $`\xi(y)`$ (Step 0(a)) gives continuity of $`(y,\eta)\mapsto\widehat{G_y}(\eta)`$. Step 0(b) then gives continuity of $`F`$. A continuous map on the separable metric space $`\mathbb C^\iota\times\mathbb C^p`$ has separable range, so it is strongly measurable. The measure $`\mu_\iota\otimes\lambda`$ is $`\sigma`$-finite.

*Pointwise formula.* By Step 0(a), applied to the Bochner integral defining $`\widehat{G_y}(\eta)`$, for all $`y,\eta`$ and $`z\in\mathbb C^{\iota'}`$ we have

```math
\widehat{G_y}(\eta)(z)=\xi(y)\,\hat f_{y,z}(\eta),\qquad f_{y,z}(x)=d(x)\,e^{q((y,z),x)},\qquad\text{(1.1)}
```

where, with $`a=A(x)y`$ and $`J=J_{\varepsilon'}`$,

```math
q((y,z),x)=\tfrac12\bigl(z^*Ja-a^*Jz\bigr)-\tfrac12(z-a)^*(z-a).
```

Indeed $`(\varrho(a)\varphi^\circ)(z)=\beta_{\varepsilon'}(a,z)\varphi^\circ_\infty(z-a)=e^{q((y,z),x)}`$. The function $`q`$ is real-$`C^\infty`$ on $`(\mathbb C^\iota\times\mathbb C^{\iota'})\times\mathbb C^p`$, since $`a=Iu(x)y`$ and $`u`$ is smooth. Each term of $`q`$ is a product of a conjugate-linear and a linear function of $`(y,z)`$, so $`q((ry,rz),x)=r^2q((y,z),x)`$ for real $`r`$. Moreover $`|e^{q((y,z),x)}|=\varphi^\circ_\infty(z-A(x)y)`$, since $`|\beta_{\varepsilon'}|=1`$.

**Step 2 (Claim A: Fourier decay with a parameter).** *Let $`T`$ be a finite-dimensional real normed space, $`\mathsf K\subseteq\mathbb C^p`$ compact, $`M\in\mathbb N`$, and let $`c,q\colon T\times\mathbb C^p\to\mathbb C`$ be real-$`C^\infty`$ with $`c(s,x)=0`$ for $`x\notin\mathsf K`$. Then there is $`C\ge0`$ with the following property. Let $`\eta\in\mathbb C^p`$, $`s\in T`$, $`a\in\mathbb C\setminus\{0\}`$ with $`\|s\|\le1`$ and $`|a|\le1`$, and let $`D\in\mathbb R`$ satisfy $`|e^{q(s,x)/a}|\le D`$ for all $`x\in\mathsf K`$. Then, with $`f(x)=c(s,x)e^{q(s,x)/a}`$,*

```math
\bigl(|a|(1+|\eta|)\bigr)^M\,|\hat f(\eta)|\le C\,D.
```

*Proof.* Use induction on $`M`$, for all $`T,c,q`$ at once.

$`M=0`$: the set $`\{\|s\|\le1\}\times\mathsf K`$ is compact, so $`|c|\le C_0`$ there for some $`C_0\ge0`$. Then $`|\hat f(\eta)|\le\int_{\mathsf K}|c(s,x)|\,|e^{q(s,x)/a}|\,d\lambda\le C_0\lambda(\mathsf K)D`$. Take $`C=C_0\lambda(\mathsf K)`$.

$`M\to M+1`$: put $`T'=T\times\mathbb C^p\times\mathbb C`$, with the max norm. Define

```math
c'((s,v,b),x)=b\bigl(i\,c(s,x)+D_xc(s,x)[v]\bigr)+c(s,x)\,D_xq(s,x)[v],\qquad q'((s,v,b),x)=q(s,x).
```

Both are real-$`C^\infty`$. For $`x\notin\mathsf K`$, the function $`c(s,\cdot)`$ vanishes on the open set $`\mathbb C^p\setminus\mathsf K`$, so $`c(s,x)=0`$ and $`D_xc(s,x)=0`$, and hence $`c'=0`$. Let $`C'`$ be the constant given by the induction hypothesis for $`(T',c',q')`$. Given $`\eta,s,a,D`$ as in the claim, let $`v=\eta/|\eta|`$ (and $`v=0`$ if $`\eta=0`$). Then $`|v|\le1`$ and $`\langle v,\eta\rangle=|\eta|`$. The function $`f`$ is $`C^\infty`$ with compact support. For such $`f`$, $`\widehat{\partial_vf}(\eta)=2\pi i\langle v,\eta\rangle\hat f(\eta)`$. To see this, note that $`\partial_v\bigl(e^{-2\pi i\langle x,\eta\rangle}f\bigr)=e^{-2\pi i\langle x,\eta\rangle}\bigl(\partial_vf-2\pi i\langle v,\eta\rangle f\bigr)`$, and that the integral of the $`v`$-derivative of a compactly supported $`C^1`$ function vanishes, by Fubini and the fundamental theorem of calculus along lines parallel to $`v`$. Put $`g=a(if+\partial_vf)`$. Then

```math
\hat g(\eta)=a\,i\,(1+2\pi|\eta|)\,\hat f(\eta),\qquad\text{so}\qquad |a|(1+|\eta|)\,|\hat f(\eta)|\le|\hat g(\eta)|.
```

Since $`\partial_ve^{q(s,x)/a}=a^{-1}D_xq(s,x)[v]\,e^{q(s,x)/a}`$, we get $`g(x)=c'((s,v,a),x)\,e^{q'((s,v,a),x)/a}`$. Moreover $`\|(s,v,a)\|\le1`$, $`a\ne0`$, and $`|e^{q'((s,v,a),x)/a}|\le D`$ on $`\mathsf K`$. Hence

```math
\bigl(|a|(1+|\eta|)\bigr)^{M+1}|\hat f(\eta)|\le\bigl(|a|(1+|\eta|)\bigr)^M|\hat g(\eta)|\le C'D,
```

which proves the claim with $`C=C'`$.

**Step 3 (Claim B: a Gaussian dominates powers).** *Let $`m\in\mathbb N`$, $`w\in\mathbb C^{\iota'}`$ and $`s,t\ge0`$ with $`s\le(1+\|w\|)t`$. Then $`s^m\varphi^\circ_\infty(w)\le e^{m^2}t^m`$.*

*Proof.* Put $`\theta=\|w\|`$. Then $`\sum_j|w_j|^2\ge\theta^2`$, so $`\varphi^\circ_\infty(w)\le e^{-\theta^2/2}`$. Also $`(1+\theta)^m\le e^{m\theta}`$. Hence $`s^m\varphi^\circ_\infty(w)\le t^me^{m\theta-\theta^2/2}\le t^me^{m^2/2}\le e^{m^2}t^m`$, because $`m\theta-\theta^2/2\le m^2/2`$.

**Step 4 (weighted bounds; $`F`$ is integrable and $`\Phi`$ is rapid).** Fix $`N\in\mathbb N`$. Put $`n_k=\lceil\|k\|\rceil`$, $`M=r'+n_kN`$ and $`m=2M+r_1+N`$, with $`r',r_1`$ from Step 0(d). Let $`C`$ be the constant of Claim A for $`T=\mathbb C^\iota\times\mathbb C^{\iota'}`$ (max of the sup norms), the compact set $`\mathsf K`$, the exponent $`M`$, the amplitude $`c(s,x)=d(x)`$ (which vanishes for $`x\notin\mathsf K`$), and the phase $`q`$ of Step 1.

By [the weighted norm of a Heisenberg translate](grh_weighted_norm_real_heis_op_le.md), and since $`\|k(\eta)\|\le\|k\||\eta|`$ and Bernoulli's inequality gives $`1+n_k|\eta|\le(1+|\eta|)^{n_k}`$, we have

```math
\|F(y,\eta)\|_{(N)}\le\bigl(1+\|k(\eta)\|\bigr)^N\|\widehat{G_y}(\eta)\|_{(N)}\le(1+|\eta|)^{n_kN}\int(1+\|z\|)^N\,|\xi(y)|\,|\hat f_{y,z}(\eta)|\,d\mu_{\iota'}(z),
```

using (1.1). Now fix $`(y,\eta,z)`$ and put $`\rho=1+\|y\|+\|z\|\ge1`$, $`s=\rho^{-1}(y,z)`$ and $`a=\rho^{-2}`$. Then $`\|s\|\le1`$ and $`0< a\le1`$, and by homogeneity $`q(s,x)/a=\rho^2q(\rho^{-1}(y,z),x)=q((y,z),x)`$, so the function of Claim A is $`f_{y,z}`$. For $`x\in\mathsf K`$, put $`w=z-A(x)y`$. Then $`\|z\|\le\|w\|+B\|y\|`$, so

```math
\rho\le1+\|y\|+\|w\|+B\|y\|\le(1+\|w\|)\,(1+B)(1+\|y\|).
```

Claim B with $`s=\rho`$ and $`t=(1+B)(1+\|y\|)`$ gives $`|e^{q((y,z),x)}|=\varphi^\circ_\infty(w)\le D`$, where $`D=e^{m^2}(1+B)^m(1+\|y\|)^m\rho^{-m}`$. Claim A then gives $`\rho^{-2M}(1+|\eta|)^M|\hat f_{y,z}(\eta)|\le CD`$. Since $`\rho^{2M-m}=\rho^{-r_1-N}`$ and $`1+\|z\|\le\rho`$, we obtain

```math
(1+|\eta|)^{n_kN}(1+\|z\|)^N|\xi(y)|\,|\hat f_{y,z}(\eta)|\le C e^{m^2}(1+B)^m\,(1+\|y\|)^m|\xi(y)|\;(1+|\eta|)^{-r'}\;(1+\|z\|)^{-r_1}=:\Psi(y,\eta,z).
```

Here we used $`(1+|\eta|)^{n_kN}=(1+|\eta|)^{M}(1+|\eta|)^{-r'}`$. The function $`\Psi`$ is measurable (as $`\xi`$ is continuous) and a product of functions of $`y`$, $`\eta`$ and $`z`$ separately. The first factor $`(1+\|y\|)^m|\xi(y)|`$ has $`\mu_\iota`$-integral $`\|\xi\|_{(m)}<\infty`$ because $`\xi`$ is [rapid](../definitions/grh_is_rapid_datum.md); the other two factors are integrable by Step 0(d). By monotonicity of the lower integral and Tonelli for $`\Psi`$,

```math
\int\|F(y,\eta)\|_{(N)}\,d(\mu_\iota\otimes\lambda)(y,\eta)\le\int\Psi\,d(\mu_\iota\otimes\lambda\otimes\mu_{\iota'})<\infty .
```

This holds for every $`N`$, and $`F`$ is strongly measurable (Step 1) for the s-finite measure $`\mu_\iota\otimes\lambda`$. So by [integrals of rapid families are rapid](grh_is_rapid_datum_integral.md), $`F`$ is $`(\mu_\iota\otimes\lambda)`$-integrable and $`\Phi=\int F`$ is rapid.

**Step 5 (the slice identity).** Fix $`x\in\mathbb C^p`$. Since $`S_x\colon\mathcal F_{\varepsilon'}\to\mathcal F_\varepsilon`$ is continuous and linear between Banach spaces (Step 0(a)) and $`F`$ is integrable, $`S_x\circ F`$ is integrable and $`S_x\Phi=\int S_x(F(y,\eta))\,d(\mu_\iota\otimes\lambda)`$. By Fubini this equals $`\int_y\bigl(\int_\eta S_x(F(y,\eta))\,d\lambda(\eta)\bigr)d\mu_\iota(y)`$. Also, for $`\mu_\iota`$-a.e. $`y`$ the section $`\eta\mapsto F(y,\eta)`$ is integrable, hence so is $`\widehat{G_y}`$, because $`\widehat{G_y}`$ is continuous (Step 1) and $`\varrho(k(\eta))`$ is an isometry (Step 0(b)). Fix such a $`y`$. By (0.1),

```math
\int S_x\bigl(F(y,\eta)\bigr)\,d\lambda(\eta)=\int e^{2\pi i\langle x,\eta\rangle}S_x\widehat{G_y}(\eta)\,d\lambda(\eta)=S_x\Bigl(\int e^{2\pi i\langle x,\eta\rangle}\widehat{G_y}(\eta)\,d\lambda(\eta)\Bigr)=S_x\bigl(G_y(x)\bigr).
```

The last equality is Fourier inversion for the continuous integrable function $`G_y`$ with integrable transform into the Banach space $`\mathcal F_{\varepsilon'}`$ (Step 0(a)). For every continuous linear functional $`\ell`$ on $`\mathcal F_{\varepsilon'}`$, the scalar function $`\ell\circ G_y`$ is continuous and integrable, with integrable transform $`\ell\circ\widehat{G_y}`$, and $`\ell`$ commutes with the Bochner integral defining the inverse transform of $`\widehat{G_y}`$. So by the Fourier inversion theorem (Folland, Thm. 8.26) $`\ell(G_y(x))`$ equals the inverse transform of $`\ell\circ\widehat{G_y}`$ at $`x`$ for almost every $`x`$, hence for every $`x`$, since both sides are continuous. By Hahn–Banach, continuous linear functionals separate points.

By Step 0(c) applied with $`w=u(x)y`$ and then axiom 3,

```math
S_x\bigl(G_y(x)\bigr)=d(x)\,\xi(y)\,\varrho_\varepsilon\bigl(u(x)y\bigr)S_x\varphi^\circ_{\varepsilon'}=\tau(x)\,\overline{\det d_{u(x)}}\;\xi(y)\,\varrho_\varepsilon\bigl(u(x)y\bigr)\varphi^\circ_\varepsilon,
```

since $`e^{x^*x}e^{-x^*x}=1`$. Integrating over $`y`$ (the identity holds for a.e. $`y`$, and constants pull out of Bochner integrals unconditionally) and using the integral formula for the [Weil representation](../definitions/grh_real_weil.md) at $`u(x)\in U(J_\varepsilon)`$, we get

```math
S_x\Phi=\tau(x)\,\overline{\det d_{u(x)}}\int\xi(y)\,\varrho_\varepsilon\bigl(u(x)y\bigr)\varphi^\circ_\varepsilon\,d\mu_\iota(y)=\tau(x)\,\omega^\infty_\varepsilon\bigl(u(x)\bigr)\xi .
```

Together with Step 4, $`\Phi`$ is a rapid vector with the required slices. $`\square`$

## Formalization

```lean
lemma MixedModel.exists_section {ι ι'} [Fintype ι] [Fintype ι'] {ε : ι → _} {ε' : ι' → _}
    {p : Type} [Fintype p] (h : MixedModel ε' ε p) {τ : _ → ℂ} (hτ : ContDiff ℝ ∞ τ)
    (hc : HasCompactSupport τ) {u : _ → _} (hu : ContDiff ℝ ∞ fun x ↦ (u x).1.1) {ξ}
    (hξ : IsRapidDatum ξ) : ∃ Φ, IsRapidDatum Φ ∧ ∀ x, h.slice x Φ = τ x • realWeil (u x) ξ :=
```
