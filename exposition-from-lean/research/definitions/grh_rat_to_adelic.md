---
type: definition
title: "Diagonal homomorphism from the rational to the adelic unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_filling_2, grh_filling_g_2, grh_to_adele_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Filling.ratToAdelic"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "201-201"
---

## Statement

Let $`E`$ be a CM field and $`S`$ a [filling](../definitions/grh_filling_2.md) over $`E`$, with associated [unitary group functor](../definitions/grh_filling_g_2.md) $`G_S`$. The diagonal homomorphism is the group homomorphism
```math
G_S(E) \longrightarrow G_S(\mathbb A_E)
```
from the rational unitary group to the adelic unitary group induced entrywise by the [diagonal ring embedding](../definitions/grh_to_adele_2.md) $`E \to \mathbb A_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L201-L201)

```lean
def ratToAdelic : S.G E →* S.G (𝔸 E) := U.map toAdele (h := map_splitGram_ratMiddle ..)
```
