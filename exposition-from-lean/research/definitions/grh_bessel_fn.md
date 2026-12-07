---
type: definition
title: "Product of local Bessel coordinates over the infinite places"
status: draft
depends_on: [grh_bessel_coord, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.besselFn"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "259-259"
  statement_hash: "631481d2e018"
  proof_hash: "5448c030fe4b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and write $`V_E^\infty`$ for its finite set of infinite places. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set for $`X_0`$, and $`k_0\in\kappa`$. Let $`G_1(\mathfrak s)`$ be the complex unitary group of the Hermitian space formed by $`\varrho`$ hyperbolic planes, the summand $`X_0`$ with identity Gram matrix, and the line spanned by $`z`$ with Gram entry $`-1`$.

Fix a [filling datum](grh_filling_2.md) $`S`$ of shape $`\mathfrak s`$ over $`E`$. At each $`v\in V_E^\infty`$, $`S`$ gives a local Bessel system $`S_v`$ with parameters $`\mathfrak s`$, the real scale $`b`$ of $`S`$, and $`|V_E^\infty|`$. Write $`I_v`$ for that system's finite nonempty coordinate set and $`W_{v,\sigma}\colon G_1(\mathfrak s)\to\mathbb C^{I_v}`$ for its continuous Bessel map on the side $`\sigma`$. The same side $`\sigma`$ is used at every place and is either $`\mathrm{full}`$ or $`\mathrm{cut}`$.

Given $`y\colon V_E^\infty\to G_1(\mathfrak s)`$ and then a coordinate tuple $`i\in I_S=\prod_{v\in V_E^\infty} I_v`$ (the [Bessel coordinate tuples](grh_bessel_coord.md)), we write $`W_{S,\sigma}(y)_i`$ for the complex number

```math
W_{S,\sigma}(y)_i
=\prod_{v\in V_E^\infty}\bigl(W_{v,\sigma}(y(v))\bigr)_{i(v)}.
```

Each factor is the $`i(v)`$-th coordinate of the local Bessel vector at $`y(v)`$. The product uses ordinary complex multiplication, with empty product equal to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L259-L259)

```lean
/-- For y in G_∞ and a tuple i of indices, the product over infinite places v of the i_v-th
coordinate of the local Bessel function at y_v. -/
def besselFn (i : S.BesselCoord) := ∏ v, (S.besselSys v).W σ (y v) (i v)
```
