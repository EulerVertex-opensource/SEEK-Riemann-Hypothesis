---
type: definition
title: "Squared frame scale of a filling datum at an infinite place"
status: draft
depends_on: [grh_filling_kappa, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_bessel_index, grh_basis_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameScaleSq"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "148-148"
  statement_hash: "e11959bd8660"
  proof_hash: "f603beff8f99"
uses_definitions: []
---

## Statement

For a filling $`S`$ of shape $`\mathfrak s`$ over a CM field $`E`$, an infinite place $`v`$ of $`E`$ and a natural number $`a`$, the squared frame scale is the real number $`\kappa_v^{2(\varrho-a)}/N`$.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), let $`\mathfrak s`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. For an infinite place $`v\in V_E^\infty`$ and every $`a\in\mathbb N`$, define

```math
\mathrm{frame\,scale\,sq}(S,v,a)\;=\;\frac{\kappa_v(S)^{\,2(\varrho(\mathfrak s)-a)}}{N_S}\in\mathbb R .
```

Conventions:

- $`\kappa_v=\mathrm{Re}\!\left(\dfrac{g\cdot\Phi_v(\varpi)}{2\pi i}\right)\in\mathbb R`$ is the [real number](grh_filling_kappa.md) of $`S`$ at $`v`$, with $`g=g_0g_1`$ the product of the two level primes of $`S`$ and $`\varpi`$ the different generator of $`S`$, viewed in $`E`$.
- $`\varrho\in\mathbb N`$ is the hyperbolic rank of $`\mathfrak s`$, and $`N\in\mathbb N`$ is the prime of $`S`$, which is cast to $`\mathbb R`$.
- The exponent $`2(\varrho-a)`$ is a natural number. The subtraction $`\varrho-a`$ is truncated natural subtraction, so it equals $`0`$ when $`a\ge\varrho`$. The power is the natural-number power in $`\mathbb R`$.
- The division is real division with the convention $`x/0=0`$, so the value is $`0`$ if $`N=0`$.
- The argument $`a`$ is a natural number, not an element of the [Bessel index set](grh_bessel_index.md).
- For $`a<\varrho`$, this equals $`\lambda_v(e_a)^2`$ for the [normalized basis scale](grh_basis_scale.md) $`\lambda_v`$ under the usual embedding of $`\mathbb R`$ into $`\mathbb C`$. At $`a=\varrho`$, it equals $`\lambda_v(z)^2`$ under the same embedding.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L148-L148)

```lean
def frameScaleSq := S.kappa v ^ (2 * (𝔰.ϱ - a)) / S.N
```
