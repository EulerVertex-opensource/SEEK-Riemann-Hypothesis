---
type: lemma
title: "An inertia scalar and the old local terms for the main line"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix H.4, \"An inertia scalar and the old local terms\", p. 114"
depends_on: [galois_line_main_pair, admissible_data_every_scale]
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

At a chosen $w\nmid\ell$ over $p_h$ the tame generator acts by a scalar $\xi$ with $\xi-1$ and $\xi^2-1$ units, with $\tau(\sigma^{-c})=\tau(\sigma)=\xi$; the restricted old local cocycles of G.2 have zero positive excess.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Write $Q=q_2$. At a chosen $w\nmid\ell$ over $p_h$ the value $\xi$
of $\tau$ on a tame generator has order $Q/\gcd(Q,j)$ by the
rank-one formula under local reciprocity. Inversion of a generator or
character preserves that order. Choose $a\in\{2,5\}$ different from
$\ell$. Since $a\mid q_0$, we have $a^s\mid Q$ and
$a^s\ge 2^s=m^{22}>2m$ on the constructed scales. If the residual
order of $\xi$ divided $2$, then $Q\mid 2j\ell^b$ for some $b$,
which would imply $a^s\mid 2j$. Thus $\xi^2-1$ and $\xi-1$ are
units. Inertia at $w$ has trivial cyclotomic character, so
$\tau(\sigma^{-c})=\tau(\sigma)=\xi$ for the chosen generator $\sigma$;
here $\sigma^{-c}=(c\sigma c^{-1})^{-1}$. This also handles the
conjugate place. At least one of $p_0,p_1$ differs from $\ell$,
so such a $\sigma$ always exists. The matrix algebra condition in
rank one holds since the identity is in the image.

For $W=T/\pi^u T$ the local Tate dual has no invariants at any such
$w$: inertia acts on it by $\xi^{-1}$ on a generator with $\xi-1$
a unit. Local duality and the Euler characteristic at $w\nmid\ell$
then give $\operatorname{length} Z^1(E_w,W)=\operatorname{length}W$.
Thus the restricted old local cocycles of G.2 have zero positive excess.
The two determinant losses for releasing the first auxiliary prime also
vanish if its Frobenius and inverse conjugate have the prescribed
residual inertia values. This is an open congruence condition in G.2.
