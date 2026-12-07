---
type: lemma
title: "Isotypic membership from local Hecke eigenconditions at almost all split places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_eigenforms_at, grh_hecke_eigenvalues, grh_isotypic_2, grh_space_forms]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Isotypic.mem_iff_eventually"
  module: "Lib.Adelic.CuspForms.BaseLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/BaseLevel.lean"
  lines: "84-85"
---

## Statement

Let $`x`$ be an [isotypic space](../definitions/grh_isotypic_2.md) of [algebraic modular forms](../definitions/grh_space_forms.md) of weight $`\kappa`$ on a definite Hermitian space $`V`$, with chosen [Hecke eigenvalue system](../definitions/grh_hecke_eigenvalues.md) $`t_w = t_{x,w}`$ at each finite place $`w`$. Then a form $`f`$ lies in $`x`$ if and only if for all but finitely many finite places $`w`$, $`f`$ lies in $`\mathrm{eigenformsAt}(V, \kappa, w, t_w)`$ [↗](../definitions/grh_eigenforms_at.md).

## Proof

This is immediate from the defining property of the chosen eigenvalue system $`x.\mathrm{heckeEigenvalues}`$ attached to the subtype element $`x \in \mathrm{Isotypic}(V, \kappa)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/BaseLevel.lean#L84-L85)

```lean
lemma Isotypic.mem_iff_eventually : f ∈ x.1 ↔ ∀ᶠ w in cofinite,
  f ∈ eigenformsAt V κ w (x.heckeEigenvalues w) := by grind
```
