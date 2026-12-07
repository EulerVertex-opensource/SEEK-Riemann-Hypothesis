---
type: lemma
title: "One-stage Bessel orbit expansion and passage to the test form"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.2, p. 20"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_aloc_seesaw_kernels]
tags: [part2_determinant, section9_short_forms]
---
For the one-stage integral one can isolate the analytic assumption. Let $R_j$ be the Bessel group of the current grading and let $W_j$ be the equivariant function produced by the preceding stage. If $K_j(r,h)$ denotes the translated theta kernel, the orbit expansion of its Bessel period reads

$$
\int_{[R_j]}W_j(r)K_j(r,h)\,dr
=\sum_{\gamma\in R_{j+1}(F)\backslash U(Y_{j+1})(F)}
W_{j+1}(\gamma h).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The source treats the orbit identity and its absolute majorant as inputs and derives the passage:

Here $W_{j+1}$ is the period of the kernel's constant term on the specified string orbit. The orbit identity and its absolute majorant are inputs for the prescribed grading. To apply it to a rapidly decreasing automorphic test form $z$, reduce $h$ by a rational element. The sum of the absolute kernel terms is bounded by a constant times the norm of its Weil operator at that reduced point. This norm is $O(\operatorname{ht}(h)^{B_*})$ for some fixed exponent $B_*$, while $|z(h)|\operatorname{ht}(h)^{B_*}$ is bounded. The Bessel quotient and the automorphic quotient have finite mass. The product is integrable, so Fubini permits passage through the two integrals and the series. Rational automorphy of $z$ turns the sum over cosets into one integral of $W_{j+1}z$ over $R_{j+1}(F)\backslash U(Y_{j+1})(\mathbb A)$. The transpose of the level-normalized lift contributes the index of its level in the standard level on both sides. This proves the one-stage passage used in the iteration; its growth and orbit assumptions are part of $\mathsf A_{\rm loc}$.
