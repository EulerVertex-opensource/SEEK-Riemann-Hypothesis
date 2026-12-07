---
type: definition
title: "Residue-field general linear data at the chosen places of a filling"
status: draft
depends_on: [grh_bessel_index, grh_cm_type_2, grh_shape_2, grh_filling_2, grh_split_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Filling.GRes"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "91-91"
  statement_hash: "6c1cec5921fc"
  proof_hash: "8d2202aef271"
uses_definitions: []
---

## Statement

**Description.** We write $`\mathsf G_S`$ for the group of families assigning to each chosen place of the filling $`S`$ an invertible matrix over the residue field at that place, with rows and columns indexed by the Bessel index set of the shape $`\mathfrak{s}`$.

**Definition.** Let $`E`$ be a field equipped with a [CM type](grh_cm_type_2.md), let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`I = I_{\mathrm{Bessel}}`$ for the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$, which is the [split index set](grh_split_index.md) $`\{0,\ldots,\varrho-1\}\sqcup I_{\mathrm{mid}}\sqcup\{0,\ldots,\varrho-1\}`$ built from the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}`$. For a finite place $`w`$, $`k_w`$ is the residue field of the local ring of integers $`\mathcal O_w`$. It is a field and an $`\mathcal{O}_E`$-algebra. Then

```math
\mathsf G_S \;:=\; \prod_{i\in\{0,1\}}\ \prod_{w \in \mathcal P_i} \mathrm{GL}_{I}\big(k_w\big).
```

The outer index $`i`$ labels the level prime $`g_i`$ of $`S`$. For each pair $`(i,w)`$ with $`w\in\mathcal P_i`$, the corresponding factor is $`\mathrm{GL}_I(k_w)`$. Here $`\mathrm{GL}_I(k)`$ is the group of units of the ring of $`I\times I`$ matrices over $`k`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L91-L91)

```lean
abbrev GRes := ∀ i (w : S.chosenPlaces i), GL 𝔰.BesselIndex (ResField w.1)
```
