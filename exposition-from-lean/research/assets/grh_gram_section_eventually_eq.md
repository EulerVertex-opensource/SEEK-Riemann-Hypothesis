---
type: lemma
title: "Local agreement of the Gram section with the section matrix"
status: draft
source:
  kind: note
depends_on: [grh_is_open_open_cell, grh_coe_gram_section]
uses_definitions: [grh_gram_section, grh_section_matrix, grh_shape_open_cell, grh_inv_corner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramSection_eventuallyEq"
  module: "New.RealPlace.GramSection"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSection.lean"
  lines: "57-58"
  statement_hash: "b17462cbd6c2"
  proof_hash: "709fe887e570"
---

## Statement

Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`M=M_{\varrho+1}(\mathbb C)`$ and let $`\mathbb D_{\mathfrak s}\subseteq M`$ be the [open cell](../definitions/grh_shape_open_cell.md), consisting of the invertible matrices $`X`$ for which the last diagonal entry of $`X^{-1}`$ has modulus less than $`1`$. For every $`Z\in\mathbb D_{\mathfrak s}`$, there is an open neighborhood $`V`$ of $`Z`$ in $`M`$ such that for every $`X\in V`$, the underlying matrix of the [Gram section](../definitions/grh_gram_section.md) $`\gamma_X\in G_1`$ equals the [section matrix](../definitions/grh_section_matrix.md) $`\gamma_{X,W,s}`$. Here $`G_1`$ is the unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes, the identity on the summand indexed by $`\kappa`$, and $`-1`$ on the line spanned by $`z`$. The section matrix is taken with the default arguments $`W=X^*`$ and $`s=\sqrt{1-\xi(X)\xi(W)}`$, with the complex square root and with $`\xi`$ denoting the [last diagonal entry of the matrix inverse](../definitions/grh_inv_corner.md).

## Proof

Fix $`Z\in\mathbb D_{\mathfrak s}`$. By the [openness of the open cell](grh_is_open_open_cell.md), $`\mathbb D_{\mathfrak s}`$ is open in $`M`$, so it is a neighborhood of $`Z`$. For each $`X\in\mathbb D_{\mathfrak s}`$, the [description of the underlying matrix of the Gram section on the open cell](grh_coe_gram_section.md) identifies the underlying matrix of $`\gamma_X`$ with $`\gamma_{X,W,s}`$. Thus $`V=\mathbb D_{\mathfrak s}`$ is an open neighborhood satisfying the required pointwise equality. Equivalently, the set where the equality holds contains $`\mathbb D_{\mathfrak s}`$ and is therefore a neighborhood of $`Z`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSection.lean#L57-L58)

```lean
lemma gramSection_eventuallyEq : (gramSection ·|>.1.1) =ᶠ[nhds Z] sectionMatrix :=
  .mono (isOpen_openCell.mem_nhds h) (@coe_gramSection _)
```
