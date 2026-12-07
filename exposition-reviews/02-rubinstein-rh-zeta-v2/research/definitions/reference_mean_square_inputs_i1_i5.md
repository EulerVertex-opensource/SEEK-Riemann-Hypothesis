---
type: definition
definition_kind: assumption
title: "Assumption (inputs (I1)–(I5) for the reference mean square)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The reference mean square Θ_0', inputs (I1)–(I5), p. 76"
tags: [part-iii, size, assumption, quoted]
---

# Assumption (inputs (I1)–(I5) for the reference mean square)

The source takes these inputs from the Lean development; they are not proved in the paper.

- (I1) The singular modulus $j$ is an algebraic integer (classical).
- (I2) The conjugates of a curve with complex multiplication by $\mathcal O_K$ run equally often through the ideal classes of $K$.
- (I3) The class mean period formula: $\langle\log A_\rho\rangle=\log\pi+\gamma+\log(2\pi/\sqrt d)-c_d$.
- (I4) The tensor-power description of the normalised reference section of ranks $N,N'$: its squared norm is $\Theta_{0,\rho}=H_\rho^{fNN'}$.
- (I5) The reference section at $\rho$ is $\theta/\theta(0)$, for the characteristic whose zero is the marked half-period, with metric $e^{-2\pi yv^2}$ in the coordinates $z=u+v\tau$.

Here $K=\mathbb Q(\sqrt{-d})$, $c_d=L'(1,\chi_d)/L(1,\chi_d)$, $\rho$ runs over embeddings of a field of definition $M$ of the CM curve with its marked point of order two, $A_\rho=|\omega|^2y$ is the area of the period lattice scaled so that $g_2^3-27g_3^2=1$, and $f=2n$.

*Notation* (transcribed from the source, §III.4, "The reference mean square"; $N,N'$ are the ranks of the pair of lattices of the reference theta function, $\chi_d$ the quadratic character of $\mathbb Q(\sqrt{-d})$, $\gamma$ Euler's constant):

Let $K=\mathbb Q(\sqrt{-d})$ have discriminant $-d$, with $d$ prime and $d\equiv7\pmod8$ (these are the hypotheses of the application; the calculation below does not use them). Write $\chi_d$ for its quadratic character and $c_d=L'(1,\chi_d)/L(1,\chi_d)$. Let $M$ be a number field of definition for the elliptic curve with complex multiplication by $\mathcal O_K$ and its marked point of order two, enlarged if necessary. Average over all $[M:\mathbb Q]$ embeddings $\rho:M\hookrightarrow\mathbb C$, denoting this average by brackets. (The chain of maps is defined over a field containing $M$, and $H_{\bar\rho}=H_\rho$; so an average over the archimedean places of that field, as in the bound for the composite, is the same as this average.) The periods at $\rho$ form a lattice $\Lambda=\omega(\mathbb Z+\tau\mathbb Z)$, $y=\Im\tau>0$. The differential is scaled so that the Weierstrass invariants satisfy $g_2^3-27g_3^2=1$. Thus $A_\rho=|\omega|^2y$ is the area of this particular lattice. The marked point and its conjugates determine which of the three even theta functions to use.

In coordinates $z=u+v\tau$ on the torus, put
$$
\theta(z)=\sum_{m\in\mathbb Z+\alpha}
e^{\pi i m^2\tau+2\pi i m(z+\beta)},\qquad
(\alpha,\beta)\in\{(0,0),(0,\tfrac12),(\tfrac12,0)\}. \tag{III.54}
$$
 Choose the characteristic whose zero is the marked half-period in these coordinates. Write $T=|\theta(0)|>0$. The normalisation of the section at the origin divides it by $\theta(0)$; this is input (I5). In Jacobi coordinates its squared norm, averaged over the torus with total mass one, is
 $$
 H_\rho=\int_0^1\!\!\int_0^1
 \frac{|\theta(u+v\tau)|^2}{T^2}e^{-2\pi yv^2}\,du\,dv
 . \tag{III.55}
 $$

Here $N,N'\ge1$ are the integer ranks of the pair of lattices of the reference theta function and $n$ is the power of $2$ of Part II, so $fNN'>0$ with $f=2n$. *Further input taken from the source:* the chain of maps is defined over a field containing $M$, and $H_{\bar\rho}=H_\rho$ (so averages over the archimedean places of that field equal averages over the embeddings $\rho$ of $M$).
