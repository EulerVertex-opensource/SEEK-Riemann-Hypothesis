---
type: lemma
title: "The level subgroup attached to a family of finite places and a subgroup of residue-field reductions is contained in $K_0$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_level_of_2, grh_kf]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "levelOf_le_Kf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "121-121"
  statement_hash: "d339b7c24242"
  proof_hash: "14e4ec484214"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`\iota`$ be any index set, let $`\mathbf w=(w_i)_{i\in\iota}`$ be a family in the set of finite places $`\Sigma_f`$ of $`E`$, and let

```math
H\le\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i}),
```

where $`k_{w_i}`$ is the residue field at $`w_i`$. Write $`G_f=G_f(E,n)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) and $`K_0=K_0(E,n)\le G_f`$ for the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), that is, $`\mathrm{GL}_n(\widehat{\mathcal O}_E)\cap G_f`$ viewed inside $`G_f`$: the elements of $`G_f`$ lying in $`\mathrm{GL}_n(\widehat{\mathcal O}_E)`$. Let $`\mathrm{red}_{\mathbf w}:K_0\to\prod_i\mathrm{GL}_n(k_{w_i})`$ be the simultaneous reduction. By definition, the [congruence level](../definitions/grh_level_of_2.md) is

```math
K(\mathbf w,H)=\iota_{K_0}\big(\mathrm{red}_{\mathbf w}^{-1}(H)\big)\le G_f,
```

where $`\iota_{K_0}:K_0\hookrightarrow G_f`$ is the inclusion. Then, as subgroups of $`G_f`$,

```math
K(\mathbf w,H)\le K_0.
```

Equivalently, if $`g\in G_f`$ equals $`\iota_{K_0}(k)`$ for some $`k\in K_0`$ with $`\mathrm{red}_{\mathbf w}(k)\in H`$, then $`g\in K_0`$.

## Proof

By definition $`K(\mathbf w,H)`$ is the image under the inclusion $`\iota_{K_0}`$ of a subgroup of $`K_0`$, so it lies in $`K_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L121-L121)

```lean
lemma levelOf_le_Kf : levelOf w H ≤ Kf .. := map_subtype_le _
```
