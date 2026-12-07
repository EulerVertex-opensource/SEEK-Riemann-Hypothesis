---
type: lemma
title: "Conjugate symmetry of the Weyl Gram form"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def]
uses_definitions: [grh_gram_form, grh_weyl_index]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "conj_gramForm"
  module: "Lib.GLn.SchurModule.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurOrthogonality.lean"
  lines: "49-50"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite index types and $`\kappa : \Phi \to \mathbb{N} \to \mathbb{N}`$. For all vectors $`\xi, \eta : \mathrm{WeylIndex}(n, \kappa) \to \mathbb{C}`$ on the [Weyl index set](../definitions/grh_weyl_index.md), the [Weyl Gram form](../definitions/grh_gram_form.md) satisfies
```math
\overline{\mathrm{gramForm}(\xi, \eta)} = \mathrm{gramForm}(\eta, \xi).
```

## Proof

By [positive definiteness of the Weyl Gram matrix](grh_weyl_gram_pos_def.md), the integer Weyl Gram matrix is Hermitian over $`\mathbb{C}`$. Therefore the associated sesquilinear form $`(\xi, \eta) \mapsto \xi^* G \eta`$ is conjugate-symmetric.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurOrthogonality.lean#L49-L50)

```lean
lemma conj_gramForm (ξ η : WeylIndex n κ → ℂ) : conj (gramForm ξ η) = gramForm η ξ :=
  star_form weylGram_posDef.1 ..
```
