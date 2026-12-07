---
type: definition
title: "Definition (Hypothesis O24: the weights of the construction)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Hypothesis O24, p. 179–180"
depends_on: [weights_interlacing_o15, hypothesis_o23_parameters, hypothesis_o12_spaces_lattices]
tags: [part-iii, objects, hypothesis, quoted]
---

# Definition (Hypothesis O24: the weights of the construction)

Assumed in the paper, taken from the Lean development (not proved). Transcribed from the source:

*Fix $x$, $u$ and a word $\mathsf w$. At each place $\tau\in\Phi$ there are numbers*
$$
\xi_0>\psi_0>\xi_1>\dots>\psi_{k-2}>\xi_{k-1}>-\theta_0,\qquad
\theta_0<w_{1}<\theta_1<w_{2}<\dots<\theta_{m-1}<w_{m}, \tag{III.288}
$$
 *with $\xi_i\in\mathbb Z+\frac12$ and $\psi_i,\theta_j,w_j\in\mathbb Z$, and with all gaps $w_j-\theta_{j-1}$ and $\theta_j-w_j$ at least $(t_0+3)/2$, such that (a)--(d) hold.*

1.  *$w_j=w_j(\tau)$ is the weight $w_{u,j}(v,s)$ of the table of §3 for the cell $(v,s)$ of $\tau$. The numbers $\psi,\theta,w$ do not depend on the word; the numbers $\xi$ do.*

2.  *For $0\le j\le m$ the forms at stage $j$ have, at the place $\tau$, the highest weight $\lambda^{(j)}(\tau)$ of rank $N_j$ with entries $\lambda^{(j)}_i=\xi_{i-1}-\frac{k+1}2+i$ for $1\le i\le k$, followed, for $j'=1,\dots,j$, by $t_0+1$ entries equal to $-w_{j'}(\tau)+\frac k2+(2j'-1)\frac{t_0+1}2$.*

3.  *At a top place $(0,t)$, $t\in T$,*
    $$
    \xi_0=a_t+\tfrac{k-1}2,\qquad \xi_{k-1}=-b_t-\tfrac{k-1}2 . \tag{III.289}
    $$

4.  *At the other places $S_{\rm c}\le\xi_0-\psi_0\le C_{\rm c}S_{\rm c}$, and at all places $0\le\psi_i\le S_{\rm c}$.*


The display (III.288) is (III.250) of §III.8, where $w_{j+1}$ is written $e_j'$. By (a), *the weights of the table are the parameters $w_j$ of the chain*. Put
$$
\{\xi_0,\dots,\xi_{k-1}\}\ \cup\ \bigcup_{i=1}^{j}\mathrm{bl}\big(-w_i(\tau),\,t_0+1\big), \tag{III.290}
$$
 a set of $N_j=k+j(t_0+1)$ half-integers; the gaps in (III.288) make the blocks disjoint. The set (III.290) is the *parameter* of the forms at stage $j$. By a direct computation from (b), the shifted weight of $\lambda^{(j)}(\tau)$ is (III.290) translated by $j(t_0+1)/2$. So (III.290) is the shifted weight of the representation obtained from that of highest weight $\lambda^{(j)}(\tau)$ by multiplying it by $\det^{-j(t_0+1)/2}$; for $j=0$ it is the shifted weight of $\lambda^{(0)}(\tau)$ itself. *Each lift adds to the parameter a block of $t_0+1$ consecutive numbers centred at $-w_j$*; in the highest weight these are $t_0+1$ equal entries. By (b) and (III.289), the highest weight at stage $0$ at a top place begins with $\lambda_1=a_t$ and ends with $\lambda_k=-b_t$: *the order $a_t$ is the length of the first row of the weight at the top place $(0,t)$* (§I.4.3). The first chain of (III.288) is the interlacing condition of the branching rule for the ranks $k$ and $k-1$. Clause (b) transcribes the list that the record attaches to stage $j$. The forms of the source are scalar functions on a finite set lying over the classes; we did not trace how the source passes from the list to the representation (§9, row 18).

**The chain.** For a word $\mathsf w$ and $0\le j\le m$ let $V_j=V_j(\mathsf w)$ be the space of forms on $\mathrm{Cl}_j(\mathsf w)$ (that is, on the classes of these lattices) of the weight $(\lambda^{(j)}(\tau))_\tau$ of O24(b). The *chain of lifts* is a sequence of linear maps
$$
V_0\xrightarrow{\ K_0\ }V_1\xrightarrow{\ K_1\ }\cdots\xrightarrow{\ K_{m-1}\ }V_m,\qquad
(K_j\phi)(L')=\sum_{L\in\mathrm{Cl}_j}\frac{1}{|\Gamma_L|}\,\epsilon(L,L')\,\mathbf K_j(L,L')\,\phi(L), \tag{III.291}
$$
 where $\mathbf K_j(L,L')$ is a linear map between the spaces of values and $|\epsilon(L,L')|=1$. That the construction provides such maps is part of Hypothesis O19. This is the form of Part II, §6.2 (the display defining $T_jf$ there), and the form assumed in §III.4. The numbering is that of §III.4; §III.7 writes $K_j:V_{j-1}\to V_j$. What $\mathbf K_j(L,L')$ is, is the subject of §5.
