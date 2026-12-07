---
type: lemma
title: "The discrete-series projection of a joint harmonic has positive real inner product"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrable_norm_pow_smul_ds_kernel, grh_measure_preserving_haar_u, grh_exists_polar, grh_ds_coeff_polar, grh_weight_minors_unitary_inv, grh_gap_integral_conj_weight_minors_smul, grh_gap_is_k_dominant_lowest_k_type, grh_formal_degree_pos, grh_k_type_norm_sq_pos, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le, grh_integrable_mul_kernel, grh_compact_dual_haar_measure, grh_is_haar_measure_haar_u]
uses_definitions: [grh_fock_dual_pair, grh_fock_space, grh_oscillator_pair, grh_hc_param_2, grh_is_joint_harmonic, grh_ds_kernel, grh_real_inner, grh_oscillator_rep, grh_is_unitary_rep_2, grh_osc_rows, grh_poly_vector, grh_is_harmonic, grh_hc_param_has_gap, grh_has_large_gap, grh_is_match_2, grh_is_joint_highest, grh_lowest_k_type, grh_ds_coeff, grh_formal_degree, grh_weight_minors, grh_k_type_norm_sq, grh_haar_u, grh_haar_k]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "OscillatorPair.re_inner_integratedRep_pos"
  module: "Lib.DiscreteSeries.Theta.LocalThetaCorrespondence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/LocalThetaCorrespondence.lean"
  lines: "33-35"
---

## Statement

Let $`R`$, $`C`$ and $`\iota`$ be finite index sets with $`R`$ nonempty, let $`\varepsilon\colon R\to\mathbb Z^\times`$, $`\varepsilon'\colon C\to\mathbb Z^\times`$ and $`\eta\colon\iota\to\mathbb Z^\times`$ be sign functions, and let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',\iota)`$. Let $`(\pi,\pi')`$ be an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`T`$ on the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\eta`$. Let $`l,l'`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\varepsilon'`$, and let $`\Phi`$ be [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$. Then
```math
\mathrm{Re}\bigl\langle\Phi,\pi(e_l)\Phi\bigr\rangle_{\mathcal F}>0,
```
where $`e_l`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l`$ on $`U(J_\varepsilon)`$, $`\pi(e_l)`$ is the integrated operator given by the Bochner integral $`\pi(e_l)x=\int_{U(J_\varepsilon)}e_l(g)\,\pi(g)x\,d\mu_{J_\varepsilon}(g)`$ for the [Cayley-chart measure](../definitions/grh_haar_u.md), $`\Phi`$ is viewed in $`\mathcal F_\eta`$ as its polynomial vector, and $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ is the [sesquilinear form](../definitions/grh_real_inner.md) of the Fock space.

## Proof

**Step 0 (notation and hypotheses).** Write $`m=|R|\ge1`$ and $`n=|C|`$, so $`|\iota|=mn`$ because $`v_T\colon R\times C\to\iota`$ is a bijection. Put $`G=U(J_\varepsilon)`$ with its [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_J`$ ($`J=J_\varepsilon`$), $`K=K_\varepsilon=G\cap U(m)`$ with its [Haar probability measure](../definitions/grh_haar_k.md) $`dk`$, $`X=\mathcal F_\eta`$, $`B(x,y)=\langle x,y\rangle_{\mathcal F}`$, and $`x_0=v_\Phi\in X`$, the [polynomial vector](../definitions/grh_poly_vector.md) of $`\Phi`$. Let $`\lambda=l/2`$, let $`\Lambda`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type of $`l`$ for $`\varepsilon`$, let $`\mu=\lambda+\rho`$ be the rounded shifted parameter as in [the polar formula](grh_ds_coeff_polar.md), let $`m_w`$ denote [weight minors](../definitions/grh_weight_minors.md), and let $`c=c_\Lambda=\int_K|m_\Lambda(k)|^2\,dk`$ be the [squared](../definitions/grh_k_type_norm_sq.md) $`K`$-type norm. The integrated representation is $`\pi(f)x=\int_Gf(g)\,\pi(g)x\,d\mu_J(g)`$ (Bochner integral), and $`e_\lambda=\deg_\lambda\overline{\psi_\lambda}`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md).

Since $`(\pi,\pi')`$ is an [oscillator pair](../definitions/grh_oscillator_pair.md), $`\pi`$ is an [oscillator representation](../definitions/grh_oscillator_rep.md) for $`T`$. This gives three facts.

- (U) $`\pi`$ is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`B`$ with growth exponent $`A:=|\iota|`$. So $`g\mapsto\pi(g)x`$ is continuous, $`B(\pi(g)x,\pi(g)y)=B(x,y)`$, $`\overline{B(x,y)}=B(y,x)`$, and $`\|\pi(g)\|\le c_0\|g\|^{A}`$ for some constant $`c_0`$.
- (D) The [row oscillator action](../definitions/grh_osc_rows.md) $`\rho_T`$ is the derived action of $`\pi`$ along $`P\mapsto v_P`$.
- (P) $`B(v_P,\pi(z)v_P)`$ is a strictly positive real number whenever $`P\ne0`$, $`P`$ is [harmonic](../definitions/grh_is_harmonic.md) for $`T`$, and $`z\in G`$ is positive definite.

Since $`\Phi`$ is [jointly harmonic](../definitions/grh_is_joint_harmonic.md), the [joint highest weight condition](../definitions/grh_is_joint_highest.md) gives the following. By conjunct 1, $`\Phi\ne0`$. By conjunct 3, $`\partial_{X_{ak}}\partial_{X_{bk}}\Phi=0`$ whenever $`\varepsilon_a\ne\varepsilon_b`$, which says that $`\Phi`$ is harmonic for $`T`$. By conjunct 4, $`\Phi`$ is a $`K`$-highest weight vector of weight $`\Lambda`$ for $`l`$ with respect to $`\rho_T`$. Hence, by (P),

```math
B\bigl(x_0,\pi(z)x_0\bigr)\in(0,\infty)\qquad\text{for every positive definite }z\in G. \qquad(P')
```

**Claim 1 (large gap).** $`l`$ has a [large gap](../definitions/grh_has_large_gap.md) relative to $`A=mn`$, that is, $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h:=500m^3+mn`$.

*Proof.* The row gap condition of the [matching](../definitions/grh_is_match_2.md) says that $`l`$ is injective, that $`l_r+m-1`$ is even for every $`r`$, and that $`|l_r-l_s|\ge2\cdot500(m+n)^3`$ whenever $`\varepsilon_r\ne\varepsilon_s`$. Since $`m\ge1`$, we have $`500(m+n)^3\ge500m^3+1500m^2n\ge500m^3+mn=h`$. So $`2h\le|l_r-l_s|`$ for such $`r,s`$, and $`l`$ has gap $`h`$. $`\square`$

In particular $`l`$ has gap $`h`$, so the cited results that require a gap apply with this $`h`$.

**Step 1 (integral form).**

**Claim 2.** For every $`x\in X`$, the map $`g\mapsto e_\lambda(g)\pi(g)x`$ is Bochner integrable on $`(G,\mu_J)`$.

*Proof.* The diagonal entries of $`J`$ are signs, so $`J^*=J`$ and $`J^2=I`$. By [part 1 of the Cayley-chart measure lemma](grh_compact_dual_haar_measure.md), the volume used in the weighted kernel estimate is $`\mu_J`$ itself. It is a [left Haar measure](grh_is_haar_measure_haar_u.md), so by uniqueness any other left Haar normalization differs by a finite positive factor and gives the same integrable functions. The kernel $`e_\lambda`$ is integrable by the kernel bound cited below with $`C=0`$, hence a.e. strongly measurable. The orbit map $`g\mapsto\pi(g)x`$ is continuous by (U) on the second-countable group $`G`$, so their product is a.e. strongly measurable. Its norm is at most $`c_0\|x\|\,|e_\lambda(g)|\,\|g\|^{A}`$. This bound is integrable by [the integrability of the discrete-series kernel against powers of the norm](grh_gap_integrable_norm_pow_smul_ds_kernel.md), applied with $`C=A`$; its hypotheses ($`R`$ nonempty and the large gap relative to $`A`$) hold by Claim 1. $`\square`$

The space $`X=\mathcal F_\eta`$ is the Gaussian vacuum model on the second-countable additive group $`\mathbb C^\iota`$ with its Borel structure and normalized Lebesgue measure. Thus [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), applies. Indeed, if $`\sum_j\|u_j\|_1<\infty`$ for vectors $`u_j\in X`$, the [pointwise evaluation bound](grh_norm_apply_le.md) gives $`|u_j(y)|\le\|u_j\|_1`$ for every $`y`$. Thus the series converges uniformly to a function $`u`$. Its sum in the ambient $`L^1`$ space is represented almost everywhere by the pointwise sum $`u`$, since Tonelli gives $`\int\sum_j |u_j(y)|\,d\mu_\iota(y)=\sum_j\|u_j\|_1<\infty`$ for the model measure $`\mu_\iota`$, and the $`L^1`$ norm of each tail is bounded by the corresponding tail of this convergent numerical series. For each evaluation point, [multiplication by the vacuum kernel preserves integrability](grh_integrable_mul_kernel.md) for every $`u_j`$. The kernel has modulus at most one, so the sum of the integrals of the absolute values is bounded by $`\sum_j\|u_j\|_1`$. Termwise integration gives the reproducing identity for the sum at every point. The series therefore converges in the model norm, proving completeness. By Claim 2 the Bochner integral defining $`\pi(e_l)x_0`$ exists in $`X`$. The functional $`B(x_0,\cdot)`$ is continuous and linear, so it commutes with the integral, and

```math
B\bigl(x_0,\pi(e_l)x_0\bigr)=\int_GF\,d\mu_J,\qquad F(g):=e_\lambda(g)\,B\bigl(x_0,\pi(g)x_0\bigr),
```

where $`F`$ is $`\mu_J`$-integrable because $`|F(g)|\le\|B\|\,\|x_0\|\,\|e_\lambda(g)\pi(g)x_0\|`$.

**Step 2 (two-sided averaging).**

**Claim 3.** Put $`\nu=dk\otimes dk`$ on $`K\times K`$ and $`A(g)=\int_{K\times K}F(k_1^{-1}gk_2)\,d\nu(k_1,k_2)`$. Then $`A`$ is $`\mu_J`$-integrable and $`\int_GA\,d\mu_J=\int_GF\,d\mu_J`$.

*Proof.* For fixed $`(k_1,k_2)\in K\times K`$, the map $`g\mapsto k_1^{-1}gk_2`$ is a bijection $`G\to G`$ of the form $`g\mapsto agb`$ with $`a=k_1^{-1}`$, $`b=k_2\in\mathrm{GL}`$ and $`b^*Jb=J`$ (because $`k_2\in G`$). By [Haar measure preservation under two-sided multiplication](grh_measure_preserving_haar_u.md), applied with $`J'=J`$ and scalar $`1`$, this map is measurable and preserves $`\mu_J`$. The diagonal sign matrix $`J`$ satisfies $`J^*=J`$ and $`J^2=I`$, so [parts 1 and 6 of the Cayley-chart measure lemma](grh_compact_dual_haar_measure.md) identify the volume on $`G`$ with $`\mu_J`$ and give its $`\sigma`$-finiteness. Indeed, the measurable density $`w_J`$ is finite on $`\Omega_J`$, so intersecting bounded balls with its finite sublevel sets gives a countable cover there by sets of finite weighted measure. The restricted Cayley chart is a measurable embedding, so the images of these sets are measurable and have finite $`\mu_J`$-measure. They cover the chart image, whose complement has pushforward measure zero. Also, $`\nu`$ is a probability measure. Consider $`\Theta(k_1,k_2,g)=(k_1,k_2,k_1^{-1}gk_2)`$, which is continuous, hence measurable, on $`K\times K\times G`$. For a measurable $`E\subseteq K\times K\times G`$, Tonelli gives

```math
(\nu\otimes\mu_J)(\Theta^{-1}E)=\int_{K\times K}\mu_J\bigl(\{g:k_1^{-1}gk_2\in E_{(k_1,k_2)}\}\bigr)\,d\nu=\int_{K\times K}\mu_J\bigl(E_{(k_1,k_2)}\bigr)\,d\nu=(\nu\otimes\mu_J)(E).
```

So $`\Theta`$ preserves $`\nu\otimes\mu_J`$. The function $`f(k_1,k_2,g)=F(g)`$ is $`\nu\otimes\mu_J`$-integrable with integral $`\int_GF`$, because $`\nu(K\times K)=1`$. Hence $`f\circ\Theta`$, $`(k_1,k_2,g)\mapsto F(k_1^{-1}gk_2)`$, is integrable with the same integral. Fubini's theorem, integrating first over $`(k_1,k_2)`$, shows that $`A`$ is $`\mu_J`$-integrable with $`\int_GA=\int f\circ\Theta=\int_GF`$. $`\square`$

**Step 3 (polar expansion).**

**Claim 4.** For every positive definite $`I\times I`$ matrix $`y`$ and every weight $`w\colon I\to\mathbb Z`$, $`m_w(y)`$ is a strictly positive real number.

*Proof.* Every principal submatrix $`y[S,S]`$ of a positive definite matrix is positive definite, so $`\det y[S,S]>0`$; the empty minor is $`1`$. Also $`\det y>0`$. Each factor $`\det y[S_t,S_t]/d_t(y)`$ of $`m_w(y)`$ (where $`d_t(y)=\det y`$ for $`t\le 0`$ and $`d_t(y)=1`$ for $`t>0`$) is therefore a positive real number. A finite product of positive reals is positive, and the convention value $`1`$ is positive too. $`\square`$

Fix $`g\in G`$. By [the polar decomposition](grh_exists_polar.md), $`g=\kappa z`$ with $`\kappa\in K`$ and $`z\in G`$ positive definite. For $`u\in K`$ put $`z_u=u^{-1}zu=u^*zu`$. It lies in $`G`$ (a product of elements of $`G`$) and is positive definite, since $`x^*z_ux=(ux)^*z(ux)>0`$ for $`x\ne0`$. For $`k_1,k_2\in K`$, apply [the polar formula](grh_ds_coeff_polar.md) (with gap $`h`$) to $`p=k_1^{-1}\kappa`$ and $`q=k_2^{-1}`$, so that $`pzq^{-1}=k_1^{-1}\kappa zk_2`$:

```math
\psi_\lambda(k_1^{-1}\kappa zk_2)=\frac1c\int_K\frac{m_\Lambda(k_1^{-1}\kappa u)\,\overline{m_\Lambda(k_2^{-1}u)}}{m_{-\mu}(z_u)}\,du.
```

By Claim 4, $`m_{-\mu}(z_u)>0`$, so conjugation leaves this denominator unchanged. Since $`c,\deg_\lambda`$ are real,

```math
F(k_1^{-1}gk_2)=\frac{\deg_\lambda}{c}\int_K\frac{\overline{m_\Lambda(k_1^{-1}\kappa u)}\,m_\Lambda(k_2^{-1}u)}{m_{-\mu}(z_u)}\,B\bigl(x_0,\pi(k_1^{-1}\kappa zk_2)x_0\bigr)\,du .
```

The integrand is jointly continuous in $`(k_1,k_2,u)\in K^3`$. Indeed, weight minors are continuous on invertible matrices (finite products of minors and of inverse determinants). The map $`u\mapsto m_{-\mu}(u^*zu)^{-1}`$ is continuous because $`m_{-\mu}`$ is continuous and positive on the positive definite matrices $`u^*zu`$. And $`(k_1,k_2)\mapsto B(x_0,\pi(k_1^{-1}\kappa zk_2)x_0)`$ is continuous by the strong continuity in (U). A continuous function on the compact space $`K^3`$ is bounded, hence integrable for the probability measure $`dk^{\otimes3}`$. By Fubini,

```math
A(g)=\int_KI(u)\,du,\qquad I(u)=\frac{\deg_\lambda}{c\,m_{-\mu}(z_u)}\int_{K\times K}\overline{m_\Lambda(k_1^{-1}\kappa u)}\,m_\Lambda(k_2^{-1}u)\,B\bigl(x_0,\pi(k_1^{-1}\kappa zk_2)x_0\bigr)\,d\nu(k_1,k_2),
```

with $`I`$ continuous on $`K`$.

**Step 4 (collapse of the $`K`$-integrals).** Fix $`u\in K`$. The left translation $`(k_1,k_2)\mapsto(\kappa uk_1,uk_2)`$ of $`K\times K`$ preserves $`\nu`$. Under it, $`k_1^{-1}\kappa u\mapsto k_1^{-1}u^{-1}\kappa^{-1}\kappa u=k_1^{-1}`$ and $`k_2^{-1}u\mapsto k_2^{-1}`$, while $`k_1^{-1}\kappa zk_2\mapsto k_1^{-1}u^{-1}\kappa^{-1}\kappa zuk_2=k_1^{-1}z_uk_2`$. Elements of $`K`$ lie in $`G`$, so by [the weight minors of an inverse](grh_weight_minors_unitary_inv.md), $`\overline{m_\Lambda(k_1^{-1})}=m_\Lambda(k_1)`$ and $`m_\Lambda(k_2^{-1})=\overline{m_\Lambda(k_2)}`$. Since $`\pi`$ is multiplicative, and by Fubini on the compact $`K\times K`$ with a continuous integrand,

```math
I(u)=\frac{\deg_\lambda}{c\,m_{-\mu}(z_u)}\int_Km_\Lambda(k_1)\left(\int_K\overline{m_\Lambda(k_2)}\,\varphi_{k_1}\bigl(\pi(k_2)x_0\bigr)\,dk_2\right)dk_1,\qquad\varphi_{k_1}=B\bigl(x_0,\pi(k_1^{-1})\pi(z_u)\,\cdot\,\bigr).
```

Apply [the averaging identity](grh_gap_integral_conj_weight_minors_smul.md) for $`K`$-highest vectors with $`\nu=\Lambda`$, with $`M=\mathbb C[X_i]`$, $`\rho=\rho_T`$, $`\iota=(P\mapsto v_P)`$, and $`v=\Phi`$. Its hypotheses hold: $`l`$ has gap $`h`$ (Claim 1); (U) and (D) hold; $`\Phi`$ is $`K`$-highest of weight $`\Lambda`$ (Step 0); and $`\Lambda`$ is $`K`$-dominant for the order $`-l`$ by [the dominance of the lowest](grh_gap_is_k_dominant_lowest_k_type.md) $`K`$-type. For each continuous linear functional $`\varphi`$ on $`X`$ it gives

```math
\int_K\overline{m_\Lambda(k)}\,\varphi\bigl(\pi(k)x_0\bigr)\,dk=c\,\varphi(x_0). \qquad\text{(H)}
```

With $`\varphi=\varphi_{k_1}`$, the inner integral is $`c\,B(x_0,\pi(k_1^{-1})w)`$, where $`w:=\pi(z_u)x_0`$.

**Claim 5 (unitarity in adjoint form).** $`B(x,\pi(k^{-1})y)=B(\pi(k)x,y)`$ for all $`k\in G`$ and $`x,y\in X`$.

*Proof.* By invariance (U) applied with $`k`$, $`B(\pi(k)x,y)=B(\pi(k)x,\pi(k)\pi(k^{-1})y)=B(x,\pi(k^{-1})y)`$. $`\square`$

**Claim 6 (left averaging).** For every $`w\in X`$, $`\int_Km_\Lambda(k)\,B(x_0,\pi(k^{-1})w)\,dk=c\,B(x_0,w)`$.

*Proof.* By Claim 5 and Hermitian symmetry (U), $`B(x_0,\pi(k^{-1})w)=B(\pi(k)x_0,w)=\overline{B(w,\pi(k)x_0)}`$. Complex conjugation commutes with the integral of a continuous function on $`K`$. Using (H) with the continuous linear functional $`\varphi=B(w,\cdot)`$, and $`c\in\mathbb R`$,

```math
\int_Km_\Lambda(k)\,B(x_0,\pi(k^{-1})w)\,dk=\overline{\int_K\overline{m_\Lambda(k)}\,B(w,\pi(k)x_0)\,dk}=\overline{c\,B(w,x_0)}=c\,B(x_0,w).\qquad\square
```

Applying Claim 6 to the outer integral gives

```math
I(u)=\frac{\deg_\lambda}{c\,m_{-\mu}(z_u)}\cdot c\cdot c\,B\bigl(x_0,\pi(z_u)x_0\bigr)=\frac{\deg_\lambda\,c}{m_{-\mu}(z_u)}\,B\bigl(x_0,\pi(z_u)x_0\bigr).
```

**Step 5 (pointwise positivity).** Four facts give positivity. $`\deg_\lambda>0`$ by [positivity of the formal degree](grh_formal_degree_pos.md), applied with $`R`$ nonempty and the large gap relative to $`mn`$ (Claim 1). $`c>0`$ by [positivity of the squared](grh_k_type_norm_sq_pos.md) $`K`$-type norm. $`m_{-\mu}(z_u)>0`$ by Claim 4. And $`B(x_0,\pi(z_u)x_0)\in(0,\infty)`$ by (P$`'`$), since $`z_u\in G`$ is positive definite. Hence $`I(u)`$ is a positive real number for every $`u\in K`$. $`I`$ is continuous on $`K`$ and $`dk`$ is a probability measure, so $`\mathrm{Re}A(g)=\int_K\mathrm{Re}I(u)\,du>0`$. This holds for every $`g\in G`$.

**Step 6 (conclusion).**

**Claim 7.** $`\mu_J(G)>0`$.

*Proof.* Since $`J`$ is a Hermitian involution, the [Cayley-chart measure](../definitions/grh_haar_u.md) $`\mu_J`$ is [positive on nonempty open sets](grh_is_haar_measure_haar_u.md). The whole group $`G`$ is open in itself and contains the identity, so $`\mu_J(G)>0`$. $`\square`$

**Claim 8.** If $`f`$ is $`\mu_J`$-integrable and $`\mathrm{Re}f(g)>0`$ for every $`g`$, then $`\mathrm{Re}\int_Gf\,d\mu_J>0`$.

*Proof.* $`\mathrm{Re}\int f=\int\mathrm{Re}f\ge0`$. If it were $`0`$, the nonnegative integrable function $`\mathrm{Re}f`$ would vanish $`\mu_J`$-a.e. It is positive everywhere, so $`\mu_J(G)=0`$, contradicting Claim 7. $`\square`$

By Claim 3, $`A`$ is integrable, and by Step 5, $`\mathrm{Re}A>0`$ everywhere. Claim 8, Claim 3 and Step 1 give

```math
\mathrm{Re}\bigl\langle\Phi,\pi(e_l)\Phi\bigr\rangle_{\mathcal F}=\mathrm{Re}\int_GF\,d\mu_J=\mathrm{Re}\int_GA\,d\mu_J>0.\qquad\blacksquare
```

## Formalization

```lean
lemma re_inner_integratedRep_pos : 0 < (realInner Φ (integratedRep π l.dsKernel Φ)).re :=
```
