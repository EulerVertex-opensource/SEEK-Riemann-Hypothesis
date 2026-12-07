---
type: theorem
title: "Theorem III.1.1 (auxiliary primes)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Theorem III.1.1, pp. 60–61; proof pp. 61–65"
depends_on: [most_auxiliary_primes_good, tail_of_log_derivative_series]
uses_definitions: [twisted_prime_sum_g_chi]
tags: [part-iii, estimate-b, auxiliary-primes]
---

# Theorem III.1.1 (auxiliary primes)

Let $M\ge1$ be an integer, $0<\varepsilon<\frac1{52}$ and $A\ge1$. There is $Y_1$ such that for every $Y\ge Y_1$ there are primes $q$ and $d$ with:

(a) $q\equiv3\bmod8$ and $\frac12Y^{\varepsilon/5}<\log q\le Y^{\varepsilon/5}$.

(b) $d\equiv7\bmod16$ and $\frac12Y^{\varepsilon/5}(\log Y)^2<\log d\le Y^{\varepsilon/5}(\log Y)^2$.

(c) $q$ divides $d+1$, and so does every odd prime $p\le Y^{\varepsilon/5}$. Neither $q$ nor $d$ divides $M$.

(d) Let $\xi$ be a Dirichlet character modulo $M$, $(i,j)\in\{0,1\}^2\setminus\{(0,0)\}$, and $\chi$ the primitive character inducing $\xi\chi_q^i\chi_d^j$. Then for all $Y\le y\le Y^A$, $|G_\chi(y)|\le y^{1/2+\varepsilon/2}$ and $|\frac{L'}L(1,\chi)|\le4\log y$.

(e) Let $\rho$ be a real primitive character whose conductor divides $8M$, $(i,j)\ne(0,0)$, and $\chi$ the primitive character inducing $\rho\chi_q^i\chi_d^j$. Then $L(s,\chi)\ne0$ for $\operatorname{Re}s>1-\tfrac1{400}$, $|\operatorname{Im}s|\le 8M\exp(Y^{\varepsilon/5})\exp(j\,Y^{\varepsilon/5}(\log Y)^2)$.

The source notes (Remark (3)) that (c) implies that every prime up to $Y^{\varepsilon/5}$ splits in $\mathbb Q(\sqrt{-d})$.

## Proof

Transcribed from the source (the passage that gives the argument):

**Step 7: the choice of $q$ and $d$.**

*The prime $q$.* Take $m_0=8$, $a_0=3$, $U=e^z$. This is admissible. Take $F=8M$ and for $\Xi$ all primitive characters of conductor dividing $8M$, the trivial one included. Step 6 gives a prime $q\equiv3\bmod8$ with $\frac z2<\log q\le z$ such that every $\xi\chi_q$ has the three properties, with box height $8Me^z$.

*The prime $d$.* Now take $m_0=16\,q\prod_{3\le p\le z}p$ and let $a_0$ be the class with $a_0\equiv7\bmod16$ and $a_0\equiv-1$ modulo $q$ and modulo every odd prime $p\le z$. Take $U=e^{z'}$. Then $\log m_0\le4z=4z'/(\log Y)^2$, and the prime factors of $m_0$ are at most $z\le Y^{1/4}$, or equal to $q$, which exceeds $Z^2$. So $(m_0,a_0,U)$ is admissible. Take $F=8Me^z\le U^{1/2}$ and $\Xi=\{\xi\chi_q^a\}$ with $\xi$ as before and $a\in\{0,1\}$. Step 6 gives a prime $d\equiv7\bmod16$ with $\frac{z'}2<\log d\le z'$, with $d\equiv-1$ modulo $q$ and modulo every odd prime up to $z$, such that every $\xi\chi_q^a\chi_d$ has the three properties, with box height $8Me^{z+z'}$.

*Verification.* Parts (a)--(c) hold by construction; $q,d>8M$. For (d): a character $\xi$ modulo $M$ is induced by a primitive character of conductor dividing $M$, so the primitive character inducing $\xi\chi_q^i\chi_d^j$ is one of those treated, and $|G_\chi(y)|\le y^{1/2+\varepsilon/2}$ on $[Y,Y^A]$. The bound $|\frac{L'}L(1,\chi)|\le4\log Y\le4\log y$ is consequence (b) of Step 4, with $\log Q\le\log(8M)+z+z'\le3z'$. Part (e) is the zero-free box. 0◻
