---
type: lemma
title: "Elementary scale checks for Theorem C"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.7, pp. 52-53"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, main_height]
tags: [part2_determinant, section11_lower_determinant]
---
The raw scales give
$L^{100}\le x$, $x^{10^6}\le x_1$, $x_1^{10^6}\le b$,
$\log L\ge10^{12}C_P$ and
$C_P\ge64$. In particular $L>e^{200}$,
$x\ge100$, $b\ge x^{10^{12}}$. The source data give
$\sqrt{x}\le m\le2\sqrt{x}$, $x^5\le r\le3x^5$,
$r/2\le k\le r$, $\delta=5r$, $1\le f\le x^{12}$.
Consequently

$$
B_0=\frac{f x b L^3}{mk}\ge\frac{f bL^3}{6x^{9/2}}
\ge100f x^{5000},\qquad
B_0\ge100x_1.
$$
The last inequality follows directly from
$b/x_1\ge x_1^{10^6-1}\ge x^{10^6(10^6-1)}$.
For the leading local defect term, its ratio to $B_0$ is at most
$4(4\cdot10^6e^{180})/L^2<1/2$; the remaining terms of
the regular-family budget satisfy
$(1+2\delta)x^{999}+x^{4000}+\log G_0+x^{30}\le x^{4001}$
using $\log G_0\le x^{32}$ and $x\ge100$.
The same bound on $\log G_0$ gives the twist-error inequality
$(4f+3)r\log G_0+2\le x^{999}$.
For the archimedean multiplier,
$(fmb/k)/B_0=m^2/(xL^3)\le4/L^3$,
hence $fmb/k+3x^{34}\le B_0$, and
$x^{33}+8f\le B_0$ as well. For the one-lift comparison,
divide its required absorption by $kB_0$:

$$
\frac{3fmbL^2+rB_0+10mx_1+6kB_0}{kB_0}
\le\frac{12}{L}+2+\frac{40}{L^3}+6<L .
$$
Also $2m^2\delta x_1\le120x^6x_1\le b$,
$4(2x_1^2+b^{-1})\le12x_1^2\le b$ and
$b\le fxbL^4=V$. Finally
$2x^{201}+x^{99}\le x^{202}$ and
$x^{99}+x^{202}b^2\le2x_1^2b^2$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The source derives each inequality from the raw scales of an [admissible datum](../definitions/admissible_datum.md); it states:

These estimates use no dimension lower bound and no sign assumption
on the main amount. The group-order and class-number bounds used in these
inequalities are detailed in Appendix D.
The auxiliary hook and box estimates enter through Aux.
