---
type: definition
title: "Definition (twisted smoothed prime sums G_chi)"
status: draft
schema_version: 3
source:
  kind: original
  location: "manuscript alpoge_claude_rh_zeta_v2, Part II, §3, (II.7), p. 33; also §I.6(d), (I.29)"
depends_on: [smoothed_prime_sum_g]
tags: [part-ii, analytic, characters]
---

# Definition (twisted smoothed prime sums G_chi)

For an odd prime $D$ let $\chi_D(r)$ be $0$ if $D\mid r$, $1$ if $r$ is a nonzero square modulo $D$, and $-1$ otherwise. For a nonprincipal Dirichlet character $\chi$ put

$$
c_\chi=\frac{L'}{L}(1,\chi),\qquad
G_\chi(x)=\sum_{r\le x}\Lambda(r)\chi(r)(x/r-1)+c_\chi x .
$$

For the trivial character, $G_\chi$ means $G$ (the smoothed prime sum). With $\Psi_\chi(t)=\sum_{r\le t}\Lambda(r)\chi(r)$, partial summation gives $G_\chi(x)=-x\int_x^\infty\Psi_\chi(t)\,dt/t^2$ (II.10).
