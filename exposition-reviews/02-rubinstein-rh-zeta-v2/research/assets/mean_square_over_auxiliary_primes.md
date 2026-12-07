---
type: lemma
title: "Mean square of short character sums over the primes of P (Step 2 of III.1)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.1, Step 2, (III.11)–(III.13), p. 63"
depends_on: [quadratic_character_sums_over_p]
uses_definitions: [admissible_prime_set_p]
tags: [part-iii, estimate-b]
---

# Mean square of short character sums over the primes of P (Step 2 of III.1)

For $y\ge1$, an odd prime $q$ and a function $\kappa$ with $|\kappa(n)|\le1$ put

$$
S(y,q,\kappa)=\sum_{n\le Z}\Lambda(n)\min\Big(1,\frac yn\Big)\kappa(n)\Big(\frac nq\Big).
$$

Let $(m_0,a_0,U)$ be admissible. Then for $Y\le y\le Y^A$ and every such $\kappa$,

$$
\sum_{q\in P}|S(y,q,\kappa)|^2\le C\,y\log y\,|P| .
$$

## Proof

Transcribed from the source:

*Proof.* Write $c_n=\Lambda(n)\min(1,y/n)$. Expanding the square,
 $$
 \sum_{q\in P}|S|^2\le\sum_{n,n'\le Z}c_nc_{n'}\Big|\sum_{q\in P}\Big(\frac{nn'}q\Big)\Big| . \tag{III.13}
 $$
  Every $q\in P$ exceeds $Z^2\ge nn'$, since $\log q>\frac12Y^{\varepsilon/6}$. Let $s$ be the product of the primes that do not divide $m_0$ and occur in $nn'$ to an odd power. All $q\in P$ lie in one residue class modulo $m_0$, and $8\mid m_0$; so by quadratic reciprocity and its supplements $(\frac{nn'}q)=\pm(\frac qs)$ with a sign that does not depend on $q$. By Step 1 the inner sum is at most $Y^{-A-1}|P|$ unless $s=1$ or $s=n^*$, when we bound it by $|P|$.

The terms $n,n'$ are prime powers. Put $\sigma(p)=\sum_{p^j\le Z}c_{p^j}$. One checks $\sigma(p)\le3\log y$, and $\sigma(p)\le2y\log p/p$ for $p>y$, whence $\sum_p\sigma(p)^2\le Cy\log y$ by Chebyshev's bound. Call $n$ *neutral* if it is an even power of a prime or a power of a prime dividing $m_0$; let $R$ be the sum of $c_n$ over such $n\le Z$. Even powers contribute at most $C\sqrt y$. The primes dividing $m_0$ that are at most $Z$ are at most $Y^{1/4}$, so there are at most $Y^{1/4}$ of them, each contributing at most $3\log y$. So $R\le C\sqrt y$.

*Pairs with $s=1$.* Either $n$, $n'$ are powers of the same prime, or both are neutral. Their contribution is at most $\big(\sum_p\sigma(p)^2+R^2\big)|P|\le Cy\log y\,|P|$.

*Pairs with $s=n^*$.* Since $n$, $n'$ are prime powers, such pairs exist only if $n^*$ is a prime or a product of two primes; then one of $n,n'$ is a power of a fixed prime while the other is a power of a second fixed prime or is neutral. The contribution is at most $(2\cdot9\log^2y+6\log y\cdot R)|P|\le Cy|P|$.

*All other pairs.* Since $\sum_{n\le Z}c_n\le y\sum_{n\le Z}\Lambda(n)/n\le Cy\log Z$, they contribute at most $Y^{-A-1}(Cy\cdot400A\log Y)^2|P|\le Cy|P|$, because $y\le Y^A$. 
