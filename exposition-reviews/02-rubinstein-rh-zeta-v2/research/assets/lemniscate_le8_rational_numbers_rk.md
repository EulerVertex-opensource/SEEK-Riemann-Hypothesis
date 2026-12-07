---
type: theorem
title: "Corollary Le8 (the rational numbers $r_k$)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Corollary Le8, p. 232"
depends_on: [lemniscate_le3, lemniscate_le4_taylor_coefficients, lemniscate_le6_identity_of_i41]
uses_definitions: [hurwitz_series_def, gaussian_theta_series_def]
tags: [part-iii, lemniscate, illustration]
---

# Corollary Le8 (the rational numbers $r_k$)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Write $\Phi(u)=\sum_{k\ge0}\phi_ku^{4k}$. Then $(4k)!\,\phi_k$ is an integer divisible by $4^k$, and*
$$
r_k=\frac{T_{4k}}{T_0\,(\varpi/\pi)^{4k}}=\frac{(4k)!\,\phi_k}{16^k}\in\frac1{4^k}\,\mathbb Z. \tag{III.392}
$$

## Proof

Transcribed from the source:

*Proof.* The equality is (III.382): $T_{4k}=(4k)!\,T_0\,\phi_k\,(\varpi/2\pi)^{4k}$. Let $\mu=1+i$, so $\mu^4=-4$ and $\mathrm{sl}(u)=\mu^{-1}\mathrm{sl}^\flat(\mu u)$. Then $2M(u)=E_1(\mu u)$ with $E_1(x)=-\frac12\int_0^x\!\!\int_0^y\mathrm{sl}^\flat(s)^2\,ds\,dy$. By Lemma Le4 (ii) and Lemma Le3, $\mathrm{sl}^\flat\cdot(\mathrm{sl}^\flat)'$ is a Hurwitz series over $\mathbb Z$, so $(\mathrm{sl}^\flat)^2=2\int_0^x\mathrm{sl}^\flat(\mathrm{sl}^\flat)'$ is twice a Hurwitz series over $\mathbb Z$, and $E_1$ is a Hurwitz series over $\mathbb Z$ with $E_1(0)=0$. By Lemma Le3, $\exp(E_1)=\sum_ne_nx^n/n!$ with $e_n\in\mathbb Z$. So $\Phi(u)=\exp(E_1(\mu u))$ gives $(4k)!\,\phi_k=e_{4k}\mu^{4k}=(-4)^ke_{4k}$. 
