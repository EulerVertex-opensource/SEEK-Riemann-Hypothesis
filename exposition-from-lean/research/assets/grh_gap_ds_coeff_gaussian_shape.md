---
type: lemma
title: "Gaussian shape of a discrete-series coefficient near the identity"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_eq_flensted_jensen, grh_flensted_jensen_eq_of_accretive, grh_conj_weight_minors, grh_weight_minors_eq_det_zpow_mul_prod, grh_ds_coeff_of_mem_max_compact_u, grh_gap_norm_ds_coeff_sub_le, grh_measure_ball_le_covering, lib_uniqueness_invariant_measures, lib_schur_unitary_triangularization, grh_norm_weight_minors_sq_le_exp]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_ds_coeff, grh_lowest_k_type, grh_hc_param_has_gap, grh_flensted_jensen, grh_weight_minors, grh_haar_k, grh_principal_minor, grh_lower_mask, grh_int_diagonal]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "dsCoeff_gaussian_shape"
  module: "New.DiscreteSeries.GaussianShape"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/GaussianShape.lean"
  lines: "48-99"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`A,L\in\mathbb N`$ and $`\delta,T\in\mathbb R`$. Let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap](../definitions/grh_has_large_gap.md) relative to $`A`$, with $`|l_a|\le L`$ for every $`a\in n`$, and let $`\Lambda`$ be its [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type and $`\psi_\lambda`$ its [Flensted–Jensen coefficient](../definitions/grh_ds_coeff.md). For a complex $`n\times n`$ matrix $`Y`$ put

```math
\log(1+Y)=\int_0^1(1+sY)^{-1}Y\,ds,
```

with the total matrix inverse (zero for a singular matrix) and the Bochner integral. Let $`g`$ be in the indefinite unitary group $`U(J_\varepsilon)`$ with $`\lVert g-1\rVert_F\le\delta`$ (Frobenius norm), and assume

```math
1\le T,\qquad |n|^2\le T,\qquad |n|^2\log(|n|+L+1)\le T,\qquad \delta T\le10^{-12}.
```

Then there is $`\kappa\in[0,1]`$ with

```math
\left|\frac{\psi_\lambda(g)}{\exp\mathrm{tr}\bigl(\mathrm{diag}(\Lambda)\log(1+(g-1))\bigr)}-\kappa\right|\le\frac{\kappa}{10}+e^{-100T}.
```

## Proof

**Notation.** Write $`N=|n|\ge1`$, $`J=J_\varepsilon=\mathrm{diag}(\varepsilon)`$, $`K=K_\varepsilon=U(J)\cap U(n)`$ with its [Haar probability measure](../definitions/grh_haar_k.md) $`dk`$. Every $`k\in K`$ is unitary and commutes with $`J`$ (from $`k^*Jk=J`$ and $`k^*=k^{-1}`$). Norms $`\lVert\cdot\rVert`$ of matrices are Frobenius norms; $`\lVert\cdot\rVert_{\rm op}`$ is the operator norm on $`\ell^2(n)`$. For $`p\subseteq n`$ let $`P_p=\mathrm{diag}(\mathbf 1_p)`$ be the coordinate projection and $`\Delta_p(Z)=\det Z_{p\times p}`$ the [principal minor](../definitions/grh_principal_minor.md) (empty minor $`1`$). $`[U,V]=UV-VU`$. $`L(Z)=\int_0^1(1+sZ)^{-1}Z\,ds`$ is the matrix of the statement. Put $`\varrho_i=2\rho_\top(i)`$ and $`\varrho^c_i=2\rho_{r_\varepsilon}(i)`$ (the signed counts of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type), $`\mu_i=(\lambda+\rho)_i=\lfloor(l_i+\varrho_i)/2\rfloor`$ and $`\Lambda_i=\mu_i-\varrho^c_i`$. Let $`m_v`$ be the [weight minor](../definitions/grh_weight_minors.md) for an integer vector $`v`$, $`\mathrm{FJ}=\mathrm{FJ}_\lambda`$ the [normalized Flensted–Jensen integral](../definitions/grh_flensted_jensen.md), and

```math
c=\int_K|m_\Lambda(k)|^2\,dk,\qquad w=-\mu,\qquad G_v(Z)=\sum_{i,j\in n}|v_i-v_j|\,|Z_{ij}|^2 .
```

By hypothesis $`l`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h=500N^3+A`$: it is injective, $`l_i+N-1`$ is even, and $`2h\le|l_i-l_j|`$ whenever $`\varepsilon_i\ne\varepsilon_j`$.

**Claim 1 (Frobenius norm).** For complex $`n\times n`$ matrices $`U,V`$: (a) $`\lVert UV\rVert\le\lVert U\rVert\lVert V\rVert`$ and $`|\mathrm{tr}(UV)|\le\lVert U\rVert\lVert V\rVert`$; (b) $`\lVert U\rVert_{\rm op}\le\lVert U\rVert=\lVert U^*\rVert`$; (c) $`\lVert kU\rVert=\lVert Uk\rVert=\lVert U\rVert`$ for unitary $`k`$, and $`\lVert PU\rVert,\lVert UP\rVert\le\lVert U\rVert`$ for an orthogonal projection $`P`$; (d) replacing some entries of $`U`$ by $`0`$, or multiplying entries by signs (for example $`U\mapsto JUJ`$), does not increase $`\lVert U\rVert`$.

*Proof.* (a) By Cauchy–Schwarz, $`|(UV)_{ij}|^2\le\sum_l|U_{il}|^2\sum_l|V_{lj}|^2`$; sum over $`i,j`$. Also $`|\mathrm{tr}(UV)|=|\sum_{i,l}U_{il}V_{li}|\le\lVert U\rVert\lVert V\rVert`$. (b) $`\lVert Ux\rVert^2=\sum_i|\sum_jU_{ij}x_j|^2\le\lVert U\rVert^2\lVert x\rVert^2`$ by Cauchy–Schwarz; the second part is clear. (c) $`\lVert U\rVert^2=\mathrm{tr}(U^*U)`$, and $`\mathrm{tr}((kU)^*kU)=\mathrm{tr}(U^*U)=\mathrm{tr}(k^*U^*Uk)`$. For $`P`$: $`\lVert U\rVert^2=\lVert PU\rVert^2+\lVert(1-P)U\rVert^2`$ since $`\mathrm{tr}(U^*PU)+\mathrm{tr}(U^*(1-P)U)=\mathrm{tr}(U^*U)`$ and $`P^*P=P`$; and $`\lVert UP\rVert=\lVert PU^*\rVert\le\lVert U\rVert`$. (d) is clear entrywise. $`\square`$

**Claim 2 (resolvents).** Let $`\lVert Z\rVert\le\sigma\le\frac12`$. (a) $`1+Z`$ is invertible (so the total inverse is the true inverse) and $`\lVert(1+Z)^{-1}-1\rVert\le2\sigma`$. (b) For $`s\in[0,1]`$ the same holds for $`sZ`$, $`s\mapsto(1+sZ)^{-1}`$ is continuous on $`[0,1]`$, and $`\lVert(1+sZ)^{-1}Z\rVert\le2\sigma`$. (c) For every matrix $`D`$, $`\int_0^1\mathrm{tr}(D(1+sZ)^{-1}Z)\,ds=\mathrm{tr}(D\,L(Z))`$, and $`\lVert L(Z)\rVert\le2\sigma`$.

*Proof.* (a) $`\lVert Z\rVert_{\rm op}\le\frac12`$ by Claim 1(b), so the Neumann series $`\sum_{k\ge0}(-Z)^k`$ converges and inverts $`1+Z`$. Put $`V=(1+Z)^{-1}-1`$; from $`(1+V)(1+Z)=1`$ we get $`V=-Z-VZ`$, so $`\lVert V\rVert\le\sigma+\lVert V\rVert/2`$ and $`\lVert V\rVert\le2\sigma`$. (b) $`\lVert sZ\rVert\le\sigma`$. On $`[0,1]`$, $`\det(1+sZ)\ne0`$ is a polynomial in $`s`$ and the inverse is the adjugate divided by it, hence continuous. With $`V_s=(1+sZ)^{-1}-1`$, $`\lVert(1+sZ)^{-1}Z\rVert\le\lVert Z\rVert+\lVert V_s\rVert\lVert Z\rVert\le\sigma+2\sigma\cdot\frac12`$. (c) The integrand of $`L(Z)`$ is continuous, hence Bochner integrable on $`[0,1]`$; the continuous linear map $`U\mapsto\mathrm{tr}(DU)`$ commutes with the integral, and the norm of the integral is at most $`\int_0^1 2\sigma\,ds`$. $`\square`$

**Claim 3 (determinant).** If $`\lVert Z\rVert\le\frac12`$, then $`\det(1+Z)=\exp\mathrm{tr}L(Z)`$.

*Proof.* By [Schur's unitary triangularization](../library/horn_matrix_analysis/assets/lib_schur_unitary_triangularization.md), $`Z=UTU^*`$ with $`U`$ unitary and $`T`$ upper triangular with diagonal $`\lambda_1,\dots,\lambda_N`$, the eigenvalues of $`Z`$; $`|\lambda_i|\le\lVert Z\rVert_{\rm op}\le\frac12`$. Then $`(1+sZ)^{-1}Z=U(1+sT)^{-1}TU^*`$, and $`(1+sT)^{-1}T`$ is upper triangular with diagonal entries $`\lambda_i/(1+s\lambda_i)`$ (the inverse of an upper triangular matrix with nonzero diagonal is upper triangular with the reciprocal diagonal). By Claim 2(c) with $`D=1`$, $`\mathrm{tr}L(Z)=\sum_i\int_0^1\frac{\lambda_i}{1+s\lambda_i}ds`$. For $`|\lambda|\le\frac12`$ the function $`\varphi(s)=(1+s\lambda)\exp(-\int_0^s\frac{\lambda}{1+\sigma\lambda}d\sigma)`$ has $`\varphi'=0`$ and $`\varphi(0)=1`$, so $`\exp\int_0^1\frac{\lambda}{1+s\lambda}ds=1+\lambda`$. Hence $`\exp\mathrm{tr}L(Z)=\prod_i(1+\lambda_i)=\det(1+T)=\det(1+Z)`$. $`\square`$

**Claim 4 (accretivity).** If $`\lVert Z-1\rVert<1`$, then $`Z`$ and $`Z^*`$ are accretive, that is, $`Z+Z^*`$ is positive definite.

*Proof.* For $`x\ne0`$, $`\langle(Z+Z^*)x,x\rangle=2\lVert x\rVert^2+2\mathrm{Re}\langle(Z-1)x,x\rangle\ge2(1-\lVert Z-1\rVert_{\rm op})\lVert x\rVert^2>0`$ by Claim 1(b). The matrix $`Z^*+Z^{**}`$ is the same. $`\square`$

**Claim 5 (compressed determinant).** Let $`P,Q`$ be orthogonal projections and $`X,Y`$ matrices, and let $`\delta,\gamma\in\mathbb R`$ with

```math
\lVert X\rVert\le\delta\le\tfrac12,\quad\mathrm{tr}([P,Q]Y)=0,\quad\lVert[P,X]-Y\rVert\le\delta\gamma,\quad\lVert Y\rVert\le\gamma,\quad\lVert Q-P\rVert\le\gamma.
```

Then $`\det(1+PX)=\exp\bigl(\mathrm{tr}(Q\,L(X))-\frac14\mathrm{tr}(Y^2)+e\bigr)`$ for some $`e\in\mathbb C`$ with $`|e|\le100\delta\gamma^2`$.

*Proof.* Clearly $`\delta,\gamma\ge0`$, and $`\lVert PX\rVert\le\delta`$ by Claim 1(c). For $`s\in[0,1]`$ put $`W=(1+sX)^{-1}`$, $`V=(1+sPX)^{-1}`$; by Claim 2, $`\lVert W-1\rVert,\lVert V-1\rVert\le2\delta`$. Let $`f(s)=\mathrm{tr}(VPX)-\mathrm{tr}(QWX)+\frac s2\mathrm{tr}(Y^2)`$, continuous on $`[0,1]`$, and $`e=\int_0^1f`$. By Claim 2(c), $`e=\mathrm{tr}L(PX)-\mathrm{tr}(QL(X))+\frac14\mathrm{tr}(Y^2)`$, and by Claim 3, $`\det(1+PX)=\exp\mathrm{tr}L(PX)`$, which is the asserted identity. It remains to show $`|f(s)|\le100\delta\gamma^2`$ for each $`s`$.

Put $`R=1-P`$, $`A=[P,X]`$, $`D=Q-P`$, $`B=WX`$, $`Z=W-1`$, $`E=[P,D]=[P,Q]`$, $`C=D-2PD`$, $`M=[P,B]`$, $`N=ZA+AZ+ZAZ`$.

(i) From $`W(1+sX)=1`$: $`0=[P,W](1+sX)+sWA`$, so $`[P,W]=-sWAW`$. Since $`1-sWX=W`$, $`M=[P,W]X+WA=WA(1-sWX)=WAW=A+N`$.

(ii) $`VP-PW=V\bigl(P(1+sX)-(1+sPX)P\bigr)W=sVPXRW`$. From $`R(1+sPX)=R`$ we get $`RV=R`$, so $`RVP=0`$, i.e. $`VP=PVP`$. Also $`PXR=PA`$ and $`PAP=0`$. Multiplying (ii) by $`X`$ on the right and taking traces, $`\mathrm{tr}(VPX)-\mathrm{tr}(PB)=s\mathrm{tr}(VPAB)`$, using $`VPXR=VPA`$. Write $`\mathrm{tr}(VPAB)=\mathrm{tr}(VPARB)`$ (as $`VPAP=0`$) $`=\mathrm{tr}(VPARBP)+\mathrm{tr}(VPARBR)`$; the last term is $`\mathrm{tr}(RVP\cdot ARB)=0`$. Since $`RMP=-RBP`$, $`\mathrm{tr}(VPARBP)=-\mathrm{tr}(VPARMP)=-\mathrm{tr}(PVPARM)=-\mathrm{tr}(VPARM)=-\mathrm{tr}(VPAM)`$, the last step because $`VPAPM=0`$. Hence

```math
\mathrm{tr}(VPX)-\mathrm{tr}(PB)=-s\mathrm{tr}(PAMV)=-s\mathrm{tr}(PA^2)-s\mathrm{tr}\bigl(PA(M(V-1)+N)\bigr).
```

(iii) $`PA+AP=A`$, so $`\mathrm{tr}(A^2)=2\mathrm{tr}(PA^2)`$.

(iv) $`(P+D)^2=P+D`$ gives $`D^2=D-PD-DP`$, hence $`CD-D=2PDP-PD-DP=EP-PE`$. By cyclicity $`\mathrm{tr}(EM)=\mathrm{tr}(EPB)-\mathrm{tr}(PEB)=\mathrm{tr}((CD-D)B)`$, and with $`\mathrm{tr}(EY)=0`$: $`-\mathrm{tr}(DB)=\mathrm{tr}(E(M-Y))-\mathrm{tr}(CDB)`$.

Since $`\mathrm{tr}(QB)=\mathrm{tr}(PB)+\mathrm{tr}(DB)`$ and $`\mathrm{tr}(A^2)-\mathrm{tr}(Y^2)=\mathrm{tr}((A-Y)(A+Y))`$, (ii)–(iv) give

```math
f(s)=\mathrm{tr}(E(M-Y))-s\mathrm{tr}\bigl(PA(M(V-1)+N)\bigr)-\mathrm{tr}(CDB)-\tfrac s2\mathrm{tr}((A-Y)(A+Y)).
```

Let $`\alpha=\lVert A\rVert\le\lVert Y\rVert+\delta\gamma\le\frac32\gamma`$. By Claim 1: $`\lVert N\rVert\le(4\delta+4\delta^2)\alpha\le6\delta\alpha`$, $`\lVert M\rVert\le4\alpha`$, $`\lVert M-Y\rVert\le\lVert A-Y\rVert+\lVert N\rVert\le\delta\gamma+6\delta\alpha`$, $`\lVert B\rVert=\lVert X+ZX\rVert\le\delta+2\delta^2\le2\delta`$, $`\lVert E\rVert\le2\gamma`$, $`\lVert C\rVert\le3\gamma`$, $`\lVert PA\rVert\le\alpha`$, $`\lVert A+Y\rVert\le\frac52\gamma`$. The four terms are therefore bounded by $`2\gamma\cdot10\delta\gamma=20\delta\gamma^2`$, $`\alpha(8\delta\alpha+6\delta\alpha)\le\frac{63}2\delta\gamma^2`$, $`3\gamma\cdot\gamma\cdot2\delta=6\delta\gamma^2`$ and $`\frac12\delta\gamma\cdot\frac52\gamma`$; the sum is below $`100\delta\gamma^2`$. $`\square`$

**Claim 6 (order facts).** (a) $`l_i+\varrho_i`$ is even, so $`\mu_i=(l_i+\varrho_i)/2`$, and $`l_i< l_j\iff\mu_i<\mu_j`$. (b) $`|\varrho^c_i|\le N-1`$. (c) If $`\varepsilon_i=\varepsilon_j`$ and $`l_i< l_j`$, then $`\Lambda_i\le\Lambda_j`$.

*Proof.* By injectivity, every $`x\ne i`$ is either below or above $`i`$, so $`\varrho_i\equiv N-1\equiv l_i\pmod 2`$; (b) also follows since $`\varrho^c_i`$ is a difference of two counts with sum at most $`N-1`$. Let $`l_i< l_j`$ and let $`m`$ (resp. $`m_c`$) be the number of $`x`$ with $`l_i< l_x< l_j`$ (resp. those with moreover $`\varepsilon_x=\varepsilon_i`$). Passing from $`i`$ to $`j`$, each such $`x`$ changes from above to below, and $`i,j`$ each contribute $`+1`$, so $`\varrho_j-\varrho_i=2m+2`$; if $`\varepsilon_i=\varepsilon_j`$, likewise $`\varrho^c_j-\varrho^c_i=2m_c+2`$. The $`m+2`$ values $`l_i< l_x< l_j`$ are distinct integers of the same parity, so $`l_j-l_i\ge2(m+1)`$. Hence $`\mu_j-\mu_i\ge2>0`$, which with totality of the order gives (a); and in case (c), $`\Lambda_j-\Lambda_i=\frac{l_j-l_i}2+(m+1)-(2m_c+2)\ge2(m-m_c)\ge0`$. $`\square`$

**Claim 7 (two identities for $`\mathrm{FJ}`$).** (a) $`\mathrm{FJ}(1,Z^*)=\overline{\mathrm{FJ}(1,Z)}`$ for every matrix $`Z`$. (b) Let $`u'`$ be a matrix with $`u'_{ij}=0`$ unless $`l_i< l_j`$ and $`\varepsilon_i=\varepsilon_j`$, put $`B=1-u'`$, and let $`Z`$ and $`BZ`$ be accretive. Then $`\mathrm{FJ}(1,BZ)=\mathrm{FJ}(1,Z)`$.

*Proof.* (a) For $`k\in K`$, $`k^*Z^*k=(k^*Zk)^*`$, so by [conjugation of weight minors](grh_conj_weight_minors.md) $`m_w(k^*Z^*k)=\overline{m_w(k^*Zk)}`$. The numerator of the integrand of $`\mathrm{FJ}(1,\cdot)`$ is $`|m_\Lambda(k)|^2\in\mathbb R`$, and conjugation commutes with division (including the convention $`x/0=0`$). So the integrand at $`Z^*`$ is the conjugate of the integrand at $`Z`$; complex conjugation is a real-linear isometry, so one is integrable iff the other is, and the Bochner integrals are conjugate (both $`0`$ in the nonintegrable case). The normalizing constant $`c`$ is real.

(b) In the order of increasing $`l`$, $`u'`$ is strictly upper triangular, so $`\det B=1`$ and $`B`$ is invertible; $`B`$ is block diagonal for the signs. By [independence of the Flensted–Jensen integral from the accretive factorization](grh_flensted_jensen_eq_of_accretive.md), applied with the matrix $`BZ`$, $`a=1`$ and $`b=B`$ (here $`a^{-1}BZ=BZ`$ and $`b^{-1}BZ=Z`$ are accretive), $`\mathrm{FJ}(B,Z)=\mathrm{FJ}(1,BZ)`$. It remains to show $`m_\Lambda(Bk)=m_\Lambda(k)`$ for $`k\in K`$; then the integrands of $`\mathrm{FJ}(B,Z)`$ and $`\mathrm{FJ}(1,Z)`$ coincide. Let $`S_t=\{i:\Lambda_i\ge t\}`$. If $`i\in S_t`$, $`j\notin S_t`$, $`i\ne j`$, then $`B_{ij}=-u'_{ij}=0`$: otherwise $`\varepsilon_i=\varepsilon_j`$ and $`l_i< l_j`$, whence $`\Lambda_i\le\Lambda_j`$ by Claim 6(c), contradicting $`\Lambda_i\ge t>\Lambda_j`$. Hence $`(Bk)_{S_t\times S_t}=B_{S_t\times S_t}k_{S_t\times S_t}`$, and $`B_{S_t\times S_t}`$ is unipotent triangular, so $`\Delta_{S_t}(Bk)=\Delta_{S_t}(k)`$. Also $`\det(Bk)=\det k\ne0`$. With $`M_\Lambda=\sum_i|\Lambda_i|`$, so that $`-M_\Lambda\le\Lambda_i\le M_\Lambda`$, the [product formula for weight minors](grh_weight_minors_eq_det_zpow_mul_prod.md) gives $`m_\Lambda(Bk)=(\det Bk)^{-M_\Lambda}\prod_{-M_\Lambda< t\le M_\Lambda}\Delta_{S_t}(Bk)=m_\Lambda(k)`$. $`\square`$

**Claim 8 (expansion of principal minors).** Let $`g\in U(J)`$, $`X=g-1`$, and $`\delta_0=\lVert X\rVert\le\frac18`$. There is a matrix $`y`$ with $`\psi_\lambda(g)=\mathrm{FJ}(1,y)`$ and $`\det y=\det g`$, such that for every $`p\subseteq n`$ with ($`i\in p`$, $`j\notin p`$ $`\Rightarrow`$ $`l_i< l_j`$) and every $`k\in K`$ there is $`\eta\in\mathbb C`$ with

```math
\Delta_p(k^*yk)=\exp\Bigl(\mathrm{tr}(P_pL(X))+\tfrac14\lVert[P_p,X]\rVert^2+\eta\Bigr),\qquad|\eta|\le200000\,\delta_0\bigl(\lVert[P_p,X]\rVert^2+\lVert[P_p,k]\rVert^2\bigr).
```

*Proof.* Let $`u`$ (resp. $`v`$) keep the entries $`X_{ij}`$ with $`\varepsilon_i=\varepsilon_j`$ and $`l_i< l_j`$ (resp. $`l_j< l_i`$), and set the others to $`0`$; these are the [lower masks](../definitions/grh_lower_mask.md) for $`-l`$ and $`l`$. Put

```math
m=X-u-uX,\qquad y=(1-u)\,g\,(1-v)=1+W,\qquad W=m-v-mv .
```

Then $`(1-u)g=1+m`$. By Claim 1, $`\lVert u\rVert,\lVert v\rVert\le\delta_0`$, $`\lVert m\rVert\le2\delta_0+\delta_0^2`$ and $`\lVert W\rVert\le3\delta_0+3\delta_0^2+\delta_0^3\le4\delta_0\le\frac12`$.

*Step 8.1 ($`\psi_\lambda(g)=\mathrm{FJ}(1,y)`$).* By Claim 4, $`g`$, $`1+m`$, $`y`$ and their adjoints are accretive. Since $`1`$ belongs to the [block-diagonal subalgebra](../definitions/grh_block_diag_alg.md) $`\mathfrak k_{\mathbb C}`$ of matrices commuting with $`J`$, the [formula of the coefficient by an accretive factorization](grh_ds_coeff_eq_flensted_jensen.md) with $`a=1`$ gives $`\psi_\lambda(g)=\mathrm{FJ}(1,g)`$. Claim 7(b) with $`u'=u`$, $`Z=g`$ gives $`\mathrm{FJ}(1,g)=\mathrm{FJ}(1,1+m)`$. The matrix $`u'=v^*`$ satisfies the support condition of Claim 7(b) ($`v^*_{ij}=\overline{v_{ji}}\ne0`$ forces $`l_i< l_j`$, $`\varepsilon_i=\varepsilon_j`$), and $`(1-v^*)(1+m)^*=y^*`$; so $`\mathrm{FJ}(1,y^*)=\mathrm{FJ}(1,(1+m)^*)`$. By Claim 7(a) twice, $`\mathrm{FJ}(1,y)=\overline{\mathrm{FJ}(1,y^*)}=\overline{\mathrm{FJ}(1,(1+m)^*)}=\mathrm{FJ}(1,1+m)=\psi_\lambda(g)`$.

*Step 8.2 (upper sets).* Let $`q\subseteq n`$ satisfy ($`i\in q`$, $`j\notin q`$ $`\Rightarrow`$ $`l_j< l_i`$). Then $`u_{ij}=0`$ and $`v_{ji}=0`$ for $`i\in q`$, $`j\notin q`$. Hence $`((1-u)g)_{q\times q}=(1-u)_{q\times q}g_{q\times q}`$ and $`y_{q\times q}=((1-u)g)_{q\times q}(1-v)_{q\times q}`$; the outer factors are unipotent triangular in the order of $`l`$. So $`\Delta_q(y)=\Delta_q(g)`$; with $`q=n`$, $`\det y=\det g`$.

*Step 8.3 (setup).* Fix $`p`$ and $`k`$ as in the claim; put $`P=P_p`$, $`R=1-P`$, $`Q=kPk^*`$, $`A=[P,X]`$, $`B=[P,u]`$, $`C=[P,v]`$, $`T=A-B-C`$, $`a=\lVert A\rVert`$, $`b=\lVert[P,k]\rVert`$. Since $`([P,Z])_{ij}=(\mathbf 1_p(i)-\mathbf 1_p(j))Z_{ij}`$, $`B`$ and $`C`$ are the corresponding masks of $`A`$, so $`\lVert B\rVert,\lVert C\rVert\le a`$. The diagonal of $`A`$ vanishes and $`l`$ is injective, so $`B+C`$ is the same-sign part of $`A`$ and $`T`$ is its opposite-sign part: $`\lVert T\rVert\le a`$ and $`JTJ=-T`$. Next, $`k[P,k]^*=P-Q`$, so $`\lVert P-Q\rVert=b`$ by Claim 1(c). $`P`$, $`R`$, $`Q`$ are orthogonal projections, and $`P,Q`$ commute with $`J`$.

*Step 8.4 (commutator of $`W`$).* Put $`G=BX+uA`$ and $`H=G+mC-(G+B-A)v`$. Then $`[P,m]=A-B-G`$ and $`[P,W]=[P,m]-C-[P,m]v-mC=T-H`$. By Claim 1, $`\lVert G\rVert\le2\delta_0a`$ and $`\lVert H\rVert\le2\delta_0a+(2\delta_0+\delta_0^2)a+(2\delta_0+2)a\delta_0\le8\delta_0a`$. Hence $`\lVert[R,W]-(-T)\rVert=\lVert H\rVert\le8\delta_0a`$ and $`\lVert[Q,W]-T\rVert\le\lVert[Q-P,W]\rVert+\lVert H\rVert\le8\delta_0b+8\delta_0a`$. Moreover $`\mathrm{tr}([Q,P]T)=0`$: $`[Q,P]`$ commutes with $`J`$, $`J^2=1`$ and $`JTJ=-T`$, so $`\mathrm{tr}([Q,P]T)=\mathrm{tr}(J[Q,P]TJ)=-\mathrm{tr}([Q,P]T)`$.

*Step 8.5 (three applications of Claim 5).* With $`(P,Q,X,Y,\delta,\gamma)`$ equal to $`(R,R,X,-A,\delta_0,a)`$, to $`(R,R,W,-T,4\delta_0,4a)`$ and to $`(Q,P,W,T,4\delta_0,4(a+b))`$, all hypotheses hold by Step 8.3–8.4 (note $`[R,X]=-A`$, $`4\delta_0\le\frac12`$, and the trace condition is vacuous for $`P=Q=R`$). Since $`\det(1+RZ)=\Delta_{n\setminus p}(1+Z)`$ (the rows of $`1+RZ`$ indexed by $`p`$ are unit rows) and $`\det(1+QW)=\det\bigl(k(1+Pk^*Wk)k^*\bigr)=\det(1+Pk^*Wk)=\Delta_p(k^*yk)`$, we obtain $`e_0,e_1,e_2`$ with

```math
\Delta_{n\setminus p}(g)=e^{\mathrm{tr}(RL(X))-\frac14\mathrm{tr}(A^2)+e_0},\quad
\Delta_{n\setminus p}(y)=e^{\mathrm{tr}(RL(W))-\frac14\mathrm{tr}(T^2)+e_1},\quad
\Delta_p(k^*yk)=e^{\mathrm{tr}(PL(W))-\frac14\mathrm{tr}(T^2)+e_2},
```

$`|e_0|\le100\delta_0a^2`$, $`|e_1|\le6400\delta_0a^2`$, $`|e_2|\le6400\delta_0(a+b)^2`$.

*Step 8.6 (combination).* $`n\setminus p`$ is an upper set as in Step 8.2, so $`\Delta_{n\setminus p}(y)=\Delta_{n\setminus p}(g)`$. By Claim 3 and $`\det y=\det g`$, $`e^{\mathrm{tr}L(W)}=e^{\mathrm{tr}L(X)}`$. Multiplying the formulas for $`\Delta_p(k^*yk)`$ and $`\Delta_{n\setminus p}(y)`$ and dividing by the nonzero exponential for $`\Delta_{n\setminus p}(g)`$,

```math
\Delta_p(k^*yk)=\exp\Bigl(\mathrm{tr}(PL(X))+\tfrac14\mathrm{tr}(A^2)-\tfrac12\mathrm{tr}(T^2)+e_2+e_1-e_0\Bigr).
```

*Step 8.7 (quadratic term).* Let $`\tilde V=(1+X)^{-1}-1=g^{-1}-1`$, so $`\lVert\tilde V\rVert\le2\delta_0`$ by Claim 2. From $`g^*Jg=J`$, $`g^*=Jg^{-1}J`$, so $`X^*=J\tilde VJ`$. As in Claim 5(i), $`[P,\tilde V]=-(1+\tilde V)A(1+\tilde V)=-(A+\tilde N)`$ with $`\tilde N=\tilde VA+A\tilde V+\tilde VA\tilde V`$. Since $`P`$ commutes with $`J`$, $`A^*=-[P,X^*]=-J[P,\tilde V]J=J(A+\tilde N)J`$. With $`\tilde J=JAJ`$: $`a^2=\mathrm{tr}(A^*A)=\mathrm{tr}(A\tilde J)+\mathrm{tr}(\tilde N\tilde J)`$. As $`T=(A-\tilde J)/2`$ and $`\mathrm{tr}(\tilde J^2)=\mathrm{tr}(A^2)`$, $`\mathrm{tr}(A^2)-2\mathrm{tr}(T^2)=\mathrm{tr}(A\tilde J)`$. Hence $`\frac14\mathrm{tr}(A^2)-\frac12\mathrm{tr}(T^2)=\frac{a^2}4+\eta'`$ with $`\eta'=-\frac14\mathrm{tr}(\tilde N\tilde J)`$, and $`\lVert\tilde J\rVert=a`$, $`\lVert\tilde N\rVert\le(4\delta_0+4\delta_0^2)a\le6\delta_0a`$ give $`|\eta'|\le\frac32\delta_0a^2`$.

So the claim holds with $`\eta=e_2+e_1-e_0+\eta'`$, and $`|\eta|\le6400\delta_0(a+b)^2+6501.5\,\delta_0a^2\le\delta_0(19301.5\,a^2+12800\,b^2)\le200000\,\delta_0(a^2+b^2)`$. The matrix $`y`$ depends only on $`g`$, $`l`$, $`\varepsilon`$. $`\square`$

**Claim 9 (threshold sums).** Let $`v\colon n\to\mathbb Z`$, $`M=\sum_i|v_i|`$, $`S_t=\{i:t\le v_i\}`$, and $`Z`$ a matrix. Then $`\sum_{-M< t\le M}\mathrm{tr}(P_{S_t}Z)=\sum_i(v_i+M)Z_{ii}`$ and $`\sum_{-M< t\le M}\lVert[P_{S_t},Z]\rVert^2=G_v(Z)`$.

*Proof.* $`-M\le v_i\le M`$. The index $`i`$ lies in $`S_t`$ for exactly the $`v_i+M`$ integers $`t\in(-M,v_i]`$. The entry $`([P_{S_t},Z])_{ij}`$ equals $`\pm Z_{ij}`$ if exactly one of $`i,j`$ lies in $`S_t`$ and $`0`$ otherwise; this happens for exactly the $`|v_i-v_j|`$ integers $`t`$ with $`\min(v_i,v_j)< t\le\max(v_i,v_j)`$, all in $`(-M,M]`$. Sum over $`i`$ (resp. $`i,j`$). $`\square`$

**Claim 10 (decay of weight minors on $`K`$).** For $`v\colon n\to\mathbb Z`$ and $`k\in K`$, $`|m_v(k)|^2\le\exp(-G_v(k)/2)`$.

*Proof.* Let $`S\subseteq n`$, $`S^c=n\setminus S`$. Columns of $`k`$ in $`S`$ are orthonormal, so $`k_{S\times S}^*k_{S\times S}=1-C`$ with $`C=k_{S^c\times S}^*k_{S^c\times S}\ge0`$, and $`1-C\ge0`$; with eigenvalues $`c_i\in[0,1]`$ of $`C`$, $`|\Delta_S(k)|^2=\det(1-C)=\prod(1-c_i)\le e^{-\mathrm{tr}C}=e^{-\lVert k_{S^c\times S}\rVert^2}`$. The rows and columns of $`k`$ indexed by $`S`$ have total squared norm $`|S|`$, so $`\lVert k_{S\times S^c}\rVert=\lVert k_{S^c\times S}\rVert`$, and $`\lVert[P_S,k]\rVert^2=\lVert k_{S\times S^c}\rVert^2+\lVert k_{S^c\times S}\rVert^2`$; thus $`|\Delta_S(k)|^2\le\exp(-\lVert[P_S,k]\rVert^2/2)`$. Now $`|\det k|=1`$ and, with $`M=\sum|v_i|`$, the [product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) gives $`|m_v(k)|^2=\prod_{-M< t\le M}|\Delta_{S_t}(k)|^2\le\exp(-\frac12\sum_t\lVert[P_{S_t},k]\rVert^2)=\exp(-G_v(k)/2)`$ by Claim 9. $`\square`$

**Claim 11 (lower bound for $`c`$).** With $`D_0=N+L_{\mathrm{bd}}+1`$, where $`L_{\mathrm{bd}}`$ denotes the bound on $`|l_a|`$ in the statement, we have $`1\le(2000D_0^6)^{2N^2}\cdot4c`$; in particular $`c>0`$ and $`-\log c\le4016\,T`$.

*Proof.* (i) *$`dk`$ is right invariant.* For $`h\in K`$ the Borel measure $`E\mapsto\nu_h(E)=\int\mathbf 1_{Eh}\,dk`$ is finite and left invariant. $`K`$ is a compact metrizable group, so multiplication and inversion are Borel for the product $`\sigma`$-algebra. By [uniqueness of invariant measures](../library/halmos_measure_theory/assets/lib_uniqueness_invariant_measures.md) with $`E_0=K`$, $`\nu_h=\nu_h(K)\,dk=dk`$.

(ii) *Lower bound near $`1`$.* By [the value](grh_ds_coeff_of_mem_max_compact_u.md) on $`K`$, $`\psi_\lambda(k)=m_\Lambda(k)`$ for $`k\in K`$; in particular $`\psi_\lambda(1)=m_\Lambda(1)=1`$ (all minors of $`1`$ equal $`1`$). By [the Lipschitz bound](grh_gap_norm_ds_coeff_sub_le.md) with $`x=1`$, if $`\lVert k-1\rVert_{\rm op}\le(200D_0^5)^{-1}`$ then $`|m_\Lambda(k)-1|\le\frac12`$, so $`4|m_\Lambda(k)|^2\ge1`$.

(iii) Apply [the covering bound](grh_measure_ball_le_covering.md) to $`S=K`$, $`\nu=dk`$ (right invariant by (i)), $`j`$ the inclusion $`K\to U(J)`$, $`y=1`$, $`R=1`$, $`D=200D_0^5\ge1`$ and $`K'=2000D_0^6\ge3DR^2`$. Every $`k\in K`$ is unitary with $`\lVert k\rVert_{\rm op}=1`$ ($`N\ge1`$), so

```math
1=\int_K dk\le(2000D_0^6)^{2N^2}\int\mathbf 1\{\lVert k-1\rVert_{\rm op}\le(200D_0^5)^{-1}\}\,dk\le(2000D_0^6)^{2N^2}\int_K4|m_\Lambda(k)|^2\,dk,
```

the last step by (ii) and Markov's inequality ($`m_\Lambda`$ is continuous on $`K`$, being $`(\det k)^{-M_\Lambda}`$ times a product of minors). This is $`1\le(2000D_0^6)^{2N^2}4c`$. Taking logarithms and using $`\log x\le x`$: $`-\log c\le\log4+2N^2\log2000+12N^2\log D_0\le4+4000N^2+12N^2\log D_0\le4016\,T`$ by $`1\le T`$, $`N^2\le T`$ and $`N^2\log D_0\le T`$. $`\square`$

**Step 1 (small parameters).** Put $`X=g-1`$, $`H=L(X)`$ and $`E=\mathrm{tr}(\mathrm{diag}(\Lambda)H)=\sum_i\Lambda_iH_{ii}`$. Then $`0\le\lVert X\rVert\le\delta`$, and $`\delta T\le10^{-12}`$, $`T\ge1`$ give $`\delta\le10^{-12}`$. In particular $`\lVert X\rVert\le\frac18`$ and, by Claim 2(c), $`|H_{ii}|\le\lVert H\rVert\le2\delta`$. Let $`y`$ be as in Claim 8. By Claim 3, $`\det(k^*yk)=\det g=e^{\mathrm{tr}H}\ne0`$ for $`k\in K`$.

**Step 2 (the denominator).** Put $`q=G_w(X)/4\ge0`$ and $`a(k)=G_\Lambda(k)/2\ge0`$. Let $`M=\sum_i|w_i|`$ and $`S_t=\{i:t\le w_i\}`$. For $`i\in S_t`$, $`j\notin S_t`$ we have $`w_i\ge t>w_j`$, so $`\mu_i<\mu_j`$ and $`l_i< l_j`$ by Claim 6(a): $`S_t`$ is admissible in Claim 8. Let $`\eta_t(k)`$ be the error of Claim 8 for $`p=S_t`$. By the [product formula](grh_weight_minors_eq_det_zpow_mul_prod.md) with $`a=-M`$, $`b=M`$, and Claim 9,

```math
m_w(k^*yk)=e^{-M\mathrm{tr}H}\prod_{-M< t\le M}\Delta_{S_t}(k^*yk)=\exp\Bigl(\sum_iw_iH_{ii}+q+\sum_t\eta_t(k)\Bigr).
```

Since $`w_i=-\mu_i=-\Lambda_i-\varrho^c_i`$, this is $`m_w(k^*yk)=\exp(q-E-r(k))`$ with $`r(k)=\sum_i\varrho^c_iH_{ii}-\sum_{-M< t\le M}\eta_t(k)`$.

**Step 3 (bound on $`r`$).** By Claim 6(b) and Step 1, $`|\sum_i\varrho^c_iH_{ii}|\le N\cdot N\cdot2\delta`$. By Claim 8 and Claim 9, $`\sum_t|\eta_t(k)|\le200000\,\delta\,(G_w(X)+G_w(k))=200000\,\delta\,(4q+G_w(k))`$. Since $`|w_i-w_j|\le|\Lambda_i-\Lambda_j|+|\varrho^c_i|+|\varrho^c_j|\le|\Lambda_i-\Lambda_j|+2N`$ and $`\sum_{i,j}|k_{ij}|^2=N`$, $`G_w(k)\le2a(k)+2N^2`$. Therefore

```math
|r(k)|\le2\delta N^2+200000\,\delta\,(4q+2a(k)+2N^2)\le10^6\,\delta\,\bigl(q+a(k)+N^2\bigr).
```

**Step 4 (integral formula).** Set $`\kappa=e^{-q}\in(0,1]`$. The map $`k\mapsto|m_\Lambda(k)|^2/m_w(k^*yk)`$ is continuous on the compact group $`K`$ (both weight minors are continuous on invertible matrices and $`m_w(k^*yk)\ne0`$ by Step 2), hence integrable. By Claim 8, the definition of $`\mathrm{FJ}(1,y)`$, and Step 2,

```math
\frac{\psi_\lambda(g)}{e^E}-\kappa=\frac1{c\,e^E}\int_K|m_\Lambda(k)|^2e^{-q+E+r(k)}\,dk-\frac{\kappa}{c}\int_K|m_\Lambda(k)|^2\,dk=\int_K\frac{\kappa\,|m_\Lambda(k)|^2}{c}\bigl(e^{r(k)}-1\bigr)\,dk,
```

where $`k\mapsto|m_\Lambda(k)|^2e^{r(k)}=e^{q-E}|m_\Lambda(k)|^2/m_w(k^*yk)`$ is continuous, so all integrals are honest.

**Step 5 (pointwise bound).** Fix $`k`$, put $`u=|r(k)|`$ and $`S=q+a(k)`$. By the exponential series, $`|e^{r(k)}-1|\le e^u-1`$.

- If $`u<\frac1{20}`$: $`e^u-1\le\sum_{j\ge1}u^j=\frac u{1-u}\le\frac1{19}<\frac1{10}`$, so the integrand has modulus at most $`\kappa|m_\Lambda(k)|^2/(10c)`$.
- If $`u\ge\frac1{20}`$: by Step 3 and $`\delta T\le10^{-12}`$, $`\frac T{20}\le uT\le10^{-6}(S+N^2)`$, so $`S\ge50000\,T-N^2\ge49999\,T`$. As $`\delta\le10^{-12}`$ and $`N^2\le T\le S`$, $`u\le10^{-6}(S+N^2)\le S/2`$. By Claim 10, $`|m_\Lambda(k)|^2\le e^{-a(k)}`$; with $`e^u-1\le e^u`$ and Claim 11 the integrand has modulus at most $`\exp(-q-a(k)+u-\log c)\le\exp(-S/2+4016\,T)\le e^{-100T}`$.

In both cases the modulus is at most $`\kappa|m_\Lambda(k)|^2/(10c)+e^{-100T}`$. Integrating over the probability space $`K`$,

```math
\Bigl|\frac{\psi_\lambda(g)}{e^E}-\kappa\Bigr|\le\frac{\kappa}{10c}\int_K|m_\Lambda|^2\,dk+e^{-100T}=\frac\kappa{10}+e^{-100T},
```

with $`\kappa\in[0,1]`$, which is the assertion. $`\blacksquare`$

## Formalization

```lean
lemma dsCoeff_gaussian_shape [Nonempty n]
    (hg : l.HasLargeGap A) (hL : ∀ a, |l a| ≤ L) {g : USign ε} (hZ : ‖g.1.1
  - 1‖ ≤ δ) (hT : 1 ≤ T) (a : card n ^ 2 ≤ T := by nlinarith) (b : card n ^ 2 * Real.log (card n +
  L + 1) ≤ T := by bound) (hδ : δ * T ≤ 1e-12 := by bound) : ∃ κ ∈ Set.Icc (0 : ℝ) 1, ‖l.dsCoeff g /
  (intDiagonal l.lowestKType * logOneAdd (g.1.1 - 1)).trace.exp - κ‖ ≤ κ / 10 + (-100 * T).exp :=
```
