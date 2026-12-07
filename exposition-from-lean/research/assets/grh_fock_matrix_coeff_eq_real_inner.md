---
type: lemma
title: "Fock matrix coefficients between block-harmonic polynomials as a substituted Fock pairing"
status: draft
source:
  kind: note
depends_on: [grh_poly_vector_one, grh_conj_model_inner, grh_model_inner_weil_rep, lib_bochner_integral_basic, lib_bochner_integral_bounded_operator, lib_differentiation_under_integral, grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_real_weil, grh_poly_vector, grh_fock_space, grh_real_inner, grh_principal_minor, grh_real_action, grh_real_multiplier, grh_real_heis, grh_real_measure, grh_vac_vector, grh_hol_coord, grh_is_vacuum_heis_op, grh_is_vacuum_heis_rep, grh_heis_deriv, grh_raise_op, grh_lower_op]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "fockMatrixCoeff_eq_realInner"
  module: "Lib.Weil.Fock.FockHarmonicCoeff"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockHarmonicCoeff.lean"
  lines: "121-130"
---

## Statement

Let $`\iota`$ be a finite index set with a sign function $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$, let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$, and let $`u\in U(J_\varepsilon)`$, the group of invertible complex matrices indexed by $`\iota`$ with $`u^*J_\varepsilon u=J_\varepsilon`$. Let $`\kappa`$ be a set and $`d\colon\iota\to\kappa`$ a map such that $`u_{ij}=0`$ for all $`i,j\in\iota`$ with $`d(i)\ne d(j)`$. Let $`K`$ be the set of polynomials $`P\in\mathbb C[X_i\mid i\in\iota]`$ with $`\partial_i\partial_jP=0`$ for all $`i,j\in\iota`$ with $`d(i)=d(j)`$ and $`\varepsilon(i)\ne\varepsilon(j)`$.

Let $`\Pi_+`$ and $`\Pi_-`$ be the diagonal matrices with $`(\Pi_\pm)_{ii}=1`$ if $`\varepsilon(i)=\pm1`$ and $`0`$ otherwise, let $`\bar u`$ be the entrywise complex conjugate of $`u`$, and put

```math
A=\Pi_+\,u\,\Pi_++\Pi_-\,\bar u\,\Pi_- ,
```

an invertible matrix with inverse $`A^{-1}`$. For a square complex matrix $`M`$ indexed by $`\iota`$ let $`L_M`$ be the $`\mathbb C`$-algebra endomorphism of $`\mathbb C[X_i\mid i\in\iota]`$ with $`L_M(X_b)=\sum_{t\in\iota}M_{tb}X_t`$. Then for all $`Q,P\in K`$,

```math
\bigl\langle v_Q,\ \omega^\infty_\varepsilon(u)\,v_P\bigr\rangle_{\mathcal F}=\Delta_{\varepsilon=-1}(u)^{-1}\,\bigl\langle v_{L_{A^{-1}}Q},\ v_P\bigr\rangle_{\mathcal F},
```

where $`v_P`$ is the [polynomial vector](../definitions/grh_poly_vector.md) of $`P`$ in the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$, $`\omega^\infty_\varepsilon`$ is the [Weil representation](../definitions/grh_real_weil.md), $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the [sesquilinear form](../definitions/grh_real_inner.md) of $`\mathcal F_\varepsilon`$, and $`\Delta_{\varepsilon=-1}(u)`$ is the [principal minor](../definitions/grh_principal_minor.md) of $`u`$ on the indices $`i`$ with $`\varepsilon(i)=-1`$.

## Proof

**Notation.** Put $`W=\mathbb C^\iota`$ with Euclidean norm $`|z|`$, $`\mu=\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$ (the [normalized measure](../definitions/grh_real_measure.md)), $`e(z)=\varphi^\circ_\infty(z)=\exp(-\tfrac12|z|^2)`$, $`J=J_\varepsilon`$, and let $`\beta(x,y)=\exp\bigl((y^*Jx-x^*Jy)/2\bigr)`$ be the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md). Write $`I_\pm=\{i:\varepsilon(i)=\pm1\}`$, and for $`g\in U(J)`$ let $`d_g=g|_{I_-\times I_-}`$, so that $`\Delta_{\varepsilon=-1}(g)=\det d_g`$ ([principal minor](../definitions/grh_principal_minor.md)), and let $`m(g)=\overline{\det d_g}`$ be the [real multiplier](../definitions/grh_real_multiplier.md) of the [Gaussian multiplier action](../definitions/grh_real_action.md). Write $`\omega=\omega^\infty_\varepsilon`$, $`\varphi^\circ=\varphi^\circ_\varepsilon`$ for the [vacuum vector](../definitions/grh_vac_vector.md), $`\varrho`$ for the [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md), $`\partial_i=\partial/\partial X_i`$, and for $`g\in U(J)`$ and polynomials $`Q,P`$

```math
C_g(Q,P)=\langle v_Q,\omega(g)v_P\rangle_{\mathcal F},\qquad B(Q,P)=\langle v_Q,v_P\rangle_{\mathcal F}=C_1(Q,P),
```

the last equality because $`\omega(1)=\mathrm{id}`$. $`C_g`$ and $`B`$ are conjugate-linear in $`Q`$ and linear in $`P`$. Let $`r`$ be the relation $`i\mathrel r j\iff d(i)=d(j)\wedge\varepsilon(i)\neq\varepsilon(j)`$, so $`K=\{P:\partial_i\partial_jP=0\text{ whenever }i\mathrel rj\}`$. For the matrix $`A`$ of the statement write $`N=A^{-1}`$ (Claim 1 shows $`A`$ is invertible) and $`T=L_N`$, so $`T(X_b)=\sum_tN_{tb}X_t`$. For $`x\in W`$ let $`D_x`$ be the [derived Heisenberg action](../definitions/grh_heis_deriv.md), $`D_xP=\sum_i\bigl(x_iR_iP-\overline{x_i\varepsilon_i}\,L_iP\bigr)`$, with the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators $`R_i,L_i`$: $`(R_i,L_i)=(X_i\cdot,\partial_i)`$ if $`\varepsilon(i)=1`$ and $`(-\partial_i,X_i\cdot)`$ if $`\varepsilon(i)=-1`$.

Standing facts. (F1) $`\beta`$ is multiplicative in each variable, $`|\beta|=1`$ and $`\beta(x,x)=1`$; hence $`\beta(0,z)=1`$, $`\beta(-a,z)=\beta(a,z)^{-1}=\overline{\beta(a,z)}`$, and expanding $`1=\beta(a+z,a+z)`$ gives $`\beta(a,z)\beta(z,a)=1`$, so $`\overline{\beta(a,z)}=\beta(z,a)`$. (F2) $`e`$ is real, even, $`e(0)=1`$. (F3) For $`g\in U(J)`$, $`\beta(gx,gy)=\beta(x,y)`$ and $`z\mapsto gz`$ preserves $`\mu`$ (items 1 and 2 of the Gaussian multiplier action); $`\mu`$ is translation invariant. (F4) By the definition of the [polynomial vector](../definitions/grh_poly_vector.md), $`v_P(z)=P(\zeta(z))e(z)`$ with the [holomorphic coordinates](../definitions/grh_hol_coord.md) $`\zeta`$: $`\zeta_i(z)=\overline{z_i}`$ on $`I_+`$ and $`z_i`$ on $`I_-`$. The map $`\zeta`$ is $`\mathbb R`$-linear with $`|\zeta(z)|=|z|`$. For every polynomial $`P`$ there are $`c_P,m_P`$ with $`|P(w)|\le c_P(1+|w|)^{m_P}`$, so $`|v_P(z)|\le c_P(1+|z|)^{m_P}\exp(-|z|^2/2)`$: each $`v_P`$ is bounded and $`\mu`$-integrable.

**Claim 1 (block facts).** Let $`g\in U(J)`$. (i) $`g^{-1}=Jg^*J`$, so $`(g^{-1})_{ab}=\varepsilon(a)\varepsilon(b)\overline{g_{ba}}`$, and $`g^{-1}\in U(J)`$. (ii) The blocks $`a_g=g|_{I_+\times I_+}`$ and $`d_g`$ are invertible; in particular $`\det d_g\neq0`$. (iii) $`A_g:=\Pi_+g\Pi_++\Pi_-\bar g\Pi_-`$ is invertible; its entries are $`(A_g)_{ki}=g_{ki}`$ if $`k,i\in I_+`$, $`\overline{g_{ki}}`$ if $`k,i\in I_-`$, and $`0`$ otherwise; and $`(A_g^*)^{-1}=(A_g^{-1})^*`$.

*Proof.* (i) From $`g^*Jg=J`$ and $`J^2=1`$, $`(Jg^*J)g=J^2=1`$; $`U(J)`$ is a group. (ii) Write $`c_g=g|_{I_-\times I_+}`$ and $`b_g=g|_{I_+\times I_-}`$. The entries of $`g^*Jg=J`$ with both indices in $`I_+`$, resp. both in $`I_-`$, read $`a_g^*a_g-c_g^*c_g=1`$ and $`b_g^*b_g-d_g^*d_g=-1`$. Hence $`|a_g\xi|^2=|\xi|^2+|c_g\xi|^2\ge|\xi|^2`$ and $`|d_g\eta|^2=|\eta|^2+|b_g\eta|^2\ge|\eta|^2`$, so these square matrices are injective, hence invertible (trivially so if a block is empty). (iii) The entry formula is immediate from $`\Pi_\pm`$ being the diagonal projections. Thus $`A_g`$ is block diagonal for $`\iota=I_+\sqcup I_-`$ with blocks $`a_g`$ and $`\overline{d_g}`$, so $`\det A_g=\det a_g\cdot\overline{\det d_g}\neq0`$. Finally $`A_g^*(A_g^{-1})^*=(A_g^{-1}A_g)^*=1`$. $`\square`$

**Claim 2 (block-diagonal inverses).** Let $`M`$ be an invertible matrix indexed by $`\iota`$ and $`\iota=\bigsqcup_b\iota_b`$ a partition with $`M_{kl}=0`$ whenever $`k,l`$ lie in different parts. Then each $`M_b=M|_{\iota_b\times\iota_b}`$ is invertible, $`(M^{-1})_{kl}=0`$ for $`k,l`$ in different parts, and $`M^{-1}|_{\iota_b\times\iota_b}=M_b^{-1}`$.

*Proof.* If $`M_b\xi=0`$, extend $`\xi`$ by zero to $`\tilde\xi\in\mathbb C^\iota`$; then $`(M\tilde\xi)_k=\sum_{l\in\iota_b}M_{kl}\xi_l`$ is $`0`$ for $`k\notin\iota_b`$ (off-part entries vanish) and $`(M_b\xi)_k=0`$ for $`k\in\iota_b`$, so $`\tilde\xi=0`$. Hence $`M_b`$ is invertible. The block-diagonal matrix $`M'`$ with blocks $`M_b^{-1}`$ satisfies $`MM'=1`$ blockwise, so $`M'=M^{-1}`$. $`\square`$

**Claim 3 (pairing against a Weil operator).** For $`g\in U(J)`$ and $`w,v\in\mathcal F_\varepsilon`$, the function $`y\mapsto v(y)\overline{w(gy)}`$ is $`\mu`$-integrable and

```math
\langle w,\omega(g)v\rangle_{\mathcal F}=m(g)\int_Wv(y)\,\overline{w(gy)}\,d\mu(y).
```

*Proof.* Since $`W=\mathbb C^\iota`$ (with $`\iota`$ finite) is a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra and $`\mathcal F_\varepsilon`$ is the vacuum model of the Heisenberg datum $`\mathrm{Heis}_\varepsilon`$ with measure $`\mu`$ and Gaussian vacuum $`e`$ (definition of the [Fock space](../definitions/grh_fock_space.md)), part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md) shows that $`\mathcal F_\varepsilon`$ is complete under its $`L^1(\mu)`$ norm, hence a complex Banach space. By the definition of the [Weil representation](../definitions/grh_real_weil.md), $`\omega(g)v=m(g)\int_Wv(y)\,\varrho(gy)\varphi^\circ\,d\mu(y)`$ as an $`\mathcal F_\varepsilon`$-valued Bochner integral. The map $`y\mapsto\varrho(gy)\varphi^\circ`$ is continuous, since $`y\mapsto gy`$ is continuous and $`\varrho`$ is jointly continuous ([Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md)), hence strongly $`\mu`$-measurable because $`W`$ is second countable with its Borel $`\sigma`$-algebra; $`v`$ is $`\mu`$-integrable, hence strongly $`\mu`$-measurable; so by part 1 of [the basic properties of the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_basic.md) the integrand is strongly $`\mu`$-measurable, and its norm is $`|v(y)|\,\|\varphi^\circ\|`$ because $`\varrho`$ is isometric, which has finite integral $`\|v\|_1\|\varphi^\circ\|`$. By part 2 of the same theorem the integrand is Bochner integrable. The map $`c\mapsto\langle w,c\rangle_{\mathcal F}`$ is a continuous complex-linear functional from the Banach space $`\mathcal F_\varepsilon`$ to $`\mathbb C`$ ([sesquilinear form](../definitions/grh_real_inner.md)), so by [bounded operators commute with the Bochner integral](../library/diestel_uhl_vector_measures/assets/lib_bochner_integral_bounded_operator.md),

```math
\langle w,\omega(g)v\rangle_{\mathcal F}=m(g)\int_Wv(y)\,\langle w,\varrho(gy)\varphi^\circ\rangle_{\mathcal F}\,d\mu(y),
```

the integrand being integrable. It remains to show $`\langle w,\varrho(a)\varphi^\circ\rangle_{\mathcal F}=\overline{w(a)}`$ for $`a\in W`$. The function of $`\varrho(a)\varphi^\circ`$ is $`z\mapsto\beta(a,z)e(z-a)`$, so by (F1), (F2) and the reproducing identity of $`w`$ at the point $`a`$ (definition of the [Fock space](../definitions/grh_fock_space.md)),

```math
\overline{\langle w,\varrho(a)\varphi^\circ\rangle_{\mathcal F}}=\int_Ww(z)\,\overline{\beta(a,z)}\,e(z-a)\,d\mu(z)=\int_Ww(z)\,\beta(z,a)\,e(a-z)\,d\mu(z)=w(a).\qquad\square
```

**Claim 4 (vacuum coefficient).** For $`g\in U(J)`$, $`|m(g)|^2\int_We(y)e(gy)\,d\mu(y)=1`$, and $`C_g(1,1)=\Delta_{\varepsilon=-1}(g)^{-1}`$. In particular $`B(1,1)=C_1(1,1)=1`$.

*Proof.* Apply item 7 of the [Gaussian multiplier action](../definitions/grh_real_action.md) to the pair $`(g,g^{-1})`$. Since $`g\cdot g^{-1}=1`$, $`m(1)=1`$ (item 5) and $`m(g^{-1})=\overline{m(g)}`$ (item 6), it reads

```math
|m(g)|^2\int_W e(g^{-1}x)\Bigl(\int_We(y)\,\beta(x,y)\,e(x+y)\,d\mu(y)\Bigr)d\mu(x)=1.
```

The reproducing identity of $`\varphi^\circ\in\mathcal F_\varepsilon`$ at the point $`-x`$, with $`\beta(y,-x)=\beta(y,x)^{-1}=\beta(x,y)`$ (F1) and $`e`$ even, gives $`\int_We(y)\beta(x,y)e(x+y)\,d\mu(y)=e(-x)=e(x)`$. Substituting $`x=gy`$ (F3) turns the outer integral into $`\int_We(y)e(gy)\,d\mu(y)`$, which proves the first assertion; in particular $`m(g)\neq0`$. By [the constant polynomial gives the vacuum](grh_poly_vector_one.md), $`v_1=\varphi^\circ`$, so Claim 3 and $`e`$ real give

```math
C_g(1,1)=m(g)\int_We(y)e(gy)\,d\mu(y)=\frac{m(g)}{|m(g)|^2}=\frac1{\overline{m(g)}}=\frac1{\det d_g}=\Delta_{\varepsilon=-1}(g)^{-1}.
```

For $`g=1`$ the block $`d_1`$ is an identity matrix (or empty), so $`B(1,1)=1`$. $`\square`$

**Claim 5 (translated polynomial vectors).** Fix a polynomial $`P`$ and $`a\in W`$, and put, for $`s\in\mathbb R`$ and $`z\in W`$,

```math
h(s,z)=\beta(sa,z)\,P\bigl(\zeta(z)-s\zeta(a)\bigr)\,e(z-sa)=\beta(sa,z)\,v_P(z-sa).
```

Then (a) $`h(0,z)=v_P(z)`$ and $`\partial_sh(0,z)=v_{D_aP}(z)`$; (b) there is a bounded $`\mu`$-integrable $`G\colon W\to[0,\infty)`$ with $`|h(s,z)|\le G(z)`$ and $`|\partial_sh(s,z)|\le G(z)`$ for all $`|s|\le1`$, $`z\in W`$.

*Proof.* The second form of $`h`$ uses the $`\mathbb R`$-linearity of $`\zeta`$. Write $`\kappa(z)=(z^*Ja-a^*Jz)/2`$, so $`\beta(sa,z)=\exp(s\kappa(z))`$. Since $`|z-sa|^2=|z|^2-2s\mathrm{Re}(a^*z)+s^2|a|^2`$, the product and chain rules give

```math
\partial_sh(s,z)=\beta(sa,z)\,e(z-sa)\Bigl[\bigl(\kappa(z)+\mathrm{Re}(a^*(z-sa))\bigr)P(\zeta(z-sa))-\sum_i\zeta_i(a)\,(\partial_iP)(\zeta(z-sa))\Bigr].
```

(a) At $`s=0`$ one has $`\kappa(z)+\mathrm{Re}(a^*z)=\tfrac12\sum_i\bigl[(1+\varepsilon_i)\overline{z_i}a_i+(1-\varepsilon_i)\overline{a_i}z_i\bigr]`$. For $`i\in I_+`$ this is $`a_i\overline{z_i}=a_i\zeta_i(z)`$ and $`\zeta_i(a)=\overline{a_i}`$; for $`i\in I_-`$ it is $`\overline{a_i}z_i=\overline{a_i}\zeta_i(z)`$ and $`\zeta_i(a)=a_i`$. Hence $`\partial_sh(0,z)=v_S(z)`$ with

```math
S=\sum_{i\in I_+}\bigl(a_iX_iP-\overline{a_i}\,\partial_iP\bigr)+\sum_{i\in I_-}\bigl(\overline{a_i}X_iP-a_i\,\partial_iP\bigr),
```

and $`S=D_aP`$: for $`i\in I_+`$, $`a_iR_iP-\overline{a_i}L_iP=a_iX_iP-\overline{a_i}\partial_iP`$; for $`i\in I_-`$, $`a_iR_iP-\overline{-a_i}L_iP=-a_i\partial_iP+\overline{a_i}X_iP`$.

(b) For $`|s|\le1`$: $`|\beta|=1`$, $`|\kappa(z)|\le|a||z|`$ (Cauchy–Schwarz), $`|\mathrm{Re}(a^*(z-sa))|\le|a|(|z|+|a|)`$ and $`|\zeta(z-sa)|\le|z|+|a|`$. With (F4) applied to $`P`$ and the $`\partial_iP`$, the bracket and the factor $`P(\zeta(z-sa))`$ are bounded by $`c(1+|z|)^{m}`$ for constants $`c,m`$ depending on $`P,a`$. Moreover $`e(z-sa)=\exp(-\tfrac12|z|^2+s\mathrm{Re}(a^*z)-\tfrac12s^2|a|^2)\le\exp(-\tfrac12|z|^2+|a||z|)\le \exp(|a|^2)\exp(-|z|^2/4)`$, using $`|a||z|\le|a|^2+\tfrac14|z|^2`$. So $`G(z)=c\,\exp(|a|^2)(1+|z|)^m\exp(-|z|^2/4)`$ works; a polynomial times a Gaussian on $`W\cong\mathbb R^{2|\iota|}`$ is bounded and integrable. $`\square`$

**Claim 6 (ladder identities).** Let $`g\in U(J)`$ and $`Q,P`$ polynomials. For every $`x\in W`$, $`C_g(Q,D_xP)=C_g(D_{-gx}Q,P)`$. Consequently, for every $`j\in\iota`$,

```math
\text{(L1)}\quad C_g(Q,R_jP)=\sum_ig_{ij}\,\varepsilon_i\,C_g(L_iQ,P),\qquad\text{(L2)}\quad \varepsilon_j\,C_g(Q,L_jP)=\sum_i\overline{g_{ij}}\,C_g(R_iQ,P).
```

*Proof.* Let $`h_P`$ be the function of Claim 5 for $`(P,a=x)`$ and $`h_Q`$ the one for $`(Q,a=-gx)`$. For $`t\in[-1,1]`$ put

```math
I_1(t)=m(g)\int_Wh_P(t,y)\,\overline{v_Q(gy)}\,d\mu(y),\qquad I_2(t)=m(g)\int_Wv_P(y)\,\overline{h_Q(t,gy)}\,d\mu(y).
```

Both integrands are integrable, being bounded by $`|m(g)|\,G_P(y)\sup|v_Q|`$ and $`|m(g)|\,|v_P(y)|\sup G_Q`$ (Claim 5(b), (F4)). *They agree:* in $`I_1(t)=m(g)\int\beta(tx,y)v_P(y-tx)\overline{v_Q(gy)}\,d\mu(y)`$ substitute $`y\mapsto y+tx`$ (translation invariance) and use $`\beta(tx,y+tx)=\beta(tx,y)`$ to get $`m(g)\int\beta(tx,y)v_P(y)\overline{v_Q(gy+tgx)}\,d\mu(y)`$. On the other hand $`h_Q(t,gy)=\beta(-tgx,gy)\,v_Q(gy+tgx)`$, and by (F1), (F3), $`\overline{\beta(-tgx,gy)}=\beta(tgx,gy)=\beta(tx,y)`$; so the two integrands coincide and $`I_1=I_2`$ on $`[-1,1]`$.

*Derivatives at $`0`$.* By Claim 5 the integrands are differentiable in $`t`$ (complex conjugation commutes with differentiation in the real variable $`t`$), with derivatives bounded by the integrable functions $`|m(g)|G_P(y)\sup|v_Q|`$ and $`|m(g)||v_P(y)|\sup G_Q`$. By [differentiation under the integral sign](../library/folland_real_analysis/assets/lib_differentiation_under_integral.md) and Claim 5(a),

```math
I_1'(0)=m(g)\int_Wv_{D_xP}(y)\overline{v_Q(gy)}\,d\mu(y)=C_g(Q,D_xP),\qquad I_2'(0)=m(g)\int_Wv_P(y)\overline{v_{D_{-gx}Q}(gy)}\,d\mu(y)=C_g(D_{-gx}Q,P),
```

the last equalities by Claim 3. Since $`I_1=I_2`$, the first assertion follows.

Now take $`x=c\,e_j`$ with $`c\in\mathbb C`$, so $`gx=c\,(g_{ij})_i`$. Then $`D_{ce_j}P=cR_jP-\bar c\,\varepsilon_jL_jP`$ and $`D_{-gx}Q=\sum_i\bigl(-cg_{ij}R_iQ+\overline{cg_{ij}}\,\varepsilon_iL_iQ\bigr)`$. Using linearity in $`P`$ and conjugate-linearity in $`Q`$,

```math
c\,\alpha-\bar c\,\beta'=c\,\gamma-\bar c\,\delta,\qquad \alpha=C_g(Q,R_jP),\ \beta'=\varepsilon_jC_g(Q,L_jP),\ \gamma=\sum_ig_{ij}\varepsilon_iC_g(L_iQ,P),\ \delta=\sum_i\overline{g_{ij}}C_g(R_iQ,P).
```

With $`c=1`$ this gives $`\alpha-\beta'=\gamma-\delta`$, and with $`c=\mathrm i`$ (divided by $`\mathrm i`$) $`\alpha+\beta'=\gamma+\delta`$. Hence $`\alpha=\gamma`$ and $`\beta'=\delta`$, which are (L1) and (L2). $`\square`$

**Claim 7 (adjoint identity).** For all polynomials $`Q,P`$ and $`i\in\iota`$, $`B(X_iQ,P)=B(Q,\partial_iP)`$.

*Proof.* Apply Claim 6 with $`g=1`$, so $`C_1=B`$ and $`g_{ki}=\delta_{ki}`$. If $`\varepsilon(i)=1`$, (L2) at $`j=i`$ reads $`B(Q,\partial_iP)=B(X_iQ,P)`$. If $`\varepsilon(i)=-1`$, (L1) at $`j=i`$ reads $`B(Q,-\partial_iP)=-B(X_iQ,P)`$. $`\square`$

**Claim 8 (multiplication recurrence).** Let $`g\in U(J)`$ with $`g_{ki}=0`$ whenever $`d(k)\neq d(i)`$, let $`j\in\iota`$, let $`Q`$ be a polynomial with $`\partial_kQ=0`$ for every $`k`$ with $`k\mathrel rj`$, and let $`P`$ be any polynomial. Then

```math
C_g(X_jQ,P)=\sum_{i\in\iota}\bigl((A_g^*)^{-1}\bigr)_{ji}\,C_g(Q,\partial_iP).
```

*Proof.* Let $`b=\{k:d(k)=d(j),\ \varepsilon(k)=\varepsilon(j)\}`$; then $`k\mathrel rj`$ iff $`d(k)=d(j)`$ and $`\varepsilon(k)\ne\varepsilon(j)`$. Put $`c_k=C_g(X_kQ,P)`$ and $`y_i=C_g(Q,\partial_iP)`$. Let $`i\in b`$.

If $`\varepsilon(j)=1`$, then (L2) at index $`i`$ (where $`L_i=\partial_i`$), with $`R_kQ=X_kQ`$ for $`k\in I_+`$ and $`R_kQ=-\partial_kQ`$ for $`k\in I_-`$, gives $`y_i=\sum_{k\in I_+}\overline{g_{ki}}\,c_k-\sum_{k\in I_-}\overline{g_{ki}}\,C_g(\partial_kQ,P)`$. A term with $`g_{ki}\neq0`$ has $`d(k)=d(i)=d(j)`$; in the second sum this forces $`k\mathrel rj`$, so $`\partial_kQ=0`$, and in the first sum it forces $`k\in b`$. Hence $`y_i=\sum_{k\in b}\overline{g_{ki}}\,c_k`$.

If $`\varepsilon(j)=-1`$, then (L1) at index $`i`$ (where $`R_i=-\partial_i`$), with $`L_kQ=\partial_kQ`$ on $`I_+`$ and $`X_kQ`$ on $`I_-`$, gives $`-y_i=\sum_{k\in I_+}g_{ki}C_g(\partial_kQ,P)-\sum_{k\in I_-}g_{ki}c_k`$, and by the same argument $`y_i=\sum_{k\in b}g_{ki}\,c_k`$.

By Claim 1(iii), in both cases $`\overline{g_{ki}}`$, resp. $`g_{ki}`$, equals $`\overline{(A_g)_{ki}}=(A_g^*)_{ik}`$ for $`i,k\in b`$. So $`(y_i)_{i\in b}=M_b\,(c_k)_{k\in b}`$ with $`M_b=A_g^*|_{b\times b}`$. The matrix $`A_g^*`$ is invertible (Claim 1) and $`(A_g^*)_{ik}=0`$ unless $`(d(i),\varepsilon(i))=(d(k),\varepsilon(k))`$, because $`(A_g)_{ki}=0`$ unless $`\varepsilon(k)=\varepsilon(i)`$, and $`g_{ki}=0`$ unless $`d(k)=d(i)`$. Claim 2 for the partition into the classes of $`k\mapsto(d(k),\varepsilon(k))`$, one of which is $`b`$, gives $`c_j=\sum_{i\in b}((A_g^*)^{-1})_{ji}y_i=\sum_{i\in\iota}((A_g^*)^{-1})_{ji}y_i`$, the entries with $`i\notin b`$ being $`0`$. $`\square`$

**Claim 9 (harmonic induction).** Let $`S`$ be a complex subspace of $`\mathbb C[X_i\mid i\in\iota]`$ with $`1\in S`$, such that $`X_jR\in S`$ whenever $`j\in\iota`$, $`R\in S`$ and $`\partial_iR=0`$ for all $`i`$ with $`i\mathrel rj`$. Then $`K\subseteq S`$. Moreover $`K`$ is closed under every $`\partial_k`$.

*Proof.* Closure: $`\partial_i\partial_j\partial_kP=\partial_k\partial_i\partial_jP=0`$ for $`i\mathrel rj`$, since partial derivatives commute. Let $`P\in K`$ with homogeneous components $`P_n`$. Since $`\partial_i\partial_j`$ maps the degree-$`n`$ component to the degree-$`(n-2)`$ component, $`(\partial_i\partial_jP)_{n-2}=\partial_i\partial_jP_n`$, so each $`P_n\in K`$; it suffices to show that every homogeneous $`P\in K`$ of degree $`n`$ lies in $`S`$. We induct on $`n`$. For $`n=0`$, $`P`$ is a constant multiple of $`1\in S`$. For degree $`n+1`$, Euler's identity gives $`(n+1)P=\sum_jX_j\,\partial_jP`$. Each $`\partial_jP`$ is homogeneous of degree $`n`$ and lies in $`K`$, hence in $`S`$ by induction, and $`\partial_i(\partial_jP)=0`$ for $`i\mathrel rj`$ because $`P\in K`$. So $`X_j\partial_jP\in S`$ for each $`j`$, and $`P=(n+1)^{-1}\sum_jX_j\partial_jP\in S`$. $`\square`$

**Step 10 (the case $`Q=1`$).** Put $`\Delta=\Delta_{\varepsilon=-1}(u)`$. Let $`S_1=\{P:C_u(1,P)=\Delta^{-1}B(1,P)\}`$, a complex subspace since both sides are linear in $`P`$. By Claim 4, $`C_u(1,1)=\Delta^{-1}=\Delta^{-1}B(1,1)`$, so $`1\in S_1`$. Let $`j\in\iota`$ and $`R`$ with $`\partial_iR=0`$ for all $`i\mathrel rj`$. By [conjugate symmetry](grh_conj_model_inner.md) and Claim 7, $`B(1,X_jR)=\overline{B(X_jR,1)}=\overline{B(R,\partial_j1)}=0`$. By Claim 1(i), $`u^{-1}\in U(J)`$ and $`(u^{-1})_{ki}=\varepsilon(k)\varepsilon(i)\overline{u_{ik}}=0`$ whenever $`d(k)\ne d(i)`$. Since $`\omega`$ is a monoid homomorphism with $`\omega(1)=\mathrm{id}`$ and [preserves the form](grh_model_inner_weil_rep.md) (applied to the Gaussian multiplier action, whose cocycle is trivial, at $`u^{-1}`$),

```math
C_u(1,X_jR)=\bigl\langle\omega(u^{-1})v_1,\ \omega(u^{-1})\omega(u)v_{X_jR}\bigr\rangle_{\mathcal F}=\bigl\langle\omega(u^{-1})v_1,v_{X_jR}\bigr\rangle_{\mathcal F}=\overline{C_{u^{-1}}(X_jR,1)}.
```

By Claim 8 for $`g=u^{-1}`$, $`Q=R`$ and $`P=1`$, $`C_{u^{-1}}(X_jR,1)=\sum_i(\cdots)\,C_{u^{-1}}(R,\partial_i1)=0`$. Thus $`C_u(1,X_jR)=0=\Delta^{-1}B(1,X_jR)`$, so $`X_jR\in S_1`$, and Claim 9 gives $`K\subseteq S_1`$.

**Step 11 (general $`Q`$).** Let $`S=\{Q:\ C_u(Q,P)=\Delta^{-1}B(TQ,P)\text{ for all }P\in K\}`$. It is a complex subspace, because both sides are conjugate-linear in $`Q`$ ($`T`$ is complex-linear and $`B`$ is conjugate-linear in its first slot). Since $`T1=1`$, Step 10 gives $`1\in S`$. Let $`Q\in S`$, $`j\in\iota`$ with $`\partial_iQ=0`$ for all $`i\mathrel rj`$, and $`P\in K`$. By Claim 1(iii) for $`g=u`$ we have $`A_u=A`$ and $`(A^*)^{-1}=N^*`$, so $`((A^*)^{-1})_{ji}=\overline{N_{ij}}`$. By Claim 8 (for $`g=u`$, using the hypothesis on $`u`$), then $`\partial_iP\in K`$ (Claim 9) and $`Q\in S`$,

```math
C_u(X_jQ,P)=\sum_i\overline{N_{ij}}\,C_u(Q,\partial_iP)=\Delta^{-1}\sum_i\overline{N_{ij}}\,B(TQ,\partial_iP).
```

Since $`T`$ is an algebra homomorphism, $`T(X_jQ)=\bigl(\sum_iN_{ij}X_i\bigr)\,TQ`$. Conjugate-linearity of $`B`$ in the first slot and Claim 7 give

```math
B(T(X_jQ),P)=\sum_i\overline{N_{ij}}\,B(X_i\,TQ,P)=\sum_i\overline{N_{ij}}\,B(TQ,\partial_iP).
```

Hence $`C_u(X_jQ,P)=\Delta^{-1}B(T(X_jQ),P)`$ for every $`P\in K`$, that is, $`X_jQ\in S`$. Claim 9 gives $`K\subseteq S`$: for all $`Q\in K`$ and $`P\in K`$, $`\langle v_Q,\omega(u)v_P\rangle_{\mathcal F}=\Delta_{\varepsilon=-1}(u)^{-1}\langle v_{L_{A^{-1}}Q},v_P\rangle_{\mathcal F}`$. $`\blacksquare`$

## Formalization

```lean
lemma fockMatrixCoeff_eq_realInner {κ} {d : ι → κ} (hd : ∀ i j, d i ≠ d j → u.1 i j = 0)
    : let K := {P | ∀ i j, d i = d j ∧ ε i ≠ ε j → pderiv i (pderiv j P) = 0}
  ∀ Q ∈ K, ∀ P ∈ K, fockMatrixCoeff u Q P = (principalMinor u (ε · = -1))⁻¹ * realInner
    (polyVector ε (linSubst (complexLinearPart u)⁻¹ Q)) P := by
```
