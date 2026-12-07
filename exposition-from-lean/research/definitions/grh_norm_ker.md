---
type: definition
title: "Kernel of the finite idèle norm composed with a character"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normKer"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "75-75"
  statement_hash: "d0bb20fedd59"
  proof_hash: "956efef009a0"
---

## Statement

Let $`E`$ and $`E'`$ be number fields with a specified $`E`$-algebra structure on $`E'`$, and let $`\mu\colon (\mathbb A_{E,f})^\times\to\mathbb C^\times`$ be a multiplicative homomorphism. For $`F=E,E'`$, write $`\mathbb A_{F,f}`$ for the ring of finite adèles of $`F`$ and $`(\mathbb A_{F,f})^\times`$ for its group of units, the finite idèles of $`F`$. Let $`N_{E'/E}\colon (\mathbb A_{E',f})^\times\to(\mathbb A_{E,f})^\times`$ be the homomorphism on units induced by the algebra norm $`\mathbb A_{E',f}\to\mathbb A_{E,f}`$. We write $`\ker(\mu\circ N_{E'/E})`$ for the subgroup of $`(\mathbb A_{E',f})^\times`$ given by
```math
\ker(\mu\circ N_{E'/E})=\{x\in(\mathbb A_{E',f})^\times\mid \mu(N_{E'/E}(x))=1\}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L75-L75)

```lean
/-- The group of finite ideles of E' whose norm to E is killed by μ. -/
noncomputable abbrev normKer := (μ.comp (Units.map (adeleNorm E E'))).ker
```
