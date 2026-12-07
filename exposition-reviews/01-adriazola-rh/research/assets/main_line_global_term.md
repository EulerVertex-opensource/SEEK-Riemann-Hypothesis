---
type: lemma
title: "The global term for the main line"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.4, \"The global term\", p. 114"
depends_on: [main_line_local_rank, main_line_inertia_scalar]
uses_definitions: [admissible_datum, terminal_selmer_datum]
tags: [appendix, appendix_h_rank_one]
---
Fix a main pair $(\nu,z)$ at stage $1\leq j\leq m$, and put $t_0=2z-1$.
Write $p_0,p_1$ for the two distinct level primes and $f=[E:\mathbb Q]/2$.
The tame character of $\nu$ at each chosen place is the $j$th power of
the prescribed residue character of order $q_2=(q_0d)^{s+6}$.
There is one chosen place from each conjugate pair above each $p_h$,
and $p_h\equiv 1\pmod {q_2^2}$. These are the level and main-pair
conditions of the construction. In particular $p_h$ splits completely in $E$,
whose conductor divides $q_1d\mid q_2$. Enlarge the coefficient field
at $\ell$ to contain the character values and all labelled embeddings.
Let $\mathcal O$ be its integer ring, $\pi$ a uniformizer, and $T$ the
stable line of §H.1, with character $\tau$.
Its weights at a pair of complex embeddings are $z-1-c_v$ and $z-1+c_v$,
and $\tau^c\tau=\epsilon_\ell^{1-t_0}$.
The only places at which the line can ramify are those above
$\ell p_0p_1$.

Choose a level prime $p_h\ne\ell$ and put $t=5r$. Uniformly in $u$, the normalized length of the space of equivariant maps from $W=T/\pi^uT$ to its conjugate Tate dual is at most $v_\ell(p_h^{t_0}-1)$; since $t_0=2z-1\le2r-1\le rt$, the factor $p_h^{t_0}-1$ occurs in the order of $\mathrm{GL}_{rt}(\mathbb F_{p_h})$. Hence the rank, scalar and length hypotheses of G.2 hold for the explicit untwisted main line.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The conjugate Tate dual of $W$ has character
$\epsilon_\ell(\tau^c)^{-1}=\tau\epsilon_\ell^{t_0}$.
As an $\mathcal O$-module the Tate dual is free of rank one over
$\mathcal O/\pi^u$: the trace-dual fractional ideal of $\mathcal O$
is principal. Choose $p_h\ne\ell$. For an arithmetic Frobenius lift
at a degree-one place over $p_h$ the cyclotomic value is $p_h$;
ramification of $T$ there does not affect the displayed character
quotient. Every equivariant map from $W$ to its conjugate Tate dual
therefore has image killed by $p_h^{t_0}-1$. Its value on a basis vector
determines the map. Uniformly in $u$, the length of the space of
equivariant maps, divided by $v_\pi(\ell)$, is at most
$v_\ell(p_h^{t_0}-1)$. The group-order budget covers this integer:
$t_0=2z-1\le 2r-1\le r t$ for $t=5r$, and the factor
$p_h^{t_0}-1$ occurs in the order of the chosen
$\mathrm{GL}_{rt}(\mathbb F_{p_h})$.
We have thus verified the rank, scalar, and length hypotheses in G.2
for the explicit untwisted line with the stated local conditions.
The residue-field size condition in G.1 can be met by an unramified
coefficient extension at each fixed torsion level (its ramification
index is unchanged).
