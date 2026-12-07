---
type: definition
title: "Bessel function with values in a complex Euclidean space"
status: draft
depends_on: [grh_is_bounded_measurable, grh_wave, grh_simple_root_sum, grh_embed_h, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsBesselFunction"
  module: "Lib.DiscreteSeries.CuspKernel.BesselSchurBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean"
  lines: "22-24"
  statement_hash: "d4987092bf28"
  proof_hash: "327e479fea37"
uses_definitions: []
---

## Statement

Fix a shape $`\mathfrak s`$ consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`G_1`$ be the complex unitary group of the Hermitian space with $`\varrho`$ hyperbolic pairs $`(e_j,e_j^*)`$, a summand $`X_0=\mathbb C^\kappa`$ with identity Gram matrix, and a line spanned by $`z`$ of norm $`-1`$ for the Hermitian form. Let $`I`$ be a finite index set, let $`\mathbb C^I`$ carry the standard inner product, and let $`\pi:U(\kappa)\to U(I)`$ be a monoid homomorphism, where both unitary groups are taken with respect to the identity Gram matrix.

Let $`\mathsf U`$ be the [subgroup](grh_bessel_u.md) of $`G_1`$ whose matrices are block upper triangular with identity diagonal blocks for the level decomposition. For $`1\le j\le\varrho`$, the levels of $`e_j`$ and $`e_j^*`$ are $`j-1`$ and $`2\varrho-j+1`$, respectively. All basis vectors of $`X_0\oplus\mathbb Cz`$ have level $`\varrho`$. In the ordered frame $`(f_1,\ldots,f_{\varrho+1})=(e_1,\ldots,e_\varrho,z)`$, put
```math
\sigma(n)=\sum_{j=1}^{\varrho}n_{f_j,f_{j+1}},
```
where $`n_{a,b}`$ is the matrix entry in row $`a`$ and column $`b`$; this is the [sum of the superdiagonal frame entries](grh_simple_root_sum.md) of $`n`$. The sum is zero when $`\varrho=0`$. For $`h\in U(\kappa)`$, the [embedded element](grh_embed_h.md) $`\iota_{\mathfrak s,1}(h)\in G_1`$ acts as $`h`$ on $`X_0`$ and fixes the other basis vectors.

For a function $`F:G_1\to\mathbb C^I`$, we say that $`F`$ is a Bessel function for $`\pi`$ if the following hold.

1. $`F`$ is strongly measurable for the measurable structure on $`G_1`$.
2. There exists a real constant $`C`$ such that $`\|F(y)\|_2\le C`$ for every $`y\in G_1`$.
3. For every $`n\in\mathsf U`$ and every $`y\in G_1`$,

   $`\displaystyle F(ny)=\exp\bigl(\sigma(n)-\overline{\sigma(n)}\bigr)\,F(y),`$

   where the factor on the right, the value $`\mathrm{wave}(\sigma(n))`$ of the [wave function](grh_wave.md), acts by complex scalar multiplication.
4. For every $`h\in U(\kappa)`$ and every $`y\in G_1`$,

   $`\displaystyle F(\iota_{\mathfrak s,1}(h)y)=\pi(h)\,F(y),`$

   where the matrix $`\pi(h)`$ acts on $`\mathbb C^I`$ as the associated continuous complex-linear operator.

Conditions 1 and 2 together say that $`F`$ is [boundedly strongly measurable](grh_is_bounded_measurable.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean#L22-L24)

```lean
/-- Bessel function: F : G₁ → ℂ^I bounded measurable, F(ny) = exp(σ(n) − conj σ(n))F(y) for n in
`besselU`, σ = `simpleRootSum`, and F(hy) = rep(h)F(y) for h in U(κ). -/
structure IsBesselFunction (F : 𝔰.G₁ → EuclideanSpace ℂ I) extends IsBoundedMeasurable F where
  map_U : ∀ n ∈ besselU, ∀ y, F (n * y) = wave (simpleRootSum n) • F y
  map_H h y : F (embedH h * y) = toEuclideanCLM (𝕜 := ℂ) (rep h) (F y)
```
