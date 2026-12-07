---
type: definition
title: "Definition (the CM field E of the construction)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §I.4.4, (I.23), p. 14; Part II, §6.1, p. 42; §III.9 §1 'The field', p. 152; §III.10 §1, p. 169"
depends_on: [auxiliary_prime_pair]
tags: [part-iii, objects, field-e]
---

# Definition (the CM field E of the construction)

Let $n=2^e$ with $e\ge2$, $N=4n$, $\zeta_N=e^{2\pi i/N}$, and let $q\equiv3\bmod8$, $d\equiv7\bmod16$ be distinct primes (an admissible pair). Put $\chi_q(a)=(a/q)$, $\chi_d(a)=(a/d)$ (Legendre symbols), and let $H=(\mathbb Z/N)^\times/\{\pm1\}$ be the group of odd residue classes modulo $N$ with $a$ and $-a$ identified, written $[a]$ (as in Part II, §4.1; written multiplicatively). The field of the construction is

$$
E=\mathbb Q\big(\zeta_N+\zeta_N^{-1},\ \sqrt{-q},\ \sqrt{-d}\big).
$$

It is the subfield of a cyclotomic field fixed by the automorphisms $\zeta\mapsto\zeta^\alpha$ with $\alpha\equiv\pm1\bmod N$ and $(\frac\alpha q)=(\frac\alpha d)=1$; it is a CM field of degree $4n$ over $\mathbb Q$ with Galois group $\mathbb Z/n\times(\mathbb Z/2)^2$ (§III.9 §1; Lemma O2). $F$ denotes its maximal real subfield and the bar complex conjugation; $\mathrm{rd}_E=|\mathrm{disc}\,E|^{1/[E:\mathbb Q]}$ is its root discriminant, and $f=2n$ the number of weight places.
