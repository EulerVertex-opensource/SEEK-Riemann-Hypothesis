---
type: lemma
title: "Chebyshev's principle: divisibility bounded by size"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §2, (II.4), p. 32; §I.0 step 2"
tags: [part-ii, divisibility]
---

# Chebyshev's principle: divisibility bounded by size

If $\Delta\in\mathbb Z\setminus\{0\}$ and $0\le e_p\le v_p(\Delta)$ for primes $p$, then

$$
\sum_p e_p\log p\le\log|\Delta| .
$$

(Analogue: a polynomial of degree $D$ with $s$ distinct roots of multiplicity $\ge m$ has $ms\le D$; on a smooth projective geometrically irreducible curve over a finite field, a nonzero rational function with pole divisor of degree $D$ has at most $\lfloor D/m\rfloor$ zeros of order $\ge m$.)

## Proof

Transcribed from the source (the passage that gives the argument):

Over the integers, write $v_p(c)$ for the exponent of a prime $p$ in a nonzero rational number $c$ (numerator exponent minus denominator exponent), and put $v_p(0)=+\infty$. The corresponding count is
$$
\sum_p e_p\log p\le\log|\Delta|,\qquad
\Delta\in\mathbb Z\setminus\{0\},\quad 0\le e_p\le v_p(\Delta). \tag{II.4}
$$
 To bound the left side one needs an independent upper bound for $|\Delta|$. For a square integer matrix of nonzero determinant $\Delta$, for example, divisibility gives a lower bound, while the lengths of its columns give an upper bound by Hadamard's inequality. Section 6 explains the corresponding comparison for lattices. (The file \[2\] states such an inequality for an earlier form of the argument. That form is stated in the archive but, according to our dependency check, is not used by the final theorem.)
