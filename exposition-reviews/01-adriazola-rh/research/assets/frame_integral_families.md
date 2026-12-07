---
type: lemma
title: "Two families of algebraic integers attached to a frame"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.2, \"Two families of algebraic integers\", p. 88"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_f_open_cell]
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

For every rational term $g$ with $K=B_c^{-1}gB_{c'}$ integral at the finite places, $Z_{ja}(g)=\langle f_j,gf_a\rangle$ and $A_{ia}(g)=(gf_a)_{e_i}$ ($0\le i<u$) belong to $\mathcal O_E$; the lattice Gram matrix $J_{\rm lat}=B_c^*J_{\rm rat}B_c$ is independent of the class.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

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
