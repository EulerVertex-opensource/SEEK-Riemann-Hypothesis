---
type: lemma
title: "The maximal integral subgroup is contained in every local-level subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_local_level, grh_cm_type_2, grh_kf]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Kf_le_localLevel"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "66-66"
  statement_hash: "2535e8076441"
  proof_hash: "0aea36effbfb"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md). Let $`n`$ be a finite index set. Let $`G_f=G_f(E,n)`$ be the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the subgroup $`U(1)`$ of $`\mathrm{GL}_n(\mathbb A_{E,f})`$. For a finite place $`w`$ of $`E`$, let $`g\mapsto g_w`$, $`G_f\to\mathrm{GL}_n(E_w)`$, be the local component homomorphism. Let $`K_w=\mathrm{GL}_n(\mathcal O_w)`$ be the integral general linear subgroup at $`w`$. Let $`K_0\le G_f`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), consisting of the elements whose image in $`\mathrm{GL}_n(\mathbb A_{E,f})`$ lies in $`\mathrm{GL}_n(\hat{\mathcal O}_E)`$. For any set $`S`$ of finite places of $`E`$, let $`K_S\le G_f`$ be the [local level subgroup](../definitions/grh_local_level.md) with the default family $`K_w=\mathrm{GL}_n(\mathcal O_w)`$. Then $`K_S=\{g\in G_f : \forall w\in S,\ g_w\in \mathrm{GL}_n(\mathcal O_w)\}`$, and the claim is

```math
K_0 \le K_S ,
```

that is, as subgroups of $`G_f`$, for every $`g\in G_f`$,

```math
g\in K_0 \implies \forall w\in S,\ g_w\in \mathrm{GL}_n(\mathcal O_w).
```

The set $`S`$ is an arbitrary set of finite places and may be infinite or empty.

## Proof

An element of $`K_0`$ has image in $`\mathrm{GL}_n(\hat{\mathcal O}_E)`$, and membership there is tested place by place, so $`g_w\in\mathrm{GL}_n(\mathcal O_w)`$ at every finite place $`w`$, in particular at every $`w\in S`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L66-L66)

```lean
lemma Kf_le_localLevel {S} : Kf E n ≤ localLevel n S := fun _ h w _ ↦ mem_Kf_iff.1 h w
```
