---
type: lemma
title: "A splitting character is trivial on principal ideles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_adele_2, grh_a, grh_splitting_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "upsilon_toAdele"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "89-89"
  statement_hash: "d6bee1b4660c"
  proof_hash: "5823eed83977"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and let $`E`$ carry a [splitting character](../definitions/grh_splitting_char.md) $`\upsilon\colon \mathbb A_E^\times\to \mathrm U(1)`$. Write $`\iota\colon E\to\mathbb A_E`$ for the [diagonal ring map](../definitions/grh_to_adele_2.md) given by the chosen embeddings at the infinite places and the canonical map at the finite adeles. For every $`x\in E^\times`$, its image $`\iota(x)`$, a unit of $`\mathbb A_E`$ under the induced map on units, satisfies
```math
\upsilon(\iota(x))=1.
```

## Proof

A splitting character is in particular a unitary Hecke character, so it is trivial on every idele whose underlying adele lies in $`\iota(E)`$; the unit $`\iota(x)`$ is such an idele.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L89-L89)

```lean
lemma _root_.upsilon_toAdele : υ.1 (x.map (toAdele (E := E)) : (𝔸 E)ˣ) = 1 := υ.2 _ ⟨x, rfl⟩
```
