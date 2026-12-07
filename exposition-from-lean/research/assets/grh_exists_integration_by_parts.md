---
type: lemma
title: "Integration by parts for the integrated discrete-series kernel"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrable_norm_pow_smul, grh_has_gap_neg, grh_ds_coeff_neg, grh_measure_preserving_haar_u, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_tonelli_nonnegative]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_is_unitary_rep_2, grh_exp_u_2, grh_ds_module, grh_ds_generator, grh_ds_action, grh_ds_kernel, grh_haar_u, grh_hc_param_has_gap, grh_ds_coeff, grh_ds_coeff_smooth, grh_formal_degree]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "exists_integration_by_parts"
  module: "Lib.DiscreteSeries.Rigidity.KernelFixes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/KernelFixes.lean"
  lines: "80-93"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\{\pm1\}`$ a sign vector, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ with a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Put $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`dg`$. Let $`X`$ be a complex Banach space, $`B`$ a bounded sesquilinear form on $`X`$, and $`\pi\colon G\to\mathcal L_{\mathbb C}(X,X)`$ a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`A`$. Let $`M`$ be a complex vector space with a $`\mathfrak{gl}_n(\mathbb C)`$-module structure $`\rho`$, and let $`\iota\colon M\to X`$ be complex linear such that $`\rho`$ is the derivative of $`\pi`$ along $`\iota`$: for every $`Y\in\mathfrak u(J_\varepsilon)`$ and $`v\in M`$, the map $`t\mapsto\pi(\exp tY)\,\iota(v)`$ ($`t\in\mathbb R`$, with $`\exp`$ [↗](../definitions/grh_exp_u_2.md) the exponential into $`G`$) has derivative $`\iota(\rho(Y)v)`$ at $`t=0`$.

Let $`D_{-\lambda}=\mathcal U(\mathfrak g)\psi_{-\lambda}`$ be the [module generated](../definitions/grh_ds_module.md) by the Flensted–Jensen coefficient of $`-l`$, with its [right-derivative action](../definitions/grh_ds_action.md) $`dR`$, and let $`\psi_{-\lambda}\in D_{-\lambda}`$ be its [generator](../definitions/grh_ds_generator.md). Let $`e_\lambda`$ be the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l`$, and let $`\pi(e_\lambda)`$ be the integrated representation: the bounded operator $`x\mapsto\int_Ge_\lambda(g)\,\pi(g)x\,dg`$ if this map is a bounded operator, and an unspecified bounded operator otherwise. Then there is a complex linear map $`\mathcal P\colon D_{-\lambda}\to\mathcal L_{\mathbb C}(X,X)`$ such that $`\mathcal P(\psi_{-\lambda})=\pi(e_\lambda)`$ and, for every complex $`n\times n`$ matrix $`Y`$, every $`f\in D_{-\lambda}`$ and every $`v\in M`$,

```math
\mathcal P(f)\bigl(\iota(\rho(Y)v)\bigr)=-\,\mathcal P\bigl(dR(Y)f\bigr)\bigl(\iota(v)\bigr).
```

## Proof

Write $`J=J_\varepsilon`$, $`G=U(J)`$, $`\mu`$ for the [Cayley-chart measure](../definitions/grh_haar_u.md) $`dg`$, and $`D=D_{-\lambda}`$. Write $`\|g\|`$ for the operator norm of the matrix $`g`$. Since $`J`$ is diagonal with entries $`\pm1`$, we have $`J^*=J=J^{-1}`$. The space $`G`$ is a subspace of $`\mathbb C^{n\times n}`$, so it is second countable and metrizable. Each element $`k\in D`$ is the restriction to $`G`$ of a real-smooth function $`\tilde k`$ on $`\mathbb C^{n\times n}`$ ([module](../definitions/grh_ds_module.md)), so $`k`$ is continuous on $`G`$. By unitarity ([definition](../definitions/grh_is_unitary_rep_2.md)), $`g\mapsto\pi(g)w`$ is continuous for every $`w\in X`$. Fix a constant $`c`$ with $`\|\pi(g)\|\le c\|g\|^A`$ for all $`g`$; necessarily $`c\ge0`$ when $`G\neq\emptyset`$, and we may replace $`c`$ by $`\max(c,0)`$.

Two facts about $`\mu`$ are used repeatedly.

*(RI) Right invariance.* Let $`b\in G`$. The map $`\phi(g)=gb`$ is a bijection of $`G`$ with inverse $`g\mapsto gb^{-1}`$, and $`b^*(1\cdot J)b=J`$. So [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md), with $`J'=J`$, $`a=1`$ and scalar $`1`$, gives $`\phi_*\mu=\mu`$. By the change-of-variables formula for image measures, $`\int_G k(gb)\,d\mu(g)=\int_G k\,d\mu`$ for every Borel $`k\colon G\to[0,\infty]`$. Likewise, for every Bochner integrable $`k`$ with values in a Banach space, $`g\mapsto k(gb)`$ is integrable with the same integral.

*(BM) Measurability.* A continuous map from a second-countable space into a Banach space is Borel measurable and has separable range. So by [basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) (item 1) it is strongly measurable. Its Bochner integrability is then equivalent to the integrability of its norm (item 2).

**Claim 1 (integrated operators).** For $`k\in D`$ and $`x\in X`$, the function $`g\mapsto k(g)\pi(g)x`$ is Bochner integrable on $`G`$. The map $`T_k\colon x\mapsto\int_Gk(g)\pi(g)x\,d\mu(g)`$ is a bounded complex-linear operator on $`X`$, and $`k\mapsto T_k`$ is complex linear from $`D`$ to $`\mathcal L_{\mathbb C}(X,X)`$.

*Proof.* By [negation preserves gaps](grh_has_gap_neg.md) with $`h=500|n|^3+A`$, the parameter $`-l`$ has a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$. Since $`n\neq\emptyset`$ and $`D`$ is the module generated by the coefficient of $`-l`$, [integrability of norm-weighted elements of the module](grh_gap_integrable_norm_pow_smul.md), applied to $`-l`$, $`k`$ and $`C=A`$, shows that $`g\mapsto k(g)\|g\|^A`$ is $`\mu`$-integrable. The function $`g\mapsto k(g)\pi(g)x`$ is continuous, and

```math
\|k(g)\pi(g)x\|\le c\,|k(g)|\,\|g\|^A\,\|x\|.
```

So it is Bochner integrable by (BM). The integrand is complex linear in $`x`$, and the integral is linear on integrable functions (item 2 of the library result), so $`T_k`$ is complex linear. By the norm inequality, $`\|T_kx\|\le\bigl(c\int_G|k(g)|\,\|g\|^A\,d\mu\bigr)\|x\|`$, so $`T_k`$ is bounded; $`X`$ is complete, so $`T_kx\in X`$. For $`k_1,k_2\in D`$, $`a\in\mathbb C`$ and $`x\in X`$, we have $`(k_1+ak_2)(g)\pi(g)x=k_1(g)\pi(g)x+a\,k_2(g)\pi(g)x`$, with both terms integrable. Linearity of the integral gives $`T_{k_1+ak_2}x=T_{k_1}x+aT_{k_2}x`$. $`\square`$

Define the complex linear map $`\mathcal P\colon D\to\mathcal L_{\mathbb C}(X,X)`$ by $`\mathcal P(k)=\deg_\lambda T_k`$, where $`\deg_\lambda\in\mathbb R`$ is the [formal degree](../definitions/grh_formal_degree.md), viewed as a complex scalar.

**Claim 2 ($`\mathcal P(\psi_{-\lambda})=\pi(e_\lambda)`$).** *Proof.* The parameter $`l`$ has gap $`500|n|^3+A`$, so [the coefficient of the negated parameter is the conjugate](grh_ds_coeff_neg.md) gives $`\psi_{-\lambda}(g)=\overline{\psi_\lambda(g)}`$ for every $`g\in G`$. Here $`\psi_{\pm\lambda}`$ is the [coefficient](../definitions/grh_ds_coeff.md) of $`\pm l`$. The [generator](../definitions/grh_ds_generator.md) $`\psi_{-\lambda}\in D`$ is its [smooth restriction](../definitions/grh_ds_coeff_smooth.md), with the same values on $`G`$. By the definition of the [discrete-series kernel](../definitions/grh_ds_kernel.md), $`e_\lambda(g)=\deg_\lambda\overline{\psi_\lambda(g)}=\deg_\lambda\psi_{-\lambda}(g)`$. So for every $`x\in X`$, by Claim 1 and linearity of the integral,

```math
\int_Ge_\lambda(g)\pi(g)x\,d\mu(g)=\deg_\lambda\int_G\psi_{-\lambda}(g)\pi(g)x\,d\mu(g)=\deg_\lambda T_{\psi_{-\lambda}}x .
```

Thus $`x\mapsto\int_Ge_\lambda(g)\pi(g)x\,dg`$ is the bounded operator $`\deg_\lambda T_{\psi_{-\lambda}}`$. By the convention in the statement, $`\pi(e_\lambda)`$ is this operator, so $`\pi(e_\lambda)=\mathcal P(\psi_{-\lambda})`$. $`\square`$

For the rest of the proof, fix $`Y\in\mathfrak u(J)`$, $`f\in D`$ and $`v\in M`$. Note that $`dR(Y)f\in D`$ (the module is stable under $`dR`$, see the [action](../definitions/grh_ds_action.md)), and for $`g\in G`$ set

```math
F(g)=f(g)\,\pi(g)\iota(v),\qquad
\Phi(g)=\bigl(dR(Y)f\bigr)(g)\,\pi(g)\iota(v)+f(g)\,\pi(g)\iota(\rho(Y)v).
```

By Claim 1 (applied to $`f`$ and to $`dR(Y)f`$), $`F`$ and $`\Phi`$ are Bochner integrable. They are continuous, and

```math
\int_G\Phi\,d\mu=T_{dR(Y)f}\,\iota(v)+T_f\,\iota(\rho(Y)v). \qquad\text{(1)}
```

The curve $`t\mapsto\exp(tY)`$, with $`\exp`$ [↗](../definitions/grh_exp_u_2.md), is continuous from $`\mathbb R`$ to $`G`$. Moreover, $`\exp((t+s)Y)=\exp(tY)\exp(sY)`$, because $`tY`$ and $`sY`$ commute and the exponential of a sum of commuting matrices is the product of the exponentials. The group law of $`G`$ is matrix multiplication.

**Claim 3 (derivative along right translates).** For every $`g\in G`$, the curve $`t\mapsto F(g\exp(tY))`$ from $`\mathbb R`$ to $`X`$ is differentiable at every $`t_0\in\mathbb R`$, with derivative $`\Phi(g\exp(t_0Y))`$.

*Proof.* Put $`h=g\exp(t_0Y)\in G`$. For $`s\in\mathbb R`$ we have $`g\exp((t_0+s)Y)=h\exp(sY)`$. Since $`\pi`$ is a monoid homomorphism,

```math
F(g\exp((t_0+s)Y))=a(s)\,b(s),\qquad a(s)=f(h\exp(sY)),\quad b(s)=\pi(h)\bigl(\pi(\exp(sY))\iota(v)\bigr).
```

The scalar function $`a(s)=\tilde f(h\exp(sY))`$ is differentiable, as the composite of the smooth function $`\tilde f`$ with the smooth curve $`s\mapsto h\exp(sY)`$ in $`\mathbb C^{n\times n}`$. By the definition of the right-derivative action $`dR`$ on $`\mathfrak u(J)`$ ([action](../definitions/grh_ds_action.md)), $`a'(0)=(dR(Y)f)(h)`$. By hypothesis, $`s\mapsto\pi(\exp(sY))\iota(v)`$ has derivative $`\iota(\rho(Y)v)`$ at $`s=0`$. Since $`\pi(h)`$ is a bounded linear operator, $`b`$ is differentiable at $`0`$ with $`b'(0)=\pi(h)\iota(\rho(Y)v)`$. Also $`b(0)=\pi(h)\pi(1)\iota(v)=\pi(h)\iota(v)`$ and $`a(0)=f(h)`$. The product rule for a scalar function times a vector-valued function gives the derivative at $`s=0`$:

```math
a'(0)b(0)+a(0)b'(0)=(dR(Y)f)(h)\pi(h)\iota(v)+f(h)\pi(h)\iota(\rho(Y)v)=\Phi(h).
```

This is the derivative of $`t\mapsto F(g\exp(tY))`$ at $`t_0`$. $`\square`$

**Claim 4 (interchange of integrals).** Let $`\Psi\colon[0,1]\times G\to[0,\infty]`$ be Borel measurable. Then $`t\mapsto\int_G\Psi(t,g)\,d\mu(g)`$ and $`g\mapsto\int_0^1\Psi(t,g)\,dt`$ are measurable, and

```math
\int_0^1\int_G\Psi(t,g)\,d\mu(g)\,dt=\int_G\int_0^1\Psi(t,g)\,dt\,d\mu(g).
```

*Proof.* We first show that $`\mu`$ is a countable sum of finite measures. By [its definition](../definitions/grh_haar_u.md), $`\mu=(C_J)_*\nu_0`$, where $`\mathrm{Leb}`$ is product Lebesgue measure on the real matrix entries and $`\nu_0`$ is the restriction of $`w_J\,d\mathrm{Leb}`$ to the open set $`\Omega_J=\{y:\det B_J(y)\neq0\}`$. The density $`w_J`$ is a real number at every point (on $`\Omega_J`$ it is a maximum of two real numbers), and it is Borel, being continuous on $`\Omega_J`$. For $`m\ge1`$, let $`E_m=\{y\in\Omega_J:\ m-1\le\max(|y|,w_J(y))< m\}`$. These are disjoint Borel sets covering $`\Omega_J`$, and $`\nu_0(E_m)\le m\,\mathrm{Leb}(\{|y|< m\})<\infty`$. Put $`\mu_m=(C_J)_*(\nu_0|_{E_m})`$, a finite measure on $`G`$. For Borel $`S\subseteq G`$, countable additivity of $`\nu_0`$ gives $`\mu(S)=\nu_0(C_J^{-1}S)=\sum_m\nu_0(C_J^{-1}S\cap E_m)=\sum_m\mu_m(S)`$. Hence $`\int_G\chi\,d\mu=\sum_m\int_G\chi\,d\mu_m`$ for every Borel $`\chi\ge0`$. This holds for indicators by the identity just shown, for simple functions by linearity, and in general by monotone convergence, since suprema of increasing sequences commute with sums of nonnegative terms.

Both $`[0,1]`$ and $`G`$ are second countable, so the Borel $`\sigma`$-algebra of $`[0,1]\times G`$ is the product of the Borel $`\sigma`$-algebras. Apply the [Tonelli theorem](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md) to Lebesgue measure on $`[0,1]`$ and the finite measure $`\mu_m`$. It shows that $`g\mapsto\int_0^1\Psi(t,g)\,dt`$ and $`t\mapsto\int_G\Psi(t,g)\,d\mu_m(g)`$ are measurable, and that $`\int_0^1\int_G\Psi\,d\mu_m\,dt=\int_G\int_0^1\Psi\,dt\,d\mu_m`$. Summing over $`m`$, the function $`t\mapsto\int_G\Psi(t,\cdot)\,d\mu=\sum_m\int_G\Psi(t,\cdot)\,d\mu_m`$ is measurable. By monotone convergence, $`\int_0^1\sum_m=\sum_m\int_0^1`$, so

```math
\int_0^1\int_G\Psi\,d\mu\,dt=\sum_m\int_G\int_0^1\Psi\,dt\,d\mu_m=\int_G\int_0^1\Psi\,dt\,d\mu .
```

$`\square`$

**Claim 5 ($`\int_G\Phi\,d\mu=0`$).** *Proof.* Let $`\varphi\colon X\to\mathbb C`$ be a continuous complex-linear functional, and put $`H(t,g)=\varphi\bigl(\Phi(g\exp(tY))\bigr)`$ on $`[0,1]\times G`$. Since $`(t,g)\mapsto g\exp(tY)`$ and $`\Phi`$ are continuous, $`H`$ is continuous, hence Borel. Write $`N=\int_G\|\Phi\|\,d\mu<\infty`$.

(a) *Integration over $`G`$ first.* Fix $`t`$ and put $`b=\exp(tY)\in G`$. By (RI), $`\int_G|H(t,g)|\,d\mu(g)\le\|\varphi\|\int_G\|\Phi(gb)\|\,d\mu(g)=\|\varphi\|N`$. By (RI) for the integrable function $`\Phi`$ and by [bounded operators commute with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md),

```math
\int_GH(t,g)\,d\mu(g)=\int_G\varphi(\Phi(g))\,d\mu(g)=\varphi\Bigl(\int_G\Phi\,d\mu\Bigr).
```

(b) *Integration over $`t`$ first.* Fix $`g`$. By Claim 3 and the continuity of $`\varphi`$, the function $`u(t)=\varphi(F(g\exp(tY)))`$ is differentiable on $`\mathbb R`$ with derivative $`u'(t)=H(t,g)`$, which is continuous in $`t`$. The fundamental theorem of calculus gives $`\int_0^1H(t,g)\,dt=u(1)-u(0)=\varphi(F(g\exp Y))-\varphi(F(g))`$.

(c) *Interchange.* By Claim 4 for $`\Psi=|H|`$ and by (a), $`\int_G\int_0^1|H|\,dt\,d\mu=\int_0^1\int_G|H|\,d\mu\,dt\le\|\varphi\|N<\infty`$. Write $`H=H_1-H_2+\mathrm i(H_3-H_4)`$, where $`H_1,H_2`$ are the positive and negative parts of $`\mathrm{Re}H`$, and $`H_3,H_4`$ those of $`\mathrm{Im}H`$. Each $`H_j`$ is continuous with $`0\le H_j\le|H|`$. By Claim 4, $`I_j:=\int_0^1\int_GH_j\,d\mu\,dt=\int_G\int_0^1H_j\,dt\,d\mu`$, and $`I_j\le\|\varphi\|N`$. For each $`t`$, the integrals $`\int_GH_j(t,\cdot)\,d\mu`$ are finite by (a), and $`\int_GH(t,\cdot)\,d\mu`$ is the corresponding combination of them. The functions $`t\mapsto\int_GH_j(t,\cdot)\,d\mu`$ are measurable, nonnegative and of finite integral $`I_j`$, hence integrable. So $`\int_0^1\int_GH\,d\mu\,dt=I_1-I_2+\mathrm i(I_3-I_4)`$. In the same way, for each $`g`$ the integrals $`\int_0^1H_j(t,g)\,dt`$ are finite, since $`H_j(\cdot,g)`$ is continuous on $`[0,1]`$. The functions $`g\mapsto\int_0^1H_j(t,g)\,dt`$ are measurable, nonnegative and of finite integral $`I_j`$. So $`\int_G\int_0^1H\,dt\,d\mu=I_1-I_2+\mathrm i(I_3-I_4)`$ as well. Hence

```math
\int_0^1\int_GH\,d\mu\,dt=\int_G\int_0^1H\,dt\,d\mu .
```

(d) *Conclusion.* By (a), the left side is $`\varphi(\int_G\Phi\,d\mu)`$. By (b), the right side is $`\int_G\bigl(\varphi(F(g\exp Y))-\varphi(F(g))\bigr)\,d\mu(g)`$. Here $`\varphi\circ F`$ is integrable by the library result, since $`F`$ is Bochner integrable. By (RI) with $`b=\exp Y`$, the function $`g\mapsto\varphi(F(g\exp Y))`$ is integrable with the same integral as $`\varphi\circ F`$. So the right side is $`0`$, and $`\varphi(z)=0`$ for $`z=\int_G\Phi\,d\mu`$ and every $`\varphi\in X^*`$.

The form $`B`$ is a bounded conjugate-linear map $`X\to\mathcal L_{\mathbb C}(X,\mathbb C)`$, so $`\varphi=B(z,\cdot)`$ is a continuous complex-linear functional. Hence $`B(z,z)=0`$, and in particular $`\mathrm{Re}B(z,z)=0`$. Positive definiteness ($`\mathrm{Re}B(x,x)>0`$ for $`x\neq0`$) forces $`z=0`$. $`\square`$

By (1) and Claim 5, for every $`Y\in\mathfrak u(J)`$, $`f\in D`$ and $`v\in M`$,

```math
T_f\,\iota(\rho(Y)v)=-\,T_{dR(Y)f}\,\iota(v),\qquad\text{hence}\qquad \mathcal P(f)\bigl(\iota(\rho(Y)v)\bigr)=-\,\mathcal P\bigl(dR(Y)f\bigr)(\iota(v)), \qquad\text{(2)}
```

after multiplying by $`\deg_\lambda`$.

**Claim 6 (extension to all complex matrices).** Identity (2) holds for every $`X_0\in\mathbb C^{n\times n}`$ in place of $`Y`$.

*Proof.* For a complex matrix $`Z`$, put $`u(Z)=\tfrac12(Z-JZ^*J)`$. Then $`u(Z)^*J+Ju(Z)=\tfrac12(Z^*J-JZ)+\tfrac12(JZ-Z^*J)=0`$, using $`J^2=1`$, so $`u(Z)\in\mathfrak u(J)`$. Let $`Y_1=u(X_0)`$ and $`Y_2=u(-\mathrm iX_0)`$. Since $`(-\mathrm iX_0)^*=\mathrm iX_0^*`$, we get $`\mathrm iY_2=\tfrac12(X_0+JX_0^*J)`$, and therefore $`Y_1+\mathrm iY_2=X_0`$. The module structure $`\rho`$ of $`\mathfrak{gl}_n(\mathbb C)`$ on $`M`$ and the action $`dR`$ on $`D`$ ([action](../definitions/grh_ds_action.md)) are complex linear in the matrix. So $`\rho(X_0)=\rho(Y_1)+\mathrm i\rho(Y_2)`$ and $`dR(X_0)=dR(Y_1)+\mathrm i\,dR(Y_2)`$. Using the complex linearity of $`\iota`$, of the operator $`\mathcal P(f)`$ and of $`\mathcal P`$ (Claim 1), together with (2) for $`Y_1`$ and $`Y_2`$, we get

```math
\begin{aligned}
\mathcal P(f)\bigl(\iota(\rho(X_0)v)\bigr)
&=\mathcal P(f)\bigl(\iota(\rho(Y_1)v)\bigr)+\mathrm i\,\mathcal P(f)\bigl(\iota(\rho(Y_2)v)\bigr)\\
&=-\mathcal P\bigl(dR(Y_1)f\bigr)(\iota(v))-\mathrm i\,\mathcal P\bigl(dR(Y_2)f\bigr)(\iota(v))\\
&=-\mathcal P\bigl(dR(Y_1)f+\mathrm i\,dR(Y_2)f\bigr)(\iota(v))=-\mathcal P\bigl(dR(X_0)f\bigr)(\iota(v)).
\end{aligned}
```

$`\square`$

The complex linear map $`\mathcal P`$ satisfies $`\mathcal P(\psi_{-\lambda})=\pi(e_\lambda)`$ by Claim 2, and the integration-by-parts identity for every complex $`n\times n`$ matrix by Claim 6. This proves the statement.

## Formalization

```lean
lemma exists_integration_by_parts : ∃ P : _ →ₗ[ℂ] _, integratedRep π l.dsKernel = P dsGenerator ∧
    ∀ Y f v, P f (ι (ρ Y v)) = -P ((-l).dsAction Y f) (ι v) :=
```
