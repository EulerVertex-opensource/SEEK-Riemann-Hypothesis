---
type: lemma
title: "A new translate from two Hilbert-Schmidt estimates"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.1, eq. (10.4), pp. 31-32"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section10_spreading]
---
In the notation of §8, put $Q=\rho(e_0)$
for the good-type projector, so that $Y_T=QY$.
On the full source the maps associated to the residue action are

$$
G=\prod_{i=0}^1\prod_{w\mid p_i\text{ chosen}}\mathrm{GL}_r(\mathbb F_w),
\qquad B_g=|G|Q\rho(g)\Pi:X\longrightarrow Y_T.
$$
The restriction of $B_g$ to $S$, multiplied by the nonzero
scalar $c_B c_{\rm ss}^{-1}$ of Theorem 9.1, is $P_g$.

Choose the source coordinates indexed by the pairs consisting of a
source class and a Bessel coordinate (the coordinate isomorphism
includes the central translation by the lattice scale).
In these coordinates $X$ is a nonzero Euclidean space. Define
${\Pi_{\rm sc}}=(\operatorname{vol}(K_{\rm pr})\nu)^{-1/2}\Pi$ in these coordinates,
where $K_{\rm pr}$ is the principal level and $\nu>0$ is the unipotent
covolume. Both volume and covolume are positive. We use the Hilbert--Schmidt norm
$\|C\|_{\rm HS}^2=\operatorname{tr}(C^*C)$.
The estimates furnished by the arithmetic argument are

$$
\begin{aligned}\|Q{\Pi_{\rm sc}}\,\operatorname{pr}_Z\|_{\rm HS}^2
&\ge \dim Z-5b^{-4}d_X\quad(Z\subset X), \\
d_T\sum_{g\in G}\|{\Pi_{\rm sc}}^*\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2
&\le |G|(1+9b^{-4})d_X^2.\end{aligned} \tag{10.2, 10.3}
$$
Assume (10.2) and (10.3), and put $\epsilon=(8b^2)^{-1}$. Then $d_T>0$, and for every subspace $F\subset Y_T$ with $\alpha=\dim F/d_T$ there is $g\in G$ with

$$
\dim B_g^{-1}F\le\left(\frac{1+\alpha}{2}
+\frac32\epsilon\right)d_X . \tag{10.4}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For $Z=X$, (10.2) gives $\|Q{\Pi_{\rm sc}}\|_{\rm HS}^2>0$,
since $b\ge1000$ and $d_X>0$. Hence $d_T>0$.
Set $\epsilon=(8b^2)^{-1}$. The admissible scales imply
$5b^{-4},9b^{-4}\le\epsilon$ and $0<\epsilon<1/16$.

Let $F\subset Y_T$, $\alpha=\dim F/d_T$, and
$C_g=\rho(g){\Pi_{\rm sc}}{\Pi_{\rm sc}}^*\rho(g)^*$. By cyclicity of trace,

$$
\langle C_g,C_h\rangle_{\rm HS}
=\|{\Pi_{\rm sc}}^*\rho(g^{-1}h){\Pi_{\rm sc}}\|_{\rm HS}^2 .
$$
Summing over both indices and tracing against $\operatorname{pr}_F$
gives the identities

$$
\left\|\sum_g C_g\right\|_{\rm HS}^2
= |G|\sum_g\|\Pi_{\rm sc}^*\rho(g)\Pi_{\rm sc}\|_{\rm HS}^2,
\qquad
\operatorname{tr}(\operatorname{pr}_F C_g)
= \|\operatorname{pr}_F\rho(g)\Pi_{\rm sc}\|_{\rm HS}^2.
$$
Cauchy--Schwarz in the space of operators and (10.3) give

$$
\left(\frac1{|G|}\sum_g
\|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2\right)^2
\le\alpha(1+\epsilon)d_X^2 .
$$
Since $2\sqrt{\alpha(1+\epsilon)}\le\alpha+1+\epsilon$,
some $g$ satisfies
$\|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\|_{\rm HS}^2
\le(1+\alpha+\epsilon)d_X/2$.
Put $Z=(Q\rho(g){\Pi_{\rm sc}})^{-1}F$.
On $Z$ the maps $Q\rho(g){\Pi_{\rm sc}}$ and $\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}$
agree: the component orthogonal to $Y_T$ is orthogonal to $F$.
Moreover $Q$ commutes with the unitary $\rho(g)$.
Thus

$$
\dim Z-\epsilon d_X
\le\|Q{\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
=\|\operatorname{pr}_F\rho(g){\Pi_{\rm sc}}\operatorname{pr}_Z\|_{\rm HS}^2
\le(1+\alpha+\epsilon)d_X/2.
$$
Coordinate change and multiplication of a map by a nonzero scalar
preserve the dimension of the preimage of every subspace. In particular
$Q\rho(g){\Pi_{\rm sc}}$ and $B_g$ have preimages of equal dimension.
We have proved, for every $F\subset Y_T$, the existence of $g$ with *[the display that follows in the source is the one stated above]*
