---
type: definition
title: "Definition (the groups Sha_l(E,e), their lengths h_{l,e}, and the statement VVle)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.9 §1, (III.252)–(III.253), pp. 151–152"
tags: [part-iii, galois-cohomology]
---

# Definition (the groups Sha_l(E,e), their lengths h_{l,e}, and the statement VVle)

Let $E$ be a number field, $\ell$ a prime, $e$ an integer, $S_\ell$ the primes of $E$ above $\ell$, $G_{E,\ell}$ the Galois group of the maximal extension of $E$ unramified outside $S_\ell$ (finite primes), $\chi_\ell$ the cyclotomic character, $W_e=\mathbb Q_\ell/\mathbb Z_\ell(-e)$ ($\sigma$ acts by $\chi_\ell(\sigma)^{-e}$), and $G_v$ a decomposition group at $v\in S_\ell$. Put

$$
\mathrm{Sha}_\ell(E,e)=\ker\Big(H^1(G_{E,\ell},W_e)\to\prod_{v\in S_\ell}H^1(G_v,W_e)\Big),\qquad h_{\ell,e}=\operatorname{length}_{\mathbb Z_\ell}\mathrm{Sha}_\ell(E,e)\in\{0,1,\dots\}\cup\{\infty\},
$$

with continuous cochain cohomology. For an integer $t\ge1$ and real $V_0$, $\mathrm{VVle}(E,t,V_0)$ means: for every prime $\ell$, $h_{\ell,e}<\infty$ for $1\le e<t$, and $\sum_{\ell\in S}\log\ell\sum_{1\le e<t}h_{\ell,e}\le V_0$ for every finite set $S$ of primes. (Lean `Sha`, `shaLen`, `VVle`; monotone in $t$ and $V_0$, `VVle.mono`.)
