---
type: definition
title: "Congruence group of a divided splitting"
status: draft
depends_on: [grh_divided_splitting]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedSplitting.congruenceGroup"
  module: "New.Rows.GluedFormTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/GluedFormTheta.lean"
  lines: "226-227"
uses_definitions: []
---

## Statement

Let $`V`$ be a [divided splitting](grh_divided_splitting.md) of an auxiliary pair $`O`$ for $`(E,r,n)`$, let $`R_0=\mathcal O_E/M^2`$ be the residue ring of the chosen modulus squared of $`O`$ and $`\bar\varpi\in R_0`$ the generator residue of $`V`$. The congruence group of $`V`$ is the stabilizer of the scalar matrix $`\bar\varpi 1_r`$ under left multiplication:
```math
\Gamma_V=\{Y\in\mathrm{GL}_r(R_0):\ Y\,(\bar\varpi 1_r)=\bar\varpi 1_r\}.
```
It is a subgroup of the finite group $`\mathrm{GL}_r(R_0)`$ and contains the identity; in particular it is finite and nonempty.

## Formalization

```lean
noncomputable def DividedSplitting.congruenceGroup := MulAction.stabilizer
  (GL r O.chosenModulusSq.ResRing) (V.genResidue • 1 : Matrix r r O.chosenModulusSq.ResRing)
```
