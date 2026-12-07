---
type: theorem
title: "Corollary Le6a (the functional equation of $\\theta$; a square root of (III.382))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Corollary Le6a, p. 230–231"
depends_on: [lemniscate_le6_identity_of_i41]
uses_definitions: [lemniscate_sine_def, gaussian_theta_series_def]
tags: [part-iii, lemniscate, illustration]
---

# Corollary Le6a (the functional equation of $\theta$; a square root of (III.382))

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*For all $z\in\mathbb C$, and with $u=\varpi z/2\pi$,*
$$
\theta(iz)=e^{-z^2/4\pi}\,\theta(z),\qquad\qquad
\frac{\sigma(u)}{\mathrm{sl}(u)}=e^{-z^2/8\pi}\,\frac{\theta(z)}{\theta(0)} . \tag{III.386}
$$

## Proof

Transcribed from the source:

*Proof.* In the proof of Theorem Le6 we saw that $\theta(z)$ and $\theta(iz)$ have the same zeros, the points of $\pi(1+i)+2\pi\mathbb Z[i]$, and that these are simple for both. So $G(z)=e^{z^2/4\pi}\,\theta(iz)/\theta(z)$ is an entire function. We also saw that $\theta(z+2\pi)=e^{\pi+z}\theta(z)$ and $\theta(z+2\pi i)=\theta(z)$. The first of these, applied at the point $iz-2\pi$, gives $\theta(iz-2\pi)=e^{\pi-iz}\theta(iz)$. Since $e^{(z+2\pi)^2/4\pi}=e^{z^2/4\pi}e^{z+\pi}$ and $e^{(z+2\pi i)^2/4\pi}=e^{z^2/4\pi}e^{iz-\pi}$, we get
$$
G(z+2\pi)=\frac{e^{z^2/4\pi}e^{z+\pi}\,\theta(iz)}{e^{\pi+z}\,\theta(z)}=G(z),\qquad
G(z+2\pi i)=\frac{e^{z^2/4\pi}e^{iz-\pi}\,e^{\pi-iz}\,\theta(iz)}{\theta(z)}=G(z). \tag{III.387}
$$
 An entire function with the two periods $2\pi$ and $2\pi i$ is bounded, so it is constant by Liouville's theorem (or by [Apo90], Theorem 1.4). Since $G(0)=1$, this is the first equation. For the second, by (III.382) with $\Theta(z)=\theta(z)\theta(iz)$ and $T_0=\theta(0)^2$,
 $$
 \Big(\frac{\sigma(u)}{\mathrm{sl}(u)}\Big)^2=\frac{\theta(z)\,\theta(iz)}{\theta(0)^2}
 =\Big(e^{-z^2/8\pi}\,\frac{\theta(z)}{\theta(0)}\Big)^2 . \tag{III.388}
 $$
  The quotient of the two meromorphic functions $\sigma(u)/\mathrm{sl}(u)$ and $e^{-z^2/8\pi}\theta(z)/\theta(0)$ has the square $1$, so it is a constant, $1$ or $-1$. Both functions tend to $1$ as $z\to0$. 
