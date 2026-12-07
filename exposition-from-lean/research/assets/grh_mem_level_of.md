---
type: lemma
title: "Membership in the level subgroup attached to a family of finite places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_level_of_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "123-123"
  statement_hash: "5ec950bbe837"
  proof_hash: "554d3b191911"
---

## Statement

Let $`n`$ be a finite set of matrix indices, let $`\iota`$ be an arbitrary index set, and let $`E`$ be a CM number field. Let $`\mathbf w\colon\iota\to\Sigma_f`$ be a family of finite places of $`E`$, with $`k_{w_i}`$ the residue field of the ring of integers of the completion at $`w_i`$. Write $`G_f(E,n)`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the group of invertible matrices over the finite adeles of $`E`$ satisfying $`g^{*}g=1`$, where $`*`$ is conjugate transpose for the CM involution. Let $`K_0(E,n)`$ be its [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of matrices whose entries and inverse entries are integral at every finite place. Let $`\mathrm{red}_{\mathbf w}\colon K_0(E,n)\to\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$ be the simultaneous reduction, given by reduction at $`w_i`$ in each coordinate.

Let $`H`$ be a subgroup of $`\prod_{i\in\iota}\mathrm{GL}_n(k_{w_i})`$, and let $`K(\mathbf w,H)`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md), the image of $`\mathrm{red}_{\mathbf w}^{-1}(H)`$ under the inclusion $`K_0(E,n)\hookrightarrow G_f(E,n)`$. For every $`g\in G_f(E,n)`$, membership in $`K(\mathbf w,H)`$ is equivalent to $`g\in K_0(E,n)`$ and $`\mathrm{red}_{\mathbf w}(g)\in H`$, where $`\mathrm{red}_{\mathbf w}(g)`$ is evaluated on $`g`$ as an element of $`K_0(E,n)`$ using the membership witness.

## Proof

This unfolds the definition of $`K(\mathbf w,H)`$ as the image of $`\mathrm{red}_{\mathbf w}^{-1}(H)`$ under the inclusion $`K_0(E,n)\hookrightarrow G_f(E,n)`$: an element $`g`$ lies in it exactly when $`g\in K_0(E,n)`$ and the reduction of $`g`$, regarded as an element of $`K_0(E,n)`$, lies in $`H`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L123-L123)

```lean
lemma mem_levelOf {g} : g ∈ levelOf w H ↔ ∃ h, reduceFamily w ⟨g, h⟩ ∈ H := by simp [levelOf]
```
