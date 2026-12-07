---
type: definition
title: "Reduced image of a subgroup of the finite adelic unitary group"
status: draft
depends_on: [grh_cm_type_2, grh_filling_2, grh_bessel_index, grh_filling_g_fin, grh_lat_middle, grh_g_res]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.reducedImage"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "124-124"
  statement_hash: "748aa5aab543"
  proof_hash: "b4ce14143824"
uses_definitions: [grh_filling_reduction]
---

## Statement

**Description.** For a subgroup $`A`$ of the finite adelic unitary group $`G^{\mathrm{lat}}_f`$, the reduced image $`\overline A`$ is the image in the finite group $`\mathsf G_S`$ of $`A\cap K^{\mathrm{lat}}`$ under the reduction homomorphism.

**Definition.** Fix a [CM number field](grh_cm_type_2.md) $`E`$ with a chosen CM type (so $`E`$ is a number field), a shape $`\mathfrak s`$ with $`\varrho`$ hyperbolic planes, and a [filling datum](grh_filling_2.md) $`S`$ over $`E`$ of shape $`\mathfrak s`$. Let $`I=I_{\mathrm{Bessel}}`$ be the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$. Write:

- $`G^{\mathrm{lat}}_f`$ for the [unitary group over the finite adeles](grh_filling_g_fin.md) $`\mathbb A_{E,f}`$ of the form made of $`\varrho`$ hyperbolic pairs together with the [lattice-basis middle Gram matrix](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,\mathbb A_f}`$ of $`S`$ over $`\mathbb A_{E,f}`$. It is a subgroup of $`\mathrm{GL}_{I}(\mathbb A_{E,f})`$.
- $`K^{\mathrm{lat}}`$ for the lattice stabilizer $`\mathrm{GL}_I(\widehat{\mathcal O}_E)\cap G^{\mathrm{lat}}_f`$, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$, where $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ is the integral general linear subgroup of $`\mathrm{GL}_I(\mathbb A_{E,f})`$. Thus $`K^{\mathrm{lat}}`$ is the subgroup of $`G^{\mathrm{lat}}_f`$ of elements that are integral invertible matrices over $`\widehat{\mathcal O}_E`$.
- $`\mathsf G_S`$ for the [product of residue-field general linear groups](grh_g_res.md) $`\prod_{i\in\{0,1\}}\prod_{w\in \mathcal P_i}\mathrm{GL}_{I}(k_w)`$, where $`\mathcal P_0,\mathcal P_1`$ are the sets of chosen places of $`S`$ and $`k_w`$ is the residue field at the finite place $`w`$.
- $`\mathrm{red} : K^{\mathrm{lat}} \to \mathsf G_S`$ for the reduction homomorphism, the group homomorphism that reduces matrix entries modulo each chosen place $`w`$ (via reduction of integral finite adeles at a place and the entrywise map on the integral general linear group).

For every subgroup $`A \le G^{\mathrm{lat}}_f`$, we write

```math
\overline A \;=\; \mathrm{red}\bigl(\iota^{-1}(A)\bigr) \;\le\; \mathsf G_S,
```

where $`\iota : K^{\mathrm{lat}} \hookrightarrow G^{\mathrm{lat}}_f`$ is the inclusion. Here $`\iota^{-1}(A)`$ is the preimage of $`A`$ under $`\iota`$, which is $`A\cap K^{\mathrm{lat}}`$ viewed as a subgroup of $`K^{\mathrm{lat}}`$. The result is the image subgroup of $`\iota^{-1}(A)`$ under $`\mathrm{red}`$, so $`\overline A=\mathrm{red}(A\cap K^{\mathrm{lat}})`$.

**Type.** The map $`A\mapsto\overline A`$ sends subgroups of $`G^{\mathrm{lat}}_f`$ to subgroups of $`\mathsf G_S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L124-L124)

```lean
def reducedImage A := (Subgroup.subgroupOf A _).map S.reduction
```
