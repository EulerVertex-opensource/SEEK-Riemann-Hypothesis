---
type: definition
title: "Chosen short invertible matrix $`\\mathrm{sr}_D(i)`$ attached to a line choice"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_flat_index, grh_std_classes, grh_principal_level, grh_pi_g_bar, grh_cyclo_conductor, grh_data_e, grh_reduced_half_gap]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.shortRows"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "60-61"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$ with tower exponent $`s`$ and lift count $`m`$. Write $`E=E(P,s)`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$ and $`N=N_1(P,s)\cdot d`$ for its [cyclotomic conductor](../definitions/grh_cyclo_conductor.md).

A line choice is a pair $`i=(c,\alpha)`$, where $`c`$ belongs to the [set of double cosets](../definitions/grh_std_classes.md) of $`U(I_{6m+1})`$ at the [principal level](../definitions/grh_principal_level.md) $`(\overline{\pi_G})^2`$, with $`\overline{\pi_G}`$ the [conjugate level element](../definitions/grh_pi_g_bar.md). The second component is a function

```math
\alpha\colon \Phi \to \mathrm{Fin}(H) \to \mathrm{Fin}(2m) \to F,
```

where $`\Phi`$ is the [set of infinite places](../definitions/grh_data_phi.md) of $`E`$, $`H`$ is the [reduced half-gap](../definitions/grh_reduced_half_gap.md), and $`F=\mathrm{Fin}(6m+1)`$ is the [flat index set](../definitions/grh_flat_index.md) of $`I_{6m+1}`$.

Let $`g`$ be the chosen representative of $`c`$. Apply the [existence of a short basis on a standard space](../assets/grh_exists_short_basis_std_space.md) to $`g`$, using that the image of $`N`$ [belongs to the different](../assets/grh_cyclo_conductor_mem_different.md) of $`E/\mathbb Q`$. Then $`\mathrm{sr}_D(i)`$ is the transpose of the underlying matrix of the chosen invertible witness over $`E`$. Its rows lie in the lattice for $`g`$, and the absolute value of each entry under every complex embedding is at most $`6N\bigl(f(6m+1)\bigr)^2`$, where $`f`$ is the number of infinite places of $`E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L60-L61)

```lean
def shortRows (i : D.LineChoice) :=
  (Space.exists_short_basis_stdSpace P.cycloConductor_mem_different i.1.out).choose.1ᵀ
```
