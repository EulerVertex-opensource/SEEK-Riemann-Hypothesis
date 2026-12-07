---
type: theorem
title: "Hilbert's Theorem 90 for a Galois extension"
status: draft
source:
  kind: textbook
  paper_id: serre_galois_cohomology
  location: "Ch. II, §1.2, Proposition 1, p. 72 (PDF p. 79); setting Ch. II, §1.1, pp. 71-72 (PDF pp. 78-79)"
depends_on: []
uses_definitions: []
tags: [grh-lean, cited-standard]
---

## Statement

Let $`\Omega/K`$ be a Galois extension of fields, finite or infinite, and let $`G=\mathrm{Gal}(\Omega/K)`$ carry its Krull topology, so that $`G`$ is a profinite group. Let $`G`$ act on the multiplicative group $`\Omega^\times`$, given the discrete topology; every element of $`\Omega^\times`$ has an open stabilizer. Then the first continuous cohomology group vanishes:

```math
H^1(G,\Omega^\times)=0.
```

Explicitly, for every continuous map $`f\colon G\to\Omega^\times`$ satisfying

```math
f(\sigma\tau)=f(\sigma)\,\sigma\bigl(f(\tau)\bigr)\qquad(\sigma,\tau\in G),
```

there exists $`m\in\Omega^\times`$ such that $`f(\sigma)=\sigma(m)/m`$ for every $`\sigma\in G`$.
