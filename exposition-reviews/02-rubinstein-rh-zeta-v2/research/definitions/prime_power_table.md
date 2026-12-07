---
type: definition
title: "Definition (the table of cells of prime powers)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §4.1, (II.11), p. 35; §I.5 'The table', (I.24), p. 15"
depends_on: [auxiliary_prime_pair, twisted_prime_sum_g_chi]
tags: [part-ii, table]
---

# Definition (the table of cells of prime powers)

Fix $x$, $\varepsilon>0$ and an admissible pair $q,d$. Choose $n=2^e$ with $x^{2+8\varepsilon}\le n\le 2x^{2+8\varepsilon}$ and put $N=4n$. For odd $r$ write $[r]=\{r,-r\}\bmod N$; the $n$ classes $[r]$ of odd residues form a group $H$ under multiplication, whose elements label columns.

For an odd prime power $r=p^h$ with $p\ne q$ attach the *row* $v(r)=(1+\chi_q(r))/2\in\{0,1\}$ and, for a fixed label $t\in H$, the *column* $t[r]$. The pair $(v,s)$ is a *cell*; there are $2n$ cells. The *coefficient* of $r=p^h$ is

$$
c(r)=(1-\chi_d(r))\log p .
$$

It is $2\log p$ for an odd power of a nonsquare modulo $d$ ($p\neq d$), zero for other powers with $p\ne d$, and $\log d$ for every power of $d$.
