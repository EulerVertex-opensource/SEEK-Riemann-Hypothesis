---
type: definition
title: "Coordinate matrix for a filling class"
status: draft
depends_on: [grh_filling_class_basis, grh_lat_basis]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classCoord"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "76-76"
  statement_hash: "bc5fce506228"
  proof_hash: "56630d072327"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Fix a filling $`S`$ of shape $`\mathfrak s`$ over $`E`$, and let $`c`$ be a double coset in $`\Gamma_f\backslash G_f/K_c`$, where $`G_f`$ is the finite adelic unitary group of the identity form on $`X_0`$, $`\Gamma_f`$ is the image of the rational unitary group in $`G_f`$, and $`K_c`$ is the column level of $`S`$. Use the representative $`\tilde c\in G_f`$ of $`c`$ selected by the quotient. Write $`A=\mathbb A_{E,f}`$ and let $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\})`$, where $`\{z\}`$ labels the singleton block for $`z`$.

Let $`h_c`$ act as $`\tilde c`$ on the $`\kappa`$ block and as the identity on the two hyperbolic index blocks and on $`z`$. Let $`B^{\mathrm{lat}}`$ be the [lattice basis matrix](grh_lat_basis.md) of $`S`$, whose columns are the standard basis vectors except that the $`k_0`$ column is replaced by $`(\bar\pi^\star)^{-1}e_{k_0}+N^{-1}z`$, with $`\bar\pi`$ the conjugate generator of $`S`$ and $`N`$ the prime of $`S`$, both viewed in $`A`$. Here $`\star`$ denotes CM conjugation on $`A`$. The [class basis matrix](grh_filling_class_basis.md) is $`B_c=h_cB^{\mathrm{lat}}`$. We write $`B_c^{-1}`$ for the coordinate matrix of class $`c`$:

```math
B_c^{-1}=(h_cB^{\mathrm{lat}})^{-1}\in\mathrm{Mat}_{I\times I}(A).
```

The inverse is taken in the group of invertible matrices, and the definition returns its underlying matrix. Let $`R=\widehat{\mathcal O}_E`$ be the subring of $`A`$ consisting of finite adeles integral at every finite place, and put $`\Lambda_0=B^{\mathrm{lat}}R^I\subseteq A^I`$. Since $`B_c=h_cB^{\mathrm{lat}}`$, the columns of $`B_c`$ form an $`R`$-basis of $`h_c\Lambda_0=B_cR^I`$. For any ambient column $`v\in A^I`$, its coefficient column in this basis is $`B_c^{-1}v`$, which lies in $`R^I`$ exactly when $`v\in h_c\Lambda_0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L76-L76)

```lean
/-- For a class c, the inverse of the matrix `Filling.classBasis` c; it takes rational coordinates
to coordinates in the basis of the lattice h_cΛ₀. -/
def Filling.classCoord := (S.classBasis c)⁻¹.1
```
