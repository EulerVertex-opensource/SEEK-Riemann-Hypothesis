---
type: lemma
title: "Invertibility of the Gram matrix over the CM field"
status: draft
source:
  kind: note
depends_on: [grh_map_j]
uses_definitions: [grh_to_adele_2, grh_space_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.isUnit_J"
  module: "Lib.Adelic.Unitary.SpaceGram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceGram.lean"
  lines: "37-37"
  statement_hash: "13baaceb00b4"
  proof_hash: "006a126ac48c"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$ of $`E`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adelic ring, with $`\mathbb A_{E,f}`$ the finite adele ring. Let $`\iota\colon E\to\mathbb A_E`$ be the [diagonal map](../definitions/grh_to_adele_2.md) given by the $`\Phi_w`$ at the infinite places and the canonical map at the finite places.

Let $`V=(J,X)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) over $`E`$ with index set $`n`$ and signs $`s`$. Thus $`J`$ is an $`n\times n`$ matrix over $`E`$, $`X\in\mathrm{GL}_n(\mathbb A_E)`$, and

```math
X^*\iota(J)X=J_{s,\mathbb A},
```

where $`\iota(J)`$ is obtained by applying $`\iota`$ entrywise, $`X^*`$ is conjugate transpose for the adelic involution, and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is diagonal with entry $`((s(i))_{w\mid\infty},1)`$ at index $`i`$. Then $`J`$ is a unit in the ring of $`n\times n`$ matrices over $`E`$.

## Proof

Taking determinants in $`X^*\iota(J)X=J_{s,\mathbb A}`$ shows that $`\iota(\det J)`$ is a unit of $`\mathbb A_E`$, since the other factors are units. Hence $`\det J\ne0`$, and $`J`$ is invertible over the field $`E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceGram.lean#L37-L37)

```lean
/-- The matrix J over E of a space (J, x) is invertible. -/
@[simp] lemma Space.isUnit_J : IsUnit V.J := isUnit_of_mapMatrix toAdele (by simp [map_J])
```
