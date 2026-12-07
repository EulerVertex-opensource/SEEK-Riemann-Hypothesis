---
type: definition
title: "The adelic matrix underlying an element of the adelic unitary group"
status: draft
depends_on: [grh_to_unitary, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.mat"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "226-226"
  statement_hash: "ea7a28818917"
  proof_hash: "c15e30939a29"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, $`n`$ a finite index set, and $`s\colon n\to\{\pm1\}`$ a sign vector. Write $`\mathbb A_E=\bigl(\prod_{v\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$ for the adele ring of $`E`$, where $`v`$ runs over the infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the finite adele ring of $`E`$. Let $`G=G_\infty\times G_f`$, where $`G_\infty=\prod_v U(\mathrm{diag}(s))`$ is one complex unitary group for each infinite place $`v`$, and $`G_f=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$. Let $`G\xrightarrow{\sim}U(J_{s,\mathbb A})`$ be the [group isomorphism](grh_to_unitary.md) onto the unitary group over $`\mathbb A_E`$ of the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$, the diagonal matrix whose $`i`$th entry is $`s_i`$ at every infinite place and $`1`$ at the finite part. It sends $`(g_\infty,g_f)`$ to the element of $`\mathrm{GL}_n(\mathbb A_E)`$ whose entries are the pairs of the infinite-place entries and the finite-part entries.

For $`g\in G`$, we write $`g`$ also for the underlying adelic matrix, the $`n\times n`$ matrix over $`\mathbb A_E`$ obtained by taking the image of $`g`$ in $`U(J_{s,\mathbb A})\subseteq\mathrm{GL}_n(\mathbb A_E)`$, then its underlying invertible matrix, and then that matrix itself, forgetting the inverse. At an infinite place $`v`$ its entries are the $`(i,j)`$ entries of $`g_\infty(v)`$. Its finite component is the matrix $`g_f\in\mathrm{GL}_n(\mathbb A_{E,f})`$ viewed as a matrix.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L226-L226)

```lean
/-- The n×n matrix over the adeles of an element g of the adelic unitary group G. -/
@[local simp] def G.mat := g.toUnitary.1.1
```
