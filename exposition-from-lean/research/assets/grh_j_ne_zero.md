---
type: lemma
title: "The distinguished element of Weil data is nonzero"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "WeilData.j_ne_zero"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "58-58"
  statement_hash: "64b4cb959ac4"
  proof_hash: "cfef52c0d84f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$. For any [Weil data](../definitions/grh_weil_data.md) on $`E`$ relative to these choices, its distinguished element $`j\in E`$ satisfies $`j\ne 0`$.

## Proof

The definition of Weil data requires $`\mathrm{Im}\Phi_w(j)>0`$ at every infinite place $`w`$, and a number field has at least one infinite place, so $`j\ne0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L58-L58)

```lean
@[grind .] lemma j_ne_zero : (j : E) ≠ 0 := by cases ‹_›; aesop
```
