---
type: definition
title: "Finite adelic saturation index of a pair of isotropic frames"
status: draft
depends_on: [grh_isotropic_frame_pair, grh_filling_g_fin, grh_lat_middle_gram, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.saturationIndex"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "348-349"
  statement_hash: "03fc90a40cfd"
  proof_hash: "1aa3ca9dc285"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling of shape $`\mathfrak s`$ over $`E`$, with prime $`N`$, and let $`k\in G^{\mathrm{lat}}_f`$, the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md) of $`S`$. This is the unitary group over the finite adele ring $`A=\mathbb A_{E,f}`$ for the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix the [lattice-basis middle Gram matrix](grh_lat_middle_gram.md) $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$ in the lattice basis.

Write $`\widehat{\mathcal O}_E`$ for the subring of $`A`$ consisting of adeles integral at every finite place. Let $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\}`$ be the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, and let $`e_a`$ be the coordinate vector in $`A^I`$ for the index $`a`$ in the first summand. Define

```math
X=\sum_{a=0}^{\varrho-1} A e_a,\qquad
M=\sum_{a=0}^{\varrho-1}\widehat{\mathcal O}_E e_a+\sum_{a=0}^{\varrho-1}\widehat{\mathcal O}_E\, k e_a,\qquad
L=\widehat{\mathcal O}_E^{\,I}\cap(X+kX).
```

Thus $`M`$ is the column lattice over $`\widehat{\mathcal O}_E`$ of the [isotropic frame pair](grh_isotropic_frame_pair.md) $`(f_X\mid kf_X)`$, and $`X+kX=\mathrm{im}(f_X\mid kf_X)`$ is its column span, intersected in $`L`$ with the integral vectors $`\widehat{\mathcal O}_E^{\,I}`$.

We write $`\mathrm{sat}(k)\in\mathbb N`$ for the saturation index: the number of elements of the additive quotient $`L/(M\cap L)`$, that is, the index $`[L:M\cap L]`$, when that quotient is finite, and $`0`$ when it is infinite. The intersection in the denominator makes the formula valid for every $`k\in G^{\mathrm{lat}}_f`$, including those for which $`M`$ is not contained in $`L`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L348-L349)

```lean
/-- The index of the Ô-span of the e_a and ke_a in Λ₀ ∩ (X + kX), all adelic. -/
def saturationIndex := submoduleIndex (colLattice (Ô E) (isotropicFramePair k))
  (intVectors .. ⊓ (colSpan (isotropicFramePair k)).restrictScalars _)
```
