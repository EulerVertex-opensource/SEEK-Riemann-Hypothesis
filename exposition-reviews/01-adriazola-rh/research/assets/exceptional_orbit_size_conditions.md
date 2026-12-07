---
type: lemma
title: "Size conditions at an exceptional prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.7, p. 29"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section9_short_forms]
---
At an exceptional marked prime (orbit length $\nu$, Frobenius power $P_0=p^o$, $q=P_0^\nu$, $\theta=1/(m^2f)$), the large-degree conditions of the edge elementary-divisor estimate hold: $q\ge a^4$ and $a\ge(\nu k\log q/\theta)^5P_0^{3r}$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Retain the notation of the exceptional case. The orbit length is constrained by $m\le o\nu$ and $\nu\le f$. Hence $q=p^{o\nu}\ge3^m\ge a^4$ at the exceptional primes ($p\ge13$). For the other large-degree condition, $o\le r$ and the tower scale imply $P_0^{3r}\le x_1^{3r^2}\le\sqrt b$. Use $\log q\le o\nu\log x_1$ in the remaining factor. The admissible bounds on $\nu,k,r,f$ give $(\nu k\,o\nu\log x_1/\theta)^5\sqrt b\le a$. This verifies the direction of both large-degree requirements: the residue field dominates the degree, which in turn dominates the precision needed to control the defects.
