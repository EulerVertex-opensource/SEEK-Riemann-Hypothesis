---
type: lemma
title: "Depth bound for integral positions"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix B.1, \"The finite quotient only needs positions in the integral group\", p. 70"
depends_on: [active_point_frame_recovery]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [appendix, appendix_b_shells]
---
For $x\in K$ with $N(x)=[R:J(x)]$, at every active pair,

$$
\prod_{i<\varrho}[R:I_i]\ge\prod_{o\text{ contributing}}q_o
\ge N(x)^{1/2}.
$$
Hence for $\varrho>0$ some index has depth at least $N(x)^{1/(2\varrho)}$; for $\varrho=0$ the pairing is active only on $K_M$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The moment in (10.11) is a sum over $K/K_M$, so restrict the outer
integral to $x\in K$. In this region a stronger form of flag recovery
gives the decay needed for summing over $J$. Write
$J(x)=\{c\in R:c(x-1)/M\text{ is integral}\}$ and
$N(x)=[R:J(x)]$. Each chosen place is unramified over its level
prime: the two level primes are prime to the conductor $q_1d$ of a
cyclotomic field containing $E$. Thus $M=p_0p_1$ has valuation one
in each local factor. Since $x$ is integral, the local denominator
ideal is either the whole valuation ring or its maximal ideal. The
latter occurs precisely when the reduction of $x$ at that component
differs from the identity.

Decompose $R$ according to the orbits of its factors under the
involution. For each orbit $o$ contributing to $N(x)$, write $q_o$
for the residue cardinality of any member. This is independent of the
member. The orbit contributes at most $q_o^2$ to $N(x)$.
At every active pair the hypotheses $(*)$ project to each orbit.
The matching conditions defining $I_i$ are componentwise over these
orbits, so $I_i$ is the product of the corresponding ideals $I_{i,o}$.
If $x$ differs from the identity modulo $M$ on $o$, the preceding
proposition applied there gives an $i$ with
$[R_o:I_{i,o}]\ge q_o$. Multiplication over contributing orbits gives

$$
\prod_{i<\varrho}[R:I_i]\ge\prod_{o\text{ contributing}}q_o
       \ge N(x)^{1/2}.
$$
Hence, for $\varrho>0$, some index has depth at least
$N(x)^{1/(2\varrho)}$. For $\varrho=0$, the induction at the top
quotient already implies $x\in K_M$ wherever the pairing is active.
