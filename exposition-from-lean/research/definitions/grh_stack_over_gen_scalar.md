---
type: definition
title: "A matrix stacked over the generator scalar matrix"
status: draft
depends_on: [grh_divided_splitting]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedSplitting.stackOverGenScalar"
  module: "New.Rows.GluedFormTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/GluedFormTheta.lean"
  lines: "212-213"
uses_definitions: []
---

## Statement

Let $`V`$ be a [divided splitting](grh_divided_splitting.md) of an auxiliary pair $`O`$ with blocks $`N,m`$, let $`R_0=\mathcal O_E/M^2`$ be the residue ring of the chosen modulus squared of $`O`$ and $`\bar\varpi\in R_0`$ the generator residue of $`V`$. Let $`a`$ be the divided index set of $`V`$, so that its divided embedding is $`d_V:a\hookrightarrow N`$. For a matrix $`s\in\mathrm{Mat}_{a\times N}(R_0)`$, the stack of $`s`$ over the generator scalar is the matrix
```math
\widehat s=\begin{pmatrix}s\\ \bar\varpi\,1_N\end{pmatrix}\in\mathrm{Mat}_{(a\sqcup N)\times N}(R_0),
```
that is, $`\widehat s_{\mathrm{inl}(x),y}=s_{x,y}`$, $`\widehat s_{\mathrm{inr}(x'),y}=\bar\varpi`$ if $`x'=y`$ and $`0`$ otherwise.

## Formalization

```lean
noncomputable def DividedSplitting.stackOverGenScalar :=
  s.fromRows (V.genResidue • 1 : Matrix N N _)
```
