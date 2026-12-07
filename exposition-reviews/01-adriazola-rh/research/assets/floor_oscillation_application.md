---
type: lemma
title: "Oscillation bound for the common-entry Fourier term"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix F.8, \"Oscillation at one complex floor\", after Lemma F.8, p. 100"
depends_on: [oscillation_at_complex_floor]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_f_open_cell]
---
If the partial correlation on the next floor is invariant under the stabilizer of the frame vector $f_j$, the floor quotient measure pushes forward to the quadric measure of Lemma F.8, and the support is bounded by $R$ in the floor basis, then the common-entry Fourier term of the cut Bessel kernel at floor $j$ (phase $\psi(\xi\langle v,y\rangle)$, $y=\sigma^{-1}f_j$) satisfies the bound of Lemma F.8; the factor $|\xi|^{-d}$ in operator norm comes from $d$ free complex coordinates.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For the common-entry Fourier term of the cut Bessel kernel, the phase at floor $j$ is $\psi(\xi\langle v,y\rangle)$ with $y=\sigma^{-1}f_j$ the orbit point of the frame vector. The partial correlation on the next floor descends to $y$ when it is invariant under the stabilizer of $f_j$, and the floor quotient measure must push forward to the quadric measure just used. Under those identifications and a bound $R$ for the support in this basis, it can be taken as $h$ in the lemma. A fixed translation in $v$ multiplies $h$ by a unit phase and preserves the estimate. Thus the factor $|\xi|^{-d}$ in operator norm comes directly from $d$ free complex coordinates, with two disjoint pairs used to handle the two quadric equations. To obtain the full fitted floor estimate one still needs the actual support radii in each position, the bounds for the remaining correlation norms, and their integrated shell estimates. The other local phase arising from unequal last entries additionally requires the Heisenberg equivariance identity.
