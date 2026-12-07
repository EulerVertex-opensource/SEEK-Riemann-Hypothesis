---
type: lemma
title: "The finite adelic matrix of the Hom-action homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "G.onHom_snd"
  module: "Lib.Weil.DualPair.PairSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSplitting.lean"
  lines: "112-112"
  statement_hash: "b1273409fa2c"
  proof_hash: "14a034d57a6d"
---

## Statement

Let $`E`$ be a CM number field, let $`n_1`$ and $`n'`$ be finite index sets, and let $`s_1:n_1\to\mathbb Z^\times`$ and $`s':n'\to\mathbb Z^\times`$ be sign functions. Write $`G(E,s)`$ for the product of the complex unitary groups of $`\mathrm{diag}(s)`$ at the infinite places of $`E`$ and the unitary group of the identity form over the finite adele ring $`\mathbb A_{E,f}`$. For each $`p=(g,h)\in G(E,s_1)\times G(E,s')`$, let $`g_f`$ and $`h_f`$ denote the underlying matrices of the finite adelic components of $`g`$ and $`h`$. The underlying matrix of the finite adelic component of $`\rho_{\mathrm{Hom}}(p)`$, for the action on the Hom space $`\rho_{\mathrm{Hom}}`$, is

```math
h_f\otimes(g_f^{-1})^{\mathsf T}.
```

This is an equality of matrices over $`\mathbb A_{E,f}`$ with rows and columns indexed by $`n'\times n_1`$. Here $`\otimes`$ is the matrix Kronecker product and $`\mathsf T`$ is ordinary transpose. The homomorphism $`\rho_{\mathrm{Hom}}\colon G(E,s_1)\times G(E,s')\to G(E,s'\otimes s_1)`$, where the [product sign vector](../definitions/grh_hom_signs.md) is $`(s'\otimes s_1)(i,j)=s'(i)s_1(j)`$, sends $`p=(g,h)`$ to the element acting by $`X\mapsto hXg^{-1}`$ on matrices with rows indexed by $`n'`$ and columns indexed by $`n_1`$, using the underlying adelic matrices of $`g`$ and $`h`$.

## Proof

By definition, the underlying adelic matrix of $`\rho_{\mathrm{Hom}}(p)`$ is $`B\otimes(A^{-1})^{\mathsf T}`$, where $`A`$ and $`B`$ are the adelic matrices of $`g`$ and $`h`$, and its finite component is obtained by applying the projection $`\mathbb A_E\to\mathbb A_{E,f}`$ entrywise. Since this projection is a ring homomorphism, it sends $`A^{-1}`$ to $`g_f^{-1}`$ and commutes with transposes and Kronecker products, whose entries are products of entries.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSplitting.lean#L112-L112)

```lean
lemma G.onHom_snd : (onHom p).2.1.1 = p.2.2 ⊗ₖ p.1.2⁻¹.1.1ᵀ := rfl
```
