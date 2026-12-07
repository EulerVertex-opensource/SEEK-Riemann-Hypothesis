---
type: lemma
title: "Coefficient estimate on a sphere in several variables"
status: deprecated
schema_version: 3
source:
  kind: paper
  paper_id: alpoge_claude_rh_zeta_v2
  location: "§III.4, 'Several variables: a coefficient estimate on a sphere', (III.38)–(III.41), pp. 72–73; 'Several blocks, and the period', p. 73"
depends_on: [entire_function_derivative_size_model]
tags: [part-iii, size]
---

# Coefficient estimate on a sphere in several variables

Let $F(z)=\sum_\alpha c_\alpha z^\alpha$ be entire on $\mathbb C^d$ with $|F(z)|\le S\exp(\|z\|^2/2)$. Let $P(\bar z)=\sum_{|\alpha|=n}A_\alpha\bar z^\alpha$ be homogeneous with coefficients in a finite-dimensional normed space, and suppose for unit vectors $u$ that $\|P(\bar u)\|\le\prod_is_i(u)^{\nu_i}$ with $s_i(u)\ge0$, $\sum_is_i(u)^2=1$, $\nu_i\ge0$, $\sum_i\nu_i=n$. With $h(v)=v\log v-v$ ($h(0)=0$),

$$
\left\|\sum_{|\alpha|=n}c_\alpha\alpha!A_\alpha\right\|\le S\,e^{1/2}(2n+2)^d\exp\Big(\tfrac12\sum_ih(\nu_i)\Big).
$$

For several blocks $z=(z_\tau)$ with $P$ homogeneous of degree $n_\tau$ in block $\tau$ the bound is the product of the block factors with $S$ once; rescaling block $\tau$ by $\lambda_\tau$ with $|\lambda_\tau|^2=\Omega_\tau^{-1}$ multiplies the squared norm by $\prod_\tau\Omega_\tau^{-n_\tau}$.

## Proof

Source, §III.4: on the unit sphere, the mean of $u^\beta\bar u^\alpha$ is $\delta_{\alpha\beta}\alpha!(d-1)!/(n+d-1)!$, so the sum equals $\frac{(n+d-1)!}{(d-1)!r^n}\int F(ru)P(\bar u)\,du$; take $r=\sqrt n$ and the weighted AM–GM bound $\prod s_i^{\nu_i}\le\prod(\nu_i/n)^{\nu_i/2}$; finally $n!(e/n)^n\binom{n+d-1}{d-1}\le e^{1/2}(2n+2)^d$. (Lean: `blockBound_of_fockJet`, `gaussianCoeffIntegral`; the Lean proof integrates over $\mathbb C^d$.)
