---
type: lemma
title: "Coefficient estimate on a sphere in several variables, and for several blocks"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Several variables: a coefficient estimate on a sphere', (III.38)–(III.41), pp. 72–73; 'Several blocks, and the period', p. 73"
depends_on: [entire_function_derivative_size_model]
tags: [part-iii, size]
---

# Coefficient estimate on a sphere in several variables, and for several blocks

Let $F(z)=\sum_\alpha c_\alpha z^\alpha$ be entire on $\mathbb C^d$, $d\ge1$, with $|F(z)|\le S\exp(\|z\|^2/2)$, where $\|z\|^2=\sum_j|z_j|^2$. Let $P(\bar z)=\sum_{|\alpha|=n}A_\alpha\bar z^\alpha$ be homogeneous with coefficients in a finite-dimensional normed space, and suppose for unit vectors $u$ that (factors with $\nu_i=0$ being omitted) $\|P(\bar u)\|\le\prod_is_i(u)^{\nu_i}$ with $s_i(u)\ge0$, $\sum_is_i(u)^2=1$, $\nu_i\ge0$, $\sum_i\nu_i=n$. With $h(v)=v\log v-v$ ($h(0)=0$),

$$
\left\|\sum_{|\alpha|=n}c_\alpha\alpha!A_\alpha\right\|\le S\,e^{1/2}(2n+2)^d\exp\Big(\tfrac12\sum_ih(\nu_i)\Big).
$$

For several blocks write $z=(z_\tau)_\tau$, and assume $|F(z)|\le S\,e^{\|z\|^2/2}$ with $\|z\|^2=\sum_\tau\|z_\tau\|^2$. Let $P$ be homogeneous of degree $n_\tau$ in block $\tau$, and assume that on the product of the unit spheres $\|P\|$ is at most the product over the blocks of bounds of the form above (with exponents $\nu_{\tau,i}\ge0$, $\sum_i\nu_{\tau,i}=n_\tau$). Then the extracted sum is bounded by the product of the corresponding block factors $e^{1/2}(2n_\tau+2)^{d_\tau}\exp(\frac12\sum_ih(\nu_{\tau,i}))$ over the blocks of positive degree, with $S$ occurring once. Multiplying all coordinates in block $\tau$ of $F$ by a scalar $\lambda_\tau$ multiplies the extracted sum by $\prod_\tau\lambda_\tau^{n_\tau}$; so its squared norm acquires the factor $\prod_\tau\Omega_\tau^{-n_\tau}$ if $|\lambda_\tau|^2=\Omega_\tau^{-1}$.

## Proof

Transcribed from the source:

*Proof.* Let $du$ be probability measure on the unit sphere in $\mathbb C^d$. Independent rotations of the coordinates show that the mean of $u^\beta\bar u^\alpha$ vanishes unless $\alpha=\beta$. Its value for $\alpha=\beta$ is $\alpha!(d-1)!/(n+d-1)!$. Indeed, integrate $|z^\alpha|^2$ against $\pi^{-d}e^{-\|z\|^2}$ first in the separate complex coordinates and then in polar coordinates. The two radial moments needed are $\int_0^\infty t^j e^{-t}\,dt=j!$ for $j=d-1,n+d-1$. Thus for $r>0$ the sum to be bounded equals
$$
\frac{(n+d-1)!}{(d-1)!\,r^n}\int F(ru) P(\bar u)\,du. \tag{III.40}
$$
 Termwise integration is valid by uniform convergence on the sphere. For $n>0$ the weighted arithmetic--geometric mean inequality, with weights $\nu_i/n$, gives $\prod_i s_i(u)^{\nu_i}\le
\prod_{\nu_i>0}(\nu_i/n)^{\nu_i/2}$. Take $r=\sqrt n$. After removing $S\exp(\frac12\sum_i h(\nu_i))$, the remaining factor is
$$
n!(e/n)^n {n+d-1\choose d-1}
\le en(n+1)^{d-1}\le e^{1/2}(2n+2)^d . \tag{III.41}
$$
 The first inequality follows by comparing $\sum_{j<n}\log j$ with $\int_1^n\log t\,dt$ and counting the weak compositions of $n$ into $d$ parts by their first $d-1$ entries. When $n=0$ the estimate follows at once from $|F(0)|\le S$ and $\|A_0\|\le1$. 
