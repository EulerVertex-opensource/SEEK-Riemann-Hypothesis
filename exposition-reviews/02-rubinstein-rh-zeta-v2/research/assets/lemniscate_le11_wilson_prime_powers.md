---
type: lemma
title: "Lemma Le11 (Wilson's theorem for prime powers)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.12, Lemma Le11, p. 235"
tags: [part-iii, lemniscate, illustration]
---

# Lemma Le11 (Wilson's theorem for prime powers)

From §III.12 (an illustration: nothing in it is used in the deduction of the Riemann hypothesis). Transcribed from the source:

*Let $p$ be an odd prime, $b\ge1$ and $P=p^b$.*

1.  *$(N+P)!'\equiv-N!'\pmod P$ for every $N\ge0$.*

2.  *$N!'\cdot(P-1-N)!'\equiv(-1)^{N+1-\lfloor N/p\rfloor}\pmod P$ for $0\le N<P$.*

## Proof

Transcribed from the source:

*Proof.* (i) The integers prime to $p$ in an interval of length $P$ represent each invertible class modulo $P$ once. In the product of all invertible classes, each class cancels against its inverse, except the classes with $x^2=1$. If $P\mid(x-1)(x+1)$ then $p$ divides only one factor, since $p$ is odd; so $x=\pm1$, and the product is $-1$. (ii) By (i) with $N=0$, $(P-1)!'\equiv-1$. The factors $j$ of $(P-1)!'$ with $j\ge P-N$ are $j=P-j'$ with $1\le j'\le N$, $p\nmid j'$; there are $N-\lfloor N/p\rfloor$ of them, and their product is $\equiv(-1)^{N-\lfloor N/p\rfloor}N!'$. 
