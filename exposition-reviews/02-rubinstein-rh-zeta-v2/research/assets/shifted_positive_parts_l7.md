---
type: lemma
title: "Lemma L7 (shifted positive parts)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.6 §4, Lemma L7, (III.127), p. 108"
tags: [part-iii, prime-sum]
---

# Lemma L7 (shifted positive parts)

Let $p\ge2$, $A\ge0$, $c\ge0$, and for odd $i\ge1$ let $\psi_i\ge1$, $c_i\ge0$. Let $\mathrm{odd}_p(A)$ be the number of odd $i\ge1$ with $p^i\le A$. Then

$$
\sum_{i\ \mathrm{odd}}\Big(\frac{A-2c}{p^i}-\psi_i+c_i-c\Big)_+\ge\sum_{i\ \mathrm{odd}}\Big(\frac A{p^i}-\psi_i\Big)_+-c\Big(1+\frac2p\Big)\mathrm{odd}_p(A),
$$

and $\mathrm{odd}_p(A)\le\frac12(\log_pA+1)$ if $A\ge1$.

## Proof

Transcribed from the source:

*Proof.* For each $i$, $\frac{A-2c}{p^i}-\psi_i+c_i-c\ge\frac A{p^i}-\psi_i-c(1+\frac2{p^i})$. The positive part is increasing, and subtracting a number $\ge0$ lowers a positive part by at most that number. If $p^i>A$ then $A/p^i-\psi_i<0$, so the term on the right is $0$ and nothing is lost. The odd $i$ with $p^i\le A$ are the odd $i$ with $1\le i\le\log_pA$; for $A\ge1$ their number is at most $\frac12(\log_pA+1)$. 
