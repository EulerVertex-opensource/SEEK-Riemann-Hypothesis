---
type: lemma
title: "Bound for one map and height of a chain of maps"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.4, 'Sums over classes, and composing the maps', (III.45)–(III.49), pp. 74–75"
depends_on: [coefficient_estimate_on_sphere_with_blocks]
tags: [part-iii, size, chain]
---

# Bound for one map and height of a chain of maps

Let $K$ be a number field with $s$ archimedean places $v$ (one embedding per conjugate pair), $V_j$ ($0\le j\le m$) finite-dimensional $K$-spaces with norms $\|\cdot\|_{j,v}$, and $K_j:V_j\to V_{j+1}$ $K$-linear. Suppose the classes at step $j$ are partitioned into $a_j$ groups of at most $H_j$ classes, with union $I_j$ and weights $0<w_j(p)\le1$, that $\|x\|_{j,v}^2=\sum_pw_j(p)\|f_p\|^2$, and that $K_jx$ is represented by $g_q=\sum_{p\in I_j}w_j(p)\epsilon_{pq}T_{pq}f_p$ with $|\epsilon_{pq}|=1$, $\|T_{pq}\|^2\le b_j(v)$. Then $\|K_j\|_v^2\le D_j(v)=a_ja_{j+1}H_jH_{j+1}b_j(v)$, and for $P=K_{m-1}\cdots K_0\ne0$ with $h(P)=s^{-1}\sum_v\log\|P\|_v^2$,

$$
h(P)\le\sum_{j=0}^{m-1}\Big\{\frac1s\sum_v\log b_j(v)+\log H_j+\log H_{j+1}+\log a_j+\log a_{j+1}\Big\}.
$$

With $b_j(v)$ from the block estimate, $\log b_j(v)\le2\log S_{j,v}+\sum_\tau\big(\sum_ih(\nu_{\tau,i})-n_\tau\log\Omega_\tau+2d_\tau\log(2n_\tau+2)+1\big)$.

## Proof

Transcribed from the source (the passage that gives the argument):

**Sums over classes, and composing the maps.** Fix the number field $K$ over which the matrices of the maps are defined. Let $v$ run over its archimedean places, with one embedding chosen for each conjugate pair, and let $s$ be the number of these places. For $0\le j\le m$ let $V_j$ be a finite-dimensional vector space over $K$. At $v$ its complexification has a norm $\|\cdot\|_{j,v}$. Consider $K$-linear maps $K_j:V_j\to V_{j+1}$ for $0\le j<m$. We write $\|K_j\|_v$ for the operator norm in these two norms.

Here is the precise information about one map needed for the chain. The classes at step $j$ are partitioned into $a_j$ groups, each containing at most $H_j$ classes. Write $I_j$ for their union and give each class $p$ a weight $0<w_j(p)\le1$. At each place a vector $x$ is represented by a tuple $f=(f_p)_{p\in I_j}$ in a complex normed space, with $\|x\|_{j,v}^2=\sum_p w_j(p)\|f_p\|^2$. Suppose that $K_jx$ is represented in the corresponding tuple space at step $j+1$ by
$$
g_q=\sum_{p\in I_j}w_j(p)\epsilon_{pq}T_{pq}f_p
\quad(q\in I_{j+1}),\qquad
|\epsilon_{pq}|=1,\qquad \|T_{pq}\|^2\le b_j(v). \tag{III.45}
$$
 The phases and the block operators may depend on $j$ and $v$. Here $b_j(v)\ge0$ is a squared bound, as supplied by the preceding coefficient estimate. Put $D_j(v)=a_j a_{j+1}H_jH_{j+1}b_j(v)$. Then $\|K_j\|_v^2\le D_j(v)$. Indeed, Cauchy--Schwarz gives
    $$
    \|g_q\|^2\le b_j(v)\Big(\sum_p w_j(p)\Big)
    \sum_p w_j(p)\|f_p\|^2 . \tag{III.46}
    $$
     Multiply by $w_{j+1}(q)$ and sum over $q$. The two sums of weights are at most $|I_j|\le a_jH_j$ and $|I_{j+1}|\le a_{j+1}H_{j+1}$. This proves the bound also when the tuples representing vectors form only a subspace of the space of all tuples.

Let $P=K_{m-1}\cdots K_0$. If $P\ne0$, define its archimedean height by $h(P)=s^{-1}\sum_v\log\|P\|_v^2$. At each $v$ a nonzero entry of the matrix of $P$ stays nonzero under the embedding of $K$. Consequently every $K_j$ has positive norm there, and every factor of $D_j(v)$ is positive. Successive application of the operator norm gives
$$
\log\|P\|_v^2\le\sum_{j=0}^{m-1}\log\|K_j\|_v^2
\le\sum_{j=0}^{m-1}\log D_j(v). \tag{III.47}
$$
 Averaging over $v$ proves
                  $$
                  h(P)\le\sum_{j=0}^{m-1}\left\{
                  \frac1s\sum_v\log b_j(v)
                  +\log H_j+\log H_{j+1}+\log a_j+\log a_{j+1}\right\}. \tag{III.48}
                  $$
                   Thus the contribution of each complex place can be estimated before the logarithms are averaged. Applying this result to the arithmetic maps requires the stated tuple representation with the same norm at the output of one map and the input of the next. The final period pairing, when appended to the chain, requires its own norm bound.

*Combining the two.* Take for $b_j(v)$ the square of the block estimate, with the period:
$$
\log b_j(v)\le2\log S_{j,v}+\sum_\tau\Big(\sum_ih(\nu_{\tau,i})-n_\tau\log\Omega_\tau+2d_\tau\log(2n_\tau+2)+1\Big), \tag{III.49}
$$
 where $d_\tau$ is the number of variables of block $\tau$. Then the height of the composite of $m$ maps is at most the sum over $j$ of the averages over $v$ of these quantities, plus the logarithms of the numbers of classes. Since $\sum_ih(\nu_i)\le h(n)=n\log n-n$ when $\sum_i\nu_i=n$, this has the shape of the first line of (II.58), provided the constants $S_{j,v}$ and the numbers of classes are under control, and provided the periods $\Omega_\tau$ average to $\Omega_E$.
