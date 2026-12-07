---
type: definition
title: "Diagonal matrices with unit-circle entries in the unitary group of a diagonal sign form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_u_sign, grh_sign_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "diagTorus"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "187-188"
---

## Statement

Let $`n`$ be a finite index type and $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment. Given a tuple $`t : n \to S^1`$ of complex numbers of modulus $`1`$, $`\mathrm{diagTorus}(\varepsilon, t)`$ is the diagonal matrix $`\mathrm{diag}(t_i)_{i \in n}`$ viewed as an element of the [unitary group](../definitions/grh_u_sign.md) $`U(\mathrm{diag}(\varepsilon))`$ preserving the [diagonal sign matrix](../definitions/grh_sign_matrix.md) $`\mathrm{signMatrix}(\varepsilon)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L187-L188)

```lean
def diagTorus (t : n → Circle) : USign ε := ⟨IsUnit.unit (a := diagonal (t ·))
  (by simp [Pi.isUnit_iff]), by simp [U, signMatrix, field, ← Circle.coe_inv_eq_conj]⟩
```
