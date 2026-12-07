---
type: definition
title: "Definition (source and target spaces and normalized maps of a datum)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 8, \"The spaces and maps\", p. 16"
depends_on: [admissible_datum]
tags: [part2_determinant]
---
Let $X$ be the space of algebraic forms on the definite rank-$k$ space
$X_0$ at its prescribed level and Weyl weight. At each of the $f$ chosen places
$w\mid N$ there is a central scaling translation $T_w$ of order dividing
$N-1$. The ramified source is $S=\bigcap_w\ker(\sum_{i=0}^{N-2}T_w^i)$.
The argument of $S(y,\tau)$ distinguishes the prime sum from this space.
Write $Y$ for the principal-level automorphic forms of the prescribed type
on the rank-$r$ space $Y_0$, with the Petersson inner product. The finite
residue group $G$ at the chosen places of $p_0,p_1$ acts through $\rho$.
The central good-type projector $e_0$ has image $Y_T=e_0Y$.
The domain dimension of the normalized maps is $d_S=\dim_\mathbb C S$,
their target dimension is $d_T=\dim_\mathbb C Y_T$, and $d_X=\dim_\mathbb C X$.
For the Poincar\'e map $\Pi:X\longrightarrow Y$ defined by the chosen Bessel
functional and point, the normalization used throughout is

$$
P_g=c_B c_{\rm ss}^{-1}|G|\,e_0\rho(g)\Pi|_S,\qquad g\in G .
$$

The seesaw gives the common unit $c_{\rm ss}$, and the local divisibility
bounds determine the positive rational $c_B$ in Section 9.
Centrality implies $P_g=\rho(g)P_1$. At each infinite place $Y_0$ has signature $(r-m/2,m/2)$: the initial
string of length $m-1$ contributes $m/2-1$ hyperbolic pairs and one
negative central line, in addition to $k$ positive directions. The chain $\Theta_\xi$ takes its good forms through $m$ lifts
to algebraic forms on the definite terminal space $Y_m$.

*Many objects here (the Bessel functional and point, the residue group action $\rho$, the seesaw unit $c_{\rm ss}$, the chain $\Theta_\xi$) are fixed in the source only by reference to the construction and the Lean development.*
