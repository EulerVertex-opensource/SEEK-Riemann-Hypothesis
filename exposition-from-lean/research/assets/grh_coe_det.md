---
type: lemma
title: "The underlying adele of the adelic unitary determinant"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.coe_det"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "114-114"
  statement_hash: "57f025e0e502"
  proof_hash: "31ab93418b2d"
---

## Statement

Let $`E`$ be a CM number field, let $`I`$ be a finite index set, and let $`s\colon I\to\mathbb Z^\times=\{\pm1\}`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$ for the adele ring, where $`V_E^\infty`$ is the set of infinite places and $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`G(E,s)`$ be the product of the complex unitary groups for $`\mathrm{diag}(s)`$ at the infinite places and the unitary group for the identity form over $`\mathbb A_{E,f}`$. For every $`g\in G(E,s)`$, write $`(g_{ij})_{i,j\in I}`$ for the entries of its [underlying adelic matrix](../definitions/grh_g_mat.md) over $`\mathbb A_E`$, and let $`\iota\colon\{a\in\mathbb A_E:a\bar a=1\}\hookrightarrow\mathbb A_E`$ be the inclusion. Then

```math
\iota\bigl(\det g\bigr)=\det\bigl((g_{ij})_{i,j\in I}\bigr),
```

where on the left $`\det`$ is the determinant homomorphism of $`G(E,s)`$ and on the right it is the ordinary determinant over $`\mathbb A_E`$.

## Proof

This holds by definition: the determinant homomorphism of $`G(E,s)`$ sends $`g`$ to the ordinary determinant of its [underlying adelic matrix](../definitions/grh_g_mat.md), regarded as an element of the norm-one subgroup, and $`\iota`$ only forgets membership in that subgroup.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L114-L114)

```lean
@[simp] lemma G.coe_det : g.det.1 = g.mat.det := rfl
```
