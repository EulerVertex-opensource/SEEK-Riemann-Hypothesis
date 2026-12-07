---
type: definition
title: "The auxiliary pair at the trivial twist"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index, grh_aux_pair, grh_tame_char_one]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.untwistedAuxPair"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "94-94"
---

## Statement

For an [admissible datum](../definitions/grh_data_2.md) $`D`$ with lift count $`m`$ over a [parameter record](../definitions/grh_parameters_2.md) $`P`$ and a [lift index](../definitions/grh_lift_index.md) $`j`$ ($`1\le j\le m`$), the untwisted auxiliary pair $`O_{1,j}`$ is the [auxiliary pair](../definitions/grh_aux_pair.md) $`O_{\vartheta,j}`$ at the [trivial tame character](../definitions/grh_tame_char_one.md) $`\vartheta=\mathbf 1`$. Use the natural-number value of $`j`$. The trivial character has place set $`Q=\varnothing`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L94-L94)

```lean
abbrev untwistedAuxPair := D.auxPair .one j
```
