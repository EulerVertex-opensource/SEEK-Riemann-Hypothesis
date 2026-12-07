---
type: lemma
title: "Evaluation of the complex Weyl Gram form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_index, grh_gram_form, grh_weyl_gram_over, grh_is_std_tableau_set, grh_weyl_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "gramForm_apply"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "50-50"
  statement_hash: "7e6dd341d941"
  proof_hash: "d88f8d7b0afd"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Set $`I=I_{n,\kappa}=\prod_{\tau\in\Phi}\mathcal T^{\mathrm{std}}(n,|n|,\kappa(\tau))`$, the [Weyl index set](../definitions/grh_weyl_index.md), where each factor consists of the fillings in the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md). Let $`G=(G_{ij})_{i,j\in I}`$ be the integral [Weyl Gram matrix](../definitions/grh_weyl_gram.md) for the constant row family $`\tau\mapsto n`$ and the column data $`\kappa`$, with its entries cast to $`\mathbb C`$; this is $`G_{n,\kappa}`$ over $`\mathbb C`$ [↗](../definitions/grh_weyl_gram_over.md). For every pair of functions $`\xi,\eta\colon I\to\mathbb C`$, the [Gram form](../definitions/grh_gram_form.md) satisfies

```math
\langle\xi,\eta\rangle_{G_{n,\kappa}}=\sum_{i\in I}\overline{\xi(i)}\left(\sum_{j\in I}G_{ij}\eta(j)\right).
```

## Proof

By definition, $`\langle\xi,\eta\rangle_{G_{n,\kappa}}`$ is the dot product of the entrywise conjugate of $`\xi`$ with $`G_{n,\kappa}\eta`$, whose $`i`$th entry is $`\sum_{j\in I}G_{ij}\eta(j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L50-L50)

```lean
lemma gramForm_apply (ξ η : WeylIndex n κ → ℂ) : gramForm ξ η = star ξ ⬝ᵥ weylGramOver *ᵥ η := rfl
```
