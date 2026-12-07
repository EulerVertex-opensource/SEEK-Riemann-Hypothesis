---
type: lemma
title: "The theta integral has no Fourier coefficient at forms that are not negative definite"
status: draft
source:
  kind: note
depends_on: [grh_gap_centre_coeff_integral_eq_tsum, grh_gap_centre_coeff_eq_integral_stabilizer, grh_gram_at_point_eq_map, grh_witt_2, grh_is_vacuum_hom_ext, grh_real_pair_weil_poly_vector, grh_gap_source_term_levi, grh_ext_integrated, grh_pair_weil_integrated_right, grh_integral_quot_measure_stages]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_splitting, grh_aut_char, grh_has_weight, grh_upsilon_u1, grh_represented_by, grh_space_hom, grh_g, grh_theta_term, grh_space_quot_measure, grh_theta_integral, grh_quot_mean, grh_std_add_char, grh_pair_theta, grh_pair_weil, grh_std_form_2, grh_pair_fock, grh_real_pair_weil, grh_real_heis_op, grh_vac_vector, grh_fock_space, grh_weil_rep, grh_real_weil, grh_poly_vector, grh_hol_coord, grh_rat_embed, grh_subgroup_qms, grh_splitting_zero_term, grh_space_theta, grh_g_mat, grh_splitting_levi, grh_proj_on, grh_integrated, grh_space_omega]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "centreCoeff_eq_zero_of_not_negative"
  module: "New.Exchange.NonnegativeVanishing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/NonnegativeVanishing.lean"
  lines: "21-103"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md) and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ with distinguished element $`\jmath`$. Let $`a,b,m,n`$ be finite index sets and $`X`$, $`Y`$, $`Z`$ [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`r`$, $`s`$, $`t`$ on $`m`$, $`n`$, $`a`$, and let $`D\in\mathrm{Spl}_b(X,Z)`$ be a [splitting](../definitions/grh_splitting.md). Let $`\nu\in\widehat{[U(1)]}`$ be an [automorphic character](../definitions/grh_aut_char.md) that [has weight](../definitions/grh_has_weight.md) $`\mu\colon V_E^\infty\to\mathbb Z`$ with tame residue characters $`\psi`$, let $`\delta\in\widehat{[U(1)]}`$, $`f\in\mathcal S(\mathrm{Hom}(X,Y))`$ in the vacuum model of the [Hom space](../definitions/grh_space_hom.md), $`g\in G(E,r)`$ in the [adelic unitary group](../definitions/grh_g.md), and $`T`$ a $`b\times b`$ matrix over $`E`$. Write $`\#s^{-1}(-1)`$ for the number of indices with sign $`-1`$ and $`\upsilon_{U(1)}`$ for the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). Assume:

1. $`\mu(\tau)<\#(-t)^{-1}(-1)`$ for every infinite place $`\tau`$, that is, every weight of $`\nu`$ is below the number of positive signs of $`Z`$;
2. $`s(i)=1`$ for some $`i\in n`$, and $`|b|+\#t^{-1}(-1)=\#s^{-1}(-1)`$;
3. $`\delta=\nu\,\upsilon_{U(1)}^{|b|}`$;
4. $`T`$ is invertible, and its adelic image is not [represented](../definitions/grh_represented_by.md) by $`\mathrm{diag}(-1)`$ at every infinite place;
5. $`D`$ has integrable terms for $`(Y,\delta,\delta,f,g)`$: with $`\theta^D(x;g,h)`$ the [theta kernel term](../definitions/grh_theta_term.md) and $`\mu_Y`$ the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md),

```math
\int_{G(E,s)}\sum_{x\in\mathrm{Mat}_{n\times b}(E)}\bigl|\theta^D(x;g,h)\bigr|\,d\mu_Y(h)<\infty.
```

Let $`F=\int_{[U(Y)]}\theta^{X,Y}_{\delta,\delta}(f)`$ be the [theta integral](../definitions/grh_theta_integral.md), a function on $`G(E,r)`$. Then

```math
F^D_{\jmath T}(g)=0,
```

where $`F^D_{\jmath T}(g)`$ is the Fourier coefficient of $`F`$ along the centre of the radical of $`D`$: the [mean](../definitions/grh_quot_mean.md) over adelic $`b\times b`$ matrices $`u`$ modulo the rational matrices of $`\psi_E(\mathrm{tr}(\jmath Tu))\,F(\mathsf z_D(u)g)`$, with $`\psi_E`$ the [standard additive character](../definitions/grh_std_add_char.md) and $`\mathsf z_D(u)`$ the element of the centre of the unipotent radical of the stabiliser of the isotropic frame of $`D`$ attached to $`u`$.

## Proof

Notation. $`J_Y`$ and $`x_Y`$ are the Gram matrix and the adelic point of $`Y`$, and $`J_s=\mathrm{diag}(s)`$ is the complex sign matrix on $`n`$. Put $`n_\pm=\{k\in n:s(k)=\pm1\}`$ and $`a_\pm=\{j\in a:t(j)=\pm1\}`$. Write $`H_0=\mathrm{Hom}(Z,Y)`$ for the [Hom space](../definitions/grh_space_hom.md). Its index set is $`n\times a`$ and its sign at $`(k,j)`$ is $`s(k)t(j)`$. For $`\varphi\in\mathcal S(\mathrm{Hom}(X,Y))`$ and an adelic $`n\times b`$ matrix $`y`$, write $`\varphi[y]=Z_{\mathrm{Hom}(D,Y)}(\varrho(\mathrm{vec}(y\tilde k^\vee))\varphi)\in\mathcal S(H_0)`$ for the mixed-model term. By the definition of the [theta kernel term](../definitions/grh_theta_term.md), $`\theta^D(x;g,h)=\theta_{H_0}\bigl((\omega_{\delta,\delta}(g,h)f)[x_Y^{-1}x_{\mathbb A}]\bigr)`$, where $`\omega_{\delta,\delta}`$ is the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md) of the pair $`(X,Y)`$. Also, $`F`$ is the lift $`\Theta(1)`$ of the constant function $`1`$ in the notation of [the unfolding lemma](grh_gap_centre_coeff_integral_eq_tsum.md): by the definitions of the [theta integral](../definitions/grh_theta_integral.md) and the [pair theta kernel](../definitions/grh_pair_theta.md), both are $`g'\mapsto\int\theta_{\mathrm{Hom}(X,Y)}(\omega_{\delta,\delta}(g',h)f)\,d\mu_Y(h)`$. The constant $`1`$ is continuous and left $`\Gamma_Y`$-invariant, and hypothesis 5 is exactly the integrability hypothesis of those lemmas for $`y=1`$.

**Step 1: no rational frame with Gram matrix $`T`$.** Suppose there is no $`x\in\mathrm{Mat}_{n\times b}(E)`$ with $`x^*J_Yx=T`$. By [Fourier coefficients of a theta lift as a sum of unfolded terms](grh_gap_centre_coeff_integral_eq_tsum.md), applied with $`(W,W_0,V)=(X,Z,Y)`$, $`(a,b)=(\delta,\delta)`$, $`y=1`$ and $`\beta=T`$, the number $`F^D_{\jmath T}(g)`$ is a sum over the empty family. So it is $`0`$. From now on fix $`x\in\mathrm{Mat}_{n\times b}(E)`$ with $`x^*J_Yx=T`$, and put $`x'=x_Y^{-1}x_{\mathbb A}\in\mathrm{Mat}_{n\times b}(\mathbb A_E)`$.

**Step 2: a place where $`T`$ is not negative.** By [the Gram matrix at the point](grh_gram_at_point_eq_map.md) with $`A=B=x`$, $`x'^*J_{s,\mathbb A}x'=(x^*J_Yx)_{\mathbb A}=T_{\mathbb A}`$. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ has component $`J_s`$ at every infinite place, and matrix products are computed componentwise. So for every infinite place $`\tau`$, the complex matrix $`w=x'_\tau`$ (the $`\tau`$-components of the entries of $`x'`$) satisfies
```math
w^*J_sw=T_\tau .
```
By hypothesis 4 there is a place $`\tau`$ with no $`C\in\mathrm{Mat}_{b\times b}(\mathbb C)`$ satisfying $`C^*(-1)C=T_\tau`$ (definition of [representation by a sign matrix](../definitions/grh_represented_by.md) with the constant sign $`-1`$). Fix this $`\tau`$ and $`w=x'_\tau`$. The matrix $`T_\tau=w^*J_sw`$ is Hermitian. Suppose $`v^*T_\tau v\le0`$ for all $`v\in\mathbb C^b`$. Then $`-T_\tau`$ is positive semidefinite, so by the spectral theorem $`-T_\tau=C^*C`$ with $`C=(-T_\tau)^{1/2}`$, and then $`T_\tau=C^*(-1)C`$, a contradiction. Hence some $`v_0`$ has $`v_0^*T_\tau v_0>0`$ (it is real since $`T_\tau`$ is Hermitian). Then $`v=(v_0^*T_\tau v_0)^{-1/2}v_0`$ satisfies $`v^*T_\tau v=1`$. Put $`X_0=wv\in\mathbb C^n`$. Then $`X_0^*J_sX_0=v^*T_\tau v=1`$, so $`X_0\ne0`$.

By hypothesis 2 there is $`i\in n`$ with $`s(i)=1`$; let $`e_i`$ be the $`i`$-th standard basis vector, so $`e_i^*J_se_i=1`$. Apply [Witt's theorem for Hermitian frames](grh_witt_2.md) over $`R=\mathbb C`$ with complex conjugation ($`z=\sqrt{-1}`$ has $`z-\bar z\ne0`$), the invertible Hermitian $`J=J_s`$, and the one-column matrices $`X_0`$, $`e_i`$ (nonzero columns have left inverses). This gives $`u\in U(J_s)`$ with
```math
u\,w\,v=e_i .
```
By hypothesis 1, $`\mu(\tau)<\#(-t)^{-1}(-1)=|a_+|`$. Let $`M\ge0`$ be the integer with $`\mu(\tau)+M+1=|a_+|`$. Let
```math
K_0=\{c\in\mathrm{GL}_n(\mathbb C): c^*c=1,\ cJ_s=J_sc,\ c\,(uw)=uw\}.
```
A unitary matrix lies in $`U(J_s)`$ exactly when it commutes with $`J_s`$. So $`K_0`$ is the subgroup of the group $`U(I_n)\cap U(J_s)`$ fixing $`uw`$, where $`I_n`$ is the identity matrix on $`\mathbb C^n`$; it is a closed subgroup of the compact unitary group, hence a compact group. Let $`\kappa`$ be its Haar probability measure. It is also right invariant: the modular function of $`K_0`$ is a continuous homomorphism to $`(0,\infty)`$, whose image is a compact subgroup of $`(0,\infty)`$, hence $`\{1\}`$. For $`c\in U(J_s)`$ write $`c_\tau\in\prod_{w'\in V_E^\infty}U(J_s)`$ for the family with $`c`$ at $`\tau`$ and $`1`$ elsewhere.

**Step 3: no invariant functional on the Fock space.** Let $`\mathcal F`$ be the [Fock space of the pair](../definitions/grh_pair_fock.md) for $`(Z,Y)`$, on $`\mathbb C^I`$ with $`I=V_E^\infty\times(n\times a)`$ and signs $`\varepsilon(w',k,j)=s(k)t(j)`$, with its $`L^1(\mu_I)`$ norm. Let $`\omega^\infty_{\mu,0}`$ be the [determinant-twisted real Weil representation](../definitions/grh_real_pair_weil.md) with weights $`(\mu,0)`$ of $`G_\infty(E,t)\times G_\infty(E,s)`$ on $`\mathcal F`$. Let $`\varrho`$ be the [Heisenberg operators](../definitions/grh_real_heis_op.md) and $`\varphi^\circ`$ the [vacuum vector](../definitions/grh_vac_vector.md).

*Claim.* Let $`l\colon\mathcal F\to\mathbb C`$ be a bounded linear functional with $`l(\omega^\infty_{\mu,0}(1,c_\tau)\xi)=l(\xi)`$ for all $`c\in K_0`$ and $`\xi\in\mathcal F`$. Then $`l=0`$.

By [bounded maps are determined by vacuum translates](grh_is_vacuum_hom_ext.md) (with $`L=l`$, $`L'=0`$; $`\mathcal F`$ is the vacuum model of its Heisenberg datum by [the definition of the Fock space](../definitions/grh_fock_space.md)), it suffices to show $`l(\varrho(y)\varphi^\circ)=0`$ for every $`y\in\mathbb C^I`$. Fix $`y`$.

(3a) *A unit vector.* Let $`Y_\tau\in\mathrm{Mat}_{n\times a_-}(\mathbb C)`$ have entries $`y(\tau,k,j)`$. Consider the linear map
```math
\phi\colon\mathbb C^n\to\mathbb C^b\times\mathbb C^{a_-}\times\mathbb C^{n_+},\qquad \phi(r)=\bigl((uw)^{\mathsf T}r,\ Y_\tau^{\mathsf T}r,\ r|_{n_+}\bigr).
```
By hypothesis 2 the target has dimension $`|b|+|a_-|+|n_+|=|n_-|+|n_+|=|n|`$. Suppose $`\ker\phi=0`$. Then $`\phi`$ is bijective, so some $`r`$ has $`(uw)^{\mathsf T}r=0`$, $`Y_\tau^{\mathsf T}r=0`$ and $`r_k=1`$ for all $`k\in n_+`$. In particular $`r_i=1`$. But $`r_i=r^{\mathsf T}e_i=r^{\mathsf T}(uw)v=((uw)^{\mathsf T}r)^{\mathsf T}v=0`$, a contradiction. Hence $`\ker\phi\ne0`$; choose $`r\in\ker\phi`$ with $`\sum_k|r_k|^2=1`$. Thus:
- (R1) $`r_k=0`$ for $`k\in n_+`$;
- (R2) $`(uw)^{\mathsf T}r=0`$;
- (R3) $`\sum_kr_ky(\tau,k,j)=0`$ for $`j\in a_-`$;
- (R4) $`r^{\mathsf T}\bar r=1`$.

(3b) *A rank-one unitary.* Put $`P=\bar r\,r^{\mathsf T}`$, the matrix with entries $`\overline{r_k}\,r_{k'}`$. By (R4), $`P^*=P`$, $`P^2=P`$, $`\mathrm{tr}P=1`$, and by (R2), $`P(uw)=\bar r\,(r^{\mathsf T}uw)=0`$. By (R1), $`J_s\bar r=-\bar r`$ and $`r^{\mathsf T}J_s=-r^{\mathsf T}`$, so $`J_sP=-P=PJ_s`$. Moreover $`P_{kk'}=0`$ unless $`k,k'\in n_-`$. For $`\eta\in\mathbb C`$ with $`|\eta|=1`$ put $`c_\eta=1+(\bar\eta-1)P`$. Then
```math
c_\eta^*c_\eta=1+\bigl((\eta-1)+(\bar\eta-1)+|\eta-1|^2\bigr)P=1,
```
$`c_\eta`$ commutes with $`J_s`$, and $`c_\eta(uw)=uw`$. So $`c_\eta\in K_0`$.

(3c) *The action on $`\varrho(y)\varphi^\circ`$.* Let $`A=A_{1,c_{\eta,\tau}}`$ be the block matrix of the real Weil representation: $`(Az)(\tau,k,j)=\sum_{k'}(c_\eta)_{kk'}z(\tau,k',j)`$, and $`A`$ is the identity on the other blocks. Then $`Ay=y+(\bar\eta-1)z`$ with
```math
z(\tau,k,j)=\sum_{k'}P_{kk'}y(\tau,k',j)=\overline{r_k}\sum_{k'}r_{k'}y(\tau,k',j),\qquad z(w',k,j)=0\ (w'\ne\tau).
```
By (R1) and (R3), $`z(\tau,k,j)=0`$ unless $`k\in n_-`$ and $`j\in a_+`$. So $`z`$ is supported on coordinates of sign $`\varepsilon=-1`$.

First, $`\omega(A)\varrho(y)=\varrho(Ay)\omega(A)`$ for the operator $`\omega(A)`$ of the [Weil representation construction](../definitions/grh_weil_rep.md) underlying the [real Weil representation](../definitions/grh_real_weil.md). Indeed, $`\beta`$ is multiplicative in each variable with $`\beta(p,p)=1`$, so $`1=\beta(p+q,p+q)=\beta(p,q)\beta(q,p)`$. Then
```math
(\varrho(p)\varrho(q)\xi)(x)=\beta(p,x)\beta(q,x-p)\xi(x-p-q)=\beta(q,p)^{-1}(\varrho(p+q)\xi)(x),
```
so $`\varrho(p)\varrho(q)=\beta(p,q)\varrho(p+q)`$. Hence, with $`\Delta`$ the multiplier and substituting $`y'\mapsto y'+p`$ (invariance of $`\mu_I`$),
```math
\omega(A)\varrho(p)\xi=\Delta(A)\int\beta(p,y')\xi(y'-p)\,\varrho(Ay')\varphi^\circ\,d\mu_I(y')=\Delta(A)\int\xi(y')\,\beta(p,y')\,\varrho(Ap+Ay')\varphi^\circ\,d\mu_I(y').
```
Since $`A`$ preserves $`\beta`$, $`\beta(p,y')\varrho(Ap+Ay')=\varrho(Ap)\varrho(Ay')`$. The bounded isometric operator $`\varrho(Ap)`$ commutes with the Bochner integral (with the zero convention, integrability of the two integrands is equivalent). So $`\omega(A)\varrho(p)=\varrho(Ap)\omega(A)`$. Since $`\omega^\infty_{\mu,0}(1,c_{\eta,\tau})`$ is a scalar multiple of $`\omega(A)`$, it satisfies the same relation.

Second, $`\varphi^\circ=v_1`$ is the [polynomial vector](../definitions/grh_poly_vector.md) of the constant polynomial $`1`$. Apply [the Weil action on polynomial vectors](grh_real_pair_weil_poly_vector.md) with first sign function $`t`$ (index set $`a`$), second sign function $`s`$ (index set $`n`$), weights $`(\mu,0)`$, first family $`1`$ and second family $`c_{\eta,\tau}`$. These are block diagonal, since $`c_\eta`$ commutes with $`J_s`$. The polynomial $`1`$ is mapped to $`1`$. The principal minors of the identity are $`1`$, and the minors of $`c_{\eta,\tau}`$ at places $`w'\ne\tau`$ are $`1`$. At $`\tau`$, $`\Delta_{s=1}(c_\eta)=1`$ because $`P`$ vanishes on $`n_+`$. On $`n_-`$, $`c_\eta=1+(\bar\eta-1)\bar r_-r_-^{\mathsf T}`$, so by the rank-one determinant formula and (R4)
```math
\Delta_{s=-1}(c_\eta)=1+(\bar\eta-1)\,r^{\mathsf T}\bar r=\bar\eta.
```
Its exponent is $`\mu(\tau)-|a_+|=-(M+1)`$. Hence $`\omega^\infty_{\mu,0}(1,c_{\eta,\tau})\varphi^\circ=\bar\eta^{-(M+1)}\varphi^\circ=\eta^{M+1}\varphi^\circ`$, and
```math
\mathsf F(\eta):=\omega^\infty_{\mu,0}(1,c_{\eta,\tau})\varrho(y)\varphi^\circ=\eta^{M+1}\varrho\bigl(y+(\bar\eta-1)z\bigr)\varphi^\circ .
```
Since $`c_\eta\in K_0`$, the hypothesis on $`l`$ gives $`l(\mathsf F(\eta))=l(\varrho(y)\varphi^\circ)`$ whenever $`|\eta|=1`$.

(3d) *Pointwise formula.* Write $`\zeta(p)_q=\overline{p_q}`$ if $`\varepsilon_q=1`$ and $`\zeta(p)_q=p_q`$ if $`\varepsilon_q=-1`$ (the [holomorphic coordinates](../definitions/grh_hol_coord.md)), and $`\langle p,q\rangle=\sum\overline{p_k}q_k`$. For $`a',x\in\mathbb C^I`$, by the formulas for $`\beta`$ and $`\varphi^\circ`$ in [the Heisenberg operators](../definitions/grh_real_heis_op.md),
```math
\beta(a',x)\varphi^\circ(x-a')=\varphi^\circ(x)\varphi^\circ(a')\exp\Bigl(\tfrac12\sum_q\bigl(\varepsilon_q(\overline{x_q}a'_q-\overline{a'_q}x_q)+\overline{a'_q}x_q+\overline{x_q}a'_q\bigr)\Bigr)=\varphi^\circ(x)\varphi^\circ(a')e^{\langle\zeta(a'),\zeta(x)\rangle}.
```
Indeed, the $`q`$-th summand is $`\overline{x_q}a'_q`$ if $`\varepsilon_q=1`$ and $`\overline{a'_q}x_q`$ if $`\varepsilon_q=-1`$. Let $`|\eta|=1`$ and $`y'=y+(\bar\eta-1)z`$. For each $`j`$ the vector $`z_j=(z(\tau,k,j))_k`$ equals $`Py_j`$, with $`P`$ an orthogonal projection. So $`|y_j+(\bar\eta-1)Py_j|^2=|(1-P)y_j|^2+|\bar\eta Py_j|^2=|y_j|^2`$, hence $`\varphi^\circ(y')=\varphi^\circ(y)`$. Since $`z`$ lives on coordinates with $`\varepsilon=-1`$, $`\zeta(y')=\zeta(y)+(\bar\eta-1)z`$, so $`\langle\zeta(y'),\zeta(x)\rangle=\langle\zeta(y),\zeta(x)\rangle+(\eta-1)b(x)`$ with $`b(x)=\sum_q\overline{z_q}x_q`$. Therefore
```math
\mathsf F(\eta)(x)=G(x)\,\eta^{M+1}e^{\eta b(x)},\qquad G(x)=\varphi^\circ(x)\varphi^\circ(y)\exp\bigl(\langle\zeta(y),\zeta(x)\rangle-b(x)\bigr).
```

(3e) *Averaging over roots of unity.* For $`N\ge1`$ let $`\eta_q=e^{2\pi\sqrt{-1}q/N}`$ and $`\Phi_N=\frac1N\sum_{q=0}^{N-1}\mathsf F(\eta_q)\in\mathcal F`$. By (3c), $`l(\Phi_N)=l(\varrho(y)\varphi^\circ)`$. Expanding the exponential and using the identity, valid for every integer $`d`$, that $`\frac1N\sum_q\eta_q^{d}`$ is $`1`$ if $`N\mid d`$ and $`0`$ otherwise,
```math
\Phi_N(x)=G(x)\sum_{m\ge0,\ N\mid M+1+m}\frac{b(x)^m}{m!}.
```
Since $`M+1+m\ge1`$, the condition forces $`m\ge N-M-1`$, so $`|\Phi_N(x)|\le|G(x)|\sum_{m\ge N-M-1}|b(x)|^m/m!`$. This tends to $`0`$ for each $`x`$ and is bounded by $`|G(x)|e^{|b(x)|}`$. Now $`|\zeta(p)|=|p|`$, and by Cauchy–Schwarz $`|G(x)|e^{|b(x)|}\le\varphi^\circ(y)\exp(-|x|^2/2+(|y|+2|z|)|x|)`$, which is $`\mu_I`$-integrable. By dominated convergence $`\|\Phi_N\|_1\to0`$. Hence $`|l(\varrho(y)\varphi^\circ)|=|l(\Phi_N)|\le\|l\|\,\|\Phi_N\|_1\to0`$, which proves the claim.

**Step 4: unfolding to the stabiliser.** $`T=x^*J_Yx`$ is invertible by hypothesis 4. Let $`S\le G(E,s)`$ be the group of the $`x_Y^{-1}\gamma x_Y`$ ([rational embedding](../definitions/grh_rat_embed.md)) with $`\gamma\in U(J_Y)(E)`$ and $`\gamma x=x`$. By [Fourier coefficients of a theta lift as periods over stabilisers](grh_gap_centre_coeff_eq_integral_stabilizer.md), applied with $`(W,W_0,V)=(X,Z,Y)`$, $`(a,b)=(\delta,\delta)`$, $`y=1`$ and $`x_0=x`$, the function $`\mathcal F_\theta(h)=\theta^D(x;g,h)`$ is left $`S`$-invariant and
```math
F^D_{\jmath T}(g)=\int_{G(E,s)}\mathcal F_\theta\,d(\beta_S\mu),
```
where $`\mu`$ is the Haar measure of $`G(E,s)`$ and $`\beta_S\mu`$ the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md).

*Claim A (continuity in the second variable).* Let $`W\in\{X,Z\}`$ be one of the two pointed spaces, with sign function $`r_W`$, let $`a',b'\in\widehat{[U(1)]}`$, let $`g'\in G(E,r_W)`$ and $`\varphi\in\mathcal S(\mathrm{Hom}(W,Y))`$. Then $`h\mapsto\omega_{a',b'}(g',h)\varphi`$ is continuous from $`G(E,s)`$ to $`\mathcal S(\mathrm{Hom}(W,Y))`$.

*Proof of Claim A.* Put $`H_W=\mathrm{Hom}(W,Y)`$, with sign function $`t_W`$. By the definition of the [determinant-twisted Weil representation](../definitions/grh_pair_weil.md),
```math
\omega_{a',b'}(g',h)\varphi=a'(\det h)\,b'(\det g')^{-1}\,\omega_{H_W}\bigl(\rho_{\mathrm{Hom}}(g',h)\bigr)\varphi ,
```
where $`\omega_{H_W}`$ is the [adelic Weil representation](../definitions/grh_space_omega.md) of $`G(E,t_W)`$ on $`\mathcal S(H_W)`$. The matrix entries of $`h`$ depend continuously on $`h`$, and $`\det h`$ is a polynomial in them, so $`h\mapsto\det h`$ is continuous into the norm-one ideles; since $`a'`$ is a continuous character, the scalar factor is continuous in $`h`$. The element $`\rho_{\mathrm{Hom}}(g',h)`$ is represented by $`h\otimes(g'^{-1})^{\mathsf T}`$, whose entries are products of entries of $`h`$ with fixed adeles, so $`h\mapsto\rho_{\mathrm{Hom}}(g',h)`$ is continuous. It therefore suffices to show that $`k\mapsto\omega_{H_W}(k)\varphi`$ is continuous on $`G(E,t_W)`$. By definition (the [Weil representation construction](../definitions/grh_weil_rep.md) for the adelic multiplier action),
```math
\omega_{H_W}(k)\varphi=\Delta(k)\int\varphi(y)\,\varrho(k\cdot y)\varphi^\circ\,d\mu_{\mathbb A}(y),
```
where $`\Delta`$ is continuous and $`(k,y)\mapsto k\cdot y`$ is jointly continuous, both by the requirements on a multiplier action, $`\varrho(z)u(x)=\beta(z,x)u(x-z)`$ is the Heisenberg operator and $`\varphi^\circ`$ the vacuum. Each $`\varrho(z)`$ is an isometry of the $`L^1(\mu_{\mathbb A})`$ norm, because $`|\beta|=1`$ and $`\mu_{\mathbb A}`$ is translation invariant. The map $`z\mapsto\varrho(z)\varphi^\circ`$ is continuous: for $`z\to z_0`$,
```math
\|\varrho(z)\varphi^\circ-\varrho(z_0)\varphi^\circ\|_1\le\int|\varphi^\circ(x-z)-\varphi^\circ(x-z_0)|\,d\mu_{\mathbb A}(x)+\int|\beta(z,x)-\beta(z_0,x)|\,|\varphi^\circ(x-z_0)|\,d\mu_{\mathbb A}(x).
```
The first term tends to $`0`$ by continuity of translation in $`L^1`$ of a locally compact abelian group (Folland, *A Course in Abstract Harmonic Analysis*, Prop. 2.41), and the second by dominated convergence, since $`\beta`$ is continuous of modulus one and $`\varphi^\circ`$ is integrable. The group $`G(E,t_W)`$ is second countable, so it suffices to test sequences $`k_m\to k`$. The integrands $`y\mapsto\varphi(y)\varrho(k_m\cdot y)\varphi^\circ`$ converge pointwise to $`y\mapsto\varphi(y)\varrho(k\cdot y)\varphi^\circ`$ and are dominated in norm by the integrable function $`|\varphi(y)|\,\|\varphi^\circ\|_1`$. By dominated convergence for Bochner integrals the integrals converge, and with the continuity of $`\Delta`$ this gives $`\omega_{H_W}(k_m)\varphi\to\omega_{H_W}(k)\varphi`$. This proves Claim A.

$`\mathcal F_\theta`$ is continuous: $`h\mapsto\omega_{\delta,\delta}(g,h)f`$ is continuous by Claim A (with $`W=X`$). Then $`\varphi\mapsto\theta_{H_0}(\varphi[x'])`$ is continuous linear, as a composite of the isometric $`\varrho`$, the continuous [zero term](../definitions/grh_splitting_zero_term.md) and the continuous [theta functional](../definitions/grh_space_theta.md). $`S`$ is discrete: it lies in the image of $`\mathrm{GL}_n(E)`$ under conjugation by $`x_Y`$, and $`E`$ is discrete in $`\mathbb A_E`$.

Let $`\mathcal H=\{h\in G(E,s):\mathrm{mat}(h)\,x'=x'\}`$, with $`\mathrm{mat}`$ the [adelic matrix](../definitions/grh_g_mat.md). It is a subgroup, and closed as the preimage of a point under the continuous map $`h\mapsto\mathrm{mat}(h)x'`$. Also $`S\le\mathcal H`$: if $`\gamma x=x`$, then $`(x_Y^{-1}\gamma_{\mathbb A}x_Y)x'=x_Y^{-1}(\gamma x)_{\mathbb A}=x'`$.

**Step 5: the average over a compact subgroup of $`\mathcal H`$.** For $`c\in K_0`$ put $`j(c)=((u^{-1}cu)_\tau,1)\in G(E,s)`$ (finite component $`1`$), and $`U=((u^{-1})_\tau,1)`$. Since $`u,c\in U(J_s)`$, these lie in $`G(E,s)`$, and $`c\mapsto j(c)`$ is a continuous injective homomorphism. Moreover $`j(c)\in\mathcal H`$: its matrix is the identity away from $`\tau`$, and $`u^{-1}cu\,w=u^{-1}c(uw)=u^{-1}uw=w=x'_\tau`$. So $`j(K_0)`$ is a compact subgroup of $`\mathcal H`$. Also, for $`c,c'\in K_0`$, comparing $`\tau`$-components,
```math
j(c)\,U\,(c'_\tau,1)=\bigl((u^{-1}cc')_\tau,1\bigr)=j(cc')\,U .
```
Fix $`s_0\in\mathcal H`$ and $`h_0\in G(E,s)`$. Put $`\varphi=\omega_{\delta,\delta}(g,h_0)f`$. Since $`(g,s_0j(c)h_0)=(1,s_0j(c))(g,h_0)`$, we have $`\omega_{\delta,\delta}(g,s_0j(c)h_0)f=\omega_{\delta,\delta}(1,s_0j(c))\varphi`$. Apply [the source mixed term of a Levi element](grh_gap_source_term_levi.md) with $`(V,V_0,T)=(X,Z,Y)`$, $`(a,b)=(\nu,\delta)`$, $`m=1`$, $`g_0=1`$, $`h=s_0j(c)`$ and the adelic matrix $`x'`$. The [Levi homomorphism](../definitions/grh_splitting_levi.md) gives $`m_D(1,1)=1`$; hypothesis 3 gives $`\nu\upsilon_{U(1)}^{|b|}=\delta`$; the scalar factor is $`1`$ for $`m=1`$; and $`(s_0j(c))^{-1}x'=x'`$ because $`s_0j(c)\in\mathcal H`$. The result is
```math
(\omega_{\delta,\delta}(1,s_0j(c))\varphi)[x']=\omega_{\nu,\delta}(1,s_0j(c))\,\psi,\qquad \psi=\varphi[x']\in\mathcal S(H_0),
```
where now $`\omega_{\nu,\delta}`$ is the Weil representation of the pair $`(Z,Y)`$. With $`\psi'=\omega_{\nu,\delta}(1,U^{-1})\psi`$ we get
```math
\mathcal F_\theta(s_0\,j(c)\,h_0)=\Lambda(c)\psi',\qquad \Lambda(c)=\theta_{H_0}\circ\omega_{\nu,\delta}(1,s_0j(c)U).
```
For each $`\xi\in\mathcal S(H_0)`$, $`c\mapsto\Lambda(c)\xi`$ is continuous on the compact $`K_0`$ (Claim A with $`W=Z`$, continuity of $`j`$, and continuity of $`\theta_{H_0}`$), hence bounded and $`\kappa`$-integrable. By the uniform boundedness principle on the Banach space $`\mathcal S(H_0)`$, $`B=\sup_c\|\Lambda(c)\|<\infty`$. So
```math
L(\xi)=\int_{K_0}\Lambda(c)\xi\,d\kappa(c)
```
is a bounded linear functional with $`\|L\|\le B`$, and $`\int_{K_0}\mathcal F_\theta(s_0j(c)h_0)\,d\kappa(c)=L(\psi')`$.

**Step 6: $`L=0`$.** We use [vanishing on projection-fixed vectors from polynomial vacuum tests](grh_ext_integrated.md) for the space $`H_0`$, with the empty set of finite places and target $`\mathbb C`$. For the empty set of places the idempotent $`e_\emptyset`$ is $`0`$ and $`F_{H_0}(0)=\mathrm{id}`$; $`\mu_L`$ is a probability measure, so the [averaging operator](../definitions/grh_proj_on.md) $`P^\emptyset`$ is the identity. Thus every $`\xi`$ satisfies $`P^\emptyset\xi=\xi`$, and it suffices to show the following: for every polynomial $`Q`$ and every $`y_f`$, $`L(I(v_Q)f_0)=0`$ with $`f_0=\varrho_f(y_f)\varphi^\circ_{H_0}`$, where $`I`$ is the [integrated archimedean action](../definitions/grh_integrated.md) of $`H_0`$. The archimedean model of $`H_0`$ is the Fock space $`\mathcal F`$ of Step 3: index set $`V_E^\infty\times(n\times a)`$, signs $`s(k)t(j)`$. Fix $`f_0`$ and put $`l(\xi)=L(I(\xi)f_0)`$, a bounded linear functional on $`\mathcal F`$. For $`c'\in K_0`$ and $`\xi\in\mathcal F`$, [equivariance of Heisenberg integration for the right factor](grh_pair_weil_integrated_right.md) (for the pair $`(Z,Y)`$, writing $`\mu_\nu`$ for the weight of $`\nu`$ in the statement) gives $`I(\omega^\infty_{\mu_\nu,0}(1,c'_\tau)\xi)f_0=\omega_{\nu,\delta}(1,(c'_\tau,1))I(\xi)f_0`$. Hence, by the multiplicativity of $`\omega_{\nu,\delta}`$, the identity of Step 5, and right invariance of $`\kappa`$,

```math
l(\omega^\infty_{\mu_\nu,0}(1,c'_\tau)\xi)=\int_{K_0}\theta_{H_0}\bigl(\omega_{\nu,\delta}(1,s_0j(cc')U)I(\xi)f_0\bigr)\,d\kappa(c)=\int_{K_0}\Lambda(c)\,I(\xi)f_0\,d\kappa(c)=l(\xi).
```

By the Claim of Step 3, $`l=0`$; in particular $`L(I(v_Q)f_0)=0`$. Hence $`L=0`$, and by Step 5
```math
\int_{K_0}\mathcal F_\theta(s_0\,j(c)\,h_0)\,d\kappa(c)=0=0\cdot\mathcal F_\theta(s_0h_0)\qquad(s_0\in\mathcal H,\ h_0\in G(E,s)).
```

**Step 7: conclusion.** Write $`G=G(E,s)`$; it is Hausdorff, locally compact and second countable. The subgroup $`\mathcal H`$ is closed, so it is again Hausdorff, locally compact and second countable; let $`\nu_{\mathcal H}`$ be a left Haar measure on it. The subgroup $`S\le\mathcal H`$ is discrete (Step 4), hence countable. By Step 6 we know

```math
\int_{K_0}\mathcal F_\theta(s_0\,j(c)\,h_0)\,d\kappa(c)=0\qquad(s_0\in\mathcal H,\ h_0\in G).
```

*Claim B (vanishing by the mean condition).* Under this condition, $`\int_G\mathcal F_\theta\,d(\beta_S\mu)=0`$.

*Proof of Claim B.* (B1) *Right translation by $`j(c)`$ preserves $`\nu_{\mathcal H}`$.* Right translation by $`b\in\mathcal H`$ maps $`\nu_{\mathcal H}`$ to $`\Delta_{\mathcal H}(b)^{\pm1}\nu_{\mathcal H}`$, with $`\Delta_{\mathcal H}`$ the continuous modular homomorphism $`\mathcal H\to(0,\infty)`$. On the compact subgroup $`j(K_0)`$ its image is a compact subgroup of $`(0,\infty)`$, hence $`\{1\}`$.

(B2) *A cutoff for $`\mathcal H`$ acting on $`G`$.* Let $`\nu'`$ be the image of $`\nu_{\mathcal H}`$ under inversion; it is right invariant, nonzero, and finite on compact sets. Since $`G`$ is locally compact and second countable, it is the union of compact sets $`K_1\subseteq K_2\subseteq\cdots`$. For $`x\in G`$ put $`A_m(x)=\{h\in\mathcal H:hx\in K_m\}=\mathcal H\cap K_mx^{-1}`$. It is compact because $`\mathcal H`$ is closed, so $`\nu'(A_m(x))<\infty`$. The $`A_m(x)`$ increase to $`\mathcal H`$, and $`\nu'(\mathcal H)>0`$, so there is a least $`m(x)`$ with $`\nu'(A_{m(x)}(x))>0`$. For $`h\in\mathcal H`$, $`A_m(hx)=A_m(x)h^{-1}`$, so by right invariance $`\nu'(A_m(hx))=\nu'(A_m(x))`$ and $`m(hx)=m(x)`$. Put
```math
\beta(x)=\frac{\mathbf 1_{K_{m(x)}}(x)}{\nu'(A_{m(x)}(x))}.
```
By Tonelli, $`x\mapsto\nu'(A_m(x))`$ is measurable, as the section measure of the Borel set $`\{(h,x):hx\in K_m\}`$; hence $`m(\cdot)`$ and $`\beta`$ are measurable. For every $`x`$, using $`m(hx)=m(x)`$,
```math
\int_{\mathcal H}\beta(hx)\,d\nu'(h)=\frac{\nu'(A_{m(x)}(x))}{\nu'(A_{m(x)}(x))}=1 .
```

(B3) *Fibring $`G`$ over the $`\mathcal H`$-orbits.* Let $`m_0=\beta\mu`$, the measure with density $`\beta`$; it is s-finite because $`\mu`$ is $`\sigma`$-finite. The map $`(z,h)\mapsto hz`$ carries $`m_0\otimes\nu_{\mathcal H}`$ to $`\mu`$. Indeed, for measurable $`A\subseteq G`$, by Tonelli and left invariance of $`\mu`$,
```math
\int_{\mathcal H}\int_G\mathbf 1_A(hz)\beta(z)\,d\mu(z)\,d\nu_{\mathcal H}(h)=\int_G\mathbf 1_A(z)\int_{\mathcal H}\beta(h^{-1}z)\,d\nu_{\mathcal H}(h)\,d\mu(z)=\int_G\mathbf 1_A(z)\int_{\mathcal H}\beta(hz)\,d\nu'(h)\,d\mu(z)=\mu(A).
```

(B3') *Counting-measure cutoffs for $`S`$ in $`G`$ and $`\mathcal H`$.* Let $`K`$ be either $`G`$ or $`\mathcal H`$. Since $`K`$ is locally compact, Hausdorff, and second countable, it is the union of an increasing sequence of compact sets $`K_1\subseteq K_2\subseteq\cdots`$ (each closed, hence Borel). Because $`S`$ is discrete in $`K`$, it is closed in $`K`$ and countable; for every $`x\in K`$ and $`m\ge 1`$, the set $`S\cap K_m x^{-1}`$ is compact and discrete, hence finite, so $`N_m(x)=|S\cap K_m x^{-1}|=\sum_{s\in S}\mathbf 1_{K_m}(sx)`$ is a finite-valued measurable function (as a countable sum of Borel indicators) that is left $`S`$-invariant (evaluate at $`\sigma x`$ for $`\sigma\in S`$ and reindex by $`s\mapsto s\sigma`$). Since $`K=\bigcup_{m\ge 1} K_m`$ and $`1\in S`$, for every $`x\in K`$ there is a least integer $`m(x)\ge 1`$ with $`N_{m(x)}(x)>0`$; left $`S`$-invariance of every $`N_m`$ gives $`m(tx)=m(x)`$ for all $`t\in S`$. Thus the measurable function $`\gamma_0(x)=\mathbf 1_{K_{m(x)}}(x)/N_{m(x)}(x)`$ satisfies $`\sum_{s\in S}\gamma_0(sx)=N_{m(x)}(x)/N_{m(x)}(x)=1`$ for every $`x\in K`$, witnessing the existence of a counting-measure cutoff for $`S`$ in both $`G`$ and $`\mathcal H`$. By the definition of the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md), the chosen densities defining $`\beta_S\mu`$ on $`G`$ and $`\nu_S=\beta_S\nu_{\mathcal H}`$ on $`\mathcal H`$ therefore both satisfy the cutoff property (measurable with orbit sum $`1`$ everywhere).

(B4) *Unfolding in stages.* Suppose $`\int_G\mathcal F_\theta\,d(\beta_S\mu)\ne0`$. Then $`\mathcal F_\theta`$ is $`\beta_S\mu`$-integrable, since otherwise the integral is $`0`$ by convention. It is also continuous, hence measurable, and left $`S`$-invariant (Step 4). Write $`\nu_S=\beta_S\nu_{\mathcal H}`$ for the [cutoff-weighted measure](../definitions/grh_subgroup_qms.md) of $`S`$ in $`\mathcal H`$. Apply [unfolding a quotient integral in stages](grh_integral_quot_measure_stages.md) with the groups $`G`$ and $`\mathcal H`$, the discrete subgroups $`\Gamma=S\le G`$ and $`\Lambda=S\le\mathcal H`$, the Haar measure $`\nu_{\mathcal H}`$, $`Z=G`$ with the s-finite measure $`m_0`$, $`T=\mathrm{id}`$, $`i`$ the inclusion $`\mathcal H\to G`$ (so $`i(\Lambda)=\Gamma`$), and $`V=\mathbb C`$; the measure-preservation hypothesis is (B3). It gives that $`f(z)=\int_{\mathcal H}\mathcal F_\theta(hz)\,d\nu_S(h)`$ is $`m_0`$-integrable with $`\int_Gf\,dm_0=\int_G\mathcal F_\theta\,d(\beta_S\mu)\ne0`$. Hence there is $`z\in G`$ with $`f(z)\ne0`$. Then $`\phi(h)=\mathcal F_\theta(hz)`$ is $`\nu_S`$-integrable on $`\mathcal H`$, since otherwise $`f(z)=0`$ by convention.

(B5) *Right translation by $`k\in j(K_0)`$ on $`S`$-invariant functions.* Let $`\gamma`$ be the cutoff defining $`\nu_S`$, so $`\gamma`$ is measurable and $`\sum_{\sigma\in S}\gamma(\sigma h)=1`$ for all $`h\in\mathcal H`$. If $`\gamma'`$ is any other measurable function with this property and $`\psi\ge0`$ is measurable and left $`S`$-invariant, then, by Tonelli for the countable sum, left invariance of $`\nu_{\mathcal H}`$ under $`\sigma^{-1}\in\mathcal H`$ and $`S`$-invariance of $`\psi`$,
```math
\int\psi\gamma\,d\nu_{\mathcal H}=\sum_{\sigma\in S}\int\psi(h)\gamma(h)\gamma'(\sigma h)\,d\nu_{\mathcal H}(h)=\sum_{\sigma\in S}\int\psi(h)\gamma(\sigma^{-1}h)\gamma'(h)\,d\nu_{\mathcal H}(h)=\int\psi\gamma'\,d\nu_{\mathcal H}.
```
For $`k\in j(K_0)`$ the function $`\gamma_k(h)=\gamma(hk^{-1})`$ has the same property, and (B1) gives $`\int\psi(hk)\gamma(h)\,d\nu_{\mathcal H}(h)=\int\psi(h)\gamma_k(h)\,d\nu_{\mathcal H}(h)`$. Hence $`\int\psi(hk)\,d\nu_S(h)=\int\psi\,d\nu_S`$. Applied to $`|\psi|`$ this shows that $`h\mapsto\psi(hk)`$ is $`\nu_S`$-integrable exactly when $`\psi`$ is. For complex $`\psi`$ with $`\psi\gamma`$ integrable, the same chain of equalities holds (Fubini for the sums, justified by the nonnegative case applied to $`|\psi|`$), so $`\int\psi(hk)\,d\nu_S(h)=\int\psi\,d\nu_S`$.

(B6) *Averaging.* Let $`\Phi(h,c)=\mathcal F_\theta(h\,j(c)\,z)`$ on $`\mathcal H\times K_0`$. It is continuous, hence measurable for the product $`\sigma`$-algebra (both spaces are second countable). The function $`\phi`$ is left $`S`$-invariant, so by (B5) applied to $`|\phi|`$, for each $`c`$, $`\int|\Phi(h,c)|\,d\nu_S(h)=\int|\phi|\,d\nu_S<\infty`$. Since $`\kappa`$ is a probability measure and $`\nu_S`$ is s-finite (it has a density with respect to $`\nu_{\mathcal H}`$), Fubini's theorem applies to $`\Phi`$ and gives
```math
\int_{K_0}\int_{\mathcal H}\Phi(h,c)\,d\nu_S(h)\,d\kappa(c)=\int_{\mathcal H}\int_{K_0}\Phi(h,c)\,d\kappa(c)\,d\nu_S(h).
```
By (B5) applied to $`\phi`$, the inner integral on the left is $`f(z)`$ for every $`c`$, so the left side is $`f(z)`$. On the right, for every $`h\in\mathcal H`$ the inner integral is $`\int_{K_0}\mathcal F_\theta(h\,j(c)\,z)\,d\kappa(c)=0`$ by the displayed condition with $`s_0=h`$ and $`h_0=z`$. So $`f(z)=0`$, a contradiction. This proves Claim B.

By Claim B, $`\int\mathcal F_\theta\,d(\beta_S\mu)=0`$, and by Step 4, $`F^D_{\jmath T}(g)=0`$.

## Formalization

```lean
lemma centreCoeff_eq_zero_of_not_negative {E} [Field E] [CMType E] [H : WeilData E] {a b m n}
  [Fintype a] [Fintype b] [Fintype m] [Fintype n] {r ν} {X : Space E m r} {s} {Y : Space E n s} {t}
  {Z : Space E a t} {D : X.Splitting Z b} {μ ψ δ f g T} [AutChar.HasWeight ν μ ψ] i (hγ : ∀ τ,
  μ τ < negCount (-t)) (ht' : s i = 1) (ht : card b + negCount t = negCount s) (d : δ =
  ν * H.upsilonU1 ^ card b) (h₀ : IsUnit T) (hR : ¬RepresentedBy (-1) (T.map toAdele)) (hi :
  D.HasIntegrableTerms Y δ δ f g) : D.centreCoeff (H.j • T) (thetaIntegral X Y δ δ f) g = 0 :=
```
