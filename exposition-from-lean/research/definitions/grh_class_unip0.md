---
type: definition
title: "Frame-fixing subgroup of the class unipotent group"
status: draft
depends_on: [grh_class_unip, grh_filling_2, grh_filling_classes, grh_filling_g_2, grh_fi_level, grh_filling_g_fin, grh_incl_h_fin, grh_rat_to_fin]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.classUnip₀"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "244-244"
  statement_hash: "509374c4d985"
  proof_hash: "1f22e9637af9"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$, and let $`c\in\mathcal C_S`$. Here $`\mathcal C_S`$ is the [double-coset space](grh_filling_classes.md) of the finite adelic unitary group of the standard Hermitian space $`X_0`$ indexed by $`\kappa`$, modulo the image of its rational unitary group on the left and the column level $`K_c`$ of $`S`$ on the right.

Write $`G_S(E)`$ for the [unitary matrix group](grh_filling_g_2.md) over $`E`$ of the form with $`\varrho`$ hyperbolic pairs and middle Gram matrix $`\mathrm{diag}(I_\kappa,-N)`$ on $`X_0\oplus Ez`$, where $`N`$ is the prime of $`S`$. Let $`\mathsf U(E)`$ be the subgroup of $`G_S(E)`$ consisting of block upper triangular matrices for the [levels of the split indices](grh_fi_level.md), with identity diagonal blocks. Write $`h_c`$ for the image in $`G^{\mathrm{lat}}_f`$, the [finite adelic unitary group in lattice coordinates](grh_filling_g_fin.md), of the chosen representative of $`c`$ under the [finite adelic inclusion in the lattice basis](grh_incl_h_fin.md), and $`u_f`$ for the [finite adelic image](grh_rat_to_fin.md) of $`u`$ in the lattice basis. Let $`K(g)`$ be the principal congruence subgroup, the kernel of the reduction $`\mathrm{red}`$ on the lattice stabilizer $`K^{\mathrm{lat}}`$, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$.

We write $`\mathsf U^0_c(g)`$ for the subgroup of $`G_S(E)`$ given by

```math
\mathsf U_c^0(g)=\bigl\{u\in\mathsf U(E)\mid h_c^{-1}u_fh_c\in K(g),\quad u e_j=e_j\ \text{for every }1\le j\le\varrho,\quad uz=z\bigr\}.
```

The frame conditions require each column indexed by $`(e_1,\ldots,e_\varrho,z)`$ to equal the corresponding identity column in every row. Thus the subgroup is the intersection of the [class unipotent group](grh_class_unip.md) $`\mathsf U_c(g)`$ with the pointwise stabilizer of this frame in $`\mathsf U(E)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L244-L244)

```lean
/-- The subgroup 𝖴⁰_c(g) of the elements of 𝖴_c(g) that fix every frame vector. -/
def classUnip₀ := S.classUnip c ⊓ besselU0
```
