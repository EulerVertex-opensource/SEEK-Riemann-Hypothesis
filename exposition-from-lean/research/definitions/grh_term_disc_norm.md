---
type: definition
title: "Product of the Archimedean Absolute Values of the Term Discriminant"
status: draft
depends_on: [grh_term_disc, grh_filling_g_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.termDiscNorm"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "102-102"
  statement_hash: "1b048ba7d41b"
  proof_hash: "b7feae79b3bc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that for each infinite place $`v`$ of $`E`$ there is a chosen embedding $`\Phi_v:E\hookrightarrow\mathbb C`$ inducing $`v`$. Let $`\mathfrak s`$ be a shape with $`\rho`$ hyperbolic pairs, a finite middle index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$, and write $`N`$ for its prime parameter. The domain of the definition is the [unitary group](grh_filling_g_2.md) $`G_S(E)`$, the group of $`E`$-linear automorphisms preserving the Hermitian form $`h`$ with $`\rho`$ hyperbolic pairs and middle Gram matrix diagonal with entries $`1`$ on $`\kappa`$ and $`-N`$ at $`z`$.

For $`\gamma\in G_S(E)`$, let $`Z(\gamma)`$ be the $`(\rho+1)\times(\rho+1)`$ matrix with entries $`h(f_j,\gamma f_\ell)`$ for the ordered frame $`(f_1,\ldots,f_{\rho+1})=(e_1,\ldots,e_\rho,z)`$. Let $`D_m(\gamma)`$ be the determinant of the leading $`m\times m`$ submatrix of $`Z(\gamma)`$, and let $`\mathfrak d_S(\gamma)=D_{\rho+1}(\gamma)\overline{D_{\rho+1}(\gamma)}-N^2D_\rho(\gamma)\overline{D_\rho(\gamma)}`$ be the [term discriminant](grh_term_disc.md). We write $`\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v`$ for the real-valued function defined by

```math
\prod_{v\mid\infty}|\mathfrak d_S(\gamma)|_v
=\prod_{v\in V_E^\infty}
\left|\Phi_v\!\left(D_{\rho+1}(\gamma)\overline{D_{\rho+1}(\gamma)}-N^2D_\rho(\gamma)\overline{D_\rho(\gamma)}\right)\right|,
```

where $`V_E^\infty`$ is the set of infinite places of $`E`$. The bars over the determinants denote CM conjugation in $`E`$, and $`N`$ is viewed as an element of $`E`$ inside the embedding. Each product factor is the ordinary complex modulus, with one factor for each infinite place. The formula includes zero term discriminant, in which case the product is zero.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L102-L102)

```lean
/-- The product over the infinite places v of E of the absolute values |𝗀(γ)|_v, where 𝗀(γ) =
|D_{ϱ+1}|² − N²|D_ϱ|². -/
def Filling.termDiscNorm := ∏ v, ‖Φ v (S.termDisc γ)‖
```
