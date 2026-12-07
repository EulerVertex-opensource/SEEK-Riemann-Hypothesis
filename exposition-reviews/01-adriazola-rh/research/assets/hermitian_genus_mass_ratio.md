---
type: proposition
title: "Ratio of consecutive Hermitian genus masses"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.1, \"The consecutive masses\", pp. 85-86"
depends_on: []
uses_definitions: [admissible_datum]
tags: [appendix]
---
We compute the scalar comparison following the Siegel and sieve estimates of
§10.5.  Write $F=E^+$, $f=[F:\mathbb Q]$,
$u=\varrho$, $n=u+1$, $r=k+2u+1$, and $D_E=|\operatorname{disc}E|$.
Let $m_j$ be the mass of the genus of the standard definite
Hermitian lattice $\mathcal O_E^j$, with each class weighted by the
reciprocal of the order of its unitary automorphism group.

For $j\ge1$ one has

$$
\frac{m_{j+1}}{m_j}
=\left(a_0^{j+1/2}\frac{j!}{(2\pi)^{j+1}}\right)^f
L_F(j+1,\chi^{j+1}).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The quadratic extension $E/F$ is unramified at every finite place.
Indeed, complex conjugation acts nontrivially on both
$\mathbb Q(\zeta_{q_1})$ and $\mathbb Q(\sqrt{-d})$. Their
conductors are coprime. At any rational prime at least one of the two
fields is unramified, and inertia fixes that field pointwise. Thus the
inertia subgroup in $E/\mathbb Q$ has trivial intersection with
$\operatorname{Gal}(E/F)$. In particular
$a_0:=D_E^{1/(2f)}=|\operatorname{disc}F|^{1/f}$.
Let $\chi$ be the quadratic Hecke character of $E/F$.

Indeed the standard lattice is self-dual at every finite place, hence
maximal integral there. At a nonsplit finite place the extension is
unramified, and every unit is a norm, including the signed determinant
of the standard form. Thus all local correction factors in the mass
formula are one. Propositions 4.4 and 4.5 and (4.2)--(4.3) of
W. T. Gan, J. P. Hanke and J.-K. Yu, On an exact mass formula of
Shimura, Duke Math. J. **107** (2001), 103--133 [ghy], give
$m_l=2^{1-fl}\prod_{h=1}^{l}|L_F(1-h,\chi^h)|$.
Taking the ratio leaves only $2^{-f}|L_F(-j,\chi^{j+1})|$.
The completed Hecke functional equation [tate] has finite conductor one and
at each real place the gamma factor
$\Gamma_{\mathbb R}(s+e)=\pi^{-(s+e)/2}\Gamma((s+e)/2)$,
where $e\equiv j+1\pmod 2$, $e\in\{0,1\}$.
The quotient of the absolute gamma factors at $j+1$ and $-j$
is $2j!/(2\pi)^{j+1}$ by the reflection and duplication
formulas. This proves the asserted ratio.
