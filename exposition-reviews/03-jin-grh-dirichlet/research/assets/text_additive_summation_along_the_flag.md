---
type: proposition
title: "Additive summation along the flag"
status: draft
source:
  kind: "original"
  location: "sections/sieve.tex, lines 134-237 (running text of the manuscript)"
depends_on: []
uses_definitions: ["conv_asymptotic_regime"]
tags: ["grh-manuscript", "sec-sieve"]
---

The assertions established in this passage of the running text (`sections/sieve.tex, lines 134-237 (running text of the manuscript)`, under the heading “Additive summation along the flag”). The passage is transcribed verbatim under Proof; below, verbatim, is each paragraph of it that another part of the manuscript cites by label.

Assume the sum of \(\beta\) at these nonzero frequencies is at
most \(\varepsilon_0\) at each \(i\). If
\[
H_i=\sum_{p\in A_f^i}\Lambda_i(h_i(p,1)),\qquad
H_i^2\le\Gamma\prod_{a<i}c_a ,
\]
then for \(V\subset A_f\) the bound is
\begin{equation}\label{eq:iterated-poisson}
\Re\sum_{t\in V}\sum_{p,q\in A_f^i}
J_{i+1}(h_i(p,t),h_i(q,t))
\le\left(\prod_{a\le i}c_a\right)
\bigl(E_*+(2i+1)\Gamma\varepsilon_0\bigr).
\end{equation}
Indeed, apply \eqref{eq:one-sided-poisson} to the head sum.
The nonzero frequencies cost at most \(c_i\varepsilon_0 H_i^2\).
The zero frequency is \(c_i\sum_{p,q}J_i(P,Q)\) with
\(P=h_i(p,1)\) and \(Q=h_i(q,1)\). At \(i=0\) it is at most
\(c_0 E_*\). For \(i>0\) the equal last entries give the sum at
\(i-1\) on \(V=A_f\). The unequal terms cost at most
\(c_i\varepsilon_0 H_i^2\), giving \(2(i-1)+1+2=2i+1\).

## Proof

*Transcribed verbatim: sections/sieve.tex, lines 134-237 (running text of the manuscript).*

\subsection{Additive summation along the flag}

Use Lebesgue measure on \(\C^\Phi\) and finite additive volume
\(v_E=2^f/\sqrt{|D_E|}\) on \(\widehat{\OO}_E\). Approximation
at finite places leaves the lattice \(\OO_E\) of covolume
\(v_E^{-1}\) at infinity, so \(\A_E/E\) has volume one. Its
character is
\[
\psi_E(z)=e^{-4\pi i\sum_{v\in\Phi}\Re z_v}\,\psi_f(z_f),
\qquad \psi_f(a+\widehat{\OO}_E)=e^{2\pi i\operatorname{Tr}_{E/\Q} a}
\quad(a\in E).
\]
The finite definition uses the Chinese remainder theorem after
clearing denominators, and is independent of \(a\) by trace
integrality. The characters \(\psi_E(y\,\cdot)\), \(y\in E\),
separate points. Indeed, subtract a rational point to make the
finite component integral. If all pairings are trivial, testing
with \(\OO_E\) puts the infinite component in the inverse
different. Subtract it too. Density of \(E\) in the finite adeles
and local trace duality then force the finite component to vanish.

Suppose \(F\ge0\) is integrable on \(\A_E\), lower semicontinuous
at a finite set \(V\subset E\), and
\(\widehat F(y)=\int F(z)\psi_E(-yz)\,dz\) is summable in absolute
value over \(E\). The periodization has these coefficients by
unfolding. By separation and density of the character algebra
it agrees almost everywhere with the continuous sum of its
Fourier series. Near the identity the periodization is at
least \(\sum_{t\in V}F(t)-\delta\) by lower semicontinuity.
Let \(\delta\downarrow0\) to obtain
\begin{equation}\label{eq:one-sided-poisson}
\sum_{t\in V}F(t)\le \sum_{y\in E}|\widehat F(y)|.
\end{equation}

Let \(S_f\) contain all finite places over \(g\) and put
\(\mathcal P=\C^\Phi\times\prod_{w\in S_f}E_w\), with finite
integer volume one. Write \(z_{S_f}\) extended by zero and use
\(\eta(z)=\prod_v e^{z_v-\overline{z_v}}\psi_f(-z_{S_f}/\varpi)\).
Let \(i_{\max}\) be the last pivot index and \(A_f\) a finite set
of nonzero \(S_f\)-units. For \(0\le i\le i_{\max}\), form \(h_i(p,t)\)
by adjoining \(t\) to \(p\in A_f^i\) and padding with ones to
length \(i_{\max}+1\). Multiply entry \(a\) at
infinity by \(l_{v,a}>0\), retaining the finite coordinates.
Write \(c_i=v_E/\prod_v l_{v,i}^2\).

Let \(J_i\) be kernels obtained from \(J_{i+1}\) by integrating
the common entry \(i\), with arbitrary values on the null
sets where a coordinate is zero. Suppose the continuous top
kernel \(J_{i_{\max}+1}\) is positive semidefinite on each common last
entry. Thus at step \(i\) the sum over pairs of heads on a
common entry is nonnegative and, at unit sample points, lower
semicontinuous by Fatou's lemma applied to the integrated top
quadratic form. Assume \(|J_0|\le E_*\) and that for nonzero
frequencies the integrals converge and satisfy
\[
\left|\int_{\mathcal P}\eta(\xi z)
J_{i+1}\bigl(P[i\leftarrow z],Q[i\leftarrow z]\bigr)\,dz\right|
\le \beta(\xi)\Lambda_i(P)\Lambda_i(Q).
\]
Here \([i\leftarrow z]\) replaces entry \(i\) and the head weights
\(\Lambda_i\) and majorant \(\beta\) are nonnegative. Also assume
for distinct \(t,u\in A_f\) at \(i<i_{\max}\) that
\[
|J_{i+1}(h_i(p,t),h_i(q,u))|
\le \varepsilon_0\Lambda_{i+1}(h_i(p,t))\Lambda_{i+1}(h_i(q,u)).
\]
The local calculation for unequal pivots uses the same Fourier
majorant at \(g^{-1}(t^{-1}-u^{-1})\) with infinite scale
\(g/l_{v,i}\).

To apply \eqref{eq:one-sided-poisson}, lift the function of the
common entry by \(z_v\mapsto l_{v,i}z_v\) and set it to zero off
the finite adeles integral outside \(S_f\). Its integral is
multiplied by \(c_i\), since the restricted finite measure
assigns \(v_E\) to the product of integer rings. In the Fourier
sum index the characters by \(y/\varpi\), \(y\in E\). Invariance
under integer translations outside \(S_f\) forces \(y\) to be
integral there, as \(\varpi\) generates the different. The
character at \(S_f\) is \(\psi_f(-y z_{S_f}/\varpi)\), and at
infinity it is \(\exp(\xi_v z_v-\overline{\xi_v z_v})\), where
\(\xi_v=2\pi i\,v(y)/(v(\varpi)l_{v,i})\). This follows from the
complex trace \(2\Re\).

Assume the sum of \(\beta\) at these nonzero frequencies is at
most \(\varepsilon_0\) at each \(i\). If
\[
H_i=\sum_{p\in A_f^i}\Lambda_i(h_i(p,1)),\qquad
H_i^2\le\Gamma\prod_{a<i}c_a ,
\]
then for \(V\subset A_f\) the bound is
\begin{equation}\label{eq:iterated-poisson}
\Re\sum_{t\in V}\sum_{p,q\in A_f^i}
J_{i+1}(h_i(p,t),h_i(q,t))
\le\left(\prod_{a\le i}c_a\right)
\bigl(E_*+(2i+1)\Gamma\varepsilon_0\bigr).
\end{equation}
Indeed, apply \eqref{eq:one-sided-poisson} to the head sum.
The nonzero frequencies cost at most \(c_i\varepsilon_0 H_i^2\).
The zero frequency is \(c_i\sum_{p,q}J_i(P,Q)\) with
\(P=h_i(p,1)\) and \(Q=h_i(q,1)\). At \(i=0\) it is at most
\(c_0 E_*\). For \(i>0\) the equal last entries give the sum at
\(i-1\) on \(V=A_f\). The unequal terms cost at most
\(c_i\varepsilon_0 H_i^2\), giving \(2(i-1)+1+2=2i+1\).
