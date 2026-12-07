---
type: lemma
title: "The polynomial bounds the divisible-coefficient length"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix G.1, p. 103"
depends_on: [one_polynomial_sharp_at_point]
uses_definitions: []
tags: [appendix, appendix_g_selmer]
---
With $P$ as in Lemma G.3, if $v(P(x))<M$ at a character point $x$, then every solution of the cocycle equations with $K'/O'$ coefficients is killed by $\ell^M$, and $v(P(x))$ bounds the normalized length of the divisible-coefficient (twisted) Selmer module.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

For coefficients $K'/O'$ ($K'=\operatorname{Frac}(O')$) use the same
cocycle and linear relations. The $\ell^M$-torsion of this solution
module is exactly the finite-level module at a character point, via
$u\bmod\ell^M\mapsto u/\ell^M\bmod O'$. If its normalized length is
strictly below $M$, every solution is already killed by $\ell^M$.
Indeed the image of a continuous cocycle in its discrete target is finite
by compactness, so each solution is torsion. An element of order
greater than $\pi'^{v_{\pi'}(\ell^M)}$ would generate a cyclic
submodule whose $\ell^M$-torsion alone has normalized length $M$.
The polynomial therefore bounds the divisible-coefficient length
whenever $v(P(x))<M$.
