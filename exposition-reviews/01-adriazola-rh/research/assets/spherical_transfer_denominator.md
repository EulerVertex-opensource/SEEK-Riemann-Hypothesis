---
type: lemma
title: "Denominator of the spherical transfer at a marked prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.5, proof of Lemma 9.5, p. 27"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_aloc_small_and_marked_primes]
tags: [part2_determinant, section9_short_forms]
---
At a marked place $w$ with residual cardinality $q_w=z^2$, rank increment $t_0+1$ and spherical operators $T_{e,i}$, assume the polynomial identity

$$
H_{e+1}(Z)F_e=R(Z)F_e H_e(z^{t_0+1}Z),\quad
H_e(Z)=\sum_{i=0}^{n_e}(-1)^iq_w^{\binom i2}T_{e,i}Z^i ,
$$
with $R(0)=1$, $R$ integral and independent of the translated vacuum on the support; this is an identity on the spherical source at $w$. Write $z=p^h$ with $2h\le f$, and suppose $jt_0\le n_m$ for the number $j$ of stages.  Then for every $i$, $z^{(t_0+1)i}q_w^{\binom i2}F_eT_{e,i}$ is an integral combination of $T_{e+1,i'}F_e$ ($i'\le i$); for $i\le r\le t_0$ the $p$-valuation of the prefactor is at most $frt_0$, and after $j$ stages the denominator $p^{jfrt_0}$, hence $p^{rf(n_m+r)}$, suffices.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Invert $R$ in the integral power series ring and read the coefficient of $Z^i$. It expresses $z^{(t_0+1)i}q_w^{\binom i2}F_eT_{e,i}$ as an integral combination of $T_{e+1,i'}F_e$ for $i'\le i$. For $i\le r$, the $p$-valuation of the prefactor is at most $frt_0$ since $z=p^h$ for $2h\le f$ and $h((t_0+1)i+i(i-1))=h(t_0i+i^2)\le2hrt_0$ for $i\le r\le t_0$. At each subsequent stage no larger index occurs, so after $j$ stages $p^{jfrt_0}$ suffices. Increasing the exponent to $rf(n_m+r)$ incurs an integral scalar since $jt_0\le n_m$. This proves the uniform transfer used above from the displayed spherical polynomial identity.
