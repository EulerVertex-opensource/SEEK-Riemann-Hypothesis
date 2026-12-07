---
type: proposition
title: "Bound for the reference mean square Theta_0 (conditional on (I1)–(I5))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'The reference mean square Θ_0', (III.53)–(III.58), pp. 76–77"
uses_definitions: [reference_mean_square_inputs_i1_i5]
tags: [part-iii, size, theta, conditional]
---

# Bound for the reference mean square Theta_0 (conditional on (I1)–(I5))

Under (I1)–(I5),

$$
\langle\log\Theta_{0,\rho}\rangle\le\frac{fNN'}2\big(\log\sqrt d-\gamma+c_d\big).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**The reference mean square $\Theta_0$.** *This paragraph is conditional on the following inputs, which are not proved here.* The notation is explained below the list.

1.  The singular modulus $j$ is an algebraic integer (classical).

2.  The conjugates of a curve with complex multiplication by $\mathcal O_K$ run equally often through the ideal classes of $K$.

3.  The class mean period formula: $\langle\log A_\rho\rangle=\log\pi+\gamma+\log(2\pi/\sqrt d)-c_d$. (It follows from Kronecker's limit formula, [Wei76, Ch. VIII, §8], applied to the decomposition of the zeta function of $\mathbb Q(\sqrt{-d})$ over ideal classes.)

4.  The tensor-power description of the normalised reference section of ranks $N$, $N'$: its squared norm is $\Theta_{0,\rho}=H_\rho^{fNN'}$.

5.  The reference section at $\rho$ is $\theta/\theta(0)$, for the characteristic whose zero is the marked half-period, with the metric $e^{-2\pi yv^2}$ in the coordinates $z=u+v\tau$.

*Conclusion.* Under (I1)--(I5),
$$
\langle\log\Theta_{0,\rho}\rangle\le\frac{fNN'}2\big(\log\sqrt d-\gamma+c_d\big). \tag{III.53}
$$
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
 =\frac{1}{\sqrt{2y}\,T^2}. \tag{III.55}
 $$
  Indeed, integration in $u$ kills the mixed Fourier terms. The remaining integrals of $e^{-2\pi y(m+v)^2}$ tile the real line. Absolute convergence on the closed parallelogram justifies termwise integration.

*The arithmetic normalisation.* On the curve $Y^2=4x^3-g_2x-g_3$, let $e$ be the $x$-coordinate of the marked point, and $e',e''$ the other two roots of the cubic. Put $a=e-e'$, $b=e-e''$, $P=ab=3e^2-g_2/4$, and $X=P^{-3}\in M$. All three roots are distinct. The discriminant identity gives $16P^2(a-b)^2=1$, while the sum of the roots gives $g_2=\tfrac43((a-b)^2+P)$. Substituting these identities into $j=1728g_2^3$ yields
$$
(X+16)^3-jX=0. \tag{III.56}
$$
 The singular modulus $j$ is an algebraic integer by complex multiplication. The displayed monic equation therefore makes $X$ a nonzero algebraic integer. This is the only integrality calculation needed here.

For clarity, the classical Jacobi identities used to recover the absolute value of $X$ are as follows. The three half-period differences, up to sign, are $\pi^2\omega^{-2}$ times the fourth powers of the three even theta constants. The two differences through $e$ use the other two constants. The product of all three constants is $2\eta(\tau)^3$, where $\eta(\tau)=e^{\pi i\tau/12}\prod_{n\ge1}(1-e^{2\pi i n\tau})$. Finally, the discriminant identity $1=(2\pi/\omega)^{12}\eta(\tau)^{24}$ gives $|\omega|=2\pi|\eta(\tau)|^2$. Hence at each embedding
$$
|\rho X|=(T/|\eta(\tau)|)^{12},\qquad
A_\rho=4\pi^2 y|\eta(\tau)|^4,\qquad
\log H_\rho=\tfrac12\log(2\pi^2)-\tfrac12\log A_\rho
-\tfrac16\log|\rho X|. \tag{III.57}
$$
 Here the same algebraic number $X$ works at every embedding because its formula uses just the marked coordinate $e$ and $g_2$.

The conjugates of a curve with complex multiplication by $\mathcal O_K$ run equally often through the ideal classes of $K$ (input (I2)). By the class mean period formula of §I.7 in the discriminant-one scale (input (I3)), $\langle\log A_\rho\rangle=\log\pi+\gamma+
 \log(2\pi/\sqrt d)-c_d$, where $\gamma$ is Euler's constant. Since $|N_{M/\mathbb Q}X|$ is a positive integer, averaging gives
 $$
 \langle\log H_\rho\rangle
 =\tfrac12(\log\sqrt d-\gamma+c_d)
 -\frac{\log |N_{M/\mathbb Q}X|}{6[M:\mathbb Q]}
 \le \tfrac12(\log\sqrt d-\gamma+c_d). \tag{III.58}
 $$
  The reference section of ranks $N,N'$ has squared norm $\Theta_{0,\rho}=H_\rho^{fNN'}$, where $f=2n$ is the number of weight places ($n$ as in Part II). This last identity uses the tensor-power description of the normalised reference section; the integral of a product on independent elliptic coordinates factors. Thus its average logarithm is at most $fNN'$ times the displayed bound. This is the conclusion stated at the head of the paragraph.

*The step that uses $L_{\rm sc}$.* This step is separate from the conclusion above. In the application $|c_d|\le4\log x$, by Theorem III.1.1(d) with $M=1$ and $\chi=\chi_d$. Put $v_{\rm host}=\mathrm{rd}_E/2$, and let $L_{\rm sc}$ be the logarithmic scale of the Lean development; it is defined in the source. In the parameters of the chain one has $\log\sqrt d-\gamma\le\log v_{\rm host}$ (the inequality $\sqrt d\le v_{\rm host}$ itself holds for $N\ge8$ but fails for $N=4$, $q=3$) and $\log v_{\rm host}+|c_d|\le2L_{\rm sc}$; both inequalities are taken from the source. So the contribution is at most $fNN' L_{\rm sc}$.
