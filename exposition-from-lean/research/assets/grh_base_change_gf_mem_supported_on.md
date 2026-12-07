---
type: lemma
title: "Support of finite adelic unitary elements under base change"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_supported_on, grh_places_above]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "baseChangeGf_mem_supportedOn"
  module: "Lib.GaloisRep.BaseChange.BaseChangePlaces"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/BaseChange/BaseChangePlaces.lean"
  lines: "141-142"
  statement_hash: "78109782bf7f"
  proof_hash: "ff5a97a1b008"
---

## Statement

Let $`E`$ and $`E'`$ be CM number fields, each equipped with a choice of complex embedding inducing each of its infinite places. Equip $`E'`$ with an $`E`$-algebra structure with structure map $`f:E\to E'`$, and let $`n`$ be a finite index set. For $`F=E,E'`$, let $`G_f(F,n)`$ be the group of invertible $`n\times n`$ matrices over the finite adele ring of $`F`$ satisfying $`g^*g=I`$, where $`g^*`$ is the conjugate transpose. Write $`g_v\in\mathrm{GL}_n(F_v)`$ for the component at a finite place $`v`$, and write $`\bar v`$ for its complex conjugate. For any set $`A`$ of finite places of $`F`$, write $`G_{f,A}`$ for the [subgroup of elements supported](../definitions/grh_supported_on.md) on $`A`$: $`g\in G_{f,A}`$ if $`g_v=I`$ whenever both $`v`$ and $`\bar v`$ lie outside $`A`$.

Let $`S`$ be any set of finite places of $`E`$ and let $`g\in G_f(E,n)`$. Put

```math
T=\{u\text{ a finite place of }E' : u|_E\in S\text{ or }\overline{u|_E}\in S\},
```

where $`u|_E`$ is the finite place obtained by contracting the prime ideal corresponding to $`u`$; thus $`T=(S\cup\overline S)_{E'}`$ is the set of [finite places above](../definitions/grh_places_above.md) $`S`$ and its complex conjugates. If $`g\in G_{f,S}`$, then its base change $`B(g)\in G_f(E',n)`$, obtained by applying the induced map of finite adele rings to each matrix entry, lies in $`G_{f,T}`$.

## Proof

Let $`u`$ be a finite place of $`E'`$ with $`u\notin T`$ and set $`w=u|_E`$. Then $`w\notin S`$ and $`\bar w\notin S`$, so $`g_w=I`$ because $`g\in G_{f,S}`$. The component of $`B(g)`$ at $`u`$ is $`g_w`$ with the map of completions applied entrywise, hence equals $`I`$, and in particular $`B(g)\in G_{f,T}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/BaseChange/BaseChangePlaces.lean#L141-L142)

```lean
lemma baseChangeGf_mem_supportedOn : g ∈ supportedOn n S → baseChangeGf g ∈ supportedOn n
  (placesAbove E' S) := by simp_all [atPlace_baseChangeGf, placesAbove]
```
