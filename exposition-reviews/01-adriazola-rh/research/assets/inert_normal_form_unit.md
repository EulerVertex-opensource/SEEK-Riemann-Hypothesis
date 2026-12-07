---
type: lemma
title: "The normal-form coefficient is a unit at an inert prime"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Appendix A.1, p. 58"
depends_on: [cm_curve_normal_form]
uses_definitions: [admissible_datum]
tags: [appendix, appendix_a_jets]
---
In the inert case the coefficient $\lambda$ of the CM normal form has unit residue.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Put $x=\wp(z+t)-\wp(t)=z^2+\cdots$ with the normalization of the chosen model,
$p=2m_0+1$ and $h_n=[z^{p-1}]x^n$. The chosen Weierstrass equation gives
$(x')^2=4x^3+a_1^2x^2+4x$ and $x''=6x^2+a_1^2x+2$.
The coefficient of $z^{p-1}$ in $(x^n x')'$ is $p[z^p](x^n x')$.
The latter coefficient before multiplication by $p$ is integral by the integral CM series bound in degrees $<q$. Expanding the derivative gives

$$
(4n+6)h_{n+2}+(n+1)a_1^2h_{n+1}+(4n+2)h_n\equiv0
\pmod{\mathfrak m_{\mathcal O}}.
$$
Now $h_0=0$, $h_{m_0}=1$, and $4n+6$ is a unit for $0\le n\le m_0-2$.
Thus $h_1$ is a unit. The identity $g''=g''(0)+x$ gives
$[z^{p+1}]\Xi=-h_1/(p+1)$, so $\lambda$ has unit residue.
