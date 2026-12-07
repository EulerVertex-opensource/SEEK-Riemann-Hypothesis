---
type: definition
title: "Standard Datum Associated with an Integral Frame"
status: draft
depends_on: [grh_semilocal_field, grh_integral_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralFrame.stdDatum"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "153-154"
  statement_hash: "450043166293"
  proof_hash: "b40b175371fa"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md), and let $`\mathcal O`$ be its distinguished compact open subring. Let $`m,n,p`$ be finite index sets and $`a`$ an arbitrary index set. Write $`\mathrm{Mat}_{u,v}(F)`$ for the matrices over $`F`$ with rows indexed by $`u`$ and columns indexed by $`v`$, and write $`\sqcup`$ for disjoint union.

Fix an [integral frame](grh_integral_frame.md) $`A\in\mathrm{Fr}_{\mathcal O}(m;n,p)`$. Its column blocks are $`K,L\in\mathrm{Mat}_{m,p}(F)`$ and $`I\in\mathrm{Mat}_{m,n}(F)`$. Its row blocks are $`K',L'\in\mathrm{Mat}_{p,m}(F)`$ and $`I'\in\mathrm{Mat}_{n,m}(F)`$. It is required that the block matrices $`P=[\,K\mid I\mid L\,]`$ and $`Q=\begin{bmatrix}K'\\ I'\\ L'\end{bmatrix}`$ have all entries in $`\mathcal O`$ and satisfy $`PQ=\mathrm{Id}_m`$ and $`QP=\mathrm{Id}_{p\sqcup(n\sqcup p)}`$. The displayed block order uses the right-nested disjoint union $`p\sqcup(n\sqcup p)`$ for the columns of $`P`$ and the rows of $`Q`$.

For any function $`G\colon\mathrm{Mat}_{a,p\sqcup n}(F)\to\mathbb C`$, we write $`\phi^{\mathrm{std}}_{A,G}\colon\mathrm{Mat}_{a,m}(F)\to\mathbb C`$ for the standard datum, defined at each $`x`$ by

```math
\phi^{\mathrm{std}}_{A,G}(x)=
\begin{cases}
G\bigl(x[\,K\mid I\,]\bigr), & \text{if }x_{ij}\in\mathcal O\text{ for every }i\in a\text{ and }j\in m,\\
0, & \text{otherwise}.
\end{cases}
```

Here $`[\,K\mid I\,]`$ is horizontal concatenation, with the $`p`$-indexed columns of $`K`$ in the left summand and the $`n`$-indexed columns of $`I`$ in the right summand.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L153-L154)

```lean
/-- The function of a matrix x equal to G(x·(K I)) if x is integral and 0 otherwise. -/
def IntegralFrame.stdDatum (G : _ → ℂ) (x : Matrix a m F) :=
  ite (IsIntMatrix O x) (G (x * A.K.fromCols A.I)) 0
```
