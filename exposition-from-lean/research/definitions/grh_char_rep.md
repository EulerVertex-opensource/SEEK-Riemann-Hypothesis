---
type: definition
title: "Scalar representation associated with a character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "charRep"
  module: "Lib.ClassField.GaloisCohomology.ContinuousCocycles"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean"
  lines: "63-63"
---

## Statement

Let $`R`$ be a commutative ring, let $`G`$ be a group, let $`M`$ be an $`R`$-module, and let $`\chi \colon G \to R^\times`$ be a multiplicative character. The scalar representation of $`G`$ on $`M`$ is the $`R`$-linear representation induced by composing $`\chi`$ with the inclusion $`R^\times \hookrightarrow R`$, so each $`g \in G`$ acts on $`M`$ by scalar multiplication by $`\chi(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean#L63-L63)

```lean
def charRep M [AddCommGroup M] [Module R M] (χ : G →* Rˣ) := actionRep R M ((Units.coeHom R).comp χ)
```
