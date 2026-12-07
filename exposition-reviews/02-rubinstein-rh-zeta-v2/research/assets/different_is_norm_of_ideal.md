---
type: lemma
title: "The different of E over Q(sqrt(-d)) is b times its conjugate"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.7 §4, 'A fact about the field E', pp. 126–127"
uses_definitions: [cm_field_e]
tags: [part-iii, size, field-e]
---

# The different of E over Q(sqrt(-d)) is b times its conjugate

Let $k_d=\mathbb Q(\sqrt{-d})$ and $E=\mathbb Q(\zeta_N+\zeta_N^{-1},\sqrt{-q},\sqrt{-d})$ with $N=4n$, $n$ a power of $2$, $q\equiv3\bmod4$ a prime dividing $d+1$, $d\equiv7\bmod8$ prime. Let $\mathfrak D$ be the different of $E/k_d$. Then (P2) every prime of $E$ dividing $\mathfrak D$ lies over $2$ or $q$, and there is an integral ideal $\mathfrak b$ of $E$, coprime to $\bar{\mathfrak b}$, with $\mathfrak D=\mathfrak b\bar{\mathfrak b}$. (In general, for a CM field over an imaginary quadratic field such $\mathfrak b$ exists iff every self-conjugate prime of $\mathfrak D$ has even exponent; it fails for $\mathbb Q(\sqrt{-7},\sqrt{-3})/\mathbb Q(\sqrt{-7})$.)

## Proof

Transcribed from the source (the passage that gives the argument):

*A fact about the field $E$.* There is an integral ideal $\mathfrak b$ of $E$ with $\mathfrak D=\mathfrak b\,\bar{\mathfrak b}$. This holds for the field of the paper, $E=\mathbb Q(\zeta_N+\zeta_N^{-1},\sqrt{-q},\sqrt{-d})$, where $N=4n$, $n$ is a power of $2$, and $q$ is a prime with $q\equiv3\bmod4$ that divides $d+1$. The proof has two steps.

*First step: every prime of $E$ that divides $\mathfrak D$ lies over $2$ or over $q$.* (This is (P2) below.) Put $F=\mathbb Q(\zeta_N+\zeta_N^{-1},\sqrt{-q})$. Then $E=k_dF$. Since $q\equiv3\bmod4$, the number $\sqrt{-q}$ lies in $\mathbb Q(\zeta_q)$ (the quadratic Gauss sum). So $F\subseteq\mathbb Q(\zeta_{Nq})$, and $F$ is unramified over $\mathbb Q$ at every prime number that does not divide $2q$. Let $\mathfrak Q$ be a prime of $E$ that does not lie over $2$ or $q$. An extension that is unramified at a prime stays unramified when the ground field is enlarged; so $E=k_dF$ is unramified over $k_d$ at $\mathfrak Q$. A prime that is unramified does not divide the different. (For $n=1$ the field $F$ is $\mathbb Q(\sqrt{-q})$, and only primes over $q$ can divide $\mathfrak D$.) The Lean has this step as `diffSupport`.

*Second step.* $2$ and $q$ split in $k_d$, because $d\equiv7\bmod8$ and $-d\equiv1\bmod q$. Complex conjugation exchanges the two primes of $k_d$ over $2$, and the two over $q$. So a prime $\mathfrak Q$ of $E$ that divides $\mathfrak D$ and its conjugate $\bar{\mathfrak Q}$ lie over different primes of $k_d$, and $\bar{\mathfrak Q}\ne\mathfrak Q$. Conjugation maps $E$ to $E$ and $k_d$ to $k_d$; so $\bar{\mathfrak D}=\mathfrak D$, and $\mathfrak Q$, $\bar{\mathfrak Q}$ occur in $\mathfrak D$ with the same exponent. Take for $\mathfrak b$ the product of one prime power from each pair. (Lean: `principal` in `KcDiff.lean`, from `diffSupport` and `kc_below_ne`; it is used through `Arith.bb_ex` to fill the field $\mathfrak b$`_spec` of the record `Host`.)

This $\mathfrak b$ is coprime to $\bar{\mathfrak b}$, as is the ideal of the source. There are other integral choices when an exponent $e$ is larger than $1$: one may take $\mathfrak Q^{i}\bar{\mathfrak Q}^{e-i}$ with $0\le i\le e$ from a pair. The Proposition below holds for every $\mathfrak b$ with $\mathfrak D=\mathfrak b\,\bar{\mathfrak b}$; its proof uses nothing else. The coprimality is not used in this section.

The splitting of $2$ and $q$ in $k_d$ is sufficient for the existence of $\mathfrak b$. It is not necessary. For a field $E$ with complex multiplication over an imaginary quadratic field, an integral $\mathfrak b$ with $\mathfrak D=\mathfrak b\,\bar{\mathfrak b}$ exists if and only if every prime of $\mathfrak D$ that is equal to its conjugate has an even exponent. (If $\bar{\mathfrak Q}=\mathfrak Q$, the exponent of $\mathfrak Q$ in $\mathfrak b\,\bar{\mathfrak b}$ is twice its exponent in $\mathfrak b$. Conversely, halve the exponents of these primes and treat the other primes in pairs as above.) So the statement fails for some fields: for $E=\mathbb Q(\sqrt{-7},\sqrt{-3})$ over $\mathbb Q(\sqrt{-7})$ the different is the prime over $3$, with exponent $1$, and it is its own conjugate.
