---
type: lemma
title: "Injectivity of the adelic vector map at a point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_vec_at_point, grh_to_adele_2, grh_cm_type_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.vecAtPoint_injective"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "67-68"
  statement_hash: "607e4759b7b6"
  proof_hash: "22a409dba480"
---

## Statement

Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md): for each infinite place $`w`$ of $`E`$, fix a complex embedding $`\Phi_w`$ inducing $`w`$. Write $`\mathbb A_E=\bigl(\prod_{w\mid\infty}\mathbb C\bigr)\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal ring map](../definitions/grh_to_adele_2.md) given by the $`\Phi_w`$ at the infinite places and the canonical ring map at the finite places.

Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`x\in\mathrm{GL}_n(\mathbb A_E)`$, and $`x^{\mathrm H}\iota(J)x=J_{s,\mathbb A}`$, where $`\iota(J)`$ is formed entrywise and $`\mathrm H`$ denotes the adelic conjugate transpose. The [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity in the finite adelic component. Then the map of [adelic coordinates at the point](../definitions/grh_vec_at_point.md)
```math
E^n\longrightarrow\mathbb A_E^n,\qquad y\longmapsto x^{-1}(\iota(y_i))_{i\in n}
```
is injective.

## Proof

Multiplication by the invertible matrix $`x^{-1}`$ is injective on $`\mathbb A_E^n`$. The map $`\iota`$ is injective because it is a ring homomorphism from a field to the nonzero ring $`\mathbb A_E`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L67-L68)

```lean
lemma vecAtPoint_injective : (⇑V.vecAtPoint).Injective :=
  (MulAction.injective V.x⁻¹).comp (@toAdele E ..).injective.comp_left
```
