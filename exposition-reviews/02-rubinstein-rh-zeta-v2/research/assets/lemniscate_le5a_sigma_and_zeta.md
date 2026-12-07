---
type: lemma
title: "Lemma Le5a (the functions $\\sigma$ and $\\zeta_{\\rm w}$)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le5a, p. 228–229"
depends_on: [lemniscate_le1_square_lattice, lemniscate_le2_properties_of_sl]
uses_definitions: [weierstrass_sigma_zeta_def]
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le5a (the functions $\sigma$ and $\zeta_{\rm w}$)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $\mathcal L$ be a lattice.*

1.  *The product converges for every $u$, and $\sigma$ is an entire function. Its zeros are the points of $\mathcal L$, and they are simple; $\sigma(u)/u\to1$ as $u\to0$. The series for $\zeta_{\rm w}$ converges for $u\notin\mathcal L$, and $\zeta_{\rm w}$ is meromorphic on $\mathbb C$; its poles are the points of $\mathcal L$, they are simple with residue $1$, and $\zeta_{\rm w}(u)-1/u\to0$ as $u\to0$.*

2.  $\sigma'/\sigma=\zeta_{\rm w}$ *and* $\zeta_{\rm w}'=-\wp$. *Hence $(\log\sigma)''=-\wp$.*

3.  *$\sigma$ and $\zeta_{\rm w}$ are odd. For every complex $\lambda\ne0$, $\sigma(\lambda u;\lambda\mathcal L)=\lambda\,\sigma(u;\mathcal L)$ and $\zeta_{\rm w}(\lambda u;\lambda\mathcal L)=\lambda^{-1}\zeta_{\rm w}(u;\mathcal L)$. In particular, if $i\mathcal L=\mathcal L$ then $\sigma(iu)=i\,\sigma(u)$ and $\zeta_{\rm w}(iu)=-i\,\zeta_{\rm w}(u)$.*

4.  *For every $\omega\in\mathcal L$ there is a constant $\eta(\omega)$ with $\zeta_{\rm w}(u+\omega)=\zeta_{\rm w}(u)+\eta(\omega)$, and*
    $$
    \sigma(u+\omega)=C_\omega\,e^{\eta(\omega)u}\,\sigma(u)\qquad\text{for a constant }C_\omega\ne0 . \tag{III.379}
    $$
     *If $\omega/2\notin\mathcal L$ then $C_\omega=-e^{\eta(\omega)\omega/2}$.*

5.  *(Legendre's relation.) If $\mathcal L=\mathbb Z\omega_1+\mathbb Z\omega_2$ with $\mathrm{Im}(\omega_2/\omega_1)>0$, then $\eta(\omega_1)\,\omega_2-\eta(\omega_2)\,\omega_1=2\pi i$.*

6.  *For the square lattice $\mathcal P=\varpi\mathbb Z[i]$ of Lemma Le1: $\eta(\varpi)=\pi/\varpi$, $\eta(i\varpi)=-i\pi/\varpi$, and*
    $$
    \sigma(u+\varpi)=-e^{\pi/2}\,e^{\pi u/\varpi}\,\sigma(u),\qquad
    \sigma(u+i\varpi)=-e^{\pi/2}\,e^{-i\pi u/\varpi}\,\sigma(u). \tag{III.380}
    $$

## Proof

Transcribed from the source:

*Proof.* (a) Fix $R>0$ and let $|u|\le R$. Only finitely many $\omega\in\mathcal L$ have $|\omega|<2R$. For the others $|u-\omega|\ge\frac12|\omega|$, and
$$
\Big|\frac1{u-\omega}+\frac1\omega+\frac u{\omega^2}\Big|=\Big|\frac{u^2}{\omega^2(u-\omega)}\Big|\le\frac{2R^2}{|\omega|^3}. \tag{III.381}
$$
 For $|x|\le\frac12$ we have $(1-x)\exp(x+\frac12x^2)=\exp\big(-\sum_{k\ge3}x^k/k\big)$, and $\big|\sum_{k\ge3}x^k/k\big|\le\frac13|x|^3\sum_{k\ge0}2^{-k}\le|x|^3$. With $x=u/\omega$ this is at most $R^3/|\omega|^3$. Since $\sum|\omega|^{-3}<\infty$, the sum over the $\omega$ with $|\omega|\ge2R$ of the terms of $\zeta_{\rm w}$, and the sum of the logarithms of the factors of $\sigma$, converge absolutely and uniformly in $|u|\le R$. A uniformly convergent series of holomorphic functions has a holomorphic sum. So in $|u|<R$ the function $\sigma$ is the product of $u$, of the finitely many factors with $|\omega|<2R$, and of the exponential of a holomorphic function; and $\zeta_{\rm w}$ is the sum of $1/u$, of finitely many terms with a simple pole of residue $1$ at one point $\omega$, and of a holomorphic function. Since $R$ is arbitrary, this gives the statements on convergence, on the zeros and on the poles. For the two limits: $\sigma(u)/u$ is the product without the factor $u$, it is holomorphic by what was said, hence continuous at $u=0$, and every factor of it is $1$ at $u=0$; so $\sigma(u)/u\to1$. In the same way $\zeta_{\rm w}(u)-1/u$ is holomorphic near $u=0$, and each term of its series vanishes at $u=0$; so $\zeta_{\rm w}(u)-1/u\to0$.

(b) A uniformly convergent series of holomorphic functions may be differentiated term by term. The logarithmic derivative of the factor $(1-u/\omega)\exp(u/\omega+u^2/2\omega^2)$ is $\frac1{u-\omega}+\frac1\omega+\frac u{\omega^2}$, and the derivative of this is $-\frac1{(u-\omega)^2}+\frac1{\omega^2}$. Compare with the series for $\zeta_{\rm w}$ and for $\wp$.

(c) The terms may be rearranged, because the convergence is absolute. Replacing $\omega$ by $-\omega$ in the product for $\sigma(-u)$ gives $-\sigma(u)$; in the same way $\zeta_{\rm w}(-u)=-\zeta_{\rm w}(u)$. The points of $\lambda\mathcal L$ are the $\lambda\omega$, and $\lambda u/\lambda\omega=u/\omega$; this gives the two rules for $\lambda$. For $\lambda=i$ and $i\mathcal L=\mathcal L$ they are the last statement.

(d) The function $\zeta_{\rm w}(u+\omega)-\zeta_{\rm w}(u)$ has the derivative $-\wp(u+\omega)+\wp(u)=0$ on the connected set $\mathbb C\setminus\mathcal L$. So it is a constant $\eta(\omega)$. By (a) the quotient $\sigma(u+\omega)/\sigma(u)$ is an entire function without zeros, and by (b) its logarithmic derivative is $\eta(\omega)$. So $\sigma(u+\omega)\,e^{-\eta(\omega)u}/\sigma(u)$ has derivative $0$; it is a constant $C_\omega\ne0$. Let $\omega/2\notin\mathcal L$ and put $u=-\omega/2$ in (III.379). Since $\sigma$ is odd, $\sigma(\omega/2)=-C_\omega e^{-\eta(\omega)\omega/2}\sigma(\omega/2)$, and $\sigma(\omega/2)\ne0$ by (a).

(e) Choose $\alpha\in\mathbb C$ such that the parallelogram with the corners $\alpha$, $\alpha+\omega_1$, $\alpha+\omega_1+\omega_2$, $\alpha+\omega_2$ has no point of $\mathcal L$ on its boundary. (Such $\alpha$ exist: a point $\omega\in\mathcal L$ lies on a side only if $\alpha$ lies on one of four lines through $\omega$, $\omega-\omega_1$ or $\omega-\omega_2$ in the directions $\omega_1$, $\omega_2$; these are countably many lines in all, and they do not cover the plane.) It contains exactly one point of $\mathcal L$ in its interior (every complex number is congruent modulo $\mathcal L$ to exactly one point $\alpha+s\omega_1+t\omega_2$ with $0\le s,t<1$), and the corners in this order go round it in the positive sense, because $\mathrm{Im}(\omega_2/\omega_1)>0$. By (a) and the residue theorem the integral of $\zeta_{\rm w}$ over the boundary is $2\pi i$. The first and the third side together give $\int_\alpha^{\alpha+\omega_1}\big(\zeta_{\rm w}(u)-\zeta_{\rm w}(u+\omega_2)\big)du=-\eta(\omega_2)\,\omega_1$, and the second and the fourth give $\int_\alpha^{\alpha+\omega_2}\big(\zeta_{\rm w}(u+\omega_1)-\zeta_{\rm w}(u)\big)du=\eta(\omega_1)\,\omega_2$.

(f) By (c), $\zeta_{\rm w}(iu+i\varpi)=-i\,\zeta_{\rm w}(u+\varpi)=\zeta_{\rm w}(iu)-i\,\eta(\varpi)$. So $\eta(i\varpi)=-i\,\eta(\varpi)$. Legendre's relation with $\omega_1=\varpi$, $\omega_2=i\varpi$ reads $2i\varpi\,\eta(\varpi)=2\pi i$. So $\eta(\varpi)=\pi/\varpi$ and $\eta(i\varpi)=-i\pi/\varpi$. Now (d) gives $C_\varpi=-e^{\pi/2}$ and $C_{i\varpi}=-e^{(-i\pi/\varpi)(i\varpi/2)}=-e^{\pi/2}$. 
