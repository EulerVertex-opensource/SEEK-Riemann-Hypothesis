---
type: lemma
title: "Existence of the zero-term operator of a splitting"
status: draft
source:
  kind: note
depends_on: [grh_gap_exists_is_adapted_and_frame_eq, grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_space_omega_u3f1, grh_box_prod_rho, grh_rho_box_prod, grh_box_prod_vac_elem, grh_is_theta_functional_raw_theta, grh_gap_eq_smul, grh_map_eq_integral]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_k_adelic, grh_i_adelic, grh_u1d4ae, grh_quot_mean, grh_raw_theta, grh_heis_rep, grh_space_u3f1, grh_adelic_heis, grh_vacuum_measure, grh_space_omega, grh_g, grh_g_mat, grh_frame_at, grh_hyp_space, grh_hyp_signs, grh_box_prod, grh_vac_elem, grh_space_rat_vectors, grh_is_rat_invariant, grh_is_theta_functional, grh_std_form_2, grh_to_adele_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.exists_zeroTerm"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "535-552"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding at each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$, and write $`A=\mathbb A_E`$. Let $`V`$ and $`V_0`$ be [Hermitian spaces with chosen adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by the finite set $`p`$, with [isotropic frame](../definitions/grh_k_adelic.md) $`\tilde k`$ and [inclusion](../definitions/grh_i_adelic.md) $`\tilde\iota`$ in adelic coordinates. Then there is a continuous complex-linear map $`L\colon\mathcal S(V)\to\mathcal S(V_0)`$ between the [adelic Banach spaces](../definitions/grh_u1d4ae.md) such that for every $`f\in\mathcal S(V)`$ and every $`y\in A^{n_0}`$,

```math
(Lf)(y)=\mathrm{mean}_{A^p/E^p}\bigl(b\mapsto f(\tilde\iota y+\tilde k b)\bigr),
```

the [mean over the compact quotient](../definitions/grh_quot_mean.md) of $`A^p`$ by the rational vectors $`E^p`$. Here $`f(z)`$ denotes evaluation of a model vector at an adelic vector.

## Proof

**Conventions.** Write $`\theta=\theta^{\mathrm{raw}}_V`$ and $`\theta_0=\theta^{\mathrm{raw}}_{V_0}`$ for the [raw theta functionals](../definitions/grh_raw_theta.md), and $`\varrho_V,\varrho_{V_0}`$ for the [Heisenberg operators](../definitions/grh_space_u3f1.md). By the definition of the [Heisenberg representation](../definitions/grh_heis_rep.md), these operators satisfy $`\varrho(u)\varrho(u')=\beta(u,u')\varrho(u+u')`$ and $`\varrho(0)=\mathrm{id}`$, they are isometries of the $`L^1`$ norm, and $`(u,h)\mapsto\varrho(u)h`$ is jointly continuous. As in the formal statement, the evaluation of a model vector at an adelic vector is the theta evaluation. For $`h\in\mathcal S(V)`$, $`z\in A^n`$, $`h_0\in\mathcal S(V_0)`$ and $`y\in A^{n_0}`$ put

```math
\varepsilon_z(h)=\theta(\varrho_V(z)h),\qquad\varepsilon^0_y(h_0)=\theta_0(\varrho_{V_0}(y)h_0),
```

so that $`f(z)=\varepsilon_z(f)`$ and $`(Lf)(y)=\varepsilon^0_y(Lf)`$ in the statement. These are bounded functionals with $`|\varepsilon_z(h)|\le\|\theta\|\,\|h\|`$, because $`\varrho_V(z)`$ is an isometry. The value of an element $`v\in\mathcal S(V)`$ as an integrable function at $`y'`$ is written $`v(y')`$; it occurs only in Step 5. Let $`\beta,\beta_0`$ be the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) of signs $`s,s_0`$, so $`\beta(u,u')=\psi_E(\tfrac j2\,u'^*J_{s,\mathbb A}u)`$ with $`J_{s,\mathbb A}`$ the [standard form](../definitions/grh_std_form_2.md). Let $`Q=A^p/E^p`$ with its Haar probability measure $`dq`$, and let $`b_q\in A^p`$ be the chosen representative of $`q`$. Let $`x_V,x_{V_0}`$ be the frames and $`J,J_0`$ the Gram matrices of $`V,V_0`$, and $`k,l,i`$ the matrices of $`D`$, so that $`\tilde k=x_V^{-1}\iota(k)`$ ([isotropic frame](../definitions/grh_k_adelic.md)) and $`\tilde\iota=x_V^{-1}\iota(i)x_{V_0}`$ ([inclusion](../definitions/grh_i_adelic.md)), where $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md), applied entrywise.

**Claim 1 (orthogonality).** *$`\tilde k^*J_{s,\mathbb A}\tilde k=0`$ and $`\tilde\iota^*J_{s,\mathbb A}\tilde k=0`$. Hence for all $`b,b'\in A^p`$ and $`y\in A^{n_0}`$,*

```math
\beta(\tilde kb,\tilde kb')=\beta(\tilde kb,\tilde\iota y)=\beta(\tilde\iota y,\tilde kb)=1 .
```

*Proof.* By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), $`(x_V^{-1}\iota(R))^*J_{s,\mathbb A}(x_V^{-1}\iota(B))=\iota(R^*JB)`$. With $`R=B=k`$ this gives $`\tilde k^*J_{s,\mathbb A}\tilde k=\iota(k^*Jk)=0`$. With $`R=i`$, $`B=k`$ it gives $`\tilde\iota^*J_{s,\mathbb A}\tilde k=x_{V_0}^*\iota(i^*Jk)=0`$, by the [splitting](../definitions/grh_splitting.md) relations $`k^*Jk=0`$ and $`i^*Jk=0`$. Then $`\beta(\tilde kb,\tilde kb')=\psi_E(\tfrac j2\,b'^*\tilde k^*J_{s,\mathbb A}\tilde kb)=\psi_E(0)=1`$ and $`\beta(\tilde kb,\tilde\iota y)=\psi_E(\tfrac j2\,y^*\tilde\iota^*J_{s,\mathbb A}\tilde kb)=1`$. Since $`J_{s,\mathbb A}`$ is Hermitian (diagonal with entries $`\pm1`$ and $`1`$), $`(\tilde kb)^*J_{s,\mathbb A}\tilde\iota y=\bigl((\tilde\iota y)^*J_{s,\mathbb A}\tilde kb\bigr)^*=0`$, so $`\beta(\tilde\iota y,\tilde kb)=1`$ as well. $`\square`$

**Claim 2 (evaluating a translate).** *For $`h\in\mathcal S(V)`$ and $`u,z\in A^n`$, $`\varepsilon_z(\varrho_V(u)h)=\beta(z,u)\,\varepsilon_{z+u}(h)`$.*

*Proof.* $`\varrho_V(z)\varrho_V(u)h=\beta(z,u)\varrho_V(z+u)h`$; apply the linear functional $`\theta`$. $`\square`$

**Claim 3 (periodicity along $`\tilde k`$).** *Let $`h\in\mathcal S(V)`$ and $`y\in A^{n_0}`$, and put $`\Phi(b)=\varepsilon_{\tilde\iota y+\tilde kb}(h)`$ for $`b\in A^p`$. Then $`\Phi`$ is continuous, $`|\Phi|\le\|\theta\|\,\|h\|`$, and $`\Phi(\iota(\xi)+b)=\Phi(b)`$ for all $`\xi\in E^p`$. Consequently $`q\mapsto\Phi(b_q)`$ is a bounded continuous function on $`Q`$, hence integrable for $`dq`$.*

*Proof.* Continuity follows from the joint continuity of $`(u,h)\mapsto\varrho_V(u)h`$, the continuity of $`\theta`$, and the continuity of $`b\mapsto\tilde\iota y+\tilde kb`$. The bound was noted above. Let $`\xi\in E^p`$ and put $`a=\tilde k\iota(\xi)`$. Since $`\iota`$ is a ring homomorphism, $`a=x_V^{-1}\iota(k\xi)`$ with $`k\xi\in E^n`$. Put $`x=\tilde\iota y+\tilde kb`$. [Quasi-periodicity under rational translations](grh_apply_vec_at_point_add.md) gives $`\beta(a,x)\,\varepsilon_{a+x}(h)=\varepsilon_x(h)`$. By Claim 1 and biadditivity, $`\beta(a,x)=\beta(\tilde k\iota(\xi),\tilde\iota y)\,\beta(\tilde k\iota(\xi),\tilde kb)=1`$, and $`a+x=\tilde\iota y+\tilde k(\iota(\xi)+b)`$, which is the periodicity. A continuous $`E^p`$-periodic function factors as $`\Phi=\bar\Phi\circ\pi`$ through the quotient map $`\pi\colon A^p\to Q`$, with $`\bar\Phi`$ continuous by the universal property of the quotient topology. Since $`\pi(b_q)=q`$, we get $`\Phi(b_q)=\bar\Phi(q)`$. Being continuous and bounded on a space of finite measure, it is integrable. $`\square`$

**Step 1 (an element of $`G(E,s)`$ moving the $`V_0`$-coordinates onto $`\tilde\iota`$).** By [the existence of an adapted element realizing the frame](grh_gap_exists_is_adapted_and_frame_eq.md) with $`t=1`$, there are $`g`$ in the [adelic unitary group](../definitions/grh_g.md) $`G(E,s)`$ and a bijection $`e\colon(p\sqcup p)\sqcup n_0\to n`$ with $`s\circ e=s_p^\pm\sqcup s_0`$, where $`s_p^\pm`$ are the [hyperbolic signs](../definitions/grh_hyp_signs.md), such that

```math
\mathrm{fr}_D(1,1)\begin{pmatrix}x_{\mathbb H_p}&0\\0&1\end{pmatrix}=\bigl(g_{i,e(k)}\bigr)_{i\in n,\ k\in(p\sqcup p)\sqcup n_0}.
```

Here $`g_{i,j}`$ are the entries of the [adelic matrix](../definitions/grh_g_mat.md) of $`g`$, and $`x_{\mathbb H_p}`$ is the point of the [hyperbolic space](../definitions/grh_hyp_space.md) $`\mathbb H_p`$. (The adaptedness of $`g`$ is not needed.) For $`y\in A^{n_0}`$ let $`w(y)\in A^n`$ be the vector with $`w(y)_{e(k)}=0`$ for $`k\in p\sqcup p`$ and $`w(y)_{e(m)}=y_m`$ for $`m\in n_0`$, that is, $`w(y)=(0\sqcup y)\circ e^{-1}`$. By the definition of the [frame](../definitions/grh_frame_at.md), $`\mathrm{fr}_D(1,1)=[\tilde\ell\mid\tilde k\mid\tilde\iota]`$. We multiply the displayed identity on the right by the column vector $`0\sqcup y`$. On the left, the block matrix fixes $`0\sqcup y`$, and the frame sends it to $`\tilde\iota y`$. On the right, the $`i`$th entry is $`\sum_kg_{i,e(k)}(0\sqcup y)_k=\sum_jg_{ij}w(y)_j`$. Hence

```math
g\,w(y)=\tilde\iota y\qquad(y\in A^{n_0}).\qquad\text{(1)}
```

Let $`\boxtimes\colon\mathcal S(\mathbb H_p)\times\mathcal S(V_0)\to\mathcal S(V)`$ be the [box product](../definitions/grh_box_prod.md) determined by $`e`$; it is defined since $`s\circ e=s_p^\pm\sqcup s_0`$, and it is bounded and bilinear. For $`y'\in A^n`$ write $`y'_1=y'\circ e\circ\iota_1\in A^{p\sqcup p}`$ and $`y'_2=y'\circ e\circ\iota_2\in A^{n_0}`$, where $`\iota_1,\iota_2`$ are the inclusions of the two summands. Write $`\varphi^\circ_U`$ for the [vacuum vector](../definitions/grh_vac_elem.md) of $`U\in\{V,V_0,\mathbb H_p\}`$.

**Step 2 (the mean functional).** For $`h\in\mathcal S(V)`$ put

```math
\Lambda(h)=\int_Q\varepsilon_{\tilde kb_q}\bigl(\omega_V(g)h\bigr)\,dq ,
```

where $`\omega_V`$ is the [Weil representation](../definitions/grh_space_omega.md). By Claim 3 (with $`y=0`$, so $`\tilde\iota y=0`$, and with $`\omega_V(g)h`$ in place of $`h`$), the integrand is integrable with modulus at most $`\|\theta\|\,\|\omega_V(g)\|\,\|h\|`$. The integrand is linear in $`h`$, so $`\Lambda`$ is a complex-linear functional with $`|\Lambda(h)|\le\|\theta\|\,\|\omega_V(g)\|\,\|h\|`$; thus $`\Lambda`$ is bounded.

*Claim 4.* For $`h\in\mathcal S(V)`$ and $`y\in A^{n_0}`$,

```math
\Lambda\bigl(\varrho_V(w(y))h\bigr)=\int_Q\varepsilon_{\tilde\iota y+\tilde kb_q}\bigl(\omega_V(g)h\bigr)\,dq.\qquad\text{(2)}
```

*Proof.* Since [the Weil representation intertwines the Heisenberg operators](grh_space_omega_u3f1.md), (1) gives $`\omega_V(g)\varrho_V(w(y))h=\varrho_V(gw(y))\omega_V(g)h=\varrho_V(\tilde\iota y)\omega_V(g)h`$. By Claims 2 and 1, $`\varepsilon_{\tilde kb}(\varrho_V(\tilde\iota y)h')=\beta(\tilde kb,\tilde\iota y)\,\varepsilon_{\tilde kb+\tilde\iota y}(h')=\varepsilon_{\tilde\iota y+\tilde kb}(h')`$ for every $`h'`$. Integrate over $`q`$ with $`b=b_q`$ and $`h'=\omega_V(g)h`$. $`\square`$

**Step 3 (functionals on $`\mathcal S(V_0)`$ and their rational invariance).** For $`y'\in A^n`$ put $`\phi_{y'}=\varrho_{\mathbb H_p}(y'_1)\varphi^\circ_{\mathbb H_p}\in\mathcal S(\mathbb H_p)`$ and

```math
\ell_{y'}(v)=\Lambda(\phi_{y'}\boxtimes v)\qquad(v\in\mathcal S(V_0)),
```

a bounded complex-linear functional on $`\mathcal S(V_0)`$.

*Claim 5.* $`\ell_{y'}`$ is [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md) of $`V_0`$: $`\ell_{y'}(\varrho_{V_0}(\tilde\gamma)v)=\ell_{y'}(v)`$ for every [rational vector](../definitions/grh_space_rat_vectors.md) $`\tilde\gamma=x_{V_0}^{-1}\iota(\gamma)`$, $`\gamma\in E^{n_0}`$, and every $`v`$.

*Proof.* Since $`\varrho_{\mathbb H_p}(0)=\mathrm{id}`$, [compatibility of the box product with Heisenberg operators](grh_box_prod_rho.md) gives

```math
\phi_{y'}\boxtimes\varrho_{V_0}(\tilde\gamma)v=\bigl(\varrho_{\mathbb H_p}(0)\phi_{y'}\bigr)\boxtimes\bigl(\varrho_{V_0}(\tilde\gamma)v\bigr)=\varrho_V\bigl((0\sqcup\tilde\gamma)\circ e^{-1}\bigr)(\phi_{y'}\boxtimes v)=\varrho_V(w(\tilde\gamma))(\phi_{y'}\boxtimes v).
```

By (2), $`\ell_{y'}(\varrho_{V_0}(\tilde\gamma)v)=\int_Q\varepsilon_{\tilde\iota\tilde\gamma+\tilde kb_q}(h')\,dq`$ with $`h'=\omega_V(g)(\phi_{y'}\boxtimes v)`$. Now $`a:=\tilde\iota\tilde\gamma=x_V^{-1}\iota(i)x_{V_0}x_{V_0}^{-1}\iota(\gamma)=x_V^{-1}\iota(i\gamma)`$ with $`i\gamma\in E^n`$. [Quasi-periodicity](grh_apply_vec_at_point_add.md) gives $`\beta(a,\tilde kb)\,\varepsilon_{a+\tilde kb}(h')=\varepsilon_{\tilde kb}(h')`$, and $`\beta(a,\tilde kb)=\beta(\tilde\iota\tilde\gamma,\tilde kb)=1`$ by Claim 1. So the integrand equals $`\varepsilon_{\tilde kb_q}(h')`$, and the integral is $`\Lambda(\phi_{y'}\boxtimes v)=\ell_{y'}(v)`$. $`\square`$

**Step 4 (the kernel).** By [the theta-functional property of the raw theta functional](grh_is_theta_functional_raw_theta.md), $`\theta_0`$ is a [theta functional](../definitions/grh_is_theta_functional.md) for $`V_0`$. Its squared vacuum coefficients have quotient mean $`1`$, so $`\theta_0\neq0`$. Fix $`u\in\mathcal S(V_0)`$ with $`\theta_0(u)=1`$. By Claim 5 and [the uniqueness of the theta functional up to scalars](grh_gap_eq_smul.md), $`\ell_{y'}=c\,\theta_0`$ for some $`c\in\mathbb C`$. Evaluating at $`u`$ gives $`c=\ell_{y'}(u)`$, so

```math
\ell_{y'}(v)=\ell_{y'}(u)\,\theta_0(v)\qquad(y'\in A^n,\ v\in\mathcal S(V_0)).\qquad\text{(3)}
```

Define $`K\colon A^n\to\mathcal S(V_0)`$ by

```math
K(y')=\ell_{y'}(u)\,\varrho_{V_0}(y'_2)\varphi^\circ_{V_0}=\Lambda\bigl(\varrho_{\mathbb H_p}(y'_1)\varphi^\circ_{\mathbb H_p}\boxtimes u\bigr)\,\varrho_{V_0}(y'_2)\varphi^\circ_{V_0}.
```

*Claim 6.* $`K`$ is continuous and $`\|K(y')\|\le C:=\|\Lambda\|\,\|\boxtimes\|\,\|\varphi^\circ_{\mathbb H_p}\|\,\|u\|\,\|\varphi^\circ_{V_0}\|`$ for all $`y'`$.

*Proof.* The maps $`y'\mapsto y'_1,y'_2`$ are continuous coordinate maps. The Heisenberg actions are jointly continuous, $`\boxtimes`$ is bounded bilinear, and $`\Lambda`$ is bounded, so both factors of $`K`$ are continuous in $`y'`$. The bound follows from $`|\Lambda(\phi_{y'}\boxtimes u)|\le\|\Lambda\|\,\|\boxtimes\|\,\|\phi_{y'}\|\,\|u\|`$ and from the fact that the Heisenberg operators are isometries. $`\square`$

*Claim 7.* For $`y\in A^{n_0}`$ let $`M_y=\varepsilon^0_y`$ on $`\mathcal S(V_0)`$ and $`N_y=\Lambda\circ\varrho_V(w(y))`$ on $`\mathcal S(V)`$, both bounded linear functionals. Then for every $`y'\in A^n`$,

```math
M_y\bigl(K(y')\bigr)=N_y\bigl(\varrho_V(y')\varphi^\circ_V\bigr).
```

*Proof.* Put $`x=\varrho_{V_0}(y'_2)\varphi^\circ_{V_0}`$. By linearity and (3) with $`v=\varrho_{V_0}(y)x`$,

```math
M_y(K(y'))=\ell_{y'}(u)\,\theta_0\bigl(\varrho_{V_0}(y)x\bigr)=\ell_{y'}\bigl(\varrho_{V_0}(y)x\bigr)=\Lambda\bigl(\phi_{y'}\boxtimes\varrho_{V_0}(y)x\bigr).
```

As in the proof of Claim 5, [compatibility of the box product with Heisenberg operators](grh_box_prod_rho.md) with $`\varrho_{\mathbb H_p}(0)=\mathrm{id}`$ gives $`\phi_{y'}\boxtimes\varrho_{V_0}(y)x=\varrho_V(w(y))(\phi_{y'}\boxtimes x)`$. Next, [equivariance of the box product](grh_rho_box_prod.md) and [the box product of vacua](grh_box_prod_vac_elem.md) give

```math
\phi_{y'}\boxtimes x=\bigl(\varrho_{\mathbb H_p}(y'\circ e\circ\iota_1)\varphi^\circ_{\mathbb H_p}\bigr)\boxtimes\bigl(\varrho_{V_0}(y'\circ e\circ\iota_2)\varphi^\circ_{V_0}\bigr)=\varrho_V(y')\bigl(\varphi^\circ_{\mathbb H_p}\boxtimes\varphi^\circ_{V_0}\bigr)=\varrho_V(y')\varphi^\circ_V .
```

Hence $`M_y(K(y'))=\Lambda\bigl(\varrho_V(w(y))\varrho_V(y')\varphi^\circ_V\bigr)=N_y(\varrho_V(y')\varphi^\circ_V)`$. $`\square`$

**Step 5 (lifting the kernel).** Let $`\mu`$ be the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) on $`A^n`$, with respect to which $`\mathcal S(V)`$ consists of integrable functions with the $`L^1`$ norm (definition of the [adelic Banach space](../definitions/grh_u1d4ae.md)). For $`v\in\mathcal S(V)`$ the function $`y'\mapsto v(y')K(y')`$ is strongly measurable: $`v`$ is measurable, and $`K`$ is continuous on the second-countable space $`A^n`$, so its range is separable. It is also dominated by $`C|v(y')|`$. So the Bochner integral

```math
L_0v=\int_{A^n}v(y')\,K(y')\,d\mu(y')\in\mathcal S(V_0)
```

exists, is linear in $`v`$, and satisfies $`\|L_0v\|\le C\|v\|`$. Thus $`L_0\colon\mathcal S(V)\to\mathcal S(V_0)`$ is continuous and complex-linear. Let $`M\colon\mathcal S(V_0)\to\mathbb C`$ and $`N\colon\mathcal S(V)\to\mathbb C`$ be bounded linear with $`M(K(y'))=N(\varrho_V(y')\varphi^\circ_V)`$ for all $`y'`$. A bounded linear map commutes with Bochner integrals. The [integral formula for bounded linear maps on the vacuum model](grh_map_eq_integral.md) applies to the vacuum model $`\mathcal S(V)`$ of the adelic Heisenberg datum, with $`T=N`$ and $`Y=\mathbb C`$. Together these give

```math
M(L_0v)=\int_{A^n}v(y')\,M(K(y'))\,d\mu(y')=\int_{A^n}v(y')\,N\bigl(\varrho_V(y')\varphi^\circ_V\bigr)\,d\mu(y')=N(v).\qquad\text{(4)}
```

**Step 6 (conclusion).** Put $`L=L_0\circ\omega_V(g^{-1})`$, a continuous complex-linear map $`\mathcal S(V)\to\mathcal S(V_0)`$. Let $`f\in\mathcal S(V)`$ and $`y\in A^{n_0}`$. By Claim 7, (4) applies to $`M=M_y`$ and $`N=N_y`$, with $`v=\omega_V(g^{-1})f`$. By (2) and $`\omega_V(g)\omega_V(g^{-1})=\omega_V(1)=\mathrm{id}`$ (the Weil representation is a homomorphism),

```math
(Lf)(y)=M_y\bigl(L_0\,\omega_V(g^{-1})f\bigr)=\Lambda\bigl(\varrho_V(w(y))\,\omega_V(g^{-1})f\bigr)=\int_Q\varepsilon_{\tilde\iota y+\tilde kb_q}(f)\,dq=\mathrm{mean}_{A^p/E^p}\bigl(b\mapsto f(\tilde\iota y+\tilde kb)\bigr),
```

the last equality being the definition of the [mean over the compact quotient](../definitions/grh_quot_mean.md) at the chosen representatives $`b_q`$. $`\blacksquare`$

## Formalization

```lean
lemma exists_zeroTerm : ∃ L : 𝒮 V →L[ℂ] 𝒮 V₀,
    ∀ f y, L f y = quotMean (_root_.ratVectors ..) (f <| D.iAdelic *ᵥ y + D.kAdelic *ᵥ ·) :=
```
