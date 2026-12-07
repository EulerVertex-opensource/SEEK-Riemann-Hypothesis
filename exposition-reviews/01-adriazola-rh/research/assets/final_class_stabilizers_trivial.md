---
type: lemma
title: "Trivial stabilizers at the final class representatives"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11, \"Local and archimedean structures\", p. 41"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section11_lower_determinant]
---
At the chosen level, every rational unitary element of rank $h\le 2n_m$ ($n_m=k+m(5r+1)$) lying in a conjugate of the level is the identity; hence the stabilizers of the final class representatives are trivial.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Indeed, if a rational unitary element $u$ belongs to a conjugate of
the level, then its characteristic polynomial has integral
coefficients (conjugate it into the integral adelic matrices).
For rank $h$, the algebraic integer $h-\operatorname{tr}u$ is
zero only if $u=1$: at a complex place the definite unitary matrix
is diagonalizable with eigenvalues on the unit circle, whose sum
can be $h$ only if they are all one. At all embeddings its modulus
is at most $2h$. The algebraic integer is divisible by every chosen place
above $p_0$, because the conjugated matrix reduces to the identity
there. The admissible congruence $p_0\equiv1$ modulo the cyclotomic conductor
makes $p_0$ completely split in $E$: its Frobenius fixes the roots
of unity generating the ambient cyclotomic field. The $2f$ primes
come in conjugate pairs. Since
$\pi_M\overline{\pi_M}=p_0p_1$ with $p_1\ne p_0$, precisely
one prime of each pair divides $\pi_M$, with multiplicity one.
Thus there are $f$ chosen primes of norm $p_0$. If the trace
difference were nonzero,
its absolute norm would be at least $p_0^f$, but at most
$(2h)^{2f}$. The rank bound $h\le2n_m$, with $n_m=k+m(5r+1)$, and
the level bound $p_0>(8n_m)^2$ make this impossible.
