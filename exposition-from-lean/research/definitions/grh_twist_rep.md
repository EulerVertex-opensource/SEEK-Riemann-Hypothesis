---
type: definition
title: "Twist of a matrix representation after change of coefficients"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "twistRep"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "64-65"
---

## Statement

Let $`O`$ and $`O'`$ be commutative rings, $`n`$ a finite index type, and $`G`$ a monoid. Given a ring homomorphism $`e : O \to O'`$, a multiplicative character $`\psi : G \to O'`$, and a matrix representation $`\rho : G \to M_n(O)`$, the *twisted representation* $`\mathrm{twistRep}(e, \psi, \rho) : G \to M_n(O')`$ is the monoid homomorphism defined by
```math
g \longmapsto \psi(g) \cdot e(\rho(g)),
```
where $`e(\rho(g)) \in M_n(O')`$ is obtained by applying $`e`$ entrywise to $`\rho(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L64-L65)

```lean
def twistRep (e : O →+* O') (ψ : G →* O') (ρ : G →* Matrix n n O) :=
  smulMonoidHom.comp (ψ.prod (e.mapMatrix.1.comp ρ))
```
