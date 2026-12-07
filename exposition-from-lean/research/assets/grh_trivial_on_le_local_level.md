---
type: lemma
title: "The subgroup trivial on a set of finite places lies in every local level on that set"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_local_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "trivialOn_le_localLevel"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "148-148"
  statement_hash: "e608a50d03a3"
  proof_hash: "48817d60e9b8"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice at each infinite place of a complex embedding inducing that place. Let $`n`$ be a finite index set, and let $`S`$ be any set of finite places of $`E`$. Write $`E_w`$ for the completion at a finite place $`w`$ and $`g_w`$ for the component of $`g`$ at $`w`$. For every family $`K=(K_w)_w`$ of subgroups $`K_w\leq \mathrm{GL}_n(E_w)`$ indexed by all finite places of $`E`$, one has $`G_f^{S}\subseteq K_S(K)`$, where $`G_f^{S}`$ is the subgroup trivial on $`S`$ and $`K_S(K)`$ is the [local level subgroup](../definitions/grh_local_level.md) for the family $`K`$:
```math
\{g\in G_f(E,n): g_w=1\text{ for every }w\in S\}
\subseteq
\{g\in G_f(E,n): g_w\in K_w\text{ for every }w\in S\}.
```
Here $`G_f(E,n)`$ is the group of invertible matrices indexed by $`n`$ over the finite adeles of $`E`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose for the adelic involution induced by CM conjugation.

## Proof

If $`g_w=1`$ for every $`w\in S`$, then $`g_w\in K_w`$ for every $`w\in S`$ because each $`K_w`$ is a subgroup.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L148-L148)

```lean
lemma trivialOn_le_localLevel {K} : trivialOn n S ≤ localLevel n S K := by aesop_cat
```
