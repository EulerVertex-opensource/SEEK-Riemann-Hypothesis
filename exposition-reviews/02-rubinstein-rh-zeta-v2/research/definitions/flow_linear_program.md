---
type: definition
title: "Definition (flows, duals and the linear program F(D))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §5, 'The linear program', (III.95), p. 91"
tags: [part-iii, divisibility, linear-programming]
---

# Definition (flows, duals and the linear program F(D))

Fix a real $\ell>1$ (in the applications an odd prime, $\ell\ge3$). Let $d\ge2$ be even; the *sites* are the elements $s\in\mathbb Z/d$, and sums $s\pm i$ are taken modulo $d$. Let $D:\mathbb Z/d\to\mathbb R_{\ge0}$. Throughout, $i$ runs over the odd integers with $1\le i<d$. A *flow* is a family $\psi(s,i)\ge0$ ($s$ a site, $i$ odd, $1\le i<d$) with

$$
\sum_i\ell^i\psi(s,i)+\sum_i\psi(s-i,i)\le D(s)\quad\text{for all }s .
$$

$\mathrm{maxFlow}(D)$ is the supremum of $\sum_{s,i}\psi(s,i)$ over flows and $F(D)=\gamma\sum_sD(s)-\mathrm{maxFlow}(D)$, $\gamma=\ell/(\ell^2-1)$. A *dual* is a family $0\le\sigma(s)\le1$ with $\ell^i\sigma(s)+\sigma(s+i)\ge1$ for all $s$ and odd $i$ with $1\le i<d$. (Lean: `IsFlow`, `Fnum`, `IsDual`.)
