---
type: definition
title: "Entrywise homomorphism between unitary groups induced by a star-preserving ring map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "U.map"
  module: "Lib.General.Groups.ValuationPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ValuationPair.lean"
  lines: "224-226"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings with involution, $`n`$ a finite index type, and $`f \colon R \to S`$ a ring homomorphism commuting with the involutions (that is, $`f(x^*) = f(x)^*`$ for all $`x \in R`$). Let $`J \in M_n(R)`$ and $`J' \in M_n(S)`$ be matrices such that applying $`f`$ entrywise carries $`J`$ to $`J'`$.

The group homomorphism

```math
U.\mathrm{map}(f) \colon U(J) \to U(J')
```

is obtained by restricting the entrywise homomorphism $`\mathrm{GL}_n(R) \to \mathrm{GL}_n(S)`$ induced by $`f`$ to the unitary subgroup $`U(J) = \{g \in \mathrm{GL}_n(R) \mid g^{\mathsf H} J g = J\}`$. Because $`f`$ commutes with the involutions and maps $`J`$ to $`J'`$, every $`g \in U(J)`$ satisfies $`f(g)^{\mathsf H} J' f(g) = f(g^{\mathsf H} J g) = f(J) = J'`$, so the image lands in $`U(J')`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ValuationPair.lean#L224-L226)

```lean
def map {J J'} (h : Matrix.map J f = J' := by simp) : U (n := n) J →* U J' := .codRestrict
  ((GeneralLinearGroup.map f).comp (U J).subtype) _ fun g ↦
  h ▸ by erw [mem_U, ← map_conjTranspose_mul_mul f hf, g.2]
```
