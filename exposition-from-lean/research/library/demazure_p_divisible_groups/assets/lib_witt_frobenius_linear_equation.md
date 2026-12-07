---
type: theorem
title: "Solvability of $\\varphi(y)-sy=a$ in the Witt vectors of an algebraically closed field"
status: draft
source:
  kind: textbook
  paper_id: demazure_p_divisible_groups
  location: "Ch. IV §4, proof of Lemma 1, p. 82 (PDF p. 89): x ↦ p^β x^(p^α) − x is surjective on B(k), giving s = p^n over the fraction field; Lemma 2, p. 82, proof pp. 82–84 (PDF pp. 89–91), gives the unit step. Integral solutions and general s ∈ W(k) need a short argument not written in the source (s = 0 directly; v_p(s) ≥ 1 by a contraction; s a unit via Lemma 2 in degree one)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`p`$ be a prime, let $`k`$ be an algebraically closed field of characteristic $`p`$, let $`W(k)`$ be the ring of $`p`$-typical Witt vectors of $`k`$, and let $`\varphi\colon W(k)\to W(k)`$ be the Witt vector Frobenius, the ring automorphism lifting $`x\mapsto x^p`$ on $`k`$. Then for every $`s\in W(k)`$ the map

```math
W(k)\to W(k),\qquad y\mapsto\varphi(y)-sy,
```

is surjective: for every $`a\in W(k)`$ there exists $`y\in W(k)`$ with

```math
\varphi(y)-sy=a.
```

In particular, for $`s=1`$ the Artin-Schreier-Witt map $`\varphi-1`$ is surjective on $`W(k)`$.
