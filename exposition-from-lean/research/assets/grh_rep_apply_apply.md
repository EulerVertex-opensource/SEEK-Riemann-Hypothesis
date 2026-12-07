---
type: lemma
title: "Composition law for a monoid representation by bounded linear operators"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "rep_apply_apply"
  module: "Lib.General.Analysis.OstrowskiTaussky"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/OstrowskiTaussky.lean"
  lines: "66-67"
---

## Statement

Let $`G`$ be a monoid, $`X`$ a complex normed vector space, and $`\rho : G \to \mathcal{B}(X)`$ a monoid homomorphism into the continuous $`\mathbb{C}`$-linear operators on $`X`$. Then for all $`g, h \in G`$ and $`v \in X`$,
```math
\rho(g)\bigl(\rho(h)(v)\bigr) = \rho(gh)(v).
```

## Proof

Immediate from multiplicativity of the monoid homomorphism $`\rho`$ and the definition of operator multiplication as composition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/OstrowskiTaussky.lean#L66-L67)

```lean
lemma rep_apply_apply {G} [Monoid G] (ρ : G →* X →L[ℂ] X) g h v : ρ g (ρ h v) =
  ρ (g * h) v := by simp
```
