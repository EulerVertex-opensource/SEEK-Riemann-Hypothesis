---
type: lemma
title: "Model divisibility at inert primes for the inverse of l(X) = X + sum X^{p^{2j}}/p^j"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §2, (II.5)–(II.6), p. 32"
tags: [part-ii, divisibility, formal-groups]
---

# Model divisibility at inert primes for the inverse of l(X) = X + sum X^{p^{2j}}/p^j

For a prime $p$ let $l(X)=X+\sum_{j\ge1}X^{p^{2j}}/p^j$ and let $U(z)=z+\cdots$ be its inverse under substitution, $U=z-\sum_{j\ge1}U^{p^{2j}}/p^j$. Put $L=p^2-1$. Then the coefficient of $z^a$ in $U$ has $p$-adic valuation at least $-(a-1)/L$ for every $a\ge1$. Consequently, for a power series $f$ with integer coefficients, the $a$th derivative at $0$ of $f(U(z))$ has valuation at least

$$
a\left(\frac1{p-1}-\frac1{p^2-1}\right)-O(1+\log_p a)
=a\left(\frac1p+\frac1{p^3}+\frac1{p^5}+\cdots\right)-O(1+\log_p a).
$$

## Proof

Transcribed from the source (the passage that gives the argument):

**Why odd powers of a prime occur.** Here is the local model in rational arithmetic. For a prime $p$ form the series
$$
l(X)=X+\sum_{j\ge1}X^{p^{2j}}/p^j. \tag{II.5}
$$
 It has a unique inverse under substitution, $U(z)=z+\cdots$, given recursively by $U=z-\sum_{j\ge1}U^{p^{2j}}/p^j$. Put $L=p^2-1$. We claim that the coefficient of $z^a$ in $U$ has valuation at least $-(a-1)/L$ for each integer $a\ge1$. This holds for $a=1$. In a product of $r=p^{2j}$ copies of $U$, the degrees $i_1,\ldots,i_r$ contributing to $z^a$ are positive and sum to $a$. Each is less than $a$. By induction their coefficients have product of valuation at least $-(a-r)/L$. Division by $p^j$ costs $j\le(r-1)/L$, proving the claim.

For a series $f$ with integer coefficients, the same product calculation gives the bound $-(a-1)/L$ for the coefficient of $z^a$ in $f(U(z))$. Its $a$th derivative at zero is $a!$ times this coefficient. Counting multiples of $p,p^2,\ldots$ in $a!$ gives $v_p(a!)=\sum_{h\ge1}\lfloor a/p^h\rfloor=a/(p-1)+O(1+\log_p a)$, where $\lfloor y\rfloor$ is the greatest integer at most $y$ and $\log_p a=\log a/\log p$. The derivative therefore has valuation at least
$$
a\left(\frac1{p-1}-\frac1{p^2-1}\right)-O(1+\log_p a)
=a\left(\frac1p+\frac1{p^3}+\frac1{p^5}+\cdots\right)-O(1+\log_p a). \tag{II.6}
$$
 The series models differentiation on an elliptic curve with complex multiplication (extra endomorphisms) at primes remaining prime in its imaginary quadratic field. The source proves a weighted version for its arithmetic maps. At odd powers $p^h$ it yields the term $(a/p^h-w)_+$ for a positive weight $w$ (quoted; see section 6.4). When $w=b$ and $a=bx$, this is precisely $b(x/p^h-1)_+$. \[3\]
