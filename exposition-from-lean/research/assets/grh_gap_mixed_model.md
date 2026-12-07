---
type: lemma
title: "Mixed Schrödinger–Fock model of an adapted splitting"
status: draft
source:
  kind: note
depends_on: [grh_gram_at_point_eq_map, grh_apply_vec_at_point_add, grh_data_ext, grh_gap_exists_real_zero_term, grh_gap_omega_proj_real_of_is_mixed_law, grh_eq_of_integrated_zero_term_eq, grh_integrated_real_heis_op, grh_adelic_sum_real_eq_real_vec]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_frame_at, grh_is_ortho_integral, grh_mixed_model, grh_real_signs, grh_k_adelic, grh_i_adelic, grh_fock_space, grh_splitting_zero_term, grh_integrated, grh_proj_real, grh_adelic_heis, grh_space_u3f1, grh_real_heis_op, grh_real_heis, grh_real_vec_2, grh_adelic_sum, grh_space_omega, grh_vac_vector, grh_heis_rep, grh_raw_theta, grh_std_form_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.Splitting.IsAdapted.mixedModel"
  module: "Lib.Weil.DualPair.FourierCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/FourierCoefficient.lean"
  lines: "44-56"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md) carrying a [Weil datum](../definitions/grh_weil_data.md). Let $`n,n_0,p`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`s_0\colon n_0\to\mathbb Z^\times`$, let $`V`$ and $`V_0`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_0,s_0)`$, and let $`D\in\mathrm{Spl}_p(V,V_0)`$ be a [splitting](../definitions/grh_splitting.md) of $`V`$ over $`V_0`$ indexed by $`p`$.

Let $`t\in\mathrm{GL}_p(\mathbb A_E)`$ be such that $`1`$ is adapted to $`t`$, that is, the [frame](../definitions/grh_frame_at.md) $`\mathrm{fr}_D(1,t)=\bigl[\tilde\ell(t^{-1})^*\mid\tilde kt\mid\tilde\iota\bigr]`$ is [orthonormal at infinity and integral](../definitions/grh_is_ortho_integral.md). Here $`\tilde\ell`$, $`\tilde k`$ and $`\tilde\iota`$ are the frames $`l`$, $`k`$ and $`i`$ of $`D`$ in [standard adelic coordinates](../definitions/grh_k_adelic.md) (see also [the adelic inclusion](../definitions/grh_i_adelic.md)), and $`A_\infty`$ denotes the archimedean part of an adelic matrix $`A`$, block diagonal over the infinite places.

Then there is a [mixed model](../definitions/grh_mixed_model.md) $`\mathcal M\in\mathrm{Mix}_{V_E^\infty\times p}(s_\infty,s_{0,\infty})`$, between the [Fock spaces](../definitions/grh_fock_space.md) $`\mathcal F_{s_\infty}`$ and $`\mathcal F_{s_{0,\infty}}`$ for the [sign functions](../definitions/grh_real_signs.md) $`s_\infty`$ and $`s_{0,\infty}`$ on pairs of an infinite place and a coordinate, with matrices
```math
L=\bigl(\tilde\ell(t^{-1})^*\bigr)_\infty,\qquad K=(\tilde kt)_\infty,\qquad I=\tilde\iota_\infty,
```
whose slice $`S_0`$ at $`0`$ satisfies $`Z_D\bigl(I_V(v)f\bigr)=I_{V_0}(S_0v)\,Z_D(P^\infty_Vf)`$ for all $`v\in\mathcal F_{s_\infty}`$ and $`f\in\mathcal S(V)`$. Here $`Z_D`$ is the [zero term](../definitions/grh_splitting_zero_term.md), $`I_V`$ the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), and $`P^\infty_V`$ the [real vacuum projection](../definitions/grh_proj_real.md).

## Proof

Throughout, $`\beta`$, $`\beta_0`$ and $`\beta_1`$ are the bicharacters of the [adelic Heisenberg data](../definitions/grh_adelic_heis.md) on $`\mathbb A_E^n`$, $`\mathbb A_E^{n_0}`$ and $`\mathbb A_E^p`$ with signs $`s`$, $`s_0`$ and $`1`$, so $`\beta(u,u')=\psi_E\bigl(\tfrac j2\,u'^*J_{s,\mathbb A}u\bigr)`$ and $`\beta_1(x,c)=\psi_E\bigl(\tfrac j2\,c^*x\bigr)`$. We write $`\varrho_V,\varrho_{V_0}`$ for the [Heisenberg operators](../definitions/grh_space_u3f1.md) on $`\mathcal S(V),\mathcal S(V_0)`$, and $`\varrho_{s_\infty}`$, $`\varrho_{s_{0,\infty}}`$ for the [Fock Heisenberg operators](../definitions/grh_real_heis_op.md). We write $`\lambda_\infty`$ for the [archimedean scaling map](../definitions/grh_real_vec_2.md) on $`\mathbb C^{V_E^\infty\times m}`$ for $`m=n,n_0,p`$, and $`\beta_{\mathbb R}`$ for the bicharacter of the [real Heisenberg datum](../definitions/grh_real_heis.md) with constant sign $`1`$ on $`V_E^\infty\times p`$, so that $`\beta_{\mathbb R}(u,b)=\exp\bigl(\tfrac12(b^*u-u^*b)\bigr)`$. Put $`\ell'=\tilde\ell(t^{-1})^*`$ and $`k'=\tilde kt`$, so that $`L=\ell'_\infty`$, $`K=k'_\infty`$ and $`I=\tilde\iota_\infty`$.

**Claim 1 (Gram relations and coordinates).** *We have*
```math
\tilde\ell^*J_{s,\mathbb A}\tilde\ell=\tilde k^*J_{s,\mathbb A}\tilde k=0,\quad \tilde k^*J_{s,\mathbb A}\tilde\ell=\tilde\ell^*J_{s,\mathbb A}\tilde k=I_p,\quad \tilde\iota^*J_{s,\mathbb A}\tilde\ell=\tilde\iota^*J_{s,\mathbb A}\tilde k=0,\quad \tilde\iota^*J_{s,\mathbb A}\tilde\iota=J_{s_0,\mathbb A}.
```
*With $`\ell^\vee=\tilde k^*J_{s,\mathbb A}`$, $`k^\vee=\tilde\ell^*J_{s,\mathbb A}`$ and $`\iota^\vee=J_{s_0,\mathbb A}\tilde\iota^*J_{s,\mathbb A}`$, one has $`\tilde\ell\ell^\vee+\tilde\iota\iota^\vee+\tilde k k^\vee=1`$. In particular every $`y\in\mathbb A_E^n`$ is uniquely of the form $`y=\tilde\ell a+\tilde\iota w+\tilde kb`$, namely with $`a=\ell^\vee y`$, $`w=\iota^\vee y`$, $`b=k^\vee y`$.*

*Proof.* Let $`x_V,x_{V_0}`$ be the frames of $`V,V_0`$ and $`J,J_0`$ their Gram matrices. Since $`x_V^*J_{\mathbb A}x_V=J_{s,\mathbb A}`$ and $`J_{s,\mathbb A}`$ is Hermitian, $`J_{\mathbb A}=(x_V^{-1})^*J_{s,\mathbb A}x_V^{-1}`$ is Hermitian, so $`J^*=J`$ because the diagonal embedding is injective and compatible with the involutions. By [the Gram identity in adelic coordinates](grh_gram_at_point_eq_map.md), $`(x_V^{-1}A_{\mathbb A})^*J_{s,\mathbb A}(x_V^{-1}B_{\mathbb A})=(A^*JB)_{\mathbb A}`$. With $`\tilde\ell=x_V^{-1}l_{\mathbb A}`$, $`\tilde k=x_V^{-1}k_{\mathbb A}`$ ([standard adelic coordinates](../definitions/grh_k_adelic.md)) and $`\tilde\iota=x_V^{-1}i_{\mathbb A}x_{V_0}`$ ([the adelic inclusion](../definitions/grh_i_adelic.md)), the [splitting](../definitions/grh_splitting.md) relations $`l^*Jl=k^*Jk=0`$, $`l^*Jk=I_p`$ (hence $`k^*Jl=(l^*Jk)^*=I_p`$), $`i^*Jl=i^*Jk=0`$ and $`i^*Ji=J_0`$ give the displayed identities; for the last one, $`\tilde\iota^*J_{s,\mathbb A}\tilde\iota=x_{V_0}^*(J_0)_{\mathbb A}x_{V_0}=J_{s_0,\mathbb A}`$. Let $`F=(\tilde\ell\mid\tilde\iota\mid\tilde k)`$, a square matrix since $`|n|=|n_0|+2|p|`$, and let $`C`$ be the matrix with row blocks $`\ell^\vee,\iota^\vee,k^\vee`$. The identities give $`CF=1`$, using $`J_{s_0,\mathbb A}^2=1`$. Over the commutative ring $`\mathbb A_E`$ a square matrix with a left inverse is invertible with the same two-sided inverse (take determinants), so $`FC=1`$, which is the stated sum. $`\square`$

**Claim 2 (multiplication law).** *For $`u,u'\in\mathbb A_E^n`$, $`\varrho_V(u)\varrho_V(u')=\beta(u,u')\,\varrho_V(u+u')`$, and similarly for $`\varrho_{V_0}`$ and for the Fock operators. Also $`\varrho_V(0)=\mathrm{id}`$.*

*Proof.* From $`(\varrho_V(u)c)(z)=\beta(u,z)c(z-u)`$ we get $`(\varrho_V(u)\varrho_V(u')c)(z)=\beta(u,z)\beta(u',z)\beta(u',u)^{-1}c(z-u-u')`$ by biadditivity. Expanding $`\beta(u+u',u+u')=1`$ with $`\beta(u,u)=\beta(u',u')=1`$ gives $`\beta(u',u)^{-1}=\beta(u,u')`$. The same computation applies to the Fock operators $`(\varrho_\varepsilon(y)v)(z)=\beta_\varepsilon(y,z)v(z-y)`$. Finally $`\beta(0,z)=1`$. $`\square`$

**Claim 3 (zero term and the frames $`\tilde k`$, $`\tilde\iota`$).** *For $`f\in\mathcal S(V)`$, $`c\in\mathbb A_E^p`$ and $`w\in\mathbb A_E^{n_0}`$,*
```math
Z_D\bigl(\varrho_V(\tilde kc)f\bigr)=Z_Df,\qquad Z_D\bigl(\varrho_V(\tilde\iota w)f\bigr)=\varrho_{V_0}(w)\,Z_Df .
```

*Proof.* Write $`h(z)=\theta^{\mathrm{raw}}(\varrho(z)h)`$ for the evaluation of a model vector, as in the definition of the [zero term](../definitions/grh_splitting_zero_term.md). By Claim 2, $`(\varrho(u)h)(z)=\beta(z,u)h(z+u)`$. Fix $`y\in\mathbb A_E^{n_0}`$ and put $`\Phi(b')=f(\tilde\iota y+\tilde kb')`$. By [quasi-periodicity under rational vectors](grh_apply_vec_at_point_add.md) applied with $`\gamma=k\xi`$, $`\xi\in E^p`$ (so that $`x_V^{-1}\iota(\gamma)=\tilde k\xi`$), and since $`\beta(\tilde k\xi,\tilde\iota y+\tilde kb')=1`$ by Claim 1, $`\Phi`$ is invariant under $`E^p`$. So the mean defining $`Z_D`$ does not depend on the representatives and is invariant under translations of $`\mathbb A_E^p/E^p`$. For $`u=\tilde kc`$ and $`z=\tilde\iota y+\tilde kb'`$, Claim 1 gives $`u^*J_{s,\mathbb A}z=0`$, so $`\beta(z,u)=1`$ and the evaluation of $`\varrho_V(\tilde kc)f`$ at $`z`$ is $`\Phi(b'+c)`$. Translation invariance of the Haar probability measure on $`\mathbb A_E^p/E^p`$ gives $`(Z_D\varrho_V(\tilde kc)f)(y)=(Z_Df)(y)`$. For $`u=\tilde\iota w`$ we have $`u^*J_{s,\mathbb A}z=w^*J_{s_0,\mathbb A}y`$, so $`\beta(z,u)=\beta_0(y,w)`$ and $`(Z_D\varrho_V(\tilde\iota w)f)(y)=\beta_0(y,w)(Z_Df)(y+w)=(\varrho_{V_0}(w)Z_Df)(y)`$. Both identities follow because [the evaluation determines the model vector](grh_data_ext.md) in $`\mathcal S(V_0)`$. $`\square`$

**Claim 4 (the mixed law of the zero term).** *Put $`T(x)=Z_D\circ\varrho_V(\tilde\ell x)`$ for $`x\in\mathbb A_E^p`$, a bounded complex-linear map $`\mathcal S(V)\to\mathcal S(V_0)`$. For all $`x,x',c\in\mathbb A_E^p`$, $`\tilde w\in\mathbb A_E^{n_0}`$ and $`F\in\mathcal S(V)`$,*
```math
T(x)\bigl(\varrho_V(\tilde\ell x'+\tilde\iota\tilde w+\tilde kc)F\bigr)=\beta_1(2x+x',c)\,\varrho_{V_0}(\tilde w)\bigl(T(x+x')F\bigr).
```
*Moreover $`T(0)=Z_D`$.*

*Proof.* Put $`y=\tilde\ell x'+\tilde\iota\tilde w+\tilde kc`$ and $`u=\tilde\ell(x+x')`$. By Claim 1, $`y^*J_{s,\mathbb A}\tilde\ell x=c^*x`$, so Claim 2 gives $`\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,c)\,\varrho_V(u+\tilde\iota\tilde w+\tilde kc)`$. Again by Claims 1 and 2, $`\beta(\tilde\iota\tilde w,u)=1`$ and $`\beta(\tilde kc,\tilde\iota\tilde w+u)=\psi_E(\tfrac j2(x+x')^*c)=\beta_1(c,x+x')=\beta_1(x+x',c)^{-1}`$, so
```math
\varrho_V(\tilde kc)\varrho_V(\tilde\iota\tilde w)\varrho_V(u)=\beta_1(x+x',c)^{-1}\varrho_V(u+\tilde\iota\tilde w+\tilde kc).
```
Hence $`\varrho_V(\tilde\ell x)\varrho_V(y)=\beta_1(x,c)\beta_1(x+x',c)\,\varrho_V(\tilde kc)\varrho_V(\tilde\iota\tilde w)\varrho_V(u)`$, and $`\beta_1(x,c)\beta_1(x+x',c)=\beta_1(2x+x',c)`$. Applying $`Z_D`$ and Claim 3 gives the identity. Finally $`T(0)=Z_D\circ\varrho_V(0)=Z_D`$ by Claim 2. $`\square`$

By Claim 1, the coordinates of $`y=\tilde\ell x'+\tilde\iota\tilde w+\tilde kc`$ with respect to the adelic frames of $`D`$ are exactly $`(x',\tilde w,c)`$, so Claim 4 says that $`T`$ obeys the law of a mixed model in the sense of [the factorization through the real vacuum projection](grh_gap_exists_real_zero_term.md) and of [the mixed-law maps at real points](grh_gap_omega_proj_real_of_is_mixed_law.md).

**Claim 5 (archimedean parts).** *For adelic matrices $`M,N`$ of compatible sizes and $`y\in\mathbb C^{V_E^\infty\times m}`$: $`(MN)_\infty=M_\infty N_\infty`$, $`(M+N)_\infty=M_\infty+N_\infty`$, $`(1)_\infty=1`$, and $`\lambda_\infty(M_\infty y)=M\lambda_\infty(y)`$.*

*Proof.* $`M_\infty`$ is block diagonal over the infinite places $`w`$ with block $`M_w`$, and $`M\mapsto M_w`$ is a ring homomorphism on matrices, which gives the first three identities. For the last one, the finite component of $`M\lambda_\infty(y)`$ is $`M_f\cdot0=0`$, and its component at $`w`$ and index $`i`$ is $`\sum_rM_{ir,w}\xi_wy_{w,r}=\xi_w(M_\infty y)_{w,i}`$, where $`\xi_w=(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}`$. $`\square`$

**Claim 6 (scalars).** *For $`u,b\in\mathbb C^{V_E^\infty\times p}`$, $`\beta_1\bigl((t^{-1})^*\lambda_\infty(u),\,t\lambda_\infty(b)\bigr)=\beta_{\mathbb R}(u,b)`$.*

*Proof.* $`(t\lambda_\infty(b))^*(t^{-1})^*\lambda_\infty(u)=\lambda_\infty(b)^*(t^{-1}t)^*\lambda_\infty(u)=\lambda_\infty(b)^*\lambda_\infty(u)`$, so the left side is $`\beta_1(\lambda_\infty(u),\lambda_\infty(b))`$. By [the real part of the orthogonal-sum coordinates](grh_adelic_sum_real_eq_real_vec.md), $`\lambda_\infty(u)=\Sigma_1(u,0)`$, and the compatibility of bicharacters in the definition of the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md) $`\Sigma_1`$ gives $`\beta_1(\Sigma_1(u,0),\Sigma_1(b,0))=\beta_{\mathbb R}(u,b)\beta_f(0,0)=\beta_{\mathbb R}(u,b)`$. $`\square`$

**Step 1 (the map $`S`$).** The frame $`\mathrm{fr}_D(1,t)`$ is orthonormal at infinity and integral by hypothesis, and $`T`$ obeys the mixed law (Claim 4). By [the factorization through the real vacuum projection](grh_gap_exists_real_zero_term.md) with $`g=1`$, there is a bounded complex-linear map $`S\colon\mathcal F_{s_\infty}\to\mathcal F_{s_{0,\infty}}`$ with $`T(0)(\omega_V(1)(I_V(v)f))=I_{V_0}(Sv)(T(0)(\omega_V(1)(P^\infty_Vf)))`$. Since $`\omega_V(1)=\mathrm{id}`$ ([the adelic Weil representation](../definitions/grh_space_omega.md) is a monoid homomorphism) and $`T(0)=Z_D`$, this reads
```math
Z_D\bigl(I_V(v)f\bigr)=I_{V_0}(Sv)\bigl(Z_D(P^\infty_Vf)\bigr)\qquad(v\in\mathcal F_{s_\infty},\ f\in\mathcal S(V)).\qquad(*)
```
The same lemma with $`g=1`$ in [the mixed-law maps at real points](grh_gap_omega_proj_real_of_is_mixed_law.md) gives, for $`a\in\mathbb C^{V_E^\infty\times p}`$,
```math
T\bigl((t^{-1})^*\lambda_\infty(a)\bigr)(P^\infty_Vf)=e^{-a^*a}\,P^\infty_{V_0}\bigl(Z_D(P^\infty_Vf)\bigr).\qquad(**)
```

**Step 2 (definition of the model).** Take $`L=\ell'_\infty`$, $`K=k'_\infty`$, $`I=\tilde\iota_\infty`$ and $`S_a=S\circ\varrho_{s_\infty}(La)`$ for $`a\in\mathbb C^{V_E^\infty\times p}`$; each $`S_a`$ is continuous and complex-linear as a composition of such maps. Then $`S_0=S\circ\varrho_{s_\infty}(0)=S`$ by Claim 2, so $`(*)`$ is the asserted property of the slice at $`0`$. It remains to check the three conditions of a [mixed model](../definitions/grh_mixed_model.md).

By Claim 5, for $`a,b\in\mathbb C^{V_E^\infty\times p}`$ and $`w\in\mathbb C^{V_E^\infty\times n_0}`$,
```math
\lambda_\infty(La)=\tilde\ell(t^{-1})^*\lambda_\infty(a),\qquad\lambda_\infty(Iw)=\tilde\iota\lambda_\infty(w),\qquad\lambda_\infty(Kb)=\tilde kt\lambda_\infty(b).\qquad(\dagger)
```

**Step 3 (decomposition).** Take $`A=(t^*\ell^\vee)_\infty`$, $`W=(\iota^\vee)_\infty`$ and $`B=(t^{-1}k^\vee)_\infty`$. By Claim 5, $`LA+IW+KB=\bigl(\tilde\ell(t^{-1})^*t^*\ell^\vee+\tilde\iota\iota^\vee+\tilde ktt^{-1}k^\vee\bigr)_\infty`$. Since $`(t^{-1})^*t^*=(tt^{-1})^*=1`$, Claim 1 turns this into $`(1)_\infty=1`$. Hence $`L(Ay)+I(Wy)+K(By)=y`$ for every $`y`$.

**Step 4 (Heisenberg law).** Fix $`a,a',b\in\mathbb C^{V_E^\infty\times p}`$, $`w\in\mathbb C^{V_E^\infty\times n_0}`$ and $`v\in\mathcal F_{s_\infty}`$. Put $`x=(t^{-1})^*\lambda_\infty(a)`$, $`x'=(t^{-1})^*\lambda_\infty(a')`$, $`c=t\lambda_\infty(b)`$ and $`\tilde w=\lambda_\infty(w)`$. By [the separation by zero terms](grh_eq_of_integrated_zero_term_eq.md) (its hypothesis is our adaptedness), it suffices to show that both sides of the required identity give the same vector after applying $`I_{V_0}(\cdot)(Z_D(P^\infty_Vf))`$, for every $`f\in\mathcal S(V)`$. Put $`F=I_V(v)f`$. Using $`(*)`$, [the integrated action of a Heisenberg operator](grh_integrated_real_heis_op.md) $`I_V(\varrho_{s_\infty}(y)v')f=\varrho_V(\lambda_\infty(y))(I_V(v')f)`$ twice, additivity of $`\lambda_\infty`$, and $`(\dagger)`$, the left side gives
```math
I_{V_0}\bigl(S\varrho_{s_\infty}(La)\varrho_{s_\infty}(La'+Iw+Kb)v\bigr)\bigl(Z_DP^\infty_Vf\bigr)=Z_D\bigl(\varrho_V(\tilde\ell x)\varrho_V(\tilde\ell x'+\tilde\iota\tilde w+\tilde kc)F\bigr).
```
By Claim 4 this equals $`\beta_1(2x+x',c)\,\varrho_{V_0}(\tilde w)\,Z_D(\varrho_V(\tilde\ell(x+x'))F)`$, and $`2x+x'=(t^{-1})^*\lambda_\infty(2a+a')`$, so the scalar is $`\beta_{\mathbb R}(2a+a',b)`$ by Claim 6. On the other side, linearity of $`I_{V_0}`$, the same integrated identity for $`V_0`$, $`(*)`$ and $`(\dagger)`$ give
```math
I_{V_0}\bigl(\beta_{\mathbb R}(2a+a',b)\,\varrho_{s_{0,\infty}}(w)S_{a+a'}v\bigr)\bigl(Z_DP^\infty_Vf\bigr)=\beta_{\mathbb R}(2a+a',b)\,\varrho_{V_0}(\tilde w)\,Z_D\bigl(\varrho_V(\tilde\ell(x+x'))F\bigr).
```
The two agree, so $`S_a(\varrho_{s_\infty}(La'+Iw+Kb)v)=\beta_{\mathbb R}(a+(a+a'),b)\,\varrho_{s_{0,\infty}}(w)(S_{a+a'}v)`$.

**Step 5 (vacuum).** Fix $`a`$ and put $`x=(t^{-1})^*\lambda_\infty(a)`$. For $`f\in\mathcal S(V)`$, by $`(*)`$, the integrated identity, $`(\dagger)`$, the definition $`P^\infty_V=I_V(\varphi^\circ_{s_\infty})`$ of the [real vacuum projection](../definitions/grh_proj_real.md), and $`(**)`$,
```math
I_{V_0}\bigl(S_a\varphi^\circ_{s_\infty}\bigr)\bigl(Z_DP^\infty_Vf\bigr)=Z_D\bigl(\varrho_V(\tilde\ell x)P^\infty_Vf\bigr)=T(x)(P^\infty_Vf)=e^{-a^*a}P^\infty_{V_0}\bigl(Z_DP^\infty_Vf\bigr).
```
The right side equals $`I_{V_0}(e^{-a^*a}\varphi^\circ_{s_{0,\infty}})(Z_DP^\infty_Vf)`$, since $`P^\infty_{V_0}=I_{V_0}(\varphi^\circ_{s_{0,\infty}})`$ and $`I_{V_0}`$ is linear. By [the separation by zero terms](grh_eq_of_integrated_zero_term_eq.md), $`S_a\varphi^\circ_{s_\infty}=e^{-a^*a}\varphi^\circ_{s_{0,\infty}}`$.

Steps 3 to 5 are the three conditions, so $`(L,K,I,(S_a)_a)`$ is a mixed model in $`\mathrm{Mix}_{V_E^\infty\times p}(s_\infty,s_{0,\infty})`$ with the stated matrices, and its slice $`S_0=S`$ satisfies $`(*)`$. $`\blacksquare`$

## Formalization

```lean
@[local simp] noncomputable def Space.Splitting.IsAdapted.mixedModel :
    MixedModel (realSigns E s) (realSigns E s₀) (InfinitePlace E × p) :=
```
