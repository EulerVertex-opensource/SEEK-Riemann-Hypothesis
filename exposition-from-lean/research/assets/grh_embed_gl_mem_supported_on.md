---
type: lemma
title: "Support of the split-level general linear embedding"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_supported_on, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.embedGL_mem_supportedOn"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "374-375"
  statement_hash: "879da83b176f"
  proof_hash: "75ead6e83ffb"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`P`$ be a finite set of finite places of $`E`$ and let $`N\in\mathbb N`$. Assume that $`P`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$: for each $`w\in P`$, the conjugate place $`\bar w`$ lies outside $`P`$, the residue field at $`w`$ has cardinality $`N`$, and the image of $`N`$ in the completion $`E_w`$ has multiplicative valuation $`\mathrm{exp}(-1)`$, the value of a uniformizer. For every finite place $`w`$, assume also that the prime ideal corresponding to $`w`$ contains the image of $`N`$ in $`\mathcal O_E`$ if and only if $`w\in P`$ or $`\bar w\in P`$.

For every $`g\in\mathrm{GL}_n(\prod_{w\in P}E_w)`$, the element $`\iota_P(g)`$ given by the split-level homomorphism in the finite adelic unitary group $`G_f(E,n)=\{u\in\mathrm{GL}_n(\mathbb A_{E,f}):u^*u=I_n\}`$ belongs to the [subgroup](../definitions/grh_supported_on.md) $`G_{f,P}`$ of elements supported on $`P\cup\bar P`$. Here $`u^*`$ is the conjugate transpose. The split-level homomorphism is defined by $`\iota_P(g)=\prod_{w\in P}\mathrm{atSplit}_w(g_w)`$, where $`g_w`$ is the entrywise projection of $`g`$ to $`\mathrm{GL}_n(E_w)`$ and $`\mathrm{atSplit}_w`$ is the [split-place homomorphism](../definitions/grh_at_split.md). The factors commute because their supports $`\{w,\bar w\}`$ are pairwise disjoint. Equivalently, the local component of $`\iota_P(g)`$ at every finite place $`v`$ with $`v\notin P`$ and $`\bar v\notin P`$ is $`I_n`$.

## Proof

For each $`w\in P`$, let $`g_w`$ be the matrix obtained by applying the coordinate projection $`\prod_{u\in P}E_u\to E_w`$ to the entries of $`g`$. This projection is a unital ring homomorphism, so the entrywise image of $`g^{-1}`$ is an inverse of $`g_w`$. Thus $`(g_w)_{w\in P}`$ is a family of elements of $`\mathrm{GL}_n(E_w)`$. The first split-level condition gives $`\bar w\notin P`$ for every $`w\in P`$, so the split-place homomorphism $`\iota_S`$ with $`S=P`$ applies to this family. By the definition of $`\iota_P`$, its value on $`g`$ is exactly the image of $`(g_w)_{w\in P}`$ under that homomorphism.

Apply the support property of the split-place homomorphism with $`S=P`$, the disjointness condition just obtained, and the family $`(g_w)_{w\in P}`$. It gives $`\iota_P(g)\in G_{f,P}`$. By definition, this subgroup is the intersection of the kernels of the local component maps $`u\mapsto u_v`$ over the places $`v`$ satisfying $`v\notin P`$ and $`\bar v\notin P`$. Membership therefore gives the asserted identity component at each such place.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L374-L375)

```lean
lemma embedGL_mem_supportedOn : embedGL g ∈ supportedOn n P :=
  atSplits_mem_supportedOn star_notMem _
```
