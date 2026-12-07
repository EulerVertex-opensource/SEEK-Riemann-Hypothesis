---
type: definition
title: "Rational-to-finite homomorphism of a filling: composite of the rational-to-adelic and adelic-to-finite maps"
status: draft
depends_on: [grh_adelic_to_fin, grh_filling_2, grh_cm_type_2, grh_shape_2, grh_a, grh_to_adele_2, grh_to_lat_basis]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.ratToFin"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "219-219"
  statement_hash: "d2f6991a58f3"
  proof_hash: "50cecc4751bd"
uses_definitions: []
---

## Statement

Plain description: for a [filling datum](grh_filling_2.md) $`S`$ of shape $`\mathfrak s`$ over $`E`$, we write $`\gamma\mapsto\gamma_f`$ for the group homomorphism from $`G_S(E)`$ to $`G^{\mathrm{lat}}_f`$ obtained by first applying the diagonal homomorphism into the adelic group and then the [finite-part map in the lattice basis](grh_adelic_to_fin.md).

Definition. Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md), $`\mathfrak s`$ a [shape](grh_shape_2.md), and $`S`$ a filling datum over $`E`$ of shape $`\mathfrak s`$. The constituent homomorphisms are

```math
G_S(E) \longrightarrow G_S(\mathbb A_E),\qquad \gamma\longmapsto\iota(\gamma),
```

```math
G_S(\mathbb A_E) \longrightarrow G^{\mathrm{lat}}_f,\qquad g\longmapsto g_f.
```

Then

```math
G_S(E) \longrightarrow G^{\mathrm{lat}}_f,\qquad \gamma\longmapsto\gamma_f := \bigl(\iota(\gamma)\bigr)_f,
```

that is, the map $`\gamma\mapsto\gamma_f`$ is the composite of the two maps above, for all $`\gamma\in G_S(E)`$. Both maps are monoid homomorphisms, and the composite is one because it is a composite of two such. Here $`\mathbb A_E`$ is the [ring](grh_a.md) $`\mathbb C^f\times\mathbb A_{E,f}`$ attached to $`E`$.

Here $`\iota(\gamma)`$ applies the [diagonal embedding](grh_to_adele_2.md) $`\iota\colon E\to\mathbb A_E`$ entrywise to $`\gamma`$. To obtain $`g_f`$, first apply the second projection $`\mathrm{pr}_2`$ onto the finite component entrywise, then apply the [change to lattice coordinates](grh_to_lat_basis.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L219-L219)

```lean
def ratToFin := S.adelicToFin.comp S.ratToAdelic
```
