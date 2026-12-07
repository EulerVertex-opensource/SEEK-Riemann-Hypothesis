---
type: definition
title: "Definition (the height-two logarithm L and its inverse g)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, §III.5 §2, Lemma 1, (III.85), p. 88"
depends_on: [p_adic_weight_classes]
tags: [part-iii, divisibility, formal-groups]
---

# Definition (the height-two logarithm L and its inverse g)

Let $K$ be a field of characteristic $0$ with a non-archimedean valuation $v$ and a prime $\ell$ with $v(\ell)=1$ (as in the definition of weights at radii). Let $\mathcal Y$ be a finite set and $\pi:\mathcal Y\to\mathcal Y$ a map, and work in the ring of formal power series over $K$ in variables $X_y$ ($y\in\mathcal Y$). For $y\in\mathcal Y$ put

$$
L_y(X)=\sum_{e\ge0}\ell^{-e}\,X_{\pi^e(y)}^{\ell^{2e}} .
$$

An *inverse* of $L$ is a family $g=(g_y)$ of power series without constant term with $L_y(g)=X_y$ for all $y$; Lemma 1 of §III.5 proves that exactly one exists, and it is denoted $g$ (Lean: `genLog`, `entLog`). In one variable ($\pi=\mathrm{id}$) $L$ is the series $l(X)=X+\sum_{j\ge1}X^{\ell^{2j}}/\ell^j$ of Part II, §2 (where the prime is written $p$).
