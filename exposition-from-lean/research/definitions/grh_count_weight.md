---
type: definition
title: "Counting weight for a filling"
status: draft
depends_on: [grh_reduced_image, grh_filling_classes, grh_shape_k, grh_tail_scale, grh_filling_g_fin, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.countWeight"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "85-86"
  statement_hash: "439242be93c4"
  proof_hash: "ad8447e9fcf0"
uses_definitions: [grh_num_inf_places]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a filling datum of shape $`\mathfrak{s}`$ over $`E`$. For each $`i\in\mathbb N`$, we write $`M_i`$ for the real counting weight

```math
M_i
=\frac{|\overline{\mathsf S}|\,|\mathcal C_S|}{N^{kf}}\,(2\tau_S^2)^i.
```

Here $`k=|\kappa|`$ is the [number of indices](grh_shape_k.md) of $`\mathfrak s`$, $`f=\#\mathrm{Inf}(E)`$ is the number of infinite places of $`E`$, $`N`$ is the split prime in the filling datum, and $`\tau_S=b^{kf/4}`$ is the [tail scale](grh_tail_scale.md), with $`b`$ the real parameter of $`S`$ and $`kf/4`$ a real exponent. The set $`\mathcal C_S`$ is the [finite double-coset set](grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard definite Hermitian form on $`E^\kappa`$. Here $`G_f`$ is its finite adelic unitary group, $`\Gamma_f`$ is the image of its rational unitary group in $`G_f`$, and $`K_c`$ is the column level of $`S`$.

Let $`\mathsf S`$ be the Bessel subgroup of the [finite adelic unitary group](grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, formed using $`\varrho`$ hyperbolic pairs and the middle form $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$ [in the lattice basis](grh_lat_middle.md). Write $`(f_0,\ldots,f_\varrho)=(e_1,\ldots,e_\varrho,z)`$ for the ordered frame. By the [frame criterion for Bessel subgroup membership](../assets/grh_mem_bessel_s_iff_frame_image.md) over the finite adeles of $`E`$, $`\mathsf S`$ consists of all $`s\in G^{\mathrm{lat}}_f`$ such that, for every $`0\le a\le\varrho`$, the difference $`s f_a-f_a`$ lies in the span over the finite adeles of the vectors $`f_b`$ with $`0\le b< a`$. For $`a=0`$ this span is $`\{0\}`$. Let $`K^{\mathrm{lat}}`$ be the lattice stabilizer, the subgroup of $`G^{\mathrm{lat}}_f`$ consisting of matrices invertible over the integral finite adeles. Then $`\overline{\mathsf S}`$ is the [reduced image](grh_reduced_image.md) of $`\mathsf S`$: the image of $`\mathsf S\cap K^{\mathrm{lat}}`$ under entrywise reduction at the places $`w\in\mathcal P_j`$ for $`j\in\{0,1\}`$, where $`\mathcal P_j`$ is the set of chosen places of $`S`$ over the $`j`$-th level prime. This image is a subgroup of the product of the groups $`\mathrm{GL}_{2\varrho+|\kappa|+1}(k_w)`$ over those pairs $`(j,w)`$, where $`k_w`$ is the residue field of the ring of integers of the completion at $`w`$. Both cardinalities and $`N`$ are viewed as real numbers in the formula, and the denominator is nonzero since the filling datum has $`N\ge 5`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L85-L86)

```lean
/-- The real number |S̄|·#{c}·N^{−kf}·(2τ²)^i, with #{c} the number of classes, k = |κ| and f
the number of infinite places; S̄ is the reduction of the Bessel subgroup
(`Filling.reducedImage`), τ = `Filling.tailScale`. -/
abbrev Filling.countWeight i := Nat.card (S.reducedImage besselS) * card S.Classes / S.N ^
  (𝔰.k * numInfPlaces E) * (2 * S.tailScale ^ 2) ^ i
```
