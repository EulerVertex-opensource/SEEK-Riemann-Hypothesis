---
type: definition
title: "Identity-or-conjugate-inverse of a Galois element"
status: draft
depends_on: [grh_conj_gal_2, grh_embedded_number_field, grh_cm_conj]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idOrConjInv"
  module: "Lib.ClassField.Places.Conjugation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/Conjugation.lean"
  lines: "21-21"
  statement_hash: "883dca844b68"
  proof_hash: "2c944ee6b06c"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a [fixed embedding](grh_embedded_number_field.md) into the algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`\mathsf c\in\mathrm{Gal}(\Omega/\mathbb Q)`$ be the [chosen complex conjugation](grh_cm_conj.md), and let $`g\mapsto g^{\mathsf c}=\mathsf c g\mathsf c`$ be the [group endomorphism](grh_conj_gal_2.md) of $`\mathrm{Gal}(\Omega/E)`$ given by conjugation by $`\mathsf c`$. For a Boolean $`b`$ and $`g\in\mathrm{Gal}(\Omega/E)`$, we write $`g^{[b]}\in\mathrm{Gal}(\Omega/E)`$ for $`g`$ if $`b`$ is true and for $`(g^{\mathsf c})^{-1}`$ if $`b`$ is false. That is, $`g^{[\mathrm{true}]}=g`$ and $`g^{[\mathrm{false}]}=(\mathsf c g\mathsf c)^{-1}=g^{-\mathsf c}=(g^{\mathsf c})^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/Conjugation.lean#L21-L21)

```lean
/-- The element g if b is true, and g^{−c} = (g^c)⁻¹ if b is false. -/
noncomputable def idOrConjInv := cond b g (conjGal g)⁻¹
```
