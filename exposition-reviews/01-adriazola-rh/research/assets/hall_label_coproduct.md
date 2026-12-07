---
type: lemma
title: "Block averaging of the label function"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix C.1, p. 72"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_c_trace]
---
In the Hall algebra (parabolic induction $*$, constant function $\mathbf u$, its $*$-inverse $\mu$, eigenvalue character sum $\beta$), with $C=(\beta\mu)*\mathbf u$ and block averaging $\delta$,

$$
\delta(\beta\mu)=(\beta\mu)\otimes\mu+\mu\otimes(\beta\mu),
\qquad \delta C=C\otimes 1+1\otimes C,
$$
In particular the average of the character over the radical of two identity diagonal blocks of positive ranks is zero.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

One can also read off the invariant multiplicity from the polynomial
definition of the label. In the Hall algebra let $*$ be parabolic
induction, $\mathbf{u}$ the constant function, $\mu$ its $*$-inverse,
and $\beta$ the sum of the chosen multiplicative character over
the eigenvalues with multiplicity. Green's function for the irreducible
label is the rank-$r$ part of $C=(\beta\mu)*\mathbf{u}$ up to sign,
with $\beta\mu$ the pointwise product. Block averaging $\delta$ is
compatible with $*$ by the finite Mackey formula (partition a stable
subspace by its intersection with the first block and its image in the
quotient). Since $\delta\mathbf{u}=\mathbf{u}\otimes\mathbf{u}$,
one has $\delta\mu=\mu\otimes\mu$. The eigenvalue sum is constant on
a block extension and equals the sum on its diagonal blocks. Consequently

$$
\delta(\beta\mu)=(\beta\mu)\otimes\mu+\mu\otimes(\beta\mu),
 \qquad \delta C=C\otimes 1+1\otimes C,
$$

where $1$ is supported in rank zero. Taking two identity diagonal
blocks of positive ranks gives zero average on their radical. This
average of the character is the dimension of the invariant subspace.
