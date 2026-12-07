---
type: lemma
title: "Idempotent criterion for triviality at a set of finite places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gf_at_place, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idem_smul_eq_iff_mem_trivialOn"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "144-146"
  statement_hash: "832a87d87707"
  proof_hash: "c01c2ccb91e2"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice at each infinite place of a complex embedding inducing that place. Let $`n`$ be a finite index set, let $`S`$ be any subset of the finite places of $`E`$, and let $`g\in G_f(E,n)`$. Here $`G_f(E,n)`$ is the group of invertible $`n\times n`$ matrices over the finite adele ring $`\mathbb A_{E,f}`$ satisfying $`g^*g=I_n`$, where $`*`$ is conjugate transpose for the adelic involution induced by CM conjugation.

Let $`e_S\in\mathbb A_{E,f}`$ be the idempotent with component $`1`$ at each $`w\in S`$ and $`0`$ at every other finite place. Write $`M_g`$ for the underlying matrix of $`g`$, and let $`G_f^{S}`$ be the subgroup of $`G_f(E,n)`$ whose image under the component map $`G_f(E,n)\to\mathrm{GL}_n(E_w)`$, $`h\mapsto h_w`$, is the identity for every $`w\in S`$, where $`E_w`$ is the completion at $`w`$. Then, with scalar multiplication on matrices taken entrywise,

```math
e_S\cdot M_g=e_S\cdot I_n\quad\Longleftrightarrow\quad g\in G_f^{S}.
```

## Proof

Equality of finite adeles is checked componentwise. At $`w\notin S`$ both sides have component $`0`$, while at $`w\in S`$ the components are the matrices $`g_w`$ and $`I_n`$; so the equality holds exactly when $`g_w=I_n`$ for every $`w\in S`$, that is, $`g\in G_f^{S}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L144-L146)

```lean
lemma idem_smul_eq_iff_mem_trivialOn : idem S • g.1.1 = idem S • 1 ↔
  g ∈ trivialOn n S := by simp +contextual [Units.ext_iff,
  atPlace, ← Matrix.ext_iff, DFunLike.ext_iff, idem_apply, apply_ite, ite_prop_iff_and]; grind
```
