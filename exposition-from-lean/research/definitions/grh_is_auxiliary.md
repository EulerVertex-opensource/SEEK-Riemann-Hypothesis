---
type: definition
title: "Auxiliary finite sets of places"
status: draft
depends_on: [grh_unram_cm_field]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IsAuxiliary"
  module: "New.Selmer.Corepresentable"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/Corepresentable.lean"
  lines: "55-55"
  statement_hash: "ce51615c416e"
  proof_hash: "005bd0db9da4"
uses_definitions: []
---

## Statement

Let $`E'\hookrightarrow\Omega`$ be a [CM number field with an embedding](grh_unram_cm_field.md) into $`\Omega`$ containing a primitive $`5040`$th root of unity, and let $`S,I'\subseteq\Sigma_f`$ be finite sets of finite places of $`E'`$. We say that $`I'`$ is auxiliary for $`S`$ if each place in $`I'`$ has prime norm, lies outside $`S`$, and has its conjugate outside both $`I'`$ and $`S`$:
```math
I'\text{ is auxiliary for }S
\;\Longleftrightarrow\;
\forall v\in I',\quad
v\notin S\ \land\ q_v\text{ is prime}\ \land\ \overline v\notin I'\ \land\ \overline v\notin S.
```
Here $`q_v\in\mathbb N`$ denotes the absolute norm of $`v`$, and $`\overline v`$ denotes the conjugate place. Primality is primality in $`\mathbb N`$. The definition imposes no nonemptiness requirement; in particular, the empty set is auxiliary for every $`S`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/Corepresentable.lean#L55-L55)

```lean
@[grind] def IsAuxiliary := ∀ v ∈ I', v ∉ S ∧ v.q.Prime ∧ star v ∉ I' ∧ star v ∉ S
```
