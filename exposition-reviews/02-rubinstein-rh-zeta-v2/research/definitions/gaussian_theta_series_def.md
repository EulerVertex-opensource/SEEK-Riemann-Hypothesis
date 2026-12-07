---
type: definition
title: "Definition (the theta series Theta of the Gaussian integers, T_n, J and M)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12.2, paragraph before Theorem Le6, p. 229; (III.384), p. 230; §I.4.1"
depends_on: [lemniscate_sine_def, weierstrass_sigma_zeta_def]
tags: [part-iii, lemniscate, illustration]
---

# Definition (the theta series Theta of the Gaussian integers, T_n, J and M)

Let

$$
\Theta(z)=\sum_{\lambda\in\mathbb Z[i]}\exp(-\pi|\lambda|^2+\lambda z)\qquad(z\in\mathbb C),
$$

and $T_n=\Theta^{(n)}(0)$ for $n\ge0$ (§I.4.1). The one-variable theta series is $\theta(z)=\sum_{a\in\mathbb Z}e^{-\pi a^2+az}$ ($z\in\mathbb C$), so that $\Theta(z)=\theta(z)\,\theta(iz)$ (III.384). In this context $\sigma$ and $\zeta_{\rm w}$ are the Weierstrass functions of the square lattice $\mathcal P$ of [the lemniscate sine](./lemniscate_sine_def.md) (with $\varpi'$ as there; $\varpi'=\varpi=2\int_0^1dt/\sqrt{1-t^4}$ by Proposition Le2). Put $J(u)=\int_0^u\mathrm{sl}(s)^2\,ds$ and $M(u)=\int_0^uJ(s)\,ds$, power series in $u$ that begin with $u^3/3$ and $u^4/12$.
