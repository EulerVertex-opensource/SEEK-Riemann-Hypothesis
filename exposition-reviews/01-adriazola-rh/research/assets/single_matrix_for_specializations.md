---
type: lemma
title: "A single polynomial matrix for all coefficient specializations"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, \"A single matrix for all coefficient specializations\", p. 102"
depends_on: []
uses_definitions: []
tags: [appendix, appendix_g_selmer]
---
Let $G=G_E$. Fix a lattice $O^n$ with continuous action $\rho$, a finite
ramification set $S$, linear homogeneous relations on cocycle values with
coefficients in $O$, and locally constant characters
$h_j:G\to\mathbb Z/\ell^N$ for $j\in J$. With exponents read in
$[0,\ell^N)$ put

$$
R_X(g)=\rho(g)\prod_{j\in J}(1+X_j)^{h_j(g)}.
$$
For an integral point $x$ over any finite coefficient extension $O'$,
let $Z(x)$ be the locally constant solutions in $(O'/\ell^M)^n$ of
$z(gh)=z(g)+R_x(g)z(h)$, the given relations and vanishing on inertia
outside $S$. This definition makes sense for arbitrary $x$.
At $x_j=\zeta_j-1$ with $\zeta_j^{\ell^N}=1$ the matrices give the
desired twisted action.

There are an open normal subgroup $H\subset G$ and a polynomial matrix $A(X)$ over $O[X_j:j\in J]$ with $n[G:H]$ columns and finitely many rows such that every solution factors through $G/H$ and, identifying $z$ with its values on the cosets of $H$ (one $n$-vector per coset), $Z(x)=\ker(A(x)\bmod\ell^M)$ for every integral point $x$ over every finite coefficient extension.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

To see that one set of columns suffices, let $G'$ be the intersection of
the kernels of $\rho\bmod\ell^M$ and all $h_j$. Every solution restricts
on $G'$ to a homomorphism. Let $H$ be the common kernel of all continuous
homomorphisms $G'\to\mathbb Z/\ell^M$ unramified outside the places above
$S$. There are finitely many by the same bounded-degree finiteness theorem
over the fixed field of $G'$. Replace $H$ by its normal core in $G$.
Every such $z$ vanishes on $H$: composing its restriction with additive
characters into $\mathbb Z/\ell^M$ detects each nonzero element of its
finite abelian target of exponent dividing $\ell^M$. The equation for
$z(gh)$ now shows $z$ factors as a function on $G/H$. Use $n[G:H]$
unknowns, one $n$-vector for each coset. Write all the equations in these
unknowns as rows over $O[X_j:j\in J]$, retaining all original pairs
$g,h$ when writing the cocycle equation. Conversely any solution of this
matrix gives a locally constant function satisfying every equation.
The polynomial ring is Noetherian, so a finite subset of the rows
generates their row module and suffices over every specialization.
