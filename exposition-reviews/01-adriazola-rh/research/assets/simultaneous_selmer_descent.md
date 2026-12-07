---
type: proposition
title: "Simultaneous descent"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition G.2, p. 102"
depends_on: [varying_local_condition, tame_tie_kernel]
uses_definitions: []
tags: [appendix]
---
Suppose $|k|>2n_i e+1$ for every $i$. Suppose at some stage that an allowable
new prime for datum $i$ and a level $1\leq h\leq e$ satisfy

$$
B(Z_{i,h}(J))\not\subseteq A(C_{i,h}).
$$
Here allowable means that the auxiliary data extend to the new prime with
arbitrary slope for $i$ and zero slope for every other datum.
One can add this prime and decrease
$D(J)=\sum_i\sum_{j=1}^e\lambda_O Z_{i,j}(J)$ by at least one.
Starting at a singleton of slope zero, this gives a set of size at most
$1+\sum_{i,j}\lambda_O Z_{i,j}(\varnothing)$ at which
$B(Z_{i,j}(J))\subseteq A(C_{i,j})$, for every allowable prime, index and level.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For the chosen $i$ take the union of the exceptional sets of
Lemma G.1 for all $e$ levels. At most $2n_i e$ residues
are excluded. Choose a nonzero remaining residue and a unit lift $a$.
At every level the new length is at most that of the old cocycles with
$Bz\in A(C_{i,j})$. This is a proper submodule at the indicated level,
so its length drops there. For other indices choose slope zero, which
simply removes the new ramification. All lengths are finite. For instance
each continuous cocycle at finite level, together with the given residual
representation, gives a homomorphism to a fixed finite affine group,
unramified off a fixed finite set enlarged by the ramification of the representation.
The finiteness theorem for number fields of bounded degree unramified
outside a fixed set gives finitely many possibilities
(J. S. Milne, Algebraic Number Theory, Theorem 8.42 [milneANT]).
Each step spends one unit of a nonnegative integer. At the initial prime
slope zero gives precisely the original cocycles. The bound follows, and
is independent of the order $\ell^N$ of the auxiliary characters.
