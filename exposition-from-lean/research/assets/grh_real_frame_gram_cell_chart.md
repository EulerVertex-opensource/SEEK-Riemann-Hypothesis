---
type: lemma
title: "The last frame Gram entry of the top-floor cell chart"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_real_frame_gram, grh_cell_chart_2, grh_shape_top, grh_u_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realFrameGram_cellChart"
  module: "Lib.DiscreteSeries.Bruhat.ComplexPlace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/ComplexPlace.lean"
  lines: "112-113"
  statement_hash: "6666c70ebe2f"
  proof_hash: "5a816203785a"
---

## Statement

Let $`\mathfrak s`$ be any shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`J_{T_1}`$ be the complex Hermitian Gram matrix with $`\varrho`$ hyperbolic pairs $`(e_i,e_i^*)`$ and middle block $`T_1=\mathrm{diag}(I_\kappa,-1)`$ on the basis indexed by $`\kappa`$ together with $`z`$. For an element $`y`$ of the unitary group $`G_1`$ of $`J_{T_1}`$, write $`Z_{\mathfrak s}(y)`$ for the [frame Gram matrix](../definitions/grh_real_frame_gram.md), the submatrix of $`J_{T_1}y`$ on the frame $`(e_1,\ldots,e_\varrho,z)`$, whose last position under zero-based indexing is $`\varrho`$. For every $`c\in\mathbb C`$ with $`|c|>1`$, the [cell chart](../definitions/grh_cell_chart_2.md) $`y=s^{\mathrm{cell}}_\varrho(c)`$ satisfies

```math
Z_{\mathfrak s}(y)_{\varrho,\varrho}=c.
```

## Proof

Since $`|c|>1`$, we have $`a=c`$, and the chart is given by the block matrix $`M`$ with $`M_{z,z}=-c`$. The row of $`J_{T_1}`$ at $`z`$ is $`-1`$ at $`z`$ and $`0`$ elsewhere, so $`Z_{\mathfrak s}(y)_{\varrho,\varrho}=(J_{T_1}M)_{z,z}=(-1)(-c)=c`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean#L112-L113)

```lean
lemma realFrameGram_cellChart (h : 1 < ‖c‖) : realFrameGram (cellChart 𝔰 𝔰.ϱ c) 𝔰.top 𝔰.top =
  c := by simp [*, U.of]
```
