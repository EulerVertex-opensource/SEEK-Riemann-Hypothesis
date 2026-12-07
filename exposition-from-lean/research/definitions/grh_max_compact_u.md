---
type: definition
title: "Maximal compact subgroup of the indefinite unitary group U(diag ε)"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "maxCompactU"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "53-53"
  statement_hash: "ce397e14c78f"
  proof_hash: "ebf9be87464e"
---

## Statement

**Description.** For a sign vector $`\varepsilon`$, $`K_\varepsilon`$ is the subgroup of the [indefinite unitary group](grh_u_sign.md) $`U(\mathrm{diag}\varepsilon)`$ consisting of its elements that are unitary in the usual sense.

**Conventions.** Let $`n`$ be a finite index type and let $`\varepsilon : n \to \mathbb{Z}^\times`$, so each $`\varepsilon_i\in\{\pm1\}`$. For $`J\in M_n(\mathbb{C})`$, define the subgroup $`U(J)\le GL_n(\mathbb{C})`$ by

```math
U(J)=\{g\in GL_n(\mathbb{C}) : g^{H}\,J\,g=J\},
```

where $`g^H=\overline{g}^{\,T}`$ is the conjugate transpose. The diagonal matrix $`\mathrm{diag}(\varepsilon)=\mathrm{diag}(\varepsilon_i)\in M_n(\mathbb{C})`$ has the signs as its diagonal entries. The identity matrix is $`1`$, so $`U(1)=\{g: g^H g=1\}`$ is the usual unitary group.

**Definition.**

```math
K_\varepsilon=\{\,g\in U(\mathrm{diag}\varepsilon) : g\in U(1)\,\}\;\le\; U(\mathrm{diag}\varepsilon).
```

The intersection $`U(1)\cap U(\mathrm{diag}\varepsilon)`$ is viewed as a subgroup of $`U(\mathrm{diag}\varepsilon)`$, given by the inverse image of $`U(1)`$ under the inclusion of $`U(\mathrm{diag}\varepsilon)`$ into $`GL_n(\mathbb{C})`$. Concretely, its elements satisfy $`g^H g=1`$ and $`g^H\mathrm{diag}(\varepsilon)g=\mathrm{diag}(\varepsilon)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L53-L53)

```lean
def maxCompactU (ε : n → ℤˣ) := (U 1).subgroupOf (U (signMatrix ε))
```
