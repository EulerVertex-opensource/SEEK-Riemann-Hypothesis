---
type: theorem
title: "Theorem Le6 (the identity of §I.4.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Theorem Le6, p. 229–230"
depends_on: [lemniscate_le2_properties_of_sl, lemniscate_le5a_sigma_and_zeta]
uses_definitions: [lemniscate_sine_def, weierstrass_sigma_zeta_def, gaussian_theta_series_def]
tags: [part-iii, lemniscate, illustration]
---

# Theorem Le6 (the identity of §I.4.1)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $\Phi=\sigma^2\wp$. It is an entire function, because the double zeros of $\sigma^2$ are at the double poles of $\wp$ (Lemma Le5a (a)). Then*
$$
\Phi(u)=\Big(\frac{\sigma(u)}{\mathrm{sl}(u)}\Big)^2=\exp\big(2M(u)\big)\quad(\text{$u$ near }0),\qquad
\Theta(z)=T_0\,\sigma(u)^2\,\wp(u)\quad\text{with }u=\frac{\varpi z}{2\pi}\quad(z\in\mathbb C). \tag{III.382}
$$

## Proof

Transcribed from the source:

*Proof.* *The function $\Phi$.* By (III.374), $\Phi=(\sigma/\mathrm{sl})^2$. It is even, and $\Phi(0)=1$, by Lemma Le5a (a) and (c). Since $(\log\sigma)''=-\wp=-\mathrm{sl}^{-2}$ by Lemma Le5a (b) and, by Proposition Le2 (a),
$$
(\log\mathrm{sl})''=\frac{\mathrm{sl}''\,\mathrm{sl}-\mathrm{sl}'^2}{\mathrm{sl}^2}
=\frac{-2\,\mathrm{sl}^4-(1-\mathrm{sl}^4)}{\mathrm{sl}^2}=-\mathrm{sl}^2-\mathrm{sl}^{-2}, \tag{III.383}
$$
 we get $(\log\Phi)''=2\,\mathrm{sl}^2$. With $\log\Phi(0)=0=(\log\Phi)'(0)$ this is $\log\Phi=2M$; in particular $\Phi(u)=1+O(u^4)$.

*The theta series as a product.* The double series converges absolutely, and with $\lambda=a+bi$ it factors:
$$
\Theta(z)=\theta(z)\,\theta(iz),\qquad \theta(z)=\sum_{a\in\mathbb Z}e^{-\pi a^2+az}. \tag{III.384}
$$
 Replacing $a$ by $a+1$ in the sum gives $\theta(z+2\pi)=e^{\pi+z}\theta(z)$; clearly $\theta(z+2\pi i)=\theta(z)$. Hence
 $$
 \Theta(z+2\pi)=e^{\pi+z}\,\Theta(z),\qquad \Theta(z+2\pi i)=e^{\pi-iz}\,\Theta(z). \tag{III.385}
 $$
  *The zeros of $\theta$.* Let $Q$ be a square with corners $\alpha,\alpha+2\pi,\alpha+2\pi+2\pi i,\alpha+2\pi i$ and no zero of $\theta$ on its boundary. The function $\theta'/\theta$ has the period $2\pi i$, and $(\theta'/\theta)(z+2\pi)=(\theta'/\theta)(z)+1$. In $\frac1{2\pi i}\oint_{\partial Q}\theta'/\theta$ the horizontal sides cancel, and the two vertical sides together give $\frac1{2\pi i}\int_\alpha^{\alpha+2\pi i}1\,dz=1$. So $\theta$ has exactly one zero in $Q$, and it is simple. The point $z_0=\pi(-1+i)$ is a zero: in $\theta(z_0)=\sum_a(-1)^ae^{-\pi a^2-\pi a}$ the substitution $a\mapsto-1-a$ changes the sign of each term. So the zeros of $\theta$ are the points of $z_0+2\pi\mathbb Z[i]$. The zeros of $\theta(iz)$ are the points $-iz_0+2\pi\mathbb Z[i]$, and $-iz_0=\pi(1+i)=z_0+2\pi$. Therefore $\Theta$ has a double zero at each point of $\pi(1+i)+2\pi\mathbb Z[i]$ and no other zero. In the variable $u=\varpi z/2\pi$ these are the points of $u_0+\mathcal P$: the poles of $\mathrm{sl}$.

*Comparison.* Let $\Psi(u)=\Theta(2\pi u/\varpi)$. By (III.385), $\log\Psi$ changes by a polynomial of degree one in $u$ under $u\mapsto u+\varpi$ and under $u\mapsto u+i\varpi$. So $(\log\Psi)''$ is an elliptic function for $\mathcal P$. Its poles are at the double zeros of $\Psi$, with principal part $-2/(u-u_0)^2$ and no term in $1/(u-u_0)$. By Proposition Le2 (e), $\mathrm{sl}(u_0+x)=-i/\mathrm{sl}(x)$, so $2\,\mathrm{sl}(u_0+x)^2=-2x^{-2}+O(x^2)$: the same principal part. Also $\mathrm{sl}^2$ is elliptic for $\mathcal P$ by Proposition Le2 (c). So $(\log\Psi)''-2\,\mathrm{sl}^2$ is an elliptic function without poles: a constant. Now $\Theta$ is even, and $T_2=\sum\lambda^2e^{-\pi|\lambda|^2}=0$ because $\lambda\mapsto i\lambda$ changes its sign. So $(\log\Psi)''(0)=0=2\,\mathrm{sl}(0)^2$ and the constant is $0$. Hence $(\log\Psi)''=(\log\Phi)''$. Both $\Psi$ and $\Phi$ are even, so $\log\Psi-\log\Phi$ is a constant near $0$; at $u=0$ it is $\log T_0$. Thus $\Psi=T_0\Phi$ near $0$, and so everywhere, both sides being entire. 
