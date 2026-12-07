---
type: definition
title: "Definition (the weighted prime sums P_{u,t,j} and main terms M_{u,t,j})"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §4.2–§4.3, (II.13), (II.14), (II.16), pp. 36–37; §I.5, (I.25)"
depends_on: [prime_power_table]
tags: [part-ii, table]
---

# Definition (the weighted prime sums P_{u,t,j} and main terms M_{u,t,j})

Let $b=\exp(x^\varepsilon)$. The *data* of the construction are: nonempty subsets $T,T_2\subset H$; integers $a_t>0$ for $t\in T$ with $|a_t/b-x|\le1$; $m$ maps of initial rank $k$; and for each translate $u\in H$ and $1\le j\le m$, $2n$ positive weights $w_{u,j}(v,s)$ (integers in the construction). Put $\delta=|T_2|/n$. The *distinguished* cells are $(1,s)$ with $s\in uT_2$; their weights satisfy $b\le w_{u,j}(1,s)\le b+O(b/(nx^2))$, and at every other cell $a_t/w_{u,j}(v,s)\ge\exp(x^{\varepsilon/3})/3$.

With $a=a_t$, $w=w_{u,j}$:

$$
P_{u,t,j}=\sum_{\substack{p\ {\rm odd\ prime}\\p\ne q}}\ \sum_{h\ge1}
(1-\chi_d(p^h))\log p\,
\big(a_t/p^h-w_{u,j}(v(p^h),t[p^h])\big)_+ ,
$$

$$
\langle\log w\rangle=\frac{1}{2n}\sum_i\log w_i,\qquad
M_{u,t,j}=a_t\big(\log a_t-1-\gamma+c_{\chi_d}-\langle\log w\rangle\big).
$$

The normalisation is $B=|T|\,m\,b\,\delta/2$.
