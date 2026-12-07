---
type: definition
title: "Definition (smoothed prime remainder)"
status: draft
source:
  kind: paper
  paper_id: adriazola2026
  location: "Section 2, eq. (2.1), p. 4"
depends_on: [legendre_weighted_von_mangoldt, regularized_log_derivative_average]
tags: [part1_analytic]
---
Let $d$ be an odd prime and $q\ge1$ coprime to $d$. With $\lambda_{d,q}$ the [Legendre-weighted von Mangoldt function](./legendre_weighted_von_mangoldt.md) and $c_{d,q}=G_{d,q}(1)$ the centering constant,

$$
R_{d,q}(y)=\sum_{1\le n\le y}\lambda_{d,q}(n)(1/n-1/y)-\frac{\log y}{\varphi(q)}-c_{d,q},\qquad y\ge1. \tag{2.1}
$$

Notation: $w_+=\max(w,0)$, and sums in $n$ start at $1$.
