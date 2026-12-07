---
type: proposition
title: "Terms of large discriminant"
status: draft
source:
  kind: "original"
  location: "sections/real-cell.tex, lines 1023-1029 (\\label{prop:real-large-class})"
depends_on: ["real_absolute_tail", "real_cell_contraction", "text_bessel_integrals_at_the_real_places_13"]
uses_definitions: ["def_automorphic_data", "def_definite_weights"]
tags: ["grh-manuscript", "sec-real-cell"]
manuscript_label: "prop:real-large-class"
---

\label{prop:real-large-class}
Consider a stable set of level-\(n\) terms with discriminant
greater than \(N^fN_n^{\min}\).
For fixed \(c,s,c'\) the norm of its cut amplitude is at most
\(\nu\sum_\gamma\alpha_n(\gamma)\), with the sum over the
chosen near representatives in Appendix~\ref{app:local}.

## Proof

*Transcribed from the proof environment, sections/real-cell.tex lines 1031-1114.*

For each double orbit under \(\mathsf U_c(g)\) and
\(\mathsf U^0_{c'}(g)\), select a representative \(\gamma\),
preferring one of the chosen near representatives when one exists.
Use the weight \(\omega_{c'}(\gamma^{-1} y)\) on the chosen term
and zero on the others. This weight sums to one under the full
left-right class action. Indeed, for each right coset modulo
\(\mathsf U^0_{c'}(g)\) there is exactly one pair of translations
giving the chosen term. The possible ambiguity belongs to
\(\mathsf U_c(g)\cap\gamma\mathsf U^0_{c'}(g)\gamma^{-1}\).
An element of this intersection fixes \(\gamma F\). The opposite
isotropic block of \(\gamma F\) has rank \(\varrho\), and a
unitriangular isometry fixing these columns is the identity:
its middle and top shear blocks vanish successively on the
rank-\(\varrho\) opposite projection. The cutoff identity for
\(\omega_{c'}\) proves the partition claim.

The cut integral vanishes unless its double orbit contains a
near term. Its two cut arguments can be put in the two frame
boxes by the class translations, using the existing right-hand
\(\omega_{c'}\) bound and the left cutoff construction.
On such a term make the change of variables \(y\mapsto\gamma t y\)
place by place in the integral, with \(t\) as in
Lemma~\ref{lem:real-cell-contraction} for \(R=R_B\).
The cut remains supported in the product of the compact sets
\(A_\gamma\) by that lemma, since
\(\omega_{c'}(ty)=\omega_{c'}(y)\) and
\(R_B\ge R_c\).
The \(L^2\) contractions tensor under the product probability
measure by Fubini, including for the single nonproduct test
\(\omega_{c'}(y)\). This test is at most one. Consequently one
choice of the translations has full compact integral of norm
at most the square root of the product of the masses in
\eqref{eq:real-cell-mass}. The sum of the errors from replacing
the cut by the full functions is at most the bound of
Corollary~\ref{cor:real-absolute-tail}, since the change of
variables has modulus one and the same orbit weight is in use.

We verify the two necessary scale inequalities. Write
\(d_I=\prod_v|I_v|\), \(q=10^5 n^4\),
\[
\begin{gathered}
S_0=\prod_{v,a}\lambda_{v,a}^2,\quad
S_1=\prod_{v,a}(\lambda_{v,a}^2)^{k+2(\varrho-a)},\\
m_E=2/\operatorname{rd}_E,\qquad
c_*=\left(\frac{\pi^k m_E^k\operatorname{rd}_E^{1/2}}
{(k-1)!N^k}\right)^f .
\end{gathered}
\]
The numerical hypothesis on the packet is
\[
M_0 g^{f\varrho(2k+2\varrho+1)}N^{kf}c_*
\le (1+b^{-9})E_0d_\infty c_G^f m_E^{-nf}
(\nu S_1/d_I)^2 .
\]
Substituting it in the product in \eqref{eq:real-cell-mass} gives
\[
\frac{4\prod_v m_{\gamma,v}(G)}
{\nu^2\alpha_n(\gamma)^2}
\le
\frac{4(1+b^{-9})2^{(k-1)f}R_B^{9nqf}\,
\delta^{2-q}S_1^2 S_0^{-2(k-1+q)}N^{-kf}}
{b^{kf}g^{f\varrho(2\varrho+1)}c_* m_E^{nf}}.
\]
Here \(S_1^2S_0^{-2(k-1+q)}\le b^{120qn^2f}\), since
\(\lambda_{v,a}^2\ge N^{-1}\) and
\(q>2\varrho+1\). After substituting \(c_*\), the remaining
factorial and discriminant factors are at most
\(b^{(k+n)f/1000}\), using
\((200fk\operatorname{rd}_E)^{1000}\le b\) and \(2\le\pi\).
The ratio is at most
\(8 b^{f(-k+18qn^3+120qn^2+(k+n)/1000)}\le1\).
Finally \(\delta\le b^{11n^3f}\) by the frame box and Hadamard.
The energy comparison \(E_0\ge \tau^{44}E_1\) gives
\[
\alpha_n(\gamma)^2
\ge b^{-46\varrho kf-11n^3f(k+1)}
\ge b^{-2k^3f}.
\]
Thus the full compact integral is bounded by
\(\nu\alpha_n/2\) per chosen term and the total tail
is at most the sum of the other halves. If there are no
near terms the cut integral is zero directly.
