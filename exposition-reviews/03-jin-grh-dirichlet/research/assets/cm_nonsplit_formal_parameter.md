---
type: lemma
title: "Formal parameter at a nonsplit prime"
status: draft
source:
  kind: "original"
  location: "sections/derivatives.tex, lines 192-212 (\\label{lem:cm-nonsplit-parameter})"
depends_on: ["cm_theta_integral_algebra", "text_the_normalized_cm_theta_function", "text_the_normalized_cm_theta_function_3"]
uses_definitions: []
tags: ["grh-manuscript", "sec-derivatives"]
manuscript_label: "lem:cm-nonsplit-parameter"
---

\label{lem:cm-nonsplit-parameter}
Let \(p\ge13\) be nonsplit in \(K\). Put \(q=p^e\), where
\(e=2\) for an inert prime and \(e=1\) for \(p=d\), and
write \(\nu=e/2\), \(Q=q-1\). There are \(\varpi,\pi\in R\)
of valuations \(\nu/Q,\nu\), respectively, and
\(S,\psi\in XR[[X]]\) with
\begin{equation}\label{eq:cm-parameter-congruence}
S-S^q\equiv X,\qquad
\psi\equiv u_0X^2+u_1S^{p+1}+u_2S^{p+q}\pmod{\pi}.
\end{equation}
In the inert case \(u_0=0\) and \(u_1\in R^\times\).
For each positive \(n\) prime to \(p\), there are
\(N_p\in R^\times\) and \(\kappa\) of valuation
\(1/(p-1)-\nu\) such that for every \(ny\in\Lambda\)
the expansion at \(\varpi X\) is
\begin{equation}\label{eq:cm-normal-form}
(U_y\theta)(\varpi X)
=\exp(\kappa\psi(N_pX))V_y(N_pX),
\qquad V_y\in R[[X]] .
\end{equation}

## Proof

*Transcribed from the proof environment, sections/derivatives.tex lines 214-329.*

The endomorphisms of the good model act on its completed
local ring at the identity. In the coordinate \(\phi(z)\)
on the parameter curve, they act by \(z\mapsto az\).
This coordinate vanishes at \(z=0\), which corresponds to
the marked point in \eqref{eq:cm-cubic}; translation by
that point identifies the two completed local rings.
The same stability holds for limits \(a\in\OO_{K,p}\).
The exponential \(\exp((a\bar a)L(z)-L(az))\) belongs
to \(\mathcal A\) for these limits, since each coefficient
is continuous in \(a\) and \(a\bar a\). In particular for
\(\zeta^Q=1\) the norm in this exponent is \(\zeta^{p+1}\).
In the inert case this is the unramified norm. In the
ramified case \(\zeta\) lies in \(\Q_p\) and
\(\zeta^{p+1}=\zeta^2\).

Take \(T=Q^{-1}\sum_{\zeta^Q=1}\zeta^{-1}\phi(\zeta z)\).
It generates \(\mathcal A\), since its linear term in
\(\phi\) is \(\phi\). Its inverse \(Z\) has the form
\[
Z(T)=T+\sum_{j\ge1} z_{1+jQ}T^{1+jQ},\qquad Z'\in R[[T]].
\]
The powers occur by \(\mu_Q\)-equivariance, and the
derivative is integral since \(dT/dz\) is an
\(\mathcal A\)-unit. Let \(\alpha=p\) in the inert case
and \(\alpha=\sqrt{-d}\) in the ramified case.
Its reduction is a purely inseparable isogeny of degree
\(q\). In the ramified case its tangent map is zero and
its degree is \(p\). In the inert case an étale
\(p\)-torsion component would give a unital action of
\(\F_{p^2}\) on a cyclic group of order \(p\); thus the
reduction of \([p]\) has no separable part.
If \(F_\alpha(T)\) is the integral endomorphism in the
\(T\) coordinate, its coefficient at \(T^q\) is a unit.
Comparing this degree in \(Z(F_\alpha(T))=\alpha Z(T)\)
gives \(v_p(z_q)=-\nu\).
Choose \(\varpi^Q=-1/z_q=\pi\).
For \(j\ge2\) one has \(v_p(1+jQ)\le(j-1)\nu\).
For \(e=2\) this follows for \(j\ge3\) from
\(1+jQ<p^j\), with \(j=2\) a unit. For \(e=1\),
the cases \(j=2,3\) are units, and for \(j\ge4\)
\(1+jQ<p^{1+\lfloor(j-1)/2\rfloor}\).
It follows from the integral derivative that
\(\varpi^{-1}Z(\varpi X)\) is integral and congruent to
\(X-X^q\) modulo \(\pi\). Its inverse is \(S\).

Set \(\kappa_0=\varpi^{p+1}/p\), and let \(\mathcal P\) retain
only degrees \(p+1\bmod Q\). We claim that
\(\psi=\kappa_0^{-1}(\mathcal P L)(\varpi X)\) has
\eqref{eq:cm-parameter-congruence}.
To check the two possible nonquadratic terms, put
\(M=(L-L_2 z^2/2)\circ Z\). Then \(M'=A Z'\), with
\(A(0)=0\) and \(A'=(\xi\circ Z)Z'\) integral.
For \(D_j=p+1+jQ\), a term in the coefficient of \(M'\)
in degree \(D_j-1\) uses the coefficient of \(A\) in
degree \(i=p+(j-h)Q>0\) and that of \(Z'\) in degree \(hQ\).
Its contribution to \([T^{D_j}]\kappa_0^{-1}M(\varpi T)\)
has valuation at least
\[
1+j\nu-v_p(D_j)-v_p(i)+v_p([T^{hQ}]Z').
\]
Here the last term is nonnegative and is \(\nu\) at \(h=1\).
For \(j=0\) the bound is nonnegative. For \(j=1\),
\(v_p(D_j)=1\) and \(i\) is divisible by \(p\) only
at \(h=1\), when \(i=p\). The bound is again nonnegative.
For \(2\le j\le7\), \(D_j\) is prime to \(p\), and
\(i=p\) is the only possibility with positive valuation.
For \(j\ge8\), both indices are at most \((j+2)q\), and
\(1+j\nu-2\log_p((j+2)q)\ge\nu\) for \(p\ge13\) and
\(e=1,2\). Thus all terms with \(j\ge2\) vanish modulo \(\pi\).
The series \(M\) starts in degree at least four. The
quadratic term is retained only if \(e=1\), when
\(v_p(\kappa_0^{-1}\varpi^2L_2/2)\ge0\).
The equivariance of \(Z\) makes the projection commute
with the substitution by \(Z\); substituting \(S\) after
rescaling therefore proves \eqref{eq:cm-parameter-congruence}.

In the inert case the \(T^{p+1}\) coefficient gives
\[
u_1=\frac{[z^{p-1}]\xi}{p+1}.
\]
To see it is a unit, for \(f\in\mathcal A\) the reduction
of \([z^{p-1}]f'\) is zero. Indeed in degrees at most \(p\),
\(Z=T\) and \(f\circ Z\) has integral coefficients,
so the derivative introduces a factor \(p\).
The cubic gives, for \(a\ge0\),
\[
(\xi^a\xi')'=(4a+6)\xi^{a+2}
+(a+1)a_1^2\xi^{a+1}+(4a+2)\xi^a .
\]
All the functions differentiated here are in \(\mathcal A\).
If \([z^{p-1}]\xi\) were zero in the residue field,
induction using \(0\le a\le(p-5)/2\) would give the same
for \(\xi^{(p-1)/2}\), whose coefficient there is one.
This proves the assertion about \(u_1\).

Finally put \(n_0=nQ\), and take \(N_p=n_0^{-1}\),
\(\kappa=-n_0^2\kappa_0\).
The product
\[
\prod_{\zeta^Q=1}
\exp\bigl(\zeta^{-(p+1)}L(\zeta z)-L(z)\bigr)
=\exp\bigl(Q(\mathcal P L-L)(z)\bigr)
\]
is an \(\mathcal A\)-unit. For each factor use the integral
exponential for the endomorphism \(\zeta^{-1}\), evaluated
at \(\zeta z\). Apply \eqref{eq:cm-translate-integrality}
to \(\delta=n_0\) and raise the product to \(n_0^2/Q\)
to replace \(\theta(z)^{n_0^2}\) by
\(\exp(-n_0^2(\mathcal P L)(z))\) times an element of
\(\mathcal A\). Elements of \(\mathcal A\) become integral
series at \(z=\varpi X\), since \(T(\varpi X)=\varpi S(X)\).
This gives \eqref{eq:cm-normal-form}, with the same
\(N_p,\kappa\) for all the translates. The valuation of
\(\kappa_0\) is \((p+1)\nu/(q-1)-1=1/(p-1)-\nu\).
