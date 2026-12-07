---
type: definition
title: "Weighted product of squared frame scales"
status: draft
depends_on: [grh_frame_scale_sq, grh_shape_k, grh_filling_2, grh_filling_g, grh_filling_kappa]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameScaleProd"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "152-152"
  statement_hash: "8e53d6bd0c46"
  proof_hash: "b3d15b84512e"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding $`\Phi_v:E\to\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\varrho\in\mathbb N`$, finite index set $`\kappa`$ with distinguished element $`k_0\in\kappa`$, and $`k=|\kappa|`$ the [number of indices](grh_shape_k.md). For a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$, write $`N`$ for its prime, $`\varpi`$ for its different generator, and $`g`$ for the [product of its level primes](grh_filling_g.md). The real number $`\kappa_v`$ is the [real part](grh_filling_kappa.md) of $`g\,\Phi_v(\varpi)/(2\pi i)`$, with $`\varpi`$ viewed as an element of $`E`$ and $`g`$ viewed in $`\mathbb C`$. We write $`\Lambda^{\mathrm{fr}}_S`$ for the real number

```math
\Lambda^{\mathrm{fr}}_S=\prod_{v\in V_E^\infty}\prod_{a=0}^{\varrho}\left(\frac{\kappa_v^{\,2(\varrho-a)}}{N}\right)^{k+2(\varrho-a)}.
```

Each base $`\kappa_v^{2(\varrho-a)}/N`$ is the [squared frame scale](grh_frame_scale_sq.md) $`\lambda_v(e_a)^2`$. Both products are finite. The exponents are natural numbers, $`\varrho-a`$ agrees with ordinary subtraction on the indicated range, and $`N`$ is cast to $`\mathbb R`$ for the division. The filling datum has $`N\ge 5`$. At $`a=\varrho`$ the factor is $`(1/N)^k`$, using $`x^0=1`$ for every real $`x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L152-L152)

```lean
/-- The product over infinite places v and a = 0,…,ϱ of (κ_v^(2(ϱ−a))/N)^(k+2(ϱ−a)), where k is
the size of κ. -/
def frameScaleProd := ∏ v, ∏ a : Fin (𝔰.ϱ + 1), S.frameScaleSq v a ^ (𝔰.k + 2 * (𝔰.ϱ - a))
```
