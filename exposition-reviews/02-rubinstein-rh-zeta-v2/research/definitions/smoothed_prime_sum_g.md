---
type: definition
title: "Definition (the smoothed prime sum G(x))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.1, (I.2), p. 5"
tags: [part-i, analytic]
---

# Definition (the smoothed prime sum G(x))

Let $\Lambda(n)=\log p$ if $n=p^h$ is a prime power and $0$ otherwise. For real $v$ write $v_+=\max(v,0)$. Define

$$
S(x)=\sum_{n\le x}\Lambda(n)\Big(\frac xn-1\Big)=\sum_n\Lambda(n)\Big(\frac xn-1\Big)_+,\qquad
G(x)=S(x)-x\log x+(1+\gamma)x ,
$$

where $\gamma$ is Euler's constant. Equivalently $S(x)=x\int_1^x\psi(t)\,dt/t^2$ with $\psi(x)=\sum_{n\le x}\Lambda(n)$.
