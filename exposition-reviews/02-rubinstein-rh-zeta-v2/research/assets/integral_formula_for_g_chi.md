---
type: lemma
title: "Integral formula for G_chi (Step 1 of III.2)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.2, Step 1, (III.23)–(III.25), pp. 66–67"
depends_on: [psi_zero_bound_in_zero_free_region]
uses_definitions: [twisted_prime_sum_g_chi, smoothed_prime_sum_g]
tags: [part-iii, estimate-c]
---

# Integral formula for G_chi (Step 1 of III.2)

For primitive $\chi$ (including $\chi=1$, with $G_1=G$) and $y\ge1$,

$$
G_\chi(y)=-y\int_y^\infty\psi_0(u,\chi)\,\frac{du}{u^2}.
$$

## Proof

Transcribed from the source:

*Proof.* Let $\delta=1$ if $\chi=1$ and $\delta=0$ otherwise, so that $\psi_0(u,\chi)=\psi(u,\chi)-\delta u$ with $\psi(u,\chi)=\sum_{n\le u}\Lambda(n)\chi(n)$. For real $s>1$, integrating the Dirichlet series term by term,
 $$
 H(s)=\int_1^\infty\psi_0(u,\chi)\,u^{-s-1}du=-\frac1s\frac{L'}{L}(s,\chi)-\frac{\delta}{s-1}. \tag{III.24}
 $$
  By Step 4 below (which does not use the present step), $|\psi_0(u,\chi)|u^{-2}$ is integrable; for this one needs, for a real $\chi$, only some interval $(1-c_\chi,1)$ free of zeros, which exists because $L(1,\chi)\ne0$. So we may let $s\to1^+$ under the integral. This gives $H(1)=-\frac{L'}L(1,\chi)$ for $\chi\ne1$, and $H(1)=-1-\gamma$ for $\chi=1$, from the expansion $-\frac{\zeta'}\zeta(s)=\frac1{s-1}-\gamma+O(s-1)$. On the other hand, by partial summation,
 $$
 y\int_1^y\psi(u,\chi)\frac{du}{u^2}=\sum_{n\le y}\Lambda(n)\chi(n)\Big(\frac yn-1\Big). \tag{III.25}
 $$
  Hence $y\int_1^y\psi_0u^{-2}du$ equals this sum minus $\delta y\log y$. Subtracting $yH(1)$ gives $-y\int_y^\infty\psi_0u^{-2}du=\sum_{n\le y}\Lambda(n)\chi(n)(y/n-1)-\delta y\log y-yH(1)$, which is $G_\chi(y)$ in both cases. This is also where the constant $1+\gamma$ in the definition of $G$ comes from. 
