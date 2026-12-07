---
type: definition
title: "Chosen embedding of a number field into the algebraic closure of the rationals"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Ω.fieldEmb"
  module: "Lib.ClassField.Places.ProfiniteGalois"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/ProfiniteGalois.lean"
  lines: "17-17"
  statement_hash: "5f9cb7f58f0c"
  proof_hash: "132069663b29"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$. For each number field $`K`$, we write $`\iota_K\colon K\to\Omega`$ for a unital ring homomorphism chosen, by the axiom of choice, from the nonempty set of unital ring homomorphisms $`K\to\Omega`$. The chosen map preserves $`0`$, $`1`$, addition, and multiplication. Its kernel is a proper ideal of the field $`K`$, so the kernel is zero and the map is an embedding. The definition specifies no further rule for selecting the homomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/ProfiniteGalois.lean#L17-L17)

```lean
/-- A chosen embedding of the number field K into Ω. -/
noncomputable def Ω.fieldEmb K [Field K] [NumberField K] : K →+* Ω := Classical.ofNonempty
```
