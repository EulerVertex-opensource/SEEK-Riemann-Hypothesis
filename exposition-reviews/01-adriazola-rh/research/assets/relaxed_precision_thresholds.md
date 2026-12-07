---
type: proposition
title: "Relaxed precision thresholds for completing the family"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 12.1, after Proposition 12.3, p. 56"
depends_on: [precision_for_completing_family, admissible_data_every_scale]
uses_definitions: [admissible_datum, determinant_bound_d]
tags: [part2_determinant]
---
At fixed $\eta$, the bounds $\log b>x^\eta$ and $x_1=\lfloor\exp(x^{\eta/6})\rfloor$ give $x^{202}=o(x_1^2)$. Hence in Proposition 12.3 the accuracy $(32bx_1^2)^{-1}$ also suffices; more generally, with $L=\log b$, a normalized error $O(b^{-1}L^{-A})$ in each of the two estimates suffices for any $A>202/\eta$, and in particular $O(b^{-1-\delta})$ suffices for every fixed $\delta>0$ (constants may depend on the fixed parameters and exponents, with a common bound over the selected data as $x$ varies).

## Proof

At fixed $\eta$, the bounds $\log b>x^\eta$ and
$x_1=\lfloor\exp(x^{\eta/6})\rfloor$ give $x^{202}=o(x_1^2)$.
Thus the accuracy $(32b x_1^2)^{-1}$ also suffices. More generally,
put $L=\log b$. A normalized error $O(b^{-1}L^{-A})$ in each
estimate suffices for any $A>202/\eta$, since $x^{202}<L^{202/\eta}$.
In particular $O(b^{-1-\delta})$ suffices for every fixed $\delta>0$.
These implications allow constants depending on the fixed parameters
and exponents, with a common bound over the selected data as $x$ varies.
