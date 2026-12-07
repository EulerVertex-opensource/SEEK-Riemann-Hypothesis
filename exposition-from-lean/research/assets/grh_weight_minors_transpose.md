---
type: lemma
title: "Invariance of the weighted minor product under transposition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weight_minors]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightMinors_transpose"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "23-23"
  statement_hash: "4f4a4b158574"
  proof_hash: "e490fd8fe4a5"
---

## Statement

Let $`I`$ be a finite index set, $`w\colon I\to\mathbb Z`$ an integer weight function, and $`X\in\mathbb C^{I\times I}`$ any square complex matrix. Then

```math
m_w(X^{\mathsf T})=m_w(X).
```

## Proof

Each principal minor is unchanged by transposition, since $`X^{\mathsf T}[S,S]=(X[S,S])^{\mathsf T}`$ and $`\det Y^{\mathsf T}=\det Y`$. In particular $`\det X^{\mathsf T}=\det X`$. So every factor of $`m_w(X^{\mathsf T})`$ equals the corresponding factor of $`m_w(X)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L23-L23)

```lean
lemma weightMinors_transpose : weightMinors w xᵀ = weightMinors w x := by simp [weightMinors]
```
