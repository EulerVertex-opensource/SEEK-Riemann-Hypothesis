---
type: definition
title: "Definition (number fields; recalled; with cited facts (C1)–(C4))"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.10, Definition O1, p. 169–170"
tags: [part-iii, objects]
---

# Definition (number fields; recalled; with cited facts (C1)–(C4))

Transcribed from the source:

A *number field* $K$ is a field containing $\mathbb Q$ of finite degree $n_0=[K:\mathbb Q]$. Its *ring of integers* $\mathfrak o_K$ is the set of elements of $K$ that are roots of monic polynomials with integer coefficients. It is a ring, and as an abelian group it is free of rank $n_0$. Every nonzero ideal of $\mathfrak o_K$ is a product of prime ideals, uniquely up to order. The *norm* of a nonzero ideal $\mathfrak a$ is the number of elements of $\mathfrak o_K/\mathfrak a$. For a prime number $p$ write $p\,\mathfrak o_K=\mathfrak p_1^{e_1}\cdots\mathfrak p_g^{e_g}$ with distinct prime ideals $\mathfrak p_i$. The field $\mathfrak o_K/\mathfrak p_i$ has $p^{f_i}$ elements; $e_i$ is the *ramification index* and $f_i$ the *residue degree*, and $\sum_ie_if_i=n_0$. The prime $p$ is *unramified* in $K$ if all $e_i=1$, and *ramified* otherwise. An *embedding* of $K$ is a field homomorphism $K\to\mathbb C$; there are $n_0$ of them. The *discriminant* $\mathrm{disc}\,K$ is $\det(\tau_i(\omega_j))^2$ for a $\mathbb Z$-basis $\omega_1,\dots,\omega_{n_0}$ of $\mathfrak o_K$ and the embeddings $\tau_1,\dots,\tau_{n_0}$, and the *root discriminant* is $\mathrm{rd}_K=|\mathrm{disc}\,K|^{1/n_0}$. (These facts are in [Neu99, Ch. I, §2--§3 and §8].) The letters $e_i$, $f_i$, $g$ of this definition always carry an index or stand in a triple $(e,f,g)$; without index, $e$ and $f$ are the numbers of "The data" below.

*Example.* $K=\mathbb Q(i)$, $\mathfrak o_K=\mathbb Z[i]$, $\mathrm{disc}=-4$, $\mathrm{rd}_K=2$. Here $5\,\mathbb Z[i]=(2+i)(2-i)$, two primes with $e_i=f_i=1$; $3\,\mathbb Z[i]$ is prime, with $f_1=2$; and $2\,\mathbb Z[i]=(1+i)^2$, with $e_1=2$: the prime $2$ is ramified.

**Cited theorems.** For (C1) and (C2) the statements were read in a local copy of [Neu99]; the other references are from memory.

- *Cyclotomic fields* ([Neu99, Ch. I, Propositions (10.2) and (10.3)]; for the Galois group, [Was82, Theorem 2.5]). Let $Q\ge3$ and $\zeta_Q=e^{2\pi i/Q}$. The field $\mathbb Q(\zeta_Q)$ has degree $\varphi(Q)$ and ring of integers $\mathbb Z[\zeta_Q]$. For each $a$ prime to $Q$ there is one automorphism $\sigma_a$ with $\sigma_a(\zeta_Q)=\zeta_Q^a$, and $a\mapsto\sigma_a$ is an isomorphism of $(\mathbb Z/Q)^\times$ onto the Galois group. A prime $p\nmid Q$ is unramified, and every prime above it has residue degree equal to the order of $p$ in $(\mathbb Z/Q)^\times$.

- *Primes in Galois extensions* ([Neu99, Ch. I, Proposition (9.1) and §9]). Let $K\subset K'$ be number fields with $K'/K$ Galois, and $\mathfrak p$ a prime ideal of $\mathfrak o_K$. The Galois group permutes the prime ideals of $\mathfrak o_{K'}$ that contain $\mathfrak p$ transitively. Hence they all have the same $e$ and $f$ over $\mathfrak p$, and $e\le[K':K]$. Ramification indices multiply in a tower of fields.

- *The conductor--discriminant formula* ([Was82, Theorem 3.11]; in general form [Neu99, Ch. VII, (11.9)]). Let $K\subset\mathbb Q(\zeta_Q)$ and let $\mathcal X$ be the group of Dirichlet characters modulo $Q$ that are trivial on the subgroup of $(\mathbb Z/Q)^\times$ fixing $K$. Then $|\mathrm{disc}\,K|=\prod_{\chi\in\mathcal X}\mathrm{cond}(\chi)$, where $\mathrm{cond}(\chi)$ is the conductor.

- *Gauss sums* ([Dav00, Ch. 2]). For a prime $q\equiv3\bmod4$ the sum $\mathfrak g_q=\sum_{a\bmod q}(a/q)\zeta_q^a$ satisfies $\mathfrak g_q^2=-q$.


**The data.** Let $n=2^e$ with $e\ge2$, $N=4n$, and let $q\equiv3\bmod8$, $d\equiv7\bmod16$ be distinct primes. Put $\chi_q(a)=(a/q)$, $\chi_d(a)=(a/d)$ (Legendre symbols), and
$$
E=\mathbb Q\big(\zeta_N+\zeta_N^{-1},\ \sqrt{-q},\ \sqrt{-d}\big),\qquad k_d=\mathbb Q(\sqrt{-d}),\qquad f=2n . \tag{III.276}
$$
 Let $H$ be the group of odd residue classes modulo $N$ with $a$ and $-a$ identified, written $[a]$, as in Part II, §4.1. The group $H$ is written multiplicatively, as in Parts I and II; §III.3, §III.6 and the source write it additively (the column $t[p^i]$ here is $t+ih_p$ in (III.120)).
