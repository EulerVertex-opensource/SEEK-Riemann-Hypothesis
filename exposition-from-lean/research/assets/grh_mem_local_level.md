---
type: lemma
title: "Membership in the Local Level Subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_local_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_localLevel"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "187-187"
  statement_hash: "f569b248b99e"
  proof_hash: "7f2f0ad1e108"
---

## Statement

Let $`E`$ be a CM number field and $`n`$ a finite indexing set. Write $`\Sigma_f`$ for the set of finite places of $`E`$ and $`E_w`$ for the completion at $`w`$. Let $`S\subseteq\Sigma_f`$, and for each $`w\in\Sigma_f`$ let $`H_w`$ be a subgroup of $`\mathrm{GL}_n(E_w)`$, with matrices indexed by $`n`$; write $`H=(H_w)_{w\in\Sigma_f}`$. Let $`g\in G_f(E,n)`$, the group of invertible matrices over the finite adeles of $`E`$ satisfying $`g^*g=I`$, where $`*`$ denotes conjugate transpose for the adelic involution. Write $`g_w`$ for the image of $`g`$ under component evaluation at $`w`$. Then, for the [local level subgroup](../definitions/grh_local_level.md) $`K_S(H)`$,

```math
g\in K_S(H)
\quad\Longleftrightarrow\quad
\forall w\in S,\; g_w\in H_w.
```

## Proof

This is the definition of the local level subgroup $`K_S(H)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L187-L187)

```lean
lemma mem_localLevel {K g} : g ∈ localLevel n S K ↔ ∀ w ∈ S, g.atPlace w ∈ K w := .rfl
```
