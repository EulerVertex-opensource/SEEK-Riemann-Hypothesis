---
type: definition
title: "Number field with a chosen embedding into a fixed algebraic closure of the rationals"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "EmbeddedNumberField"
  module: "Lib.ClassField.Places.DecompositionLocal"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/DecompositionLocal.lean"
  lines: "13-13"
  statement_hash: "6be0d2ff8541"
  proof_hash: "6be0d2ff8541"
---

## Statement

Let $`K`$ be a field, and fix $`\Omega=\overline{\mathbb{Q}}`$, the fixed algebraic closure of $`\mathbb Q`$. An embedded number field structure on $`K`$ consists of two components: the requirement that $`K`$ is a number field, and a $`K`$-algebra structure on $`\Omega`$. The structure map $`K\to\Omega`$ of this algebra is the chosen embedding. We then call $`K`$ an embedded number field.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/DecompositionLocal.lean#L13-L13)

```lean
/-- A number field K together with a chosen embedding into the fixed algebraic closure `Ω`
of ℚ, given as an algebra structure. -/
class EmbeddedNumberField K [Field K] extends NumberField K, Algebra K Ω
```
