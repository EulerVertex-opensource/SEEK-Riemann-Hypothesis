---
type: lemma
title: "Short pairs at a small inert prime have disjoint endpoints"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.6, \"Small inert primes\", p. 65"
depends_on: []
uses_definitions: [admissible_datum, permissible_pair]
tags: [appendix, appendix_a_jets]
---
Let $p\le k$ be inert. Then $p$ is prime to $q_1$ and $2$ splits in $K$. With $P(\tau)=-p\tau$, call $(\tau,e)$ a short pair if $e$ is positive and odd, $2e<\ell_0$, and $\tau,P^e\tau\in\Phi_b$. Distinct short pairs have disjoint endpoints (an endpoint may be either end), and there are no loops.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Assume $p$ inert and $p\le k$, with the integral normalized frame
and the unit leading coefficients in the inert coupling computation of
Appendix A.3. In the permissible family $2$ splits since $d\equiv7\pmod8$.
Moreover $p$ is prime to $q_1$: the odd prime divisors of $q_0$
satisfy $d\equiv-1$ modulo each such divisor, so quadratic reciprocity
gives $(p/d)=1$ for them, and $q_1$ has the same prime divisors as $q_0$.
Set $P(\tau)=-p\tau$ on the group of places. For odd $e$ the partner is
$P^e(\tau)$. Call $(\tau,e)$ a short pair if $e$ is positive and odd,
$2e<\ell_0$, and both $\tau$ and $P^e\tau$ belong to $\Phi_b$.
Distinct short pairs have disjoint endpoints, where an endpoint may
mean either end. Two different exponents at one start would give three
members of $\Phi_b$ at the forbidden powers $0,e,e'$. Two pairs ending
at the same point with $e<e'$ would give, from the start of the longer
pair, three at powers $0,e'-e,e'$. When the exponents are equal the
starts coincide since $P$ is a permutation. If an end were a start,
there would be three members at powers $0,e,e+e'$, with
$e+e'<\ell_0$. The same reasoning excludes a loop (take $e'=e$).
Each use of sparseness is valid since $P^i=(-1)^i p^i$ and signs
are allowed independently.
