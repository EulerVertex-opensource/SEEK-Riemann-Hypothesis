---
type: definition
title: "Diagonal matrix of normalized basis scales at an infinite place"
status: draft
depends_on: [grh_filling_2, grh_bessel_index, grh_filling_g, grh_filling_kappa, grh_basis_scale]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.basisScaleGL"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "185-185"
  statement_hash: "91b3fa0f036c"
  proof_hash: "a7345567c963"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place $`w`$, with a chosen embedding $`\Phi_w:E\hookrightarrow\mathbb C`$ inducing $`w`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Given a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak s`$ and an infinite place $`v`$ of $`E`$, let $`I`$ be the [Bessel index set](grh_bessel_index.md)

```math
I=F\sqcup\bigl((\kappa\sqcup\{z\})\sqcup F\bigr),
\qquad F=\{0,\ldots,\varrho-1\}.
```

The first and last blocks index $`e_a`$ and $`e_a^*`$, respectively, and $`\{z\}`$ denotes the singleton block for $`z`$. Write $`N`$ for the prime of $`S`$, $`g`$ for the [product of the level primes](grh_filling_g.md) of $`S`$, and $`\varpi\in\mathcal O_E`$ for the different generator of $`S`$, and put

```math
\kappa_v=\mathrm{Re}\!\left(\frac{g\,\Phi_v(\varpi)}{2\pi\mathrm i}\right),
\qquad s_v(a)=\frac{\kappa_v^{\varrho-a}}{\sqrt N}\quad(0\le a\le\varrho),
```

where $`\kappa_v`$ is the [real number](grh_filling_kappa.md) of $`S`$ at $`v`$, $`\varpi`$ is viewed in $`E`$, and the square root is real. The subtraction in the exponent is natural-number subtraction, and $`a\le\varrho`$ ensures it agrees with ordinary subtraction. Define the [normalized basis scales](grh_basis_scale.md) $`\lambda_v:I\to\mathbb C`$ by

```math
\lambda_v(e_a)=s_v(a),\qquad \lambda_v(j)=1\ (j\in\kappa),\qquad \lambda_v(z)=s_v(\varrho)=\frac1{\sqrt N},\qquad \lambda_v(e_a^*)=s_v(a)^{-1}.
```

By the [nonvanishing of the normalized basis scales](../assets/grh_basis_scale_ne_zero.md), each $`\lambda_v(i)`$ is nonzero and hence defines a complex unit. We write $`\mathrm{diag}(\lambda_v)\in\mathrm{GL}_I(\mathbb C)`$ for the image of this family of units under the diagonal homomorphism $`u\mapsto\mathrm{diag}(u)`$. Its diagonal entry at $`i`$ is $`\lambda_v(i)`$ and every off-diagonal entry is zero. Its inverse has diagonal entries $`\lambda_v(i)^{-1}`$ and zero off-diagonal entries.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L185-L185)

```lean
/-- The invertible diagonal complex matrix whose entries are the scales `Filling.basisScale` of the
normalised basis at v. -/
def basisScaleGL := diagGL (.mk0 _ <| S.basisScale_ne_zero v ·)
```
