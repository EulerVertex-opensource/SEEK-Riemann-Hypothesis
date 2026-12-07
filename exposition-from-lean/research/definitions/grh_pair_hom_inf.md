---
type: definition
title: "Block-diagonal homomorphism for the archimedean unitary pair"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_inf_2, grh_hom_signs]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "pairHomInf"
  module: "Lib.Weil.DualPair.PairReal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairReal.lean"
  lines: "30-31"
---

## Statement

Let $`E`$ be a number field, let $`n, n'`$ be finite index sets, and let $`s : n \to \mathbb{Z}^\times`$ and $`s' : n' \to \mathbb{Z}^\times`$ be sign tuples. Write $`G_\infty`$ [↗](../definitions/grh_g_inf_2.md) for the archimedean unitary group. The group homomorphism $`\mathrm{pairHomInf}`$ sends $`(x, y) \in G_\infty(E, s) \times G_\infty(E, s')`$ to the block-diagonal matrix with one block per infinite place of $`E`$. At each infinite place $`w`$ of $`E`$, the block is the matrix of the action $`z \mapsto y_w z x_w^{-1}`$ on complex matrices with rows indexed by $`n'`$ and columns indexed by $`n`$. The assembled matrix preserves the diagonal Hermitian form with entry $`s'(i)s(j)`$ at $`(w,i,j)`$, given by the product signs $`\mathrm{homSigns}(s, s')`$ [↗](../definitions/grh_hom_signs.md) repeated at each infinite place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairReal.lean#L30-L31)

```lean
def pairHomInf := blockU.comp (.pi fun w ↦ (pairHom ..).comp ((Pi.evalMonoidHom _ w).prodMap
  (Pi.evalMonoidHom _ w)) : GInf .. × GInf .. →* GInf E (homSigns s s'))
```
