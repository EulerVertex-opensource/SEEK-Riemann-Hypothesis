---
type: proposition
title: "The leading constant survives the cancellation of frame scales"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.1, \"The factors in the comparison\", p. 86"
depends_on: [frame_mass_bound]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f6_open_reduction_moment]
tags: [appendix, appendix_f_open_cell]
---
Assume the normalizations required of the filling (level class formula $h=H(N^k-1)^fm_k$ and the displayed values of $C_{{\rm Pois},i},R_{k-1},c_S,C_{\rm S},\nu,C_{\rm dec}$). Then $\prod_iC_{{\rm Pois},i}=R_{k-1}^2W$, $Pc^fD_E^{u/2}=c_SN^{2kf}V^{n+2J}$, and

$$
\frac{C_{\rm S}W}{\delta I_*\nu^2}
= \frac{H P m_r}{h}\le 1+b^{-9},
$$
where $I_*=(he)^2/(\delta m_r)$ and the inequality is (F.1) of [Mass bound for the frame](frame_mass_bound.md), valid at the constructed scales.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here are the normalizations required of the filling. Write $h$ for
its number of level classes, $e$ for the number of tensor-product
Bessel coordinates, $H$ for the order of the reduction of the
unitary subgroup on the rank-$k$ part, and $J=u(k+u)$.
The reduced unipotent has order $U=M^{f(2J+u)}$, the reduced
Bessel group has order $HU$, and $d_X=he$. The level class
formula is $h=H(N^k-1)^f m_k$. To obtain it from the fitted
level, the row congruence at each of the $f$ split level places
has index $N^k-1$, since $\mathrm{GL}_k(\mathbb F_N)$ acts
transitively on nonzero rows. The remaining principal level
has index $H$ by reduction. The mass multiplies by the level
index by orbit--stabilizer; at the fine level the stabilizers
are trivial. This uses the stated identification of the level
and surjectivity onto the respective reduction groups.

Write $V=(2/a_0)^f$, $c_j=2\pi^j/(j-1)!$,
$v_j=\prod_{l=1}^j c_l$, $c=c_k v_k/v_r$ and
$\Theta=\pi^{(2u+1)k}v_k/v_r$. Put

$$
g_v=Mw_v/(2\pi),\quad t_{vi}=g_v^{2(u-i)}/N,\quad
\Lambda=\prod_{v,i} t_{vi}^{k+2(u-i)},\qquad 0\le i\le u.
$$
In the measures of the filling the scalar quantities take the values

$$
\begin{aligned}
C_{{\rm Pois},i}&= V/\prod_v t_{vi}^2,&
R_{k-1}&=c^{f/2}e^{-1}\prod_{v,i}t_{vi}^{k-1+2(u-i)},\\
c_S&=\left(\frac{\pi^k}{(k-1)!N^k}\right)^f D_E^{1/4}V^k,&
C_{\rm S}&=(HU)Uh\,c_S,\\
\nu&=U N^{-kf} V^{-J} D_E^{u/4}/\Lambda,&
C_{\rm dec}&=\prod_v\Theta
\left(\frac{g_v^{2u+1}}{MN}\right)^{k-n^7}.
\end{aligned}
$$
In this display $e^{-1}=1/e$ denotes the reciprocal coordinate
count.  Set $W=V^n(e/\Lambda)^2/c^f$. Cancellation of one
factor $t_{vi}$ gives $\prod_i C_{{\rm Pois},i}=R_{k-1}^2 W$.
The relation between the rank-$k$ sphere and the frame is

$$
P c^f D_E^{u/2}=c_S N^{2kf}V^{n+2J}.
$$
Indeed, $s_{i+1,v}=c_{i+1}2^i/w_v^{i+1/2}$. Multiplication over
$i=k,\ldots,r-1$ cancels $v_k/v_r$, with
$\sum_{i=k}^{r-1}i=(2u+1)(k+u)$. Substituting
$\prod_v w_v=a_0^f$ proves the relation. It follows that

$$
\frac{C_{\rm S}W}{\delta I_*\nu^2}
 = \frac{H P m_r}{h}\le 1+b^{-9},
$$
where $I_*=(he)^2/(\delta m_r)$ and the inequality is
(F.1). In particular the leading constant survives
the cancellation of all frame scales.
