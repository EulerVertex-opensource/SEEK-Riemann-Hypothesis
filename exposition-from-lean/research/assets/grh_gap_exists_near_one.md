---
type: lemma
title: "Moving a near-block-diagonal point of a two-factor datum close to the identity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hc_param_2, grh_is_steep, grh_lowest_k_type, grh_sub_one_pair, grh_laplace_integrand, grh_ds_coeff, grh_flensted_jensen, grh_weight_minors, grh_principal_minor]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTwoFactor.exists_near_one"
  module: "New.DiscreteSeries.TwoFactorSetup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/TwoFactorSetup.lean"
  lines: "119-148"
---

## Statement

Let $`n,m,X`$ be finite index sets, $`S`$ a group, $`M\in\mathbb N`$, $`B,r\in\mathbb R`$, and $`e\colon X\sqcup\{0,\ldots,M-1\}\simeq n`$ a bijection. Let $`\varepsilon`$ and $`\eta`$ be signs on $`n`$ and $`m`$, let $`l`$ and $`k`$ be [Harish-Chandra parameters](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ and $`\eta`$, with [lowest](../definitions/grh_lowest_k_type.md) $`K`$-types $`\Lambda_l`$ and $`\Lambda_k`$, let $`\tau\colon X\to m`$, $`\varphi\colon S\to\mathbb C`$, and let $`j=(j_1,j_2)\colon S\to U(J_\varepsilon)\times U(J_\eta)`$ be a group homomorphism into the indefinite unitary groups. For a pair of matrices $`x=(x_1,x_2)`$ put $`\mathrm{ph}(x)=\mathrm{tr}(\mathrm{diag}(\Lambda_l)x_1)-\mathrm{tr}(\mathrm{diag}(\Lambda_k)x_2)`$, and write $`j(s)-1`$ for the [pair with the identity subtracted](../definitions/grh_sub_one_pair.md). Let $`P`$ (an $`n\times X`$ matrix) and $`Q`$ (an $`m\times X`$ matrix) be the matrices whose column at $`x\in X`$ is the standard basis vector at $`e(x)`$ and at $`\tau(x)`$, respectively. Assume the two-factor hypotheses:

- $`l`$ is [steep](../definitions/grh_is_steep.md) for $`B`$ and $`e`$;
- $`\mathrm{ph}(j(s)-1)=\varphi(s)`$, $`\mathrm{tr}(j_1(s)-1)=\mathrm{tr}(j_2(s)-1)`$, $`\varphi(st)=\varphi(s)+\varphi(t)`$ and $`\mathrm{Re}\varphi(s)=0`$ for all $`s,t\in S`$;
- $`\eta(\tau x)=1`$ and $`\Lambda_k(\tau x)=0`$ for all $`x\in X`$;
- for all $`i,i'\in m`$: $`0\le\Lambda_k(i)`$, and $`\Lambda_k(i)\le3B`$ whenever $`\eta(i)\ne\eta(i')`$;
- for every unitary $`X\times X`$ matrix $`u`$ there is $`s\in S`$ with $`j(s)-1=\bigl(P(u-1)P^*,\ Q(u-1)Q^*\bigr)`$.

For a complex matrix $`g`$ indexed by a set with signs $`\sigma`$, let $`a_\sigma(g)`$ be its block-diagonal part, keeping the entries $`g_{ab}`$ with $`\sigma_a=\sigma_b`$ and replacing the others by $`0`$; $`\lVert\cdot\rVert_F`$ is the Frobenius norm. Assume $`1\le B`$ and $`0< r\le1/100`$, and let $`s\in S`$ with $`(g,g')=j(s)`$ satisfy

```math
\lVert g-a_\varepsilon(g)\rVert_F^2+\lVert g'-a_\eta(g')\rVert_F^2\le r^2 .
```

Then there is $`t\in S`$ with $`\Theta_{j,\varphi}(s)=\Theta_{j,\varphi}(t)`$, $`\lVert j_1(t)-1\rVert_F\le10r`$ and $`\lVert j_2(t)-1\rVert_F\le10r`$, where $`\Theta_{j,\varphi}`$ is the [Laplace integrand](../definitions/grh_laplace_integrand.md), built from the [Flensted–Jensen coefficients](../definitions/grh_ds_coeff.md) of $`l`$ and $`k`$.

## Proof

Throughout, $`\lVert\cdot\rVert`$ is the Frobenius norm, $`Y^*`$ is the conjugate transpose, and for a sign vector $`\sigma`$ on a finite set $`I`$ we write $`J_\sigma=\mathrm{diag}(\sigma)`$ and $`U(J_\sigma)=\{h:h^*J_\sigma h=J_\sigma\}`$. Since $`J_\sigma^2=1`$, every $`h\in U(J_\sigma)`$ is invertible with $`h^{-1}=J_\sigma h^*J_\sigma`$. The block-diagonal part $`a_\sigma`$ is as in the statement. Matrix inverses are total: a singular matrix has inverse $`0`$.

**Claim 1 (Frobenius norm).** Let $`Y,Z`$ be complex matrices of compatible sizes.
(a) $`|\mathrm{tr}(YZ)|\le\lVert Y\rVert\lVert Z\rVert`$ and $`\lVert YZ\rVert\le\lVert Y\rVert\lVert Z\rVert`$.
(b) If $`\kappa^*\kappa=1`$, then $`\lVert\kappa Y\rVert=\lVert Y\rVert`$.
(c) If $`Z`$ is square with $`\lVert Z\rVert\le\frac12`$, then $`1+Z`$ is invertible and $`\lVert(1+Z)^{-1}-1\rVert\le2\lVert Z\rVert`$.

*Proof.* (a) We have $`\mathrm{tr}(YZ)=\sum_{i,j}Y_{ij}Z_{ji}`$, so Cauchy–Schwarz gives the first inequality. For the second, $`\lVert YZ\rVert^2=\sum_{i,k}|\sum_jY_{ij}Z_{jk}|^2\le\sum_{i,k}(\sum_j|Y_{ij}|^2)(\sum_j|Z_{jk}|^2)=\lVert Y\rVert^2\lVert Z\rVert^2`$. (b) $`\lVert\kappa Y\rVert^2=\mathrm{tr}(Y^*\kappa^*\kappa Y)=\mathrm{tr}(Y^*Y)=\lVert Y\rVert^2`$. (c) Suppose $`(1+Z)x=0`$ for a column vector $`x`$. Then $`x=-Zx`$, and (a) gives $`|x|\le\lVert Z\rVert|x|\le|x|/2`$, so $`x=0`$. Hence $`1+Z`$ is invertible. Put $`V=(1+Z)^{-1}-1`$. From $`(1+V)(1+Z)=1`$ we get $`V=-Z-VZ`$, so $`\lVert V\rVert\le\lVert Z\rVert+\lVert V\rVert\lVert Z\rVert\le\lVert Z\rVert+\lVert V\rVert/2`$, that is, $`\lVert V\rVert\le2\lVert Z\rVert`$. $`\square`$

**Claim 2 (trace identity).** Let $`h\in U(J_\sigma)`$ and let $`w\colon I\to\mathbb R`$. Then

```math
2\mathrm{Re}\mathrm{tr}\bigl(\mathrm{diag}(w)(h-1)\bigr)=-\sum_{i,j\in I}w_i\sigma_i\sigma_j\,|(h-1)_{ij}|^2 .
```

*Proof.* Put $`M=(h-1)(1-h^{-1})=h+h^{-1}-2`$. Since $`h^{-1}=J_\sigma h^*J_\sigma`$, we have $`(h^{-1})_{ji}=\sigma_j\sigma_i\overline{h_{ij}}`$. In particular $`(h^{-1})_{ii}=\overline{h_{ii}}`$, so $`M_{ii}=2\mathrm{Re}h_{ii}-2`$ and $`\sum_iw_iM_{ii}=2\mathrm{Re}\mathrm{tr}(\mathrm{diag}(w)(h-1))`$. On the other hand, $`(1-h^{-1})_{ji}=\delta_{ji}-\sigma_i\sigma_j\overline{h_{ij}}=-\sigma_i\sigma_j\overline{(h-1)_{ij}}`$; for $`i=j`$ this reads $`1-\overline{h_{ii}}=-\overline{(h_{ii}-1)}`$. Hence $`M_{ii}=\sum_j(h-1)_{ij}(1-h^{-1})_{ji}=-\sum_j\sigma_i\sigma_j|(h-1)_{ij}|^2`$. Multiply by $`w_i`$ and sum over $`i`$. $`\square`$

**Claim 3 (weighted inequality).** Let $`h\in U(J_\sigma)`$, $`A,C\in\mathbb R`$ and $`v,w\colon I\to\mathbb R`$. Assume $`Av_i^2\le w_i`$ for every $`i`$, and $`w_i\le C`$ whenever $`\sigma_i\ne\sigma_{i'}`$ for some $`i'`$. Then

```math
A\lVert\mathrm{diag}(v)(h-1)\rVert^2+2\mathrm{Re}\mathrm{tr}\bigl(\mathrm{diag}(w)(h-1)\bigr)\le2C\lVert h-a_\sigma(h)\rVert^2 .
```

*Proof.* By Claim 2 the left side equals $`\sum_{i,j}(Av_i^2-\sigma_i\sigma_jw_i)|(h-1)_{ij}|^2`$. If $`\sigma_i=\sigma_j`$, the coefficient is $`Av_i^2-w_i\le0`$. If $`\sigma_i\ne\sigma_j`$, the coefficient is $`Av_i^2+w_i\le2w_i\le2C`$; moreover $`i\ne j`$, so $`(h-1)_{ij}=h_{ij}=(h-a_\sigma(h))_{ij}`$. Therefore the left side is at most $`2C\sum_{\sigma_i\ne\sigma_j}|h_{ij}|^2=2C\lVert h-a_\sigma(h)\rVert^2`$. $`\square`$

**Claim 4 (blocks of weight zero).** Let $`p`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\sigma`$ with [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda`$ and [coefficient](../definitions/grh_ds_coeff.md) $`\psi_p`$. Let $`Z\subseteq I`$ satisfy $`\sigma_i=1`$ and $`\Lambda_i=0`$ for $`i\in Z`$. Let $`\kappa\in U(J_\sigma)`$ be such that $`(\kappa-1)_{ij}=0`$ unless $`i,j\in Z`$. Then:
(i) $`\kappa_{ij}=0`$ whenever $`\sigma_i\ne\sigma_j`$; moreover $`\kappa J_\sigma=J_\sigma\kappa`$ and $`\kappa^*\kappa=1`$;
(ii) $`\mathrm{diag}(\Lambda)(\kappa-1)=0`$;
(iii) $`a_\sigma(\kappa h)=\kappa\,a_\sigma(h)`$ for every matrix $`h`$;
(iv) $`\psi_p(\kappa h)=\psi_p(h)`$ for every matrix $`h`$;
(v) $`\lVert\kappa h-1\rVert^2+2\mathrm{Re}\mathrm{tr}(\kappa h-1)\le2\lVert h-a_\sigma(h)\rVert^2`$ for every $`h\in U(J_\sigma)`$.

*Proof.* (i) If $`\sigma_i\ne\sigma_j`$, then $`i\ne j`$, and $`i,j`$ are not both in $`Z`$ (where $`\sigma=1`$). So $`\kappa_{ij}=\delta_{ij}+(\kappa-1)_{ij}=0`$. Hence $`(J_\sigma\kappa)_{ij}=\sigma_i\kappa_{ij}=\kappa_{ij}\sigma_j=(\kappa J_\sigma)_{ij}`$. Then $`\kappa^*\kappa=(\kappa^*J_\sigma)(J_\sigma\kappa)=(\kappa^*J_\sigma\kappa)J_\sigma=J_\sigma^2=1`$.
(ii) $`(\mathrm{diag}(\Lambda)(\kappa-1))_{ij}=\Lambda_i(\kappa-1)_{ij}`$. This vanishes if $`i\notin Z`$ because then $`(\kappa-1)_{ij}=0`$, and if $`i\in Z`$ because then $`\Lambda_i=0`$.
(iii) Write $`(\kappa h)_{ij}=\sum_l\kappa_{il}h_{lj}`$; by (i) only indices $`l`$ with $`\sigma_l=\sigma_i`$ contribute. If $`\sigma_i=\sigma_j`$, such $`l`$ have $`h_{lj}=a_\sigma(h)_{lj}`$, so $`a_\sigma(\kappa h)_{ij}=(\kappa h)_{ij}=(\kappa a_\sigma(h))_{ij}`$. If $`\sigma_i\ne\sigma_j`$, then $`a_\sigma(\kappa h)_{ij}=0`$, and $`(\kappa a_\sigma(h))_{ij}=\sum_l\kappa_{il}a_\sigma(h)_{lj}=0`$, because a nonzero term would need $`\sigma_i=\sigma_l=\sigma_j`$.
(iv) First, $`m_\Lambda(\kappa x)=m_\Lambda(x)`$ for every matrix $`x`$, where $`m_\Lambda`$ is the [weight minor](../definitions/grh_weight_minors.md). Put $`S_t=\{i:t\le\Lambda_i\}`$. Since $`\Lambda=0`$ on $`Z`$, we have $`Z\subseteq S_t`$ for $`t\le0`$ and $`Z\cap S_t=\varnothing`$ for $`t>0`$. Let $`S`$ be any set with $`Z\subseteq S`$ or $`Z\cap S=\varnothing`$. For $`i\in S`$ and $`l\notin S`$ we have $`i\ne l`$ and $`\{i,l\}\not\subseteq Z`$, so $`\kappa_{il}=0`$. Hence $`(\kappa x)_{S,S}=\kappa_{S,S}x_{S,S}`$, and the [principal minors](../definitions/grh_principal_minor.md) satisfy $`\Delta_S(\kappa x)=\Delta_S(\kappa)\Delta_S(x)`$. If $`Z\subseteq S`$, then $`\kappa`$ is the identity outside $`S\times S`$, so $`\Delta_S(\kappa)=\det\kappa`$. If $`Z\cap S=\varnothing`$, then $`\kappa_{S,S}=1`$ and $`\Delta_S(\kappa)=1`$. Also $`\det(\kappa x)=\det\kappa\det x`$ and $`\det\kappa\ne0`$. Now compare the factors $`f_t(x)=\Delta_{S_t}(x)/\delta_t(x)`$ of $`m_\Lambda`$. For $`t>0`$, $`f_t(\kappa x)=\Delta_{S_t}(x)=f_t(x)`$. For $`t\le0`$, $`f_t(\kappa x)=\det\kappa\,\Delta_{S_t}(x)/(\det\kappa\det x)`$. This equals $`f_t(x)`$ if $`\det x\ne0`$, and both sides are $`0`$ if $`\det x=0`$ (division by zero gives zero). All factors agree, so the finite products agree.
Now let $`h`$ be any matrix and put $`a=a_\sigma(h)`$. By (iii), $`a_\sigma(\kappa h)=\kappa a`$. We have $`(\kappa a)^{-1}=a^{-1}\kappa^{-1}`$: if $`a`$ is invertible this is the usual rule, and if $`a`$ is singular then so is $`\kappa a`$, and both sides are $`0`$. Hence $`a_\sigma(\kappa h)^{-1}\kappa h=a^{-1}h`$. By the definition of the [Flensted–Jensen integral](../definitions/grh_flensted_jensen.md), $`\mathrm{FJ}(\kappa a,z)`$ and $`\mathrm{FJ}(a,z)`$ have the same normalization. Their integrands also agree pointwise, since $`m_\Lambda(\kappa aq)=m_\Lambda(aq)`$ for every $`q`$. So $`\psi_p(\kappa h)=\mathrm{FJ}(\kappa a,a^{-1}h)=\mathrm{FJ}(a,a^{-1}h)=\psi_p(h)`$.
(v) We have $`\kappa h\in U(J_\sigma)`$. Claim 3 with $`A=C=1`$ and $`v=w=1`$ applies, since $`1\le1`$. It gives $`\lVert\kappa h-1\rVert^2+2\mathrm{Re}\mathrm{tr}(\kappa h-1)\le2\lVert\kappa h-a_\sigma(\kappa h)\rVert^2`$. By (iii) and (i), and Claim 1(b), $`\lVert\kappa h-a_\sigma(\kappa h)\rVert=\lVert\kappa(h-a_\sigma(h))\rVert=\lVert h-a_\sigma(h)\rVert`$. $`\square`$

**Step 0 (notation).** Write $`J=J_\varepsilon`$, $`(g,g')=j(s)`$, $`D=g-1`$, $`\alpha=\lVert g-a_\varepsilon(g)\rVert^2`$ and $`\beta=\lVert g'-a_\eta(g')\rVert^2`$, so that $`\alpha+\beta\le r^2`$. Write $`\psi_l,\psi_k`$ for the coefficients of $`l`$ and $`k`$; by definition of the [Laplace integrand](../definitions/grh_laplace_integrand.md), $`\Theta(t)=\psi_l(j_1(t))\,\overline{\psi_k(j_2(t))}\,\exp(-\varphi(t))`$. The map $`x\mapsto e(x)`$ is injective, so the columns of $`P`$ are distinct standard basis vectors. Hence $`P^*P=1_X`$, and $`PP^*`$ is the diagonal $`0/1`$ matrix of the set $`e(X)`$. Steepness gives $`\varepsilon=1`$ on $`e(X)`$, so $`JP=P`$ and $`P^*J=P^*`$, and $`J`$ commutes with $`PP^*`$. Let $`\chi\colon n\to\{0,1\}`$ be $`0`$ on $`e(X)`$ and $`1`$ elsewhere, so $`\mathrm{diag}(\chi)=1-PP^*`$. Put

```math
c=(1-PP^*)D=\mathrm{diag}(\chi)(g-1),
```

and note that $`P^*c=0`$.

**Step 1 (bounds on $`c`$).** Apply Claim 3 to $`h=g`$, $`\sigma=\varepsilon`$, $`A=B`$, $`v=\chi`$, $`w=-\Lambda_l`$, $`C=3B`$. The hypotheses hold by steepness. At $`i=e(x)`$: $`\chi_i=0`$ and $`\Lambda_l(i)=0`$, so $`B\chi_i^2=0\le0`$ and $`-\Lambda_l(i)=0\le3B`$. At $`i=e(i')`$ with $`i'\in\{0,\dots,M-1\}`$: $`\chi_i=1`$ and $`-\Lambda_l(i)\in[B,3B]`$. This gives

```math
B\lVert c\rVert^2\le6B\alpha+2\mathrm{Re}\mathrm{tr}\bigl(\mathrm{diag}(\Lambda_l)D\bigr).
```

Next apply Claim 3 to $`h=g'`$, $`\sigma=\eta`$, $`A=0`$, $`v=0`$, $`w=\Lambda_k`$, $`C=3B`$. The hypotheses are exactly the assumed bounds $`0\le\Lambda_k(i)`$ and $`\Lambda_k(i)\le3B`$ for $`\eta(i)\ne\eta(i')`$. This gives $`2\mathrm{Re}\mathrm{tr}(\mathrm{diag}(\Lambda_k)(g'-1))\le6B\beta`$. Since $`\varphi(s)=\mathrm{ph}(j(s)-1)`$ has real part $`0`$, the two real parts of traces are equal, so $`B\lVert c\rVert^2\le6B(\alpha+\beta)\le6Br^2`$. As $`B\ge1>0`$,

```math
\lVert c\rVert^2\le6r^2,\qquad\text{so}\qquad\lVert c\rVert\le\sqrt6\,r .
```

Finally, apply Claim 3 to $`h=g`$ with $`A=-1`$, $`v=\chi`$, $`w=-\chi`$, $`C=0`$; the hypotheses hold since $`-\chi_i^2=-\chi_i\le0`$. This gives $`-\lVert c\rVert^2-2\mathrm{Re}\mathrm{tr}c\le0`$, that is,

```math
\mathrm{Re}\mathrm{tr}c\ge-\tfrac12\lVert c\rVert^2 .
```

**Step 2 (a unitary on $`X`$).** We have $`\lVert c/2\rVert\le\sqrt6\,r/2\le\sqrt6/200<\frac12`$. By Claim 1(c), $`W=(1+c/2)^{-1}`$ exists, $`(1+c/2)W=1`$, and $`\lVert W-1\rVert\le\lVert c\rVert`$. From $`W=1-\frac12cW`$ and $`P^*c=0`$ we get $`P^*W=P^*`$. Define the $`n\times X`$ matrix $`N=DWP`$ and the $`X\times X`$ matrix

```math
u=1+N^*P .
```

*Claim: $`uu^*=1`$, so $`u`$ is unitary.* We have $`uu^*=1+N^*P+P^*N+N^*PP^*N`$, so we must show $`N^*P+P^*N+N^*PP^*N=0`$. Since $`g^*Jg=J`$, we have $`D^*J+JD+D^*JD=0`$. Multiply on the left by $`P^*W^*`$ and on the right by $`WP`$; using $`N^*=P^*W^*D^*`$,

```math
N^*JWP+P^*W^*JN+N^*JN=0 .
```

Write $`W=(1+c/2)W-\frac12cW`$ and use $`(1+c/2)W=1`$, $`JP=P`$ and $`cWP=(1-PP^*)DWP=(1-PP^*)N`$:

```math
N^*JWP=N^*JP-\tfrac12N^*JcWP=N^*P-\tfrac12N^*J(1-PP^*)N .
```

Taking adjoints of the same computation gives $`P^*W^*JN=P^*N-\frac12N^*(1-PP^*)JN`$. Since $`J(1-PP^*)=(1-PP^*)J=J-PP^*`$, adding up yields $`N^*P+P^*N-N^*(J-PP^*)N+N^*JN=0`$, that is, $`N^*P+P^*N+N^*PP^*N=0`$. Since $`X`$ is finite, $`uu^*=1`$ also gives $`u^*u=1`$.

**Step 3 (the element $`t`$ and the integrand).** By the last two-factor hypothesis applied to $`u`$, there is $`s_0\in S`$ with $`\kappa_1:=j_1(s_0)=1+P(u-1)P^*`$ and $`\kappa_2:=j_2(s_0)=1+Q(u-1)Q^*`$. Put $`t=s_0s`$, so $`j(t)=(\kappa_1g,\kappa_2g')`$. The entries of $`P(u-1)P^*`$ vanish outside $`e(X)\times e(X)`$. The entries of $`Q(u-1)Q^*`$ are $`\sum_{\tau x=i,\ \tau y=i'}(u-1)_{xy}`$, so they vanish outside $`\tau(X)\times\tau(X)`$. Claim 4 applies to $`(n,\varepsilon,l,Z=e(X),\kappa_1)`$, because steepness gives $`\varepsilon=1`$ and $`\Lambda_l=0`$ on $`e(X)`$. It also applies to $`(m,\eta,k,Z=\tau(X),\kappa_2)`$, because $`\eta(\tau x)=1`$ and $`\Lambda_k(\tau x)=0`$. The pair $`(\kappa_1,\kappa_2)`$ lies in $`U(J_\varepsilon)\times U(J_\eta)`$ because it equals $`j(s_0)`$. Claim 4 does not use injectivity of $`\tau`$.
By Claim 4(ii) for both factors,

```math
\varphi(s_0)=\mathrm{ph}(j(s_0)-1)=\mathrm{tr}\bigl(\mathrm{diag}(\Lambda_l)(\kappa_1-1)\bigr)-\mathrm{tr}\bigl(\mathrm{diag}(\Lambda_k)(\kappa_2-1)\bigr)=0 .
```

By additivity, $`\varphi(t)=\varphi(s_0)+\varphi(s)=\varphi(s)`$. Claim 4(iv) gives $`\psi_l(\kappa_1g)=\psi_l(g)`$ and $`\psi_k(\kappa_2g')=\psi_k(g')`$. Hence $`\Theta_{j,\varphi}(t)=\Theta_{j,\varphi}(s)`$.

**Step 4 (a trace identity).** Let $`T=j_1(t)-1=\kappa_1g-1`$ and $`T'=j_2(t)-1`$. Since $`u-1=N^*P`$, we have $`\kappa_1=1+PN^*PP^*`$, so $`T=D+PN^*PP^*(1+D)`$. Since $`c=D-PP^*D`$,

```math
T-c=PR,\qquad R=P^*D+N^*PP^*(1+D).
```

Then $`\mathrm{tr}((T-c)(W-1))=\mathrm{tr}(RWP)-\mathrm{tr}(RP)`$. Using $`DWP=N`$ and $`P^*WP=P^*P=1`$, we get $`RWP=P^*N+N^*P+N^*PP^*N`$, which is $`0`$ by Step 2. Using $`P^*P=1`$, we get $`RP=P^*DP+N^*P+N^*PP^*DP`$. On the other hand, $`\mathrm{tr}c=\mathrm{tr}D-\mathrm{tr}(P^*DP)`$ and

```math
\mathrm{tr}T=\mathrm{tr}D+\mathrm{tr}\bigl(N^*PP^*(1+D)P\bigr)=\mathrm{tr}D+\mathrm{tr}(N^*P)+\mathrm{tr}(N^*PP^*DP).
```

Therefore $`\mathrm{tr}((T-c)(W-1))=\mathrm{tr}c-\mathrm{tr}T`$. By Claim 1(a), the triangle inequality and $`\lVert W-1\rVert\le\lVert c\rVert`$,

```math
\mathrm{Re}\mathrm{tr}c-\mathrm{Re}\mathrm{tr}T\le\lVert T-c\rVert\,\lVert W-1\rVert\le(\lVert T\rVert+\lVert c\rVert)\lVert c\rVert .
```

**Step 5 (the norm bounds).** Put $`x=\lVert T\rVert`$ and $`y=\lVert c\rVert\le\sqrt6\,r`$. By Step 4 and the last inequality of Step 1,

```math
-2\mathrm{Re}\mathrm{tr}T\le2(x+y)y-2\mathrm{Re}\mathrm{tr}c\le2xy+3y^2 .
```

Claim 4(v) for the first factor gives $`x^2+2\mathrm{Re}\mathrm{tr}T\le2\alpha`$. For the second factor it gives $`\lVert T'\rVert^2+2\mathrm{Re}\mathrm{tr}T'\le2\beta`$, and $`\mathrm{tr}T'=\mathrm{tr}T`$ by the trace hypothesis at $`t`$. Hence

```math
x^2\le2\alpha+2xy+3y^2,\qquad\lVert T'\rVert^2\le2\beta+2xy+3y^2 .
```

From the first inequality, $`(x-y)^2\le2\alpha+4y^2\le2r^2+24r^2=26r^2`$. Since $`r>0`$, $`x\le y+\sqrt{26}\,r\le(\sqrt6+\sqrt{26})r<7.6\,r\le10r`$. From the second inequality, $`\lVert T'\rVert^2\le2r^2+2(7.6r)(2.45r)+18r^2<58r^2<100r^2`$, so $`\lVert T'\rVert<10r`$. Thus $`t=s_0s`$ satisfies $`\Theta_{j,\varphi}(s)=\Theta_{j,\varphi}(t)`$, $`\lVert j_1(t)-1\rVert\le10r`$ and $`\lVert j_2(t)-1\rVert\le10r`$. $`\blacksquare`$

## Formalization

```lean
lemma IsTwoFactor.exists_near_one (H : IsTwoFactor l k j τ B e φ) r (hB : 1 ≤ B) (e0 : 0 < r) (he :
  r ≤ 100⁻¹) s (h : ‖(j s).1.1.1 - blockDiagPart ε (j s).1‖ ^ 2 + ‖(j s).2.1.1 - blockDiagPart η
  (j s).2‖ ^ 2 ≤ r ^ 2) : ∃ t, l.laplaceIntegrand k j φ s =
  l.laplaceIntegrand k j φ t ∧ ‖(subOnePair j t).1‖ ≤ 10 * r ∧ ‖(subOnePair j t).2‖ ≤ 10 * r :=
```
