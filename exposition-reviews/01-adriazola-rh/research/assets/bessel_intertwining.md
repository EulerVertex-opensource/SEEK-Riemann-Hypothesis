---
type: lemma
title: "Intertwining on the Bessel subgroup"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, \"Near the Bessel subgroup\", p. 34"
depends_on: [amplitude_block_identity]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f1_period_series]
tags: [part2_determinant, section10_spreading]
---
Let $r_\psi(g)$ be the operator whose blocks come from the amplitude sum restricted to the Bessel subgroup $R$. Then $r_\psi$ is a unitary representation of $R$ (extended by zero off $R$), $q_{gt}=q_gr_\psi(t)$, and $\rho(t)\Pi_{\rm sc}=\Pi_{\rm sc}r_\psi(t)$ for $t\in R$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Here is how the action and the trace enter the proof.
For $t\in R$, a rational Bessel term over the column class and
$t^{-1}$ specifies a new class and a unitary change of Bessel
coordinates. In the Bessel-only sum on that column, the block
at the new class is this unitary matrix (with the conjugation
fixed by the inner product), and every other block vanishes.
Indeed one moves the term to the identity block, where integrating
the two cutoffs and the Bessel function gives $\nu$ times the
identity. This identity-block normalization and the change of class
coordinates are among the fitted identities in F1. Composing two
term changes multiplies their matrices. The blocks at inverse group
elements are adjoints by replacing the rational term by its inverse.
Thus $r_\psi(1)=1$ and $r_\psi$ is unitary on $R$.
Applying the same change of variables on the right to the
full sum gives $q_{gt}=q_g r_\psi(t)$. For $u\in X$,
$d=\rho(t){\Pi_{\rm sc}}u-{\Pi_{\rm sc}}r_\psi(t)u$ now satisfies
${\Pi_{\rm sc}}^*\rho(g)^{-1}d=0$ for every $g$; hence it is orthogonal to
the span of every $\rho(g){\Pi_{\rm sc}}X$. It belongs to that very span, so
$d=0$. This proves $\rho(t){\Pi_{\rm sc}}={\Pi_{\rm sc}}r_\psi(t)$.
