---
type: lemma
title: "Lemma G4 (the class number of Q(sqrt l) is less than l)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.9 §5, Lemma G4, pp. 161–162"
tags: [part-iii, galois-cohomology, illustration]
---

# Lemma G4 (the class number of Q(sqrt l) is less than l)

For every prime $\ell$ the class number of $\mathbb Q(\sqrt\ell)$ is less than $\ell$.

## Proof

Transcribed from the source:

*Proof.* Put $F=\mathbb Q(\sqrt\ell)$ and write $h$ for its class number. Let $\mathfrak d$ be the discriminant of $F$: $\mathfrak d=\ell$ if $\ell\equiv1\pmod4$, $\mathfrak d=4\ell$ if $\ell\equiv3\pmod4$, and $\mathfrak d=8$ if $\ell=2$. In each case $\tfrac12\sqrt{\mathfrak d}\le\sqrt\ell$. Write $\alpha'$ for the conjugate of $\alpha\in F$, and $N(\mathfrak a)$ for the norm of an ideal.

*Minkowski's bound: every ideal class of $F$ contains an integral ideal of norm at most $\tfrac12\sqrt{\mathfrak d}$.* This is [Neu99, Ch. I, §6, Exercise 3] for a field of degree $2$ with two real places. It is an exercise there, so we give the proof from two statements of the text, (5.2) and (4.4). Let $\mathfrak a$ be a nonzero integral ideal. Its image under $\alpha\mapsto(\alpha,\alpha')$ is a lattice in $\mathbb R^2$ of covolume $\sqrt{\mathfrak d}\,N(\mathfrak a)$ [Neu99, Ch. I, (5.2)]. For $T>0$ the set $|x|+|y|\le T$ is convex and symmetric, of area $2T^2$. Minkowski's lattice point theorem [Neu99, Ch. I, (4.4)] says that it contains a nonzero point of the lattice if $2T^2>4\sqrt{\mathfrak d}\,N(\mathfrak a)$. The inequality is strict there. (The case of equality for compact sets is the last sentence of Exercise 2 of §4 there, without proof; we do not use it.) Take $T^2=2\sqrt{\mathfrak d}\,N(\mathfrak a)$. For every $T'>T$ the theorem gives a nonzero lattice point with $|x|+|y|\le T'$. The lattice has only finitely many points with $|x|+|y|\le 2T$. So one of them, nonzero, serves for a sequence of numbers $T'$ decreasing to $T$. We get $\alpha\in\mathfrak a$, $\alpha\ne0$, with $|\alpha|+|\alpha'|\le T$, hence
$$
|\alpha\alpha'|\ \le\ \tfrac14\big(|\alpha|+|\alpha'|\big)^2\ \le\ \tfrac14T^2=\tfrac12\sqrt{\mathfrak d}\,N(\mathfrak a). \tag{III.266}
$$
 Now let an ideal class be given, and let $\mathfrak a$ be an integral ideal in the inverse class. The ideal $(\alpha)\mathfrak a^{-1}$ is integral, because $\alpha\in\mathfrak a$. It lies in the given class, and its norm is $|\alpha\alpha'|/N(\mathfrak a)\le\tfrac12\sqrt{\mathfrak d}$.

*Counting: for $j\ge1$, the number of integral ideals of $F$ of norm $j$ is at most $j$.* An ideal of norm $j$ is in one way a product, over the primes $p$ dividing $j$, of ideals whose norms are the powers of $p$ in $j$. So let $j=p^{k}$. If $p$ splits, $(p)=\mathfrak p\mathfrak p'$, the ideals of norm $p^k$ are the $k+1$ ideals $\mathfrak p^{k_1}\mathfrak p'^{\,k_2}$ with $k_1+k_2=k$. If $p$ is inert, there is one such ideal for even $k$ and none for odd $k$. If $p$ ramifies, $(p)=\mathfrak p^2$, there is one, $\mathfrak p^{k}$. In each case the number is at most $k+1$, the number of divisors of $p^k$. Hence the number of ideals of norm $j$ is at most the number of positive divisors of $j$, which is at most $j$.

*Conclusion.* Every ideal class contains an integral ideal of norm $j\le\tfrac12\sqrt{\mathfrak d}\le\sqrt\ell$. The sum of the integers $j$ with $1\le j\le\sqrt\ell$ is at most $\tfrac12\sqrt\ell\,(\sqrt\ell+1)$. So
$$
h\ \le\ \sum_{1\le j\le\sqrt\ell}j\ \le\ \frac{\sqrt\ell\,(\sqrt\ell+1)}2=\frac{\ell+\sqrt\ell}2\ <\ \ell , \tag{III.267}
$$
 because $\sqrt\ell<\ell$ for $\ell>1$. This holds for every prime $\ell$, including $2$ and $3$.
