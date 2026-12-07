---
type: lemma
title: "Tensor products of label idempotents are central idempotents"
status: draft
source:
  kind: note
depends_on: [grh_label_idem_orthogonal, grh_is_central_proj_pi_tensor_elem]
uses_definitions: [grh_is_central_proj, grh_tuple_idem, grh_label_idem]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isCentralProj_tupleIdem"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "112-113"
---

## Statement

Let $`\iota`$ and $`n`$ be finite index sets, let $`(k_w)_{w \in \iota}`$ be a family of finite fields, and let $`c = (c_w)_{w \in \iota}`$ be a tuple of polynomials $`c_w \in k_w[X]`$. Then the [tuple idempotent](../definitions/grh_tuple_idem.md) $`\bigotimes_{w \in \iota} e_{c_w}`$ is a [central idempotent](../definitions/grh_is_central_proj.md) in the complex group algebra $`\mathbb{C}[\prod_{w \in \iota} \mathrm{GL}_n(k_w)]`$.

## Proof

For each $`w \in \iota`$, the [label idempotent](../definitions/grh_label_idem.md) $`e_{c_w}`$ is idempotent by [orthogonality of label idempotents](../assets/grh_label_idem_orthogonal.md), and is central because its coefficients are class functions on $`\mathrm{GL}_n(k_w)`$. Applying [central idempotence of tensor products](../assets/grh_is_central_proj_pi_tensor_elem.md) gives that $`\bigotimes_{w \in \iota} e_{c_w}`$ is a central idempotent.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L112-L113)

```lean
lemma isCentralProj_tupleIdem : IsCentralProj (tupleIdem n c) :=
  .piTensorElem (⟨labelIdem_orthogonal.1 <| c ·, by aesop⟩)
```
