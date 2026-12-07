---
type: lemma
title: "Right multiplication by the Bessel frame-fixing subgroup preserves the frame image"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_u0_iff, grh_submatrix_mul_bessel_frame]
uses_definitions: [grh_frame_image, grh_filling_2, grh_bessel_u, grh_frame_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameImage_mul_of_mem_besselU0"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "189-190"
  statement_hash: "47f193b8c802"
  proof_hash: "56f8343c612f"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Put $`I=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$ and $`F=\{0,\ldots,\varrho\}`$. The map $`f\colon F\to I`$ lists the frame $`(e_1,\ldots,e_\varrho,z)`$, where the $`e_j`$ index the first copy of $`\{0,\ldots,\varrho-1\}`$. The group $`G_S(E)`$ consists of the invertible $`I\times I`$ matrices over $`E`$ preserving the Gram matrix for $`\varrho`$ hyperbolic pairs and the middle block $`\mathrm{diag}(1_\kappa,-N)`$, where $`N`$ is the prime of $`S`$. Let $`\mathsf U^0`$ be the frame-fixing Bessel unipotent subgroup of this group. Its elements are block upper triangular with identity diagonal blocks for the levels $`i`$ on the first copy of $`\{0,\ldots,\varrho-1\}`$, $`\varrho`$ on the middle block, and $`2\varrho-i`$ on the last copy, with $`i`$ starting at zero. They fix every standard basis vector indexed by $`f(F)`$. For an $`I\times I`$ matrix $`M`$, define the [frame image](../definitions/grh_frame_image.md) $`M[\ast,f]=(M_{a,f(j)})_{a\in I,\,j\in F}`$. For every $`\gamma,u\in G_S(E)`$, if $`u\in \mathsf U^0`$, then
```math
(\gamma u)[\ast,f]=\gamma[\ast,f],
```
where the group elements are identified with their underlying matrices.

## Proof

Assume $`u\in \mathsf U^0`$. By [the frame submatrix criterion for the frame stabilizer](grh_mem_bessel_u0_iff.md), $`u`$ belongs to the [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ and $`u[f,f]=1_F`$, where $`u[f,f]=(u_{f(i),f(j)})_{i,j\in F}`$ is the [frame submatrix](../definitions/grh_frame_matrix.md) and $`1_F`$ is the identity matrix indexed by $`F`$. The underlying matrix of the group product $`\gamma u`$ is the product of the underlying matrices. Apply [the restriction of a matrix product to the Bessel frame](grh_submatrix_mul_bessel_frame.md) to the matrix of $`\gamma`$, with the identity row map on $`I`$ and right factor $`u\in\mathsf U`$. By the definition of the frame image, this gives
```math
(\gamma u)[\ast,f]=\gamma[\ast,f]\,u[f,f]=\gamma[\ast,f]\,1_F.
```
For each $`a\in I`$ and $`j\in F`$, the $`(a,j)`$ entry of the last product is $`\sum_{i\in F}\gamma_{a,f(i)}\delta_{ij}=\gamma_{a,f(j)}`$. This is the corresponding entry of $`\gamma[\ast,f]`$, proving the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L189-L190)

```lean
lemma frameImage_mul_of_mem_besselU0 : u ∈ besselU0 → frameImage (γ * u).1.1 =
  frameImage γ := by simp_all [mem_besselU0_iff, submatrix_mul_besselFrame]
```
