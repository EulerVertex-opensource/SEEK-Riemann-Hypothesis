---
type: lemma
title: "Tied cocycles as kernels of evaluation maps"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, p. 101"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_g_selmer]
---
Let $O$ be the integer ring of a finite extension of $\mathbb Q_\ell$, with uniformizer
$\pi$ and residue field $k$. Write $v(\ell)=1$, and use $\lambda_O$ for ordinary
composition length. The normalized length is $\lambda_O/v_\pi(\ell)$.
We first explain how the auxiliary primes for several lattices can be chosen by a
single descent, and then construct the polynomials governing the finite-level lengths.
Throughout this subsection the finite-level modules consist of cocycles satisfying
the specified linear relations. Passing to a quotient by coboundaries in the
middle of the argument would change the lengths.

Fix a torsion level $\ell^M$, and put $e=v_\pi(\ell^M)$.
For a finite family of lattices of ranks $n_i$, write $Z_{i,h}(J)$ for the
cocycles modulo $\pi^h$ unramified outside the designated places and $J\cup\bar J$,
satisfying the original relations and the following new conditions.
At each $w\in J$ fix a tame inertia generator $\gamma_w$, a Frobenius
$\phi_w$ and a slope $s_{i,w}\in O$. Require

$$
z(\gamma_w)=s_{i,w}z(\phi_w),\qquad
z(\gamma_w^{-c})=s_{i,w}z(\phi_w^{-c}),\qquad
g^{-c}=(cgc^{-1})^{-1}
$$
for the chosen complex conjugation $c$. Take the auxiliary primes and conjugates
off the old ramification, distinct from one another, and prime to $\ell$.
At a prospective new prime $w$, let $C_{i,h}$ allow ramification at $w,\bar w$
without imposing either new relation. The maps $A,B$ evaluate a cocycle on the
two indicated inertia and Frobenius elements, respectively. Here $d=2n_i$.

Then $\ker A=Z_{i,h}(J)$ on $C_{i,h}$, and for a unit $a$, imposing slope $a^{-1}$ at $w$ gives $\ker(aA-B)$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The equality $\ker A=Z_{i,h}(J)$ on $C_{i,h}$ follows directly. At either new
place the original lattice is unramified, so the cocycle restricts to a
homomorphism on inertia. Its image is an $\ell$-group. Wild inertia and the
prime-to-$\ell$ part of tame inertia map trivially, and the $\ell$-part of
tame inertia is procyclic. Vanishing on the chosen generator therefore
removes all new ramification. For a unit $a$, imposing slope $a^{-1}$ gives
the kernel of $aA-B$.
