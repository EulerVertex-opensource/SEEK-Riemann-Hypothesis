---
type: definition
title: "Reduction homomorphism from the integral-lattice stabilizer to the product of residue-field general linear groups"
status: draft
depends_on: [grh_lat_stabilizer, grh_g_res, grh_reduce_at_2, grh_int_gl_map, grh_bessel_index, grh_cm_type_2, grh_int_gl_2, grh_shape_2, grh_filling_2, grh_filling_g_fin]
uses_definitions: [grh_filling_g_fin, grh_g_res, grh_int_gl_map, grh_lat_stabilizer, grh_reduce_at_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.reduction"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "115-116"
  statement_hash: "4ce9a5e66442"
  proof_hash: "0f13802c769e"
---

## Statement

The reduction map sends an element of the stabilizer of the integral lattice to its tuple of reductions at the chosen places.

**Scope.** $`E`$ is a field with a [CM type](grh_cm_type_2.md), $`\mathfrak s`$ is a [shape](grh_shape_2.md), and $`S`$ is a [filling](grh_filling_2.md) of $`(E,\mathfrak s)`$. Write $`\widehat{\mathcal O}_E`$ for the finite integral adeles and $`I=I_{\mathrm{Bessel}}`$ for the [Bessel basis index set](grh_bessel_index.md) of $`\mathfrak s`$. Write $`G^{\mathrm{lat}}_f`$ for the [group of finite adelic unitary transformations in lattice coordinates](grh_filling_g_fin.md). The [integral general linear subgroup](grh_int_gl_2.md) $`\mathrm{GL}^{\mathrm{int}}_I(\widehat{\mathcal O}_E)`$ is the image of $`\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ in the ambient group $`\mathrm{GL}_I(\mathbb A_{E,f})`$.

Let $`\Lambda`$ be the [lattice stabilizer](grh_lat_stabilizer.md) in $`G^{\mathrm{lat}}_f`$.

```math
\Lambda=G^{\mathrm{lat}}_f\cap\mathrm{GL}^{\mathrm{int}}_I(\widehat{\mathcal O}_E).
```

For each $`i\in\{0,1\}`$, write $`\mathcal P^{S}(i)`$ for the finite set of places specified by the $`i`$th chosen-place field of the [filling record](grh_filling_2.md) $`S`$. The record requires each of these places to have residue-field order equal to the $`i`$th level prime. For each such $`w`$, write $`k_w`$ for the residue field of the local ring of integers at $`w`$. The [product of residue-field general linear groups](grh_g_res.md) is

```math
\mathsf G_S=\prod_{i=0}^{1}\ \prod_{w\in\mathcal P^{S}(i)}\mathrm{GL}_{I}(k_w).
```

**Definition.** The group homomorphism $`\mathrm{red}_S\colon\Lambda\to\mathsf G_S`$ has components

```math
\mathrm{red}_S(g)_{i,w}=(\mathrm{red}_w)_*\big(\iota(g)\big).
```

Here $`\iota\colon\Lambda\to\mathrm{GL}^{\mathrm{int}}_I(\widehat{\mathcal O}_E)`$ is the inclusion obtained by restricting the ambient inclusion of $`G^{\mathrm{lat}}_f`$ to $`\Lambda`$ and taking the integral general linear subgroup as codomain. The [reduction map](grh_reduce_at_2.md) $`\mathrm{red}_w\colon\widehat{\mathcal O}_E\to k_w`$ evaluates an adele at $`w`$ and then takes its residue. For a ring homomorphism $`f\colon\widehat{\mathcal O}_E\to k_w`$, the [induced group homomorphism](grh_int_gl_map.md) $`f_*\colon\mathrm{GL}^{\mathrm{int}}_I(\widehat{\mathcal O}_E)\to\mathrm{GL}_I(k_w)`$ applies $`f`$ entrywise. These component homomorphisms define the homomorphism into the displayed product.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L115-L116)

```lean
protected def reduction : S.latStabilizer →* S.GRes := .pi fun _ ↦
  .pi (reduceAt · |> intGL.map |>.comp (S.GFin.subtype.subgroupComap _))
```
