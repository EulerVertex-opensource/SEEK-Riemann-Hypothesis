---
type: lemma
title: "Entrywise characterization of the image of a general linear group over a subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_intGL"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "147-149"
---

## Statement

Let $`R`$ be a commutative ring, $`O \subseteq R`$ a subring, $`n`$ a finite index type, and $`g \in \mathrm{GL}_n(R)`$. Then $`g`$ lies in the [integral general linear subgroup](../definitions/grh_int_gl_2.md) $`\mathrm{intGL}(n, O)`$ if and only if every entry of $`g`$ and every entry of $`g^{-1}`$ lies in $`O`$:
```math
g \in \mathrm{intGL}(n, O) \iff (\forall i, j,\; g_{ij} \in O) \wedge (\forall i, j,\; (g^{-1})_{ij} \in O).
```

## Proof

If $`g`$ is the image of some $`h \in \mathrm{GL}_n(O)`$ under the subring inclusion $`O \hookrightarrow R`$, then both $`g`$ and $`g^{-1}`$ (the image of $`h^{-1}`$) have all entries in $`O`$. Conversely, if all entries of $`g`$ and $`g^{-1}`$ lie in $`O`$, we may view them as matrices $`A, B \in M_n(O)`$; since $`O \hookrightarrow R`$ is injective and $`AB = I_n`$ in $`M_n(R)`$, we have $`AB = I_n`$ in $`M_n(O)`$, so $`A \in \mathrm{GL}_n(O)`$ maps to $`g`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L147-L149)

```lean
lemma mem_intGL {g} : g ∈ intGL n O ↔ (∀ i j, g i j ∈ O) ∧ ∀ i j, g⁻¹ i j ∈ O := ⟨(·.choose_spec
  ▸ by simp [← map_inv]), fun ⟨a, b⟩ ↦ ⟨.mkOfMulEqOne (⟨_, a · ·⟩) (⟨_, b · ·⟩)
  (map_injective O.subtype_injective (Matrix.map_mul.trans (g.3.trans (by simp)))), rfl⟩⟩
```
