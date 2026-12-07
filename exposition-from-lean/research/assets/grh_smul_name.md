---
type: lemma
title: "Compatibility of the naming map with complex scalar multiplication"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_name, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.smul_name"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "37-37"
  statement_hash: "99003a4c2030"
  proof_hash: "4eaac0efc0f4"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`S`$ be any set of finite places of $`E`$. Fix a Hermitian space with a chosen adelic point $`V`$ for $`(E,n,s)`$ and any function $`\Psi:\mathbb A_{E,f}^n\to\mathbb C`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Write $`\mathcal N_S`$ for the [naming map](../definitions/grh_name.md) of $`V`$ at $`S`$, whose values are continuous complex-linear endomorphisms of the model space $`\mathcal S(V)`$. For every $`c\in\mathbb C`$ and every $`f\in\mathcal S(V)`$,

```math
c\cdot\bigl(\mathcal N_S(\Psi)f\bigr)=\mathcal N_S(c\cdot\Psi)f,
```

where $`(c\cdot\Psi)(x)=c\Psi(x)`$.

## Proof

The naming map $`\mathcal N_S`$ is complex-linear, and scalar multiplication of operators is pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L37-L37)

```lean
lemma smul_name (c : ℂ) f : c • V.name S Ψ f = V.name S (c • Ψ) f := by simp
```
