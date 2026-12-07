---
type: definition
title: "Infinite places of the field attached to admissible data"
status: draft
depends_on: [grh_data_e, grh_parameters_2, grh_data_2, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Φ"
  module: "New.Data.AdmissibleData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/AdmissibleData.lean"
  lines: "66-66"
  statement_hash: "498f6da5ab3e"
  proof_hash: "17f770be5f5f"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md) and let $`D`$ be an [admissible datum](grh_data_2.md) over $`P`$, with exponent $`s`$. Put $`K=\mathbb{Q}(i\sqrt{d})`$ and $`N_1=N_0\,3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md). The [field](grh_data_e.md) $`E=E_s`$ attached to $`D`$ is obtained from $`K`$ by adjoining a primitive $`N_1`$th root of unity.

We write $`\Phi`$ for the set of infinite places of $`E`$:

```math
\Phi=V_E^\infty.
```

An element of $`\Phi`$ is a class of field embeddings $`E\hookrightarrow\mathbb{C}`$ under complex conjugation. The group of infinite places is identified with $`\mathrm{Gal}(E/K)`$ by the [Galois isomorphism](grh_gal_of_place.md) and with $`(\mathbb{Z}/N_1\mathbb{Z})^\times`$ by the [cyclotomic isomorphism](grh_place_mul_equiv.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/AdmissibleData.lean#L66-L66)

```lean
/-- The set of infinite places of the field E of the data; it is a group, identified with
(ℤ/N₁)^× and with Gal(E/K). -/
protected abbrev Φ := InfinitePlace D.E
```
