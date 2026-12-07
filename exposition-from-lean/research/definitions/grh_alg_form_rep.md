---
type: definition
title: "Right translation on algebraic forms of weight $(\\kappa,e)$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_std_space_2, grh_weight_rep, grh_cm_type_2, grh_emb_fin, grh_alg_form]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "algFormRep"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "76-76"
---

## Statement

Let $`E`$ be a field with a [CM type](../definitions/grh_cm_type_2.md), $`n`$ a finite index type, and $`\Phi`$ the set of infinite places of $`E`$. Fix arbitrary functions $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ and $`e\colon\Phi\to\mathbb Z`$.

The representation $`\mathrm{algFormRep}`$ of the finite adelic unitary group $`U(I_n)(\mathbb{A}_{E,f})`$ is the right-translation action for the [finite adelic embedding](../definitions/grh_emb_fin.md) of the [standard definite Hermitian space](../definitions/grh_std_space_2.md) $`I_n`$ and its [weight representation](../definitions/grh_weight_rep.md). It acts on the complex space of [algebraic forms of weight](../definitions/grh_alg_form.md) $`(\kappa,e)`$. For every form $`\phi`$ in this space and all $`g,x\in U(I_n)(\mathbb{A}_{E,f})`$,
```math
\bigl(\mathrm{algFormRep}(g)\phi\bigr)(x)=\phi(xg).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L76-L76)

```lean
abbrev algFormRep := smoothFormRep (stdSpace E n).embFin (weightRep κ e _)
```
