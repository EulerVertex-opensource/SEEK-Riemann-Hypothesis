---
type: lemma
title: "Separation of rational frames"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma F.1, p. 88"
depends_on: [frame_integral_families]
uses_definitions: [admissible_datum]
tags: [appendix]
---
Let $u=\varrho$, $n=u+1$, and write the ordered frame as
$F=(e_0,\ldots,e_{u-1},z)$, with $f_u=z$. In rational coordinates the Hermitian
space is the orthogonal sum of $u$ hyperbolic planes and $X_0\perp Ez$,
where $X_0$ has identity Gram matrix and $\langle z,z\rangle=-N$.
The $e_i$ pair with their duals $e_i^*$. At a complex place $v$, let
$\Phi_v$ be the chosen embedding and put $s_{va}=g_v^{u-a}/\sqrt N$ for
$0\le a\le u$, where $1\le |g_v|\le b^{23}$ is the local scale.
Changing to the normalized real-place basis multiplies the matrix entry
in row $i$, column $j$ by $s_{vj}/s_{vi}$ on frame rows and columns.
On $X_0$ use scale one and on $e_a^*$ the inverse scale of $e_a$.
The normalized Gram operator $J$ exchanges each hyperbolic pair, is the
identity on $X_0$ and acts by $-1$ on $z$. In particular $\|J\|=1$.

Let $B_c$ be the finite adelic class basis. In the standard lattice basis
one middle column $x$ of $X_0$ is replaced by $x/\bar\pi+z/N$,
where $\pi\bar\pi=N$; the basis is then moved by the class representative
acting isometrically on $X_0$. Each $B_c$ fixes the frame columns and
leaves the rows along $e_i$ unchanged. Its integral Gram matrix
$J_{\rm lat}=B_c^*J_{\rm rat}B_c$ is independent of the class:
the altered column has squared Hermitian length $1/N-1/N=0$
and pairing $-1$ with $z$. For every rational term $g$ with
$K=B_c^{-1}gB_{c'}$ integral at the finite places, the two families

$$
Z_{ja}(g)=\langle f_j,g f_a\rangle,\qquad
A_{ia}(g)=(g f_a)_{e_i}\quad(0\le i<u)
$$
belong to $\mathcal O_E$. Indeed $Z_{ja}(g)$ is the $(f_j,f_a)$ entry
of $J_{\rm lat}K$ and $A_{ia}(g)$ is the corresponding row and
column of $K$. These equalities also hold at places dividing $N$.

Put $\rho=b^{37n}R$, $R\ge1$. In the normalized bases let $y_v$ be
points with $\|y_v^{-1}f_j\|\le\rho$ and Bessel length at most
$b^{6n+2}R$. Suppose that for a rational term $g$ as above, writing
$g_v$ for its normalized matrix,

$$
\delta_{va}:=\|y_v^{-1}(g_v-1)f_a\|<(N\rho)^{-1}
\qquad\text{for all }v,a.
$$
Then $gF=F$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

With the displayed change of basis,

$$
|\Phi_v(Z_{ja}(g)-Z_{ja}(1))|
\le |s_{vj}s_{va}|^{-1}\,\|y_v^{-1}f_j\|\,\delta_{va}
\le N\rho\,\delta_{va}.
$$
This is Cauchy--Schwarz applied to the normalized Gram operator after
using invariance of the form under $y_v$. An algebraic integer of
modulus strictly below one at each chosen embedding is zero, by its
absolute norm. Hence every pairing agrees with its value for the identity.
Pairing with the $e_i$ and $z$ gives the expected dual and $z$
coordinates of $g f_a$. Unitarity gives the same length as $f_a$.
After those coordinates have been fixed, the difference can have no
$X_0$ component: the remaining contribution to the length is the sum
of its squared absolute coordinates at a complex embedding. Consequently
$(g-1)f_a=\sum_{i<u}d_i e_i$ with $d_i=A_{ia}(g)-A_{ia}(1)\in\mathcal O_E$.

Fix $a$ and descend on $i$. After $d_j=0$ for $j>i$, the $i$th row of
any Bessel unipotent $w$ applied to $(g_v-1)f_a$ equals
$\Phi_v(d_i)s_{va}/s_{vi}$, by unitriangularity on the isotropic flag.
The Bessel subgroup splits as a unipotent times a compact middle
isometry acting isometrically in the normalized Euclidean metric.
Thus the infimum defining the length permits a unipotent $w$ with
$\|w y_v\|\le b^{6n+2}R$ (the additive one in the length absorbs
the approximation to its infimum). It follows that

$$
|\Phi_v(d_i)|\le b^{23u}\|w y_v\|\delta_{va}
\le b^{23u+6n+2}R\,\delta_{va}\le\rho\,\delta_{va}<1 .
$$
The norm argument gives $d_i=0$ and closes the induction.
