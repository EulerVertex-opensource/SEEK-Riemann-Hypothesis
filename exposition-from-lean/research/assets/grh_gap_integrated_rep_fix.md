---
type: lemma
title: "The integrated column representation fixes the theta image of a joint harmonic"
status: draft
source:
  kind: note
depends_on: [grh_gap_integrated_rep_fix_of_is_k_highest, grh_gap_integrated_rep_ds_kernel_casimir, grh_gap_re_inner_integrated_rep_pos, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_swap_osc_rows_e, grh_ds_coeff_schur_orthogonality, grh_ds_coeff_inv, grh_ds_coeff_one]
uses_definitions: [grh_fock_dual_pair, grh_oscillator_pair, grh_hc_param_2, grh_is_joint_harmonic, grh_ds_kernel, grh_fock_dual_pair_swap, grh_fock_dual_pair_eta, grh_oscillator_rep, grh_is_unitary_rep_2, grh_fock_space, grh_poly_vector, grh_real_inner, grh_osc_rows, grh_raise_op, grh_lower_op, grh_hc_param_has_gap, grh_has_large_gap, grh_is_match_2, grh_is_joint_highest, grh_is_harmonic, grh_lowest_k_type, grh_casimir_value, grh_ds_coeff, grh_formal_degree, grh_haar_u, grh_exp_u_2]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "OscillatorPair.integratedRep_fix"
  module: "Lib.DiscreteSeries.Theta.LocalThetaCorrespondence"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Theta/LocalThetaCorrespondence.lean"
  lines: "50-67"
---

## Statement

Let $`R`$, $`C`$ and $`I`$ be finite index sets with $`R`$ and $`C`$ nonempty, let $`\varepsilon\colon R\to\mathbb Z^\times`$ and $`\varepsilon'\colon C\to\mathbb Z^\times`$ be signs, let $`T`$ be a [Fock dual pair](../definitions/grh_fock_dual_pair.md) for $`(\varepsilon,\varepsilon',I)`$, and let $`(\Pi,\Pi')`$ be an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`T`$. Let $`l=2\lambda`$ and $`l'=2\lambda'`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\varepsilon'`$, and let $`\Phi`$ be [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T,l,l')`$. Let $`f\colon U(J_{\varepsilon'})\to\mathbb C`$ be a function on the indefinite unitary group such that $`g\mapsto f(g)\lVert g\rVert^{|I|}`$ is integrable, $`\lVert g\rVert`$ being the operator norm, and such that for every $`g\in U(J_{\varepsilon'})`$

```math
\int_{U(J_{\varepsilon'})}f(y)\,e_{\lambda'}(y^{-1}g)\,dy=e_{\lambda'}(g),
```

where $`e_{\lambda'}`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) of $`l'`$. Write $`e_\lambda`$ for the kernel of $`l`$. All group integrals and integrability conditions use the [Cayley-chart measure](../definitions/grh_haar_u.md) on the corresponding group. For $`\Psi=\Pi`$ or $`\Pi'`$ acting on $`U(J_\delta)`$, the integrated operator at each function argument $`\varphi`$ used here is given by the Bochner integral $`\Psi(\varphi)x=\int_{U(J_\delta)}\varphi(g)\,\Psi(g)x\,d\mu_{J_\delta}(g)`$. Put $`v=\Pi(e_\lambda)v_\Phi`$, where $`v_\Phi`$ is the [polynomial vector](../definitions/grh_poly_vector.md) of $`\Phi`$. Then $`\Pi'(f)v=v`$.

## Proof

**Notation.** Put $`m=|R|\ge1`$ and $`n=|C|\ge1`$. Since $`T`$ contains a bijection $`\nu\colon R\times C\to I`$, $`|I|=mn`$. Write $`X_{rc}`$ for the variable $`X_{\nu(r,c)}`$, and let $`A_{rc}`$ and $`B_{rc}`$ be the [raising](../definitions/grh_raise_op.md) and [lowering](../definitions/grh_lower_op.md) operators at $`\nu(r,c)`$ for the [variable signs](../definitions/grh_fock_dual_pair_eta.md) $`\eta_T(\nu(r,c))=\sigma\varepsilon_r\varepsilon'_c`$. For $`\eta=1`$ they are $`A=X\cdot`$ and $`B=\partial`$; for $`\eta=-1`$ they are $`A=-\partial`$ and $`B=X\cdot`$. Let $`\rho=\rho_T`$ be the [row oscillator action](../definitions/grh_osc_rows.md) of $`T`$ and $`\rho'=\rho_{T^{\mathrm{swap}}}`$ that of the [swapped pair](../definitions/grh_fock_dual_pair_swap.md). Write $`E^R_{ab}=\rho(E_{ab})`$ for $`a,b\in R`$ and $`E^C_{ab}=\rho'(E_{ab})`$ for $`a,b\in C`$, and put

```math
\Omega=\sum_{a,b\in R}E^R_{ab}E^R_{ba},\qquad \Omega'=\sum_{a,b\in C}E^C_{ab}E^C_{ba}
```

(products are compositions). For a polynomial $`P`$, $`v_P`$ is its [polynomial vector](../definitions/grh_poly_vector.md) in the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F`$. Write $`\langle\cdot,\cdot\rangle`$ for the [sesquilinear form](../definitions/grh_real_inner.md) of $`\mathcal F`$. Let $`\Lambda,\Lambda'`$ be the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-types of $`l`$ and $`l'`$, and $`\mathrm{cas}`$ the [Casimir value](../definitions/grh_casimir_value.md). All integrals over $`U(J_\delta)`$ are for its [Haar measure](../definitions/grh_haar_u.md). The joint harmonicity of $`\Phi`$ gives the [matching](../definitions/grh_is_match_2.md) of $`(l,l')`$ and the five conjuncts of the [joint highest weight condition](../definitions/grh_is_joint_highest.md). We use conjunct 2 ($`\Phi`$ is $`K`$-highest of weight $`\Lambda'`$ for $`l'`$ in $`\rho'`$) and conjunct 4 ($`\Phi`$ is $`K`$-highest of weight $`\Lambda`$ for $`l`$ in $`\rho`$; in particular $`E^R_{aa}\Phi=\Lambda_a\Phi`$ for all $`a\in R`$).

**Step 0 (standing facts).**

*Claim 0a: $`\mathcal F`$ is complete.* Let $`u_k\in\mathcal F`$ with $`\sum_k\lVert u_k\rVert_{L^1}<\infty`$. The reproducing kernel $`K(y,x)=\beta_{\eta_0}(y,x)\varphi^\circ_\infty(x-y)`$ (where $`\eta_0`$ is the sign function of the common Fock space $`\mathcal F`$ of $`\Pi`$ and $`\Pi'`$) satisfies $`|K|\le1`$. So $`|u_k(x)|=|\int u_kK\,d\mu|\le\lVert u_k\rVert_{L^1}`$ for every $`x`$, and $`s(x)=\sum_ku_k(x)`$ converges absolutely at every point. The partial sums converge in $`L^1`$ (since $`L^1`$ is complete) and pointwise to $`s`$, so $`s`$ is their $`L^1`$ limit. Since $`\sum_k\int|u_kK|\,d\mu<\infty`$, dominated convergence gives $`s(x)=\sum_k\int u_kK\,d\mu=\int sK\,d\mu`$ for every $`x`$. Hence $`s\in\mathcal F`$, and every absolutely summable series in $`\mathcal F`$ converges in $`\mathcal F`$.

*Claim 0b: gaps.* The row gap of the matching says $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`500(m+n)^3`$. Since $`n\ge1`$, $`(m+n)^3\ge m^3+3m^2n\ge m^3+mn`$, so $`500(m+n)^3\ge500m^3+mn`$. A parameter with gap $`h`$ has gap $`h'`$ for every $`h'\le h`$, so $`l`$ has a [large gap](../definitions/grh_has_large_gap.md) relative to $`mn=|I|`$. In the same way, $`l'`$ has gap $`500(n+m)^3\ge500n^3+mn`$ (using $`m\ge1`$), so $`l'`$ has a large gap relative to $`|I|`$.

*Claim 0c: integrated operators.* Let $`\Psi\in\{\Pi,\Pi'\}`$ act through $`U(J_\delta)`$, with growth bound $`\lVert\Psi(g)\rVert\le c_\Psi\lVert g\rVert^{|I|}`$ (an [oscillator representation](../definitions/grh_oscillator_rep.md) is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) with exponent $`|I|`$). Let $`\varphi\colon U(J_\delta)\to\mathbb C`$ be such that $`g\mapsto\varphi(g)\lVert g\rVert^{|I|}`$ is integrable. For each $`x\in\mathcal F`$, the map $`g\mapsto\varphi(g)\Psi(g)x`$ is a.e. strongly measurable, because $`\varphi`$ is a.e. strongly measurable and $`g\mapsto\Psi(g)x`$ is continuous. It is bounded in norm by $`c_\Psi\lVert x\rVert\,|\varphi(g)|\lVert g\rVert^{|I|}`$, so it is Bochner integrable. The map $`x\mapsto\int\varphi(g)\Psi(g)x\,dg`$ is linear, with norm at most $`c_\Psi\int|\varphi|\lVert g\rVert^{|I|}`$, so it is a bounded operator. Hence it is the integrated operator $`\Psi(\varphi)`$. Moreover, for every bounded operator $`S`$ on $`\mathcal F`$, $`S\Psi(\varphi)x=\int\varphi(g)\,S\Psi(g)x\,dg`$, since bounded operators commute with Bochner integrals. This applies to $`\varphi=f`$ (hypothesis), to $`\varphi=e_\lambda`$ (by [integrability](grh_gap_integrable_norm_pow_smul_ds_kernel.md) of $`e_\lambda\lVert g\rVert^{C}`$ with $`A=C=|I|`$ and Claim 0b), and likewise to $`\varphi=e_{\lambda'}`$.

*Claim 0d: swapping.* Swapping twice returns $`T`$: $`(T^{\mathrm{swap}})^{\mathrm{swap}}`$ has sign $`-(-\sigma)=\sigma`$, shifts $`(\gamma,\gamma')`$ and bijection $`(r,c)\mapsto\nu(r,c)`$. So $`(\Pi',\Pi)`$ is an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`T^{\mathrm{swap}}`$: $`\Pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$, $`\Pi`$ is one for $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$, and the commutation condition is symmetric. Next, $`\Phi`$ is jointly harmonic for $`(T^{\mathrm{swap}},l',l)`$. The two gap conditions are exchanged, with the same threshold $`500(m+n)^3`$. The centred parameters of $`T^{\mathrm{swap}}`$ and of its swap are $`\xi'`$ and $`\xi`$. A column $`c`$ and a row $`r`$ are matched for $`T^{\mathrm{swap}}`$ when $`\xi'_c=-\xi_r`$ and $`|n-m|<(-\sigma)\varepsilon'_c\varepsilon_r\xi'_c=\sigma\varepsilon_r\varepsilon'_c\xi_r`$, which is exactly the matching of $`r`$ and $`c`$ for $`T`$. So the row and column conditions are exchanged. The five conjuncts of the joint highest weight condition for $`(T^{\mathrm{swap}},l',l)`$ and weights $`(\Lambda',\Lambda)`$ are, by $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$, conjuncts 1, 4, 5, 2, 3 for $`(T,l,l')`$. The lowest $`K`$-types depend only on the parameter and its signs.

**Step 1 (derived actions of the projected vectors).** Put $`\iota(P)=\Pi(e_\lambda)v_P`$ and $`\iota'(P)=\Pi'(e_{\lambda'})v_P`$; both are $`\mathbb C`$-linear in $`P`$.

*Claim 1: $`\rho'`$ is the derivative of $`\Pi'`$ along $`\iota`$, and $`\rho`$ is the derivative of $`\Pi`$ along $`\iota'`$.* Take $`h\in U(J_{\varepsilon'})`$ and $`x\in\mathcal F`$. By Claim 0c with $`S=\Pi'(h)`$ and the commutation $`\Pi'(h)\Pi(g)=\Pi(g)\Pi'(h)`$,

```math
\Pi'(h)\Pi(e_\lambda)x=\int e_\lambda(g)\,\Pi'(h)\Pi(g)x\,dg=\int e_\lambda(g)\,\Pi(g)\Pi'(h)x\,dg=\Pi(e_\lambda)\Pi'(h)x .
```

Let $`Y`$ satisfy $`Y^*J_{\varepsilon'}+J_{\varepsilon'}Y=0`$, and let $`P`$ be a polynomial. Then $`\Pi'(\exp(tY))\iota(P)=\Pi(e_\lambda)\bigl(\Pi'(\exp(tY))v_P\bigr)`$, with $`\exp`$ the [exponential](../definitions/grh_exp_u_2.md) into $`U(J_{\varepsilon'})`$. Since $`\Pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$, the inner map has derivative $`v_{\rho'(Y)P}`$ at $`t=0`$. Composing with the bounded linear operator $`\Pi(e_\lambda)`$ preserves differentiability, so the derivative is $`\Pi(e_\lambda)v_{\rho'(Y)P}=\iota(\rho'(Y)P)`$. The second assertion is the first one for the oscillator pair $`(\Pi',\Pi)`$ of $`T^{\mathrm{swap}}`$ (Claim 0d), with $`(T^{\mathrm{swap}})^{\mathrm{swap}}=T`$.

**Step 2 (canonical commutation).** *Claim 2: for all variables $`i,j`$, $`A_iA_j=A_jA_i`$, $`B_iB_j=B_jB_i`$, and $`B_iA_j=A_jB_i+\delta_{ij}`$.* Each of $`A_i,B_i`$ is $`\pm`$ multiplication by $`X_i`$ or $`\pm\partial_i`$. For $`i\ne j`$, operators in different variables commute (multiplications commute, partial derivatives commute, and $`\partial_i`$ commutes with multiplication by $`X_j`$), which gives all three identities. For $`i=j`$, the first two identities are trivial. For the third with $`\eta_i=1`$: $`\partial_i(X_iP)=X_i\partial_iP+P`$. With $`\eta_i=-1`$: $`B_iA_iP=-X_i\partial_iP`$, while $`A_iB_iP=-\partial_i(X_iP)=-X_i\partial_iP-P`$, so $`B_iA_i=A_iB_i+1`$.

Since $`\nu`$ is a bijection, the variables $`\nu(r,c)`$ and $`\nu(r',c')`$ coincide exactly when $`(r,c)=(r',c')`$.

**Step 3 (comparison of the two Casimirs on $`\Phi`$).** By definition, $`E^R_{ab}=s_{ab}F_{ab}+\gamma\delta_{ab}`$ with $`F_{ab}=\sum_{c\in C}A_{ac}B_{bc}`$ and $`s_{ab}\in\{1,\sigma\}`$, where $`s_{ab}=s_{ba}`$ and $`s_{aa}=1`$. By [the column action in raising and lowering operators](grh_swap_osc_rows_e.md), $`E^C_{ab}=-s'_{ab}G_{ab}+\gamma'\delta_{ab}`$ with $`G_{ab}=\sum_{r\in R}B_{ra}A_{rb}`$ and $`s'_{ab}\in\{1,\sigma\}`$, $`s'_{ab}=s'_{ba}`$, $`s'_{aa}=1`$; the operators are the same $`A,B`$. Since $`\sigma^2=1`$,

```math
\Omega=\sum_{a,b\in R}F_{ab}F_{ba}+2\gamma\sum_{a\in R}F_{aa}+m\gamma^2,\qquad
\Omega'=\sum_{a,b\in C}G_{ab}G_{ba}-2\gamma'\sum_{a\in C}G_{aa}+n\gamma'^2 .
```

Let $`N=\sum_{r\in R,c\in C}A_{rc}B_{rc}`$. Then $`\sum_aF_{aa}=N`$, and by Claim 2 $`\sum_aG_{aa}=\sum_{a,r}(A_{ra}B_{ra}+1)=N+mn`$.

*Rows.* By Claim 2, $`B_{bc}A_{bd}=A_{bd}B_{bc}+\delta_{cd}`$, so

```math
\sum_{a,b\in R}F_{ab}F_{ba}=\sum_{a,b\in R}\sum_{c,d\in C}A_{ac}B_{bc}A_{bd}B_{ad}=\mathcal Q+mN,\qquad
\mathcal Q=\sum_{a,b\in R}\sum_{c,d\in C}A_{ac}A_{bd}B_{bc}B_{ad}.
```

*Columns.* Fix $`a,b\in C`$ and $`r,s\in R`$. Claim 2 gives $`B_{sb}A_{sa}=A_{sa}B_{sb}+\delta_{ab}`$, $`B_{ra}A_{rb}=A_{rb}B_{ra}+\delta_{ab}`$, and $`B_{ra}A_{sa}=A_{sa}B_{ra}+\delta_{rs}`$. Hence

```math
B_{ra}A_{rb}A_{sa}=A_{rb}A_{sa}B_{ra}+\delta_{rs}A_{rb}+\delta_{ab}A_{sa},
```

and therefore

```math
B_{ra}A_{rb}B_{sb}A_{sa}=B_{ra}A_{rb}A_{sa}B_{sb}+\delta_{ab}B_{ra}A_{rb}
=A_{rb}A_{sa}B_{ra}B_{sb}+\delta_{rs}A_{rb}B_{sb}+\delta_{ab}A_{sa}B_{sa}+\delta_{ab}(A_{ra}B_{ra}+1).
```

Summing over $`r,s\in R`$ and then over $`a,b\in C`$ gives

```math
\sum_{a,b\in C}G_{ab}G_{ba}=\sum_{a,b\in C}\sum_{r,s\in R}A_{rb}A_{sa}B_{ra}B_{sb}+nN+2mN+nm^2 .
```

Rename $`r,s,b,a`$ as $`a,b,c,d`$. Since the $`B`$'s commute, the quartic sum becomes $`\sum A_{ac}A_{bd}B_{ad}B_{bc}=\mathcal Q`$. Therefore

```math
\Omega-\Omega'=(2\gamma+2\gamma'-m-n)\,N+m\gamma^2-n(\gamma'-m)^2 .
```

Finally, $`\sum_{a\in R}E^R_{aa}=N+m\gamma`$, and conjunct 4 gives $`N\Phi=\bigl(\sum_{a\in R}\Lambda_a-m\gamma\bigr)\Phi`$. With the integer

```math
\kappa=(2\gamma+2\gamma'-m-n)\Bigl(\sum_{a\in R}\Lambda_a-m\gamma\Bigr)+m\gamma^2-n(\gamma'-m)^2,
```

we obtain $`\Omega\Phi=\Omega'\Phi+\kappa\Phi`$.

**Step 4 (eigenvalues on the projected vectors).**

(i) Apply [the Casimir lemma for the discrete-series projector](grh_gap_integrated_rep_ds_kernel_casimir.md) to $`n\to R`$, $`\varepsilon`$, $`A=|I|`$, $`l`$ (Claim 0b), $`X=\mathcal F`$ (Claim 0a), $`B=\langle\cdot,\cdot\rangle`$, $`\pi=\Pi`$, $`M`$ the polynomial ring, $`\rho_T`$, and $`P\mapsto v_P`$. The hypotheses hold because $`\Pi`$ is an oscillator representation for $`T`$, which gives unitarity with exponent $`|I|`$ and the derived action $`\rho_T`$ along $`P\mapsto v_P`$. The lemma gives $`\Pi(e_\lambda)v_{\Omega\Phi}=\mathrm{cas}(l)\Pi(e_\lambda)v_\Phi`$. With Step 3 and linearity,

```math
\iota(\Omega'\Phi)=\iota(\Omega\Phi)-\kappa\,\iota(\Phi)=(\mathrm{cas}(l)-\kappa)\,\iota(\Phi).
```

(ii) Apply the same lemma to $`C`$, $`\varepsilon'`$, $`A=|I|`$, $`l'`$, $`\Pi'`$ and $`\rho'`$ along $`P\mapsto v_P`$, using that $`\Pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$. It gives $`\Pi'(e_{\lambda'})v_{\Omega'\Phi}=\mathrm{cas}(l')\Pi'(e_{\lambda'})v_\Phi`$, hence

```math
\iota'(\Omega\Phi)=\kappa\,\iota'(\Phi)+\iota'(\Omega'\Phi)=(\kappa+\mathrm{cas}(l'))\,\iota'(\Phi).
```

(iii) By [positivity of the projected harmonic](grh_gap_re_inner_integrated_rep_pos.md), applied to the oscillator pair $`(\Pi',\Pi)`$ of $`T^{\mathrm{swap}}`$, the nonempty row set $`C`$, and $`\Phi`$ jointly harmonic for $`(T^{\mathrm{swap}},l',l)`$ (Claim 0d), we get $`\mathrm{Re}\langle v_\Phi,\Pi'(e_{\lambda'})v_\Phi\rangle>0`$. Hence $`\iota'(\Phi)\ne0`$.

**Step 5 (rigidity forces equality).** *Claim 5a: in the setting of [the fixing lemma](grh_gap_integrated_rep_fix_of_is_k_highest.md), $`e_\lambda*e_\lambda=e_\lambda`$, that is, $`\int e_\lambda(z)e_\lambda(z^{-1}y)\,dz=e_\lambda(y)`$ for every $`y`$.* Write $`e_\lambda=d\,\overline{\psi_\lambda}`$ with $`d=\deg_\lambda`$ the real [formal degree](../definitions/grh_formal_degree.md) and $`\psi_\lambda`$ the [coefficient](../definitions/grh_ds_coeff.md). By $`\psi_\lambda(g^{-1})=\overline{\psi_\lambda(g)}`$ [↗](grh_ds_coeff_inv.md) applied to $`g=z^{-1}y`$, $`\overline{\psi_\lambda(z^{-1}y)}=\psi_\lambda(y^{-1}z)`$. Hence

```math
\int e_\lambda(z)e_\lambda(z^{-1}y)\,dz=d^2\int\psi_\lambda(y^{-1}z)\,\overline{\psi_\lambda(z)}\,dz .
```

[Schur orthogonality](grh_ds_coeff_schur_orthogonality.md) with $`x=y^{-1}`$ and $`a=1`$ (its hypotheses are the large gap) gives $`d\int\psi_\lambda(y^{-1}z)\overline{\psi_\lambda(z)}\,dz=\psi_\lambda(y^{-1})\psi_\lambda(1)`$. This equals $`\overline{\psi_\lambda(y)}`$ by $`\psi_\lambda(1)=1`$ [↗](grh_ds_coeff_one.md) and the inversion formula. Multiplying by $`d`$ gives $`e_\lambda(y)`$.

*Claim 5b: in the setting of the fixing lemma (without $`f`$), if moreover $`\iota(v)\ne0`$, then $`c=\mathrm{cas}(l)`$.* Take $`f=e_\lambda`$. Then $`g\mapsto e_\lambda(g)\lVert g\rVert^A`$ is integrable by [weighted integrability of the discrete-series kernel](grh_gap_integrable_norm_pow_smul_ds_kernel.md), and $`\int e_\lambda(y)e_\lambda(y^{-1}g)\,dy=e_\lambda(g)`$ by Claim 5a. The fixing lemma gives $`\pi(e_\lambda)\iota(v)=\iota(v)`$. By the Casimir lemma (whose hypotheses are among those of the fixing lemma), $`\pi(e_\lambda)\iota(\Omega v)=\mathrm{cas}(l)\pi(e_\lambda)\iota(v)=\mathrm{cas}(l)\iota(v)`$. On the other hand, $`\pi(e_\lambda)\iota(\Omega v)=\pi(e_\lambda)(c\,\iota(v))=c\,\iota(v)`$. So $`(c-\mathrm{cas}(l))\iota(v)=0`$, and $`\iota(v)\ne0`$ gives $`c=\mathrm{cas}(l)`$.

*Claim 5c: $`\kappa+\mathrm{cas}(l')\le\mathrm{cas}(l)`$.* Suppose instead that $`\mathrm{cas}(l)<\kappa+\mathrm{cas}(l')`$. Apply Claim 5b to $`R`$, $`\varepsilon`$, $`A=|I|`$, $`l`$, $`X=\mathcal F`$, $`B=\langle\cdot,\cdot\rangle`$ and $`\pi=\Pi`$, with $`\rho_T`$ along $`\iota'`$ and $`v=\Phi`$. The hypotheses hold: the large gap by Claim 0b, unitarity because $`\Pi`$ is an oscillator representation, the derived action by Claim 1, $`K`$-highest of weight $`\Lambda`$ by conjunct 4, $`\iota'(\Omega\Phi)=c\,\iota'(\Phi)`$ with $`c=\kappa+\mathrm{cas}(l')\ge\mathrm{cas}(l)`$ by Step 4(ii), and $`\iota'(\Phi)\ne0`$ by Step 4(iii). Claim 5b gives $`\kappa+\mathrm{cas}(l')=\mathrm{cas}(l)`$, a contradiction.

**Step 6 (conclusion).** Apply [the fixing lemma](grh_gap_integrated_rep_fix_of_is_k_highest.md) to $`C`$ (nonempty), $`\varepsilon'`$, $`A=|I|`$, $`l'`$, $`X=\mathcal F`$, $`B=\langle\cdot,\cdot\rangle`$, $`\pi=\Pi'`$, the polynomial ring with $`\rho'`$, the map $`\iota`$, the function $`f`$, $`v=\Phi`$ and $`c=\mathrm{cas}(l)-\kappa`$. Its hypotheses hold:
- the large gap of $`l'`$ relative to $`|I|`$, by Claim 0b;
- unitarity with exponent $`|I|`$, since $`\Pi'`$ is an oscillator representation for $`T^{\mathrm{swap}}`$;
- the derived action $`\rho'`$ along $`\iota`$, by Claim 1;
- the integrability of $`f(g)\lVert g\rVert^{|I|}`$ and $`\int f(y)e_{\lambda'}(y^{-1}g)\,dy=e_{\lambda'}(g)`$, by hypothesis;
- $`\Phi`$ is $`K`$-highest of weight $`\Lambda'`$ for $`l'`$ in $`\rho'`$, by conjunct 2;
- $`\iota(\Omega'\Phi)=(\mathrm{cas}(l)-\kappa)\iota(\Phi)`$, by Step 4(i);
- $`\mathrm{cas}(l')\le\mathrm{cas}(l)-\kappa`$, by Claim 5c.

The lemma gives $`\Pi'(f)\iota(\Phi)=\iota(\Phi)`$, that is, $`\Pi'(f)v=v`$ for $`v=\Pi(e_\lambda)v_\Phi`$. $`\blacksquare`$

## Formalization

```lean
lemma integratedRep_fix {f : _ → ℂ} (hf : Integrable fun g ↦ f g * ‖g.1.1‖ ^ card I) (hr : ∀ g, ∫ y,
    f y * l'.dsKernel (y⁻¹ * g) =
  l'.dsKernel g) : letI v := integratedRep π l.dsKernel Φ; integratedRep π' f v = v :=
```
