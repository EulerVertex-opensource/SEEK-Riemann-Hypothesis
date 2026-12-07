---
type: lemma
title: "The coefficient 1 - chi_d vanishes at the powers of 2 and of q"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §4.1, after (II.11), p. 35; §I.5, p. 16"
uses_definitions: [auxiliary_prime_pair, prime_power_table]
tags: [part-ii, table]
---

# The coefficient 1 - chi_d vanishes at the powers of 2 and of q

For an admissible pair $q,d$ one has $\chi_d(2)=\chi_d(q)=1$, so $c(r)=(1-\chi_d(r))\log p$ vanishes at every power of $2$ and of $q$.

## Proof

Transcribed from the source (the passage that gives the argument):

The coefficient at $r=p^h$, before inserting a weight, is
$$
c(r)=(1-\chi_d(r))\log p. \tag{II.11}
$$
 If $p\ne d$ it is $2\log p$ for an odd power of a nonsquare modulo $d$ and zero otherwise. At $p=d$ it is $\log d$ for every power. The two omitted primes $2,q$ have $\chi_d(2)=\chi_d(q)=1$. Indeed $d\equiv7\bmod 8$ gives the first identity. For the second, $q,d\equiv3\bmod 4$ and $d\equiv-1\bmod q$, so quadratic reciprocity gives $(q/d)=-(d/q)=-(-1/q)=1$. So $c(r)$ vanishes at every power of $2$ and of $q$; omitting these primes changes nothing.
