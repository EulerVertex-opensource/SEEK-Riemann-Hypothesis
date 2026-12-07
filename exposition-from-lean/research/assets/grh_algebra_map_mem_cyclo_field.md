---
type: lemma
title: "The chosen embedding lands in the conductor fixed field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_e, grh_cyclo_conductor, grh_parameters_2, grh_data_2, grh_parameters_n1, grh_to_cyclo_field, grh_cyclo_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.algebraMap_mem_cycloField"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "20-21"
  statement_hash: "195eb5c5f0fa"
  proof_hash: "bda61137c7f6"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, and every $`x\in E`$, where $`E=E(P,s)`$ is the [CM field](../definitions/grh_data_e.md) of $`D`$ at the exponent $`s`$ of $`D`$, let $`\Omega=\overline{\mathbb Q}`$ and $`N=N_1(s)\,d`$, with $`N_1(s)`$ the [cyclotomic order](../definitions/grh_parameters_n1.md) and $`d`$ the prime of $`P`$. Equip $`\Omega`$ with the $`E`$-algebra structure obtained by composing the [chosen embedding](../definitions/grh_to_cyclo_field.md) $`E\hookrightarrow\mathbb Q(\zeta_{N})`$ with the inclusion of $`\mathbb Q(\zeta_N)`$ into $`\Omega`$. Then the structure map $`\iota_{\Omega/E}`$ satisfies
```math
\iota_{\Omega/E}(x)\in\mathbb Q(\zeta_N).
```
Here $`\mathbb Q(\zeta_N)`$ is the fixed field in $`\Omega`$ of $`\ker\bar\chi_N`$, the kernel of the mod-$`N`$ cyclotomic character $`\bar\chi_N`$ of $`\mathrm{Gal}(\Omega/\mathbb Q)`$.

## Proof

Write $`F=\mathbb Q(\zeta_N)`$. The algebra structure is induced by the composite of the chosen embedding $`E\hookrightarrow F`$ and the inclusion $`F\hookrightarrow\Omega`$. Consequently, the structure map sends $`x`$ to the element of $`\Omega`$ underlying the image of $`x`$ in $`F`$. That element lies in $`F`$, which proves $`\iota_{\Omega/E}(x)\in F`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L20-L21)

```lean
lemma Data.algebraMap_mem_cycloField x : algebraMap D.E Ω x ∈ cycloField D.cycloConductor :=
  Subtype.prop _
```
