---
type: definition
title: "The real number κ_v of a filling datum at an infinite place"
status: draft
depends_on: [grh_filling_g, grh_cm_type_2, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.kappa"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "128-128"
  statement_hash: "1febb64eee74"
  proof_hash: "be45cbceec7e"
uses_definitions: []
---

## Statement

For a filling $`S`$ of shape $`\mathfrak s`$ over a CM field $`E`$ (with its chosen CM type, giving the place embeddings $`\Phi`$) and an infinite place $`v`$ of $`E`$, the real number $`\kappa_v`$ is the real part of $`g\,\Phi_v(\varpi)/(2\pi i)`$.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), $`\mathfrak s`$ a [shape](grh_shape_2.md), and $`S`$ a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. For an infinite place $`v\in V_E^\infty`$ we write $`\kappa_v=\kappa_v(S)\in\mathbb R`$ for

```math
\kappa_v \;=\; \mathrm{Re}\!\left(\frac{g\cdot \Phi_v(\varpi)}{2\pi i}\right),
```

where:

- $`g = g_0 g_1\in\mathbb N`$ is the [product](grh_filling_g.md) of the two level primes $`g_0,g_1`$ of $`S`$, viewed in $`\mathbb C`$;
- $`\varpi\in E`$ is the different generator of $`S`$, an element of the ring of integers $`\mathcal O_E`$ viewed in $`E`$;
- $`\Phi_v : E \to \mathbb C`$ is the ring homomorphism at the place $`v`$ given by the CM type's place embedding, so $`\Phi_v(\varpi)`$ is the image of $`\varpi`$ under the chosen embedding at $`v`$;
- $`\pi`$ is the real number $`\pi`$, viewed in $`\mathbb C`$, and $`i`$ is the imaginary unit;
- $`\mathrm{Re}`$ is the real part of a complex number.

The division is complex division.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L128-L128)

```lean
def kappa := (S.g * Φ v S.ϖ.val / (2 * π * .I)).re
```
