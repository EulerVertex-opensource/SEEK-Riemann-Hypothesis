---
type: lemma
title: "The additive sieve error"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.1, \"The additive sieve error\", p. 87"
depends_on: [filling_scalar_comparison]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [appendix, appendix_f_open_cell]
---
Under the filling normalizations, for $t=|T|\le f$,

$$
C_{\rm S}W b^{2403n^9 f} C_{\rm dec}
\le b^{2404n^9 f+2kf-11kf}I_*\nu^2
\le b^{-10-6kt}I_*\nu^2 .
$$
and after division by $R_{k-1}^2b^{-6kt}I_*\nu^2$ the two block bounds of Section 10.5 give at most $(1+z^6)\{(1+z^9)^2(1+z^6)+z^{10}\}\le1+z^4$, $z=b^{-1}\le10^{-3}$; hence F6 holds given the Siegel estimate, the sieve bound and the identification of measures.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Write $s=\sqrt{a_0}$, $Q=Ms^2/(2\pi)$, and
$X=Q^{2u+1}/(MN)$. Dividing by $I_0=HUhe$ and inserting the
constants above gives

$$
\frac{C_{\rm S}W C_{\rm dec}}{e I_0\nu^2}
=\left[
(2/s^2)^{n+2u^2}
\frac{s^{1-2u}}{2 M^{u(2u+1)}} X^{-n^7}
\right]^f .
$$
For verification, the quotient before simplification is
$c_S V^{n+2J} N^{2kf} C_{\rm dec}/(U c^f D_E^{u/2})$.
Use $\Theta/c=\pi^{(2u+1)k}/c_k$ and
$C_{\rm dec}=\Theta^f X^{f(k-n^7)}$. The factor $X^{fk}$
cancels the remaining factorial and powers involving $k$.
Here $Q\ge1$, since each fitted $g_v\ge1$, and
$X^{-1}\le MN\le b^{23+60n}$. Since $s\ge1$, $u\ge1$,
and $n+2u^2+(23+60n)n^7\le n^9$ for $n\ge10^5$, the
quotient is at most $b^{n^9 f}$. The scale bounds
$e\le b^{2kf}$, $b^{11kf}I_0\le I_*$ and $512000n^9\le k$
therefore give, for $t=|T|\le f$,

$$
C_{\rm S}W b^{2403n^9 f} C_{\rm dec}
    \le b^{2404n^9 f+2kf-11kf}I_*\nu^2
    \le b^{-10-6kt}I_*\nu^2 .
$$
These size bounds are among the fitting estimates. In particular the
last inequality uses $2404n^9f+10\le 3kf$.

Finally $f\le b/1000$ eventually, so
$(1+b^{-10})^f\le\exp(b^{-9}/1000)\le 1+b^{-9}$.
After division by $R_{k-1}^2 b^{-6kt} I_*\nu^2$, the two block
bounds of §10.5 now give at most

$$
(1+z^6)\{(1+z^9)^2(1+z^6)+z^{10}\}\le 1+z^4,
\qquad z=b^{-1}\le10^{-3}.
$$
To see the last inequality, put $y=z^4/100$, replace each of
$z^6,z^9,z^{10}$ by $y$, and use
$(1+y)^4+y(1+y)\le1+17y$ for $0\le y\le1$.
The same comparison is valid for the empty fixer. This proves the
scalar estimate from the displayed filling normalizations. After the parametrization in §F.6, the Siegel estimate for the block sum,
the finite-place and archimedean kernel estimates giving the sieve
bound, and the identification of the fitted measures and level
with those used above remain hypotheses of the application.
