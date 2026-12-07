---
type: lemma
title: "The adelic image of the inverse Gram matrix is a left inverse"
status: draft
source:
  kind: note
depends_on: [grh_is_unit_j]
uses_definitions: [grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.map_J_inv_mul_map_J"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "39-40"
  statement_hash: "5061fa2763d7"
  proof_hash: "3716c6eec7e5"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, given by a chosen complex embedding inducing each infinite place of $`E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`V`$ consists of a matrix $`J=J_V`$ over $`E`$, a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and the identity $`x^*\iota_*(J)x=J_{s,\mathbb A}`$, where $`x^*`$ denotes conjugate transpose and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite adeles. Here $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, $`\iota\colon E\to\mathbb A_E`$ is the [diagonal ring map](../definitions/grh_to_adele_2.md) using the chosen embeddings at the infinite places and the canonical map to the finite adeles, and $`\iota_*`$ applies $`\iota`$ entrywise. Then, in the ring of $`n\times n`$ matrices over $`\mathbb A_E`$,

```math
\iota_*(J^{-1})\,\iota_*(J)=I_n.
```

## Proof

Taking determinants in $`x^*\iota_*(J)x=J_{s,\mathbb A}`$ shows that $`\iota(\det J)`$ is a unit, so $`\det J\ne0`$ and $`J`$ is invertible over $`E`$. Since $`\iota_*`$ is a ring homomorphism on matrices, $`\iota_*(J^{-1})\,\iota_*(J)=\iota_*(J^{-1}J)=I_n`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L39-L40)

```lean
lemma Space.map_J_inv_mul_map_J : V.J⁻¹.map toAdele * V.J.map toAdele = 1 :=
  GeneralLinearGroup.coe_map_inv_mul_map _ V.isUnit_J.unit
```
