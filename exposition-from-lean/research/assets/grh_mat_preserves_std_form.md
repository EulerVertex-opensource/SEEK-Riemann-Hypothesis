---
type: lemma
title: "The matrix of an adelic unitary element preserves the standard form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_form_2, grh_g_mat, grh_to_unitary]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.mat_preserves_stdForm"
  module: "Lib.Weil.MixedModel.ZeroTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/ZeroTerm.lean"
  lines: "32-32"
  statement_hash: "d61bd4c5e6b6"
  proof_hash: "6fb745918856"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`s\colon n\to\mathbb Z^\times`$ be a family of signs. Write $`J_{s,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the diagonal matrix over the adele ring $`\mathbb A_E`$ whose component at each infinite place is $`\mathrm{diag}(s)`$ and whose finite adelic component is the identity. For every $`g\in G(E,s)=G_\infty(E,s)\times G_f(E,n)`$, let $`M`$ be its associated $`n\times n`$ [adelic matrix](../definitions/grh_g_mat.md). Then

```math
M^{\mathrm H}J_{s,\mathbb A}M=J_{s,\mathbb A},
```

where $`\mathrm H`$ is conjugate transpose with respect to the involution on $`\mathbb A_E`$. Here $`G_\infty(E,s)`$ is the product over the infinite places of the complex unitary groups for $`\mathrm{diag}(s)`$, and $`G_f(E,n)`$ is the unitary group for the identity matrix over the finite adele ring of $`E`$.

## Proof

Under the identification of $`G(E,s)`$ with $`U(J_{s,\mathbb A})`$, the matrix $`M`$ is an element of $`U(J_{s,\mathbb A})`$, and the asserted equation is its defining condition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/ZeroTerm.lean#L32-L32)

```lean
lemma G.mat_preserves_stdForm : g.matᴴ * stdForm E s * g.mat = stdForm E s := g.toUnitary.2
```
