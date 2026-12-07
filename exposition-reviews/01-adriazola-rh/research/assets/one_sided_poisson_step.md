---
type: lemma
title: "One-sided Poisson step"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Lemma F.7, p. 99"
depends_on: []
uses_definitions: []
tags: [appendix]
---
Suppose $F\ge0$ is integrable on $X_\Sigma$ and lower semicontinuous at the points $\iota_r(t)$ of a finite set $V\subset\mathcal O_{E,\Sigma}$. If $\sum_{y\ne0}|\widehat F(\xi(y))|\le L$, where $y$ runs over $\mathcal O_{E,\Sigma}$, then

$$
\sum_{t\in V}F(\iota_r(t))
\le \frac{(2/a_0)^f}{\prod_v r_v^2}
\left(\int_{X_\Sigma}F+L\right).
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The diagonal $\Sigma$-integers form a lattice before scaling. Indeed $\mathcal O_{E,\Sigma}$ represents every coset in $\prod_{w\in \Sigma} E_w/\mathcal O_w$ by the Chinese remainder theorem for fractional ideals, and the residual lattice in the archimedean coordinates is $\mathcal O_E$. Thus its covolume after scaling is $v_L=2^{-f}\sqrt{|\operatorname{disc}E|}\prod_vr_v^2$. The displayed characters give its full dual: in the standard adelic pairing the annihilator of diagonal $E$ is $E$. A character surviving averaging on integral components outside $\Sigma$ is indexed by $y/\omega$ for $y$ integral off $\Sigma$, because the trace dual of $\mathcal O_w$ is the inverse different. The archimedean dilation divides its frequency by $r_v$.
On the quotient by the scaled lattice, periodize $F$ by its nonnegative translates. Tonelli gives an integrable periodic function with Fourier coefficients $v_L^{-1}\widehat F(\xi(y))$ when normalized quotient probability measure is used (up to reversing the character index). Absolute summability gives a continuous Fourier series $S$ equal almost everywhere to that periodization, with $S(0)\le v_L^{-1}(\int F+L)$. For every $\varepsilon>0$, lower semicontinuity at the finitely many points provides a neighborhood of zero on which $\sum_{t\in V} F(x+\iota_r(t))\ge\sum_{t\in V} F(\iota_r(t))-\varepsilon$. This finite sum is bounded by the periodization there. Arbitrarily small neighborhoods contain points of almost-everywhere equality with $S$; continuity at zero now gives the stated inequality.
