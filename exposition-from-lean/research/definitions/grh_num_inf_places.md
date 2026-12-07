---
type: definition
title: "Number of infinite places of a number field"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "numInfPlaces"
  module: "Lib.General.Analysis.ZpowSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Analysis/ZpowSum.lean"
  lines: "32-32"
  statement_hash: "ae0e149496b7"
  proof_hash: "575935f35496"
---

## Statement

The quantity $`\#\mathrm{Inf}(K)`$ is the number of infinite places of the number field $`K`$, a finite extension of $`\mathbb{Q}`$. The surrounding setting also includes a second number field $`L`$ and assumes that $`K`$ is totally complex. The definition applies to every number field $`K`$ and depends only on $`K`$.

An infinite place of $`K`$ is an absolute value $`K\to\mathbb{R}`$ that arises as the pullback of the complex absolute value along a ring homomorphism $`\varphi\colon K\to\mathbb{C}`$. The set of infinite places is

```math
V^{\infty}(K)=\{\, w\ \text{an absolute value on }K \mid \exists\, \varphi\colon K \to \mathbb{C}\ \text{a ring homomorphism},\ w(x)=|\varphi(x)|\ \text{for all }x\in K \,\}.
```

The set $`V^{\infty}(K)`$ is finite. Its cardinality defines the count

```math
\#\mathrm{Inf}(K)=\mathrm{card}\bigl(V^{\infty}(K)\bigr)\in\mathbb{N}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Analysis/ZpowSum.lean#L32-L32)

```lean
noncomputable abbrev numInfPlaces := card (InfinitePlace K)
```
