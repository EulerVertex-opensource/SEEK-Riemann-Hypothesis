---
type: lemma
title: "Mixed-law maps on the projected transformed vectors at real points"
status: draft
source:
  kind: note
depends_on: [grh_space_omega_u3f1, grh_integrated_integrated, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_fubini_tonelli, lib_tonelli_nonnegative, lib_complex_gaussian_integral_accretive, lib_lebesgue_linear_change_of_variables]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_g, grh_frame_at, grh_is_ortho_integral, grh_space_omega, grh_proj_real, grh_u1d4ae, grh_space_u3f1, grh_adelic_heis, grh_real_vec_2, grh_integrated, grh_vac_vector, grh_fock_space, grh_adelic_sum, grh_heis_rep, grh_real_measure, grh_vacuum_fn, grh_std_form_2, grh_std_add_char, grh_g_mat]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.omega_projReal_of_isMixedLaw"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "364-389"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) with adelic frames $`\tilde\ell,\tilde k,\tilde\iota`$. Let $`T\colon\mathbb A_E^p\to\mathcal L(\mathcal S(V),\mathcal S(V_0))`$ be a family of bounded complex-linear maps between the [adelic Banach spaces](../definitions/grh_u1d4ae.md) that obeys the law of a mixed model: for all $`x\in\mathbb A_E^p`$, all adelic vectors $`y`$ of $`V`$ and all $`f\in\mathcal S(V)`$,

```math
T(x)\bigl(\varrho_V(y)f\bigr)=\beta_1(2x+a,\,b)\;\varrho_{V_0}(w)\bigl(T(x+a)f\bigr),
```

where $`a,b\in\mathbb A_E^p`$ and the adelic vector $`w`$ of $`V_0`$ are the coordinates of $`y`$ with respect to the adelic frames of $`D`$, so that $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$, the operators $`\varrho_V(y)`$ and $`\varrho_{V_0}(w)`$ are the [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\beta_1`$ is the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,1}`$ on $`\mathbb A_E^p`$ with all signs $`1`$. Let $`g\in G(E,s)`$ (the [adelic unitary group](../definitions/grh_g.md)) and $`t\in\mathrm{GL}_p(\mathbb A_E)`$ be such that the [adelic frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(g,t)`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md).

Then for every $`a\in\mathbb C^{V_E^\infty\times p}`$ and every $`f\in\mathcal S(V)`$,

```math
T\bigl((t^{-1})^*\lambda_\infty(a)\bigr)\Bigl(\omega_V(g)\bigl(P^\infty_Vf\bigr)\Bigr)=\exp\!\Bigl(-\sum_{q\in V_E^\infty\times p}|a_q|^2\Bigr)\,P^\infty_{V_0}\Bigl(T(0)\bigl(\omega_V(g)(P^\infty_Vf)\bigr)\Bigr),
```

where $`\lambda_\infty\colon\mathbb C^{V_E^\infty\times p}\to\mathbb A_E^p`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md), $`(t^{-1})^*`$ is the conjugate transpose of the inverse of $`t`$, $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md), and $`P^\infty_V`$, $`P^\infty_{V_0}`$ are the [real vacuum projections](../definitions/grh_proj_real.md) of $`V`$ and $`V_0`$.

## Proof

**Notation.** For a finite index set $`Q`$ write $`|y|^2=\sum_{q\in Q}|y_q|^2`$ and $`v^*u=\sum_{q\in Q}\overline{v_q}u_q`$ for $`u,v\in\mathbb C^Q`$. Let $`\mu_Q=\pi^{-|Q|}\lambda_{\mathbb C^Q}`$ be the [normalized Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^Q`$, and put $`\gamma(y)=\exp(-\tfrac12|y|^2)`$. Set $`Q_V=V_E^\infty\times n`$, $`Q_p=V_E^\infty\times p`$, $`Q_0=V_E^\infty\times n_0`$, and $`N=|Q_p|`$. For each index set we use the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty`$. Its $`i`$th coordinate is $`((\xi_wy_{w,i})_w,0)`$ with $`\xi_w=(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}`$. These are also the coordinates of the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) $`\Sigma_s(y,0)`$, for every sign function $`s`$, since the finite component is $`\alpha\cdot0=0`$. So $`\Sigma_s(y,0)=\lambda_\infty(y)`$. By the definitions of the [real vacuum projection](../definitions/grh_proj_real.md), the [integrated action](../definitions/grh_integrated.md) and the [Gaussian vacuum vector](../definitions/grh_vac_vector.md), we get

```math
P^\infty_Vh=\int_{\mathbb C^{Q_V}}\gamma(y)\,\varrho_V(\lambda_\infty(y))h\,d\mu_{Q_V}(y),\qquad P^\infty_{V_0}c=\int_{\mathbb C^{Q_0}}\gamma(y)\,\varrho_{V_0}(\lambda_\infty(y))c\,d\mu_{Q_0}(y).
```

Fix $`a`$ and $`f`$ as in the statement. Put $`h=\omega_V(g)f\in\mathcal S(V)`$, and for $`z\in\mathbb C^{Q_p}`$ put

```math
N_z=T\bigl((t^{-1})^*\lambda_\infty(z)\bigr)h\in\mathcal S(V_0).
```

Write $`P=P^\infty_V`$ and $`P_0=P^\infty_{V_0}`$.

**Claim 1 (integrands of the real vacuum projections).** For every $`h'\in\mathcal S(V)`$ the map $`y\mapsto\gamma(y)\varrho_V(\lambda_\infty(y))h'`$ is continuous and Bochner integrable on $`(\mathbb C^{Q_V},\mu_{Q_V})`$. For every bounded complex-linear map $`L`$ from $`\mathcal S(V)`$ to a complex Banach space,

```math
L(Ph')=\int\gamma(y)\,L\bigl(\varrho_V(\lambda_\infty(y))h'\bigr)\,d\mu_{Q_V}(y).
```

The same holds for $`V_0`$ and $`P_0`$.

*Proof.* The map $`\lambda_\infty`$ is real-linear from a finite-dimensional space into $`\mathbb A_E^n`$ with its product topology. It is continuous, because its infinite components are $`\xi_wy_{w,i}`$ and its finite components are $`0`$. The map $`(y,h')\mapsto\varrho_V(y)h'`$ is jointly continuous, and $`\|\varrho_V(y)h'\|=\|h'\|`$ (both by the definition of the [Heisenberg representation](../definitions/grh_heis_rep.md)). So the integrand is continuous with norm $`\gamma(y)\|h'\|`$. Moreover $`\int\gamma\,d\mu_{Q_V}=2^{|Q_V|}<\infty`$ by the [Gaussian integral](../library/folland_harmonic_phase_space/assets/lib_complex_gaussian_integral_accretive.md) with $`A=\tfrac12I`$ and $`b=c=0`$. A continuous function on the second countable space $`\mathbb C^{Q_V}`$ is strongly measurable, and with an integrable norm it is Bochner integrable, by the [basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) (parts 1 and 2). The displayed formula follows because [bounded operators commute with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md). $`\square`$

**Claim 2 (point evaluations).** For $`z\in\mathbb A_E^{n_0}`$, the map $`\mathrm{ev}_z(c)=c(z)`$ is a continuous linear functional on $`\mathcal S(V_0)`$ with $`|c(z)|\le\|c\|`$. Two elements of $`\mathcal S(V_0)`$ that agree at every point are equal.

*Proof.* By the [definition](../definitions/grh_u1d4ae.md) of $`\mathcal S(V_0)`$, $`c(z)=\int c(y)\beta_{s_0}(y,z)\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y)`$. Here $`|\beta_{s_0}|=1`$, and $`|\varphi^\circ_{\mathbb A}|\le1`$, because the [adelic vacuum function](../definitions/grh_vacuum_fn.md) is a real exponential with nonpositive exponent times either a value of $`\psi_f`$, of modulus $`1`$, or $`0`$. Hence $`|c(z)|\le\int|c|\,d\mu_{\mathbb A}=\|c\|`$, and linearity is clear. Elements of $`\mathcal S(V_0)`$ are functions with pointwise operations, which gives the last assertion. $`\square`$

**Claim 3 (coordinates in the frame).** Let $`J_s=J_{s,\mathbb A}`$ and $`J_{s_0}=J_{s_0,\mathbb A}`$ be the [standard forms](../definitions/grh_std_form_2.md). Let $`u,b\in\mathbb A_E^p`$ and $`w\in\mathbb A_E^{n_0}`$, and set $`Y=\tilde\ell u+\tilde\iota w+\tilde kb`$. Then

```math
\tilde k^*J_sY=u,\qquad\tilde\ell^*J_sY=b,\qquad J_{s_0}\tilde\iota^*J_sY=w .
```

So $`(u,b,w)`$ is the coordinate triple of $`Y`$ with respect to the adelic frames of $`D`$, and the mixed law applies to $`Y`$ with these coordinates.

*Proof.* Recall $`\tilde\ell=x^{-1}l_{\mathbb A}`$, $`\tilde k=x^{-1}k_{\mathbb A}`$, $`\tilde\iota=x^{-1}i_{\mathbb A}x_0`$, where $`x^*J_{\mathbb A}x=J_s`$ and $`x_0^*(J_0)_{\mathbb A}x_0=J_{s_0}`$. Entrywise embedding commutes with products and with conjugate transposition. Moreover $`J_s`$ is diagonal with entries $`\pm1`$, hence self-adjoint. So $`J_{\mathbb A}=(x^{-1})^*J_sx^{-1}`$ is self-adjoint, and $`J^*=J`$ by injectivity of the embedding. For matrices $`M,M'`$ over $`E`$ we get $`(x^{-1}M_{\mathbb A})^*J_s(x^{-1}M'_{\mathbb A})=(M^*JM')_{\mathbb A}`$. The [splitting](../definitions/grh_splitting.md) relations, together with their conjugate transposes (using $`J^*=J`$), then give the following:
- $`\tilde k^*J_s\tilde\ell=(k^*Jl)_{\mathbb A}=((l^*Jk)^*)_{\mathbb A}=I`$, $`\tilde k^*J_s\tilde k=0`$, $`\tilde k^*J_s\tilde\iota=((i^*Jk)^*)_{\mathbb A}x_0=0`$;
- $`\tilde\ell^*J_s\tilde k=I`$, $`\tilde\ell^*J_s\tilde\ell=0`$, $`\tilde\ell^*J_s\tilde\iota=((i^*Jl)^*)_{\mathbb A}x_0=0`$;
- $`\tilde\iota^*J_s\tilde\iota=x_0^*(J_0)_{\mathbb A}x_0=J_{s_0}`$, $`\tilde\iota^*J_s\tilde k=\tilde\iota^*J_s\tilde\ell=0`$.

Applying these to $`Y`$ and using $`J_{s_0}^2=I`$ gives the three identities. $`\square`$

**Claim 4 (the archimedean frame matrix).** Let $`F=\mathrm{fr}_D(g,t)`$, with column index set $`K=(p\sqcup p)\sqcup n_0`$. Let $`R\colon\mathbb C^{V_E^\infty\times K}\to\mathbb C^{Q_V}`$ be the complex matrix $`R_{(w,i),(w',k)}=\delta_{ww'}F_{ik,w}`$, where $`F_{ik,w}`$ is the component of $`F_{ik}`$ at $`w`$. Then:
1. $`\lambda_\infty(Ry')=F\lambda_\infty(y')`$ for all $`y'`$;
2. $`R`$ is unitary, so $`|Ry'|=|y'|`$ and $`\gamma(Ry')=\gamma(y')`$. For every $`\mu_{Q_V}`$-integrable $`\phi`$, the function $`\phi\circ R`$ is $`\mu_{V_E^\infty\times K}`$-integrable and $`\int\phi\,d\mu_{Q_V}=\int\phi\circ R\,d\mu_{V_E^\infty\times K}`$;
3. writing $`y'=(y_1,y_2,y_3)`$ with $`y_1,y_2\in\mathbb C^{Q_p}`$ and $`y_3\in\mathbb C^{Q_0}`$,

```math
g\,\lambda_\infty(Ry')=\tilde\ell\,(t^{-1})^*\lambda_\infty(y_1)+\tilde k\,t\,\lambda_\infty(y_2)+\tilde\iota\,\lambda_\infty(y_3).
```

*Proof.* (1) At an infinite place $`w`$, the $`i`$th coordinate of $`F\lambda_\infty(y')`$ is $`\sum_kF_{ik,w}\xi_wy'_{w,k}=\xi_w(Ry')_{w,i}`$. Its finite component is $`\sum_kF_{ik,f}\cdot0=0`$.

(2) $`(R^*R)_{(w,k),(w',k')}=\delta_{ww'}(F_w^*F_w)_{kk'}=\delta_{ww'}\delta_{kk'}`$, because $`F`$ is [orthonormal at infinity](../definitions/grh_is_ortho_integral.md). Since $`|n|=|n_0|+2|p|=|K|`$, the matrix $`R`$ is square, hence unitary. As a real-linear map of $`\mathbb R^{2|Q_V|}`$ it preserves the Euclidean norm $`|\cdot|`$, so it is orthogonal and $`|\det R|=1`$. The normalizing constants agree because $`|V_E^\infty\times K|=|Q_V|`$. The integral identity is the [linear change of variables](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md) (part 2).

(3) The [adelic frame](../definitions/grh_frame_at.md) is $`F=\mathrm{mat}(g^{-1})[\tilde\ell(t^{-1})^*\mid\tilde kt\mid\tilde\iota]`$. The [matrix](../definitions/grh_g_mat.md) of $`g^{-1}`$ is the inverse of that of $`g`$, so $`gF=[\tilde\ell(t^{-1})^*\mid\tilde kt\mid\tilde\iota]`$. Now apply (1); the three blocks of $`\lambda_\infty(y')`$ are $`\lambda_\infty(y_1),\lambda_\infty(y_2),\lambda_\infty(y_3)`$. $`\square`$

**Claim 5 (the bicharacter in real coordinates).** For $`u,v\in\mathbb C^{Q_p}`$,

```math
\beta_1\bigl((t^{-1})^*\lambda_\infty(u),\,t\lambda_\infty(v)\bigr)=\exp\bigl(\tfrac12(v^*u-u^*v)\bigr)=:b(u,v),
```

and $`|b(u,v)|=1`$.

*Proof.* Since $`J_{1,\mathbb A}=I`$, the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) gives $`\beta_1(X,Y)=\psi_E(\iota(j/2)Y^*X)`$. For $`X=(t^{-1})^*X'`$ and $`Y=tY'`$ we have $`Y^*X=Y'^*t^*(t^{-1})^*X'=Y'^*(t^{-1}t)^*X'=Y'^*X'`$. So the left side equals $`\beta_1(\lambda_\infty(u),\lambda_\infty(v))=\beta_1(\Sigma_{\mathbf 1}(u,0),\Sigma_{\mathbf 1}(v,0))`$. By the defining compatibility of the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) (index set $`p`$, all signs $`1`$), this is $`\beta_{\mathbb R}(u,v)\beta_f(0,0)`$. Here $`\beta_f(0,0)=\psi_f(0)=1`$ and $`\beta_{\mathbb R}(u,v)=\exp(\frac12\sum_q(\overline{v_q}u_q-\overline{u_q}v_q))`$. The exponent is purely imaginary. $`\square`$

**Claim 6 (iterated integration).** Let $`(X,\mu)`$ and $`(Y,\nu)`$ be $`\sigma`$-finite measure spaces, and let $`\Phi\colon X\times Y\to\mathbb C`$ be measurable for the product $`\sigma`$-algebra and $`\mu\otimes\nu`$-integrable. Suppose $`\Phi(x,\cdot)`$ is $`\nu`$-integrable for every $`x`$. Then $`\Psi(x)=\int\Phi(x,y)\,d\nu(y)`$ is measurable and $`\mu`$-integrable, and $`\int\Psi\,d\mu=\int\Phi\,d(\mu\otimes\nu)`$.

*Proof.* Write $`\Phi=\sum_{k=0}^3i^k\Phi_k`$, where $`\Phi_0,\Phi_2`$ are the positive and negative parts of $`\mathrm{Re}\Phi`$ and $`\Phi_1,\Phi_3`$ those of $`\mathrm{Im}\Phi`$. Each $`\Phi_k`$ is measurable with $`0\le\Phi_k\le|\Phi|`$. By [Tonelli](../library/folland_real_analysis/assets/lib_tonelli_nonnegative.md), each $`x\mapsto\int\Phi_k(x,y)\,d\nu(y)`$ is measurable with values in $`[0,\infty]`$. These values are finite for every $`x`$, since they are at most $`\int|\Phi(x,\cdot)|\,d\nu<\infty`$. Hence $`\Psi=\sum_ki^k\int\Phi_k(\cdot,y)\,d\nu(y)`$ is measurable. By [Fubini](../library/folland_real_analysis/assets/lib_fubini_tonelli.md), the function $`x\mapsto\int\Phi(x,y)\,d\nu(y)`$, which is $`\Psi`$ everywhere, is integrable with integral $`\int\Phi\,d(\mu\otimes\nu)`$. $`\square`$

**Claim 7 (the main formula).** Let $`\Lambda`$ be a continuous linear functional on $`\mathcal S(V_0)`$ and let $`x\in\mathbb C^{Q_p}`$. Then $`c\mapsto e^{-|c|^2}\Lambda(P_0N_c)`$ is $`\mu_{Q_p}`$-integrable, and

```math
\Lambda\Bigl(T\bigl((t^{-1})^*\lambda_\infty(x)\bigr)\bigl(\omega_V(g)(Pf)\bigr)\Bigr)=2^Ne^{-|x|^2}\int_{\mathbb C^{Q_p}}e^{-|c|^2}\,\Lambda(P_0N_c)\,d\mu_{Q_p}(c).
```

*Proof.* (a) Put $`\tilde x=(t^{-1})^*\lambda_\infty(x)`$. The map $`L=\Lambda\circ T(\tilde x)\circ\omega_V(g)`$ is a bounded linear functional on $`\mathcal S(V)`$. By Claim 1, the left side equals $`\int\Phi_0\,d\mu_{Q_V}`$ with $`\Phi_0(y)=\gamma(y)L(\varrho_V(\lambda_\infty(y))f)`$, a continuous integrable function. By the [intertwining property](grh_space_omega_u3f1.md), $`\omega_V(g)\varrho_V(\lambda_\infty(y))f=\varrho_V(g\lambda_\infty(y))h`$. Hence $`\Phi_0(y)=\gamma(y)\Lambda(T(\tilde x)\varrho_V(g\lambda_\infty(y))h)`$. By Claim 4(2), the left side equals $`\int G\,d\mu_{V_E^\infty\times K}`$ with $`G=\Phi_0\circ R`$, which is continuous and integrable.

(b) Fix $`y'=(y_1,y_2,y_3)`$. By Claim 4(2),(3), $`G(y')=\gamma(y_1)\gamma(y_2)\gamma(y_3)\Lambda(T(\tilde x)\varrho_V(Y)h)`$, where $`Y=\tilde\ell u+\tilde\iota w+\tilde k b_{\mathrm{ad}}`$ with $`u=(t^{-1})^*\lambda_\infty(y_1)`$, $`b_{\mathrm{ad}}=t\lambda_\infty(y_2)`$ and $`w=\lambda_\infty(y_3)`$. By Claim 3 these are the coordinates of $`Y`$, so the mixed law gives

```math
T(\tilde x)\varrho_V(Y)h=\beta_1(2\tilde x+u,\,b_{\mathrm{ad}})\;\varrho_{V_0}(\lambda_\infty(y_3))\,T(\tilde x+u)h .
```

Since $`\lambda_\infty`$ is additive and matrix multiplication is linear, $`\tilde x+u=(t^{-1})^*\lambda_\infty(x+y_1)`$ and $`2\tilde x+u=(t^{-1})^*\lambda_\infty(2x+y_1)`$. Thus $`T(\tilde x+u)h=N_{x+y_1}`$, and by Claim 5 the scalar is $`b(2x+y_1,y_2)`$. Therefore

```math
G(y_1,y_2,y_3)=\gamma(y_1)\gamma(y_2)\,b(2x+y_1,y_2)\cdot\gamma(y_3)\,\Lambda\bigl(\varrho_{V_0}(\lambda_\infty(y_3))N_{x+y_1}\bigr).
```

(c) Identify $`\mathbb C^{V_E^\infty\times K}=\mathbb C^{Q_p}\times\mathbb C^{Q_p}\times\mathbb C^{Q_0}`$. On Borel sets, $`\mu_{V_E^\infty\times K}=\mu_{Q_p}\otimes\mu_{Q_p}\otimes\mu_{Q_0}`$, and the Borel $`\sigma`$-algebra is the product $`\sigma`$-algebra ([Lebesgue measure on products](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md), part 1; the normalizing powers of $`\pi`$ multiply). Since $`G`$ is continuous, it is measurable for the product $`\sigma`$-algebra.

(d) Integration in $`y_3`$. Fix $`(y_1,y_2)`$. By Claim 1 for $`V_0`$ applied to $`L=\Lambda`$, the section $`y_3\mapsto G(y_1,y_2,y_3)`$ is integrable, with integral

```math
H(y_1,y_2)=\gamma(y_1)\gamma(y_2)\,b(2x+y_1,y_2)\,\varphi(y_1),\qquad\varphi(y_1)=\Lambda(P_0N_{x+y_1}).
```

By Claim 6, with $`X=\mathbb C^{Q_p}\times\mathbb C^{Q_p}`$ and $`Y=\mathbb C^{Q_0}`$, the function $`H`$ is measurable and integrable, and $`\int H=\int G`$.

(e) Integration in $`y_2`$. Fix $`y_1`$. Then $`|H(y_1,y_2)|=|\gamma(y_1)\varphi(y_1)|\gamma(y_2)`$, so the section in $`y_2`$ is integrable. Set $`u=2x+y_1`$. Then $`\gamma(y_2)b(u,y_2)=\exp(-y_2^*Ay_2+B^*y_2+y_2^*C)`$ with $`A=\frac12I_{Q_p}`$, $`B=-\frac12u`$ and $`C=\frac12u`$, where $`A+A^*=I`$ is positive definite. The [Gaussian integral](../library/folland_harmonic_phase_space/assets/lib_complex_gaussian_integral_accretive.md) gives $`\int\gamma(y_2)b(u,y_2)\,d\mu_{Q_p}(y_2)=(\det A)^{-1}e^{B^*A^{-1}C}=2^Ne^{-|u|^2/2}`$. So the section integral is

```math
K(y_1)=2^N\gamma(y_1)\gamma(2x+y_1)\varphi(y_1).
```

By Claim 6, with $`X=Y=\mathbb C^{Q_p}`$, $`K`$ is measurable and integrable and $`\int K=\int H`$.

(f) Translation. Substitute $`y_1=c-x`$, using translation invariance ([part 2](../library/folland_real_analysis/assets/lib_lebesgue_linear_change_of_variables.md) with $`T=\mathrm{id}`$). Then $`c\mapsto K(c-x)`$ is integrable with the same integral. Moreover $`|c-x|^2+|c+x|^2=2|c|^2+2|x|^2`$, so

```math
K(c-x)=2^N\exp\bigl(-\tfrac12(|c-x|^2+|c+x|^2)\bigr)\Lambda(P_0N_c)=2^Ne^{-|x|^2}e^{-|c|^2}\Lambda(P_0N_c).
```

This proves the integrability assertion. Combining (a) to (f), the left side equals $`\int G=\int H=\int K`$, which is the right side. $`\square`$

**Claim 8 (idempotence).** $`P_0(P_0c)=P_0c`$ for every $`c\in\mathcal S(V_0)`$.

*Proof.* We have $`P_0=I_{V_0}(\varphi^\circ_\varepsilon)`$. By the [composition rule for integrated operators](grh_integrated_integrated.md) with $`v=w=\varphi^\circ_\varepsilon`$, $`P_0(P_0c)=\varphi^\circ_\varepsilon(0)\,P_0c`$. Moreover $`\varphi^\circ_\varepsilon(0)=\exp(0)=1`$. $`\square`$

**Conclusion.** Fix $`z\in\mathbb A_E^{n_0}`$. Claim 7 with $`\Lambda=\mathrm{ev}_z`$ (Claim 2) and $`x=a`$ gives

```math
\Bigl(T\bigl((t^{-1})^*\lambda_\infty(a)\bigr)\bigl(\omega_V(g)(Pf)\bigr)\Bigr)(z)=2^Ne^{-|a|^2}\int e^{-|c|^2}(P_0N_c)(z)\,d\mu_{Q_p}(c).
```

Claim 7 with $`\Lambda=\mathrm{ev}_z\circ P_0`$, which is continuous and linear, and $`x=0`$, where $`(t^{-1})^*\lambda_\infty(0)=0`$, gives, after Claim 8,

```math
\Bigl(P_0\bigl(T(0)(\omega_V(g)(Pf))\bigr)\Bigr)(z)=2^N\int e^{-|c|^2}(P_0P_0N_c)(z)\,d\mu_{Q_p}(c)=2^N\int e^{-|c|^2}(P_0N_c)(z)\,d\mu_{Q_p}(c).
```

Comparing the two, the left side of the statement and $`e^{-|a|^2}P_0(T(0)(\omega_V(g)(Pf)))`$ agree at every $`z\in\mathbb A_E^{n_0}`$. By Claim 2 they are equal in $`\mathcal S(V_0)`$. Since $`|a|^2=\sum_{q\in V_E^\infty\times p}|a_q|^2`$, this is the assertion. $`\blacksquare`$

## Formalization

```lean
lemma IsAdapted.omega_projReal_of_isMixedLaw a f : T (t.1⁻¹ᴴ *ᵥ realVec a) (V.ω g (V.projReal f)) =
    exp (-(star a ⬝ᵥ a)) • V₀.projReal (T 0 (V.ω g (V.projReal f))) :=
```
