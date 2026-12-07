---
type: definition
title: "Definition (good orbit patterns W)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.3, 'Good orbits', conditions (G1)–(G3), p. 70"
tags: [part-iii, columns, combinatorics]
---

# Definition (good orbit patterns W)

Let $\delta_1=x^{-\varepsilon/8}$. Let $n'\ge1$ and $W\subset\{0,\dots,n'-1\}$, read cyclically. Fix integers $L_2,K,r\ge1$, and put $u=\lceil1/\delta_1\rceil$, $\ell=(6r+1)u$, $M_0=\lceil(5+8\varepsilon)10^{6r+1}\log x\rceil$, $G'=(M_0+5)\ell$ and $N_1=\lceil\max(6eG'\delta_1,(5+8\varepsilon)\log_2x)\rceil+1$. Cut $\{0,\dots,n'-1\}$ into $\lfloor n'/\ell\rfloor$ consecutive *tiles* of length $\ell$ (numbered cyclically; a shorter remainder is ignored), and each tile into $6r+1$ *cells* of length $u$, numbered $1,\dots,6r+1$. A tile is *marked* if its odd-numbered cells contain no point of $W$ and each even-numbered cell contains exactly one point of $W$, at an even position. $W$ is *good* if

- (G1) every cyclic window of length $L_2$ contains at most $K$ points of $W$;
- (G2) among any $M_0+1$ consecutive tiles at least one is marked;
- (G3) every cyclic window of length $G'$ contains at most $N_1$ points of $W$.
