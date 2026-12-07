---
type: lemma
title: "Reindexing a space with the standard signed point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_stably_unram, grh_signed_space, grh_space_reindex, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.signedSpace_eq_reindex"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "78-79"
  statement_hash: "8939fe2f5517"
  proof_hash: "d0724b90e623"
---

## Statement

Let $`n`$ and $`m`$ be finite index sets, and let $`s:n\to\mathbb Z^\times`$ and $`t:m\to\mathbb Z^\times`$ be sign functions. Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding inducing each infinite place, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Assume that $`E`$ is [stably unramified](../definitions/grh_stably_unram.md), that is, $`E`$ contains a primitive $`5040`$th root of unity. Let $`e:n\to m`$ be a bijection with $`s\circ e^{-1}=t`$. If the adelic point $`x_V`$ equals the point of the [signed diagonal space](../definitions/grh_signed_space.md) $`I_s`$ in $`\mathrm{GL}_n(\mathbb A_E)`$, then

```math
I_t=e_*V
```

as Hermitian spaces with a chosen adelic point for $`E`$, $`m`$ and $`t`$, where $`e_*V`$ is the [reindexed space](../definitions/grh_space_reindex.md). Here such a space for an index set $`I`$ and signs $`u`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$, both indexed by $`I`$, with $`x^*J_{\mathbb A_E}x=J_{u,\mathbb A}`$. The matrix $`J_{\mathbb A_E}`$ is obtained by applying the adelic embedding to each entry, and the [standard form](../definitions/grh_std_form_2.md) $`J_{u,\mathbb A}`$ is diagonal with entries $`u(i)`$ at every infinite place and the identity matrix at the finite places. Reindexing relabels both rows and columns of $`J`$ and $`x`$ along $`e`$.

## Proof

A pointed Hermitian space is determined by its adelic point, since $`x^*J_{\mathbb A_E}x=J_{u,\mathbb A}`$ determines $`J_{\mathbb A_E}`$ and the adelic embedding is injective. The point of $`e_*V`$ is the point of $`I_s`$ with rows and columns relabelled along $`e`$, which is the diagonal matrix whose $`j`$-th entry is the one attached to the sign $`s(e^{-1}(j))=t(j)`$, that is, the point of $`I_t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L78-L79)

```lean
lemma signedSpace_eq_reindex [StablyUnram E] {e h} (hV : V.x = (signedSpace E s).x) :
  signedSpace _ t = V.reindex e h := h ▸ by ext : 2; simp_all [signedSpace, reindex]
```
