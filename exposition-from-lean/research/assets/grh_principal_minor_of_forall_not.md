---
type: lemma
title: "Principal minor over an empty selected index set equals 1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_principal_minor]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "principalMinor_of_forall_not"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "147-147"
---

## Statement

Let $`n`$ be a finite index set, let $`x \in M_n(\mathbb{C})`$, and let $`p : n \to \mathrm{Prop}`$ be a decidable predicate such that $`\neg p(i)`$ for all $`i \in n`$. Then the [principal minor](../definitions/grh_principal_minor.md) satisfies $`\mathrm{principalMinor}(x, p) = 1`$.

## Proof

When $`p(i)`$ fails for every $`i \in n`$, the selected index subtype $`\{i \in n \mid p(i)\}`$ is empty, so the principal submatrix is $`0 \times 0`$ and its determinant is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L147-L147)

```lean
lemma principalMinor_of_forall_not (h : ∀ i, ¬p i) : principalMinor x p = 1 := by aesop
```
