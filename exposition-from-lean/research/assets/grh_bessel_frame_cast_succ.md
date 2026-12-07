---
type: lemma
title: "The Bessel frame restricted to the first $\\varrho$ positions is the left injection"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_frame, grh_shape_2, grh_bessel_index, grh_split_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "besselFrame_castSucc"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "151-151"
  statement_hash: "3d4c75a2f036"
  proof_hash: "5382dce6d0e0"
---

## Statement

Let $`\mathfrak s`$ be a [shape](../definitions/grh_shape_2.md) with natural number $`\varrho`$. Let $`I_{\mathrm{Bessel}}=\mathrm{Fin}\varrho\oplus I_{\mathrm{mid}}\oplus\mathrm{Fin}\varrho`$ be its [Bessel index set](../definitions/grh_bessel_index.md), the [split index set](../definitions/grh_split_index.md) built from $`\varrho`$ and the [middle index set](../definitions/grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$. For $`a\in\mathrm{Fin}\varrho`$ write $`e_a\in I_{\mathrm{Bessel}}`$ for the element $`a`$ of the first block. Let $`f_{\mathfrak s}:\{0,\dots,\varrho\}\to I_{\mathrm{Bessel}}`$ be the [Bessel frame](../definitions/grh_bessel_frame.md), obtained by appending the value $`z`$ (the extra point of the middle block) at the end of the left injection $`a\mapsto e_a`$ of $`\mathrm{Fin}\varrho`$ into $`I_{\mathrm{Bessel}}`$. Then for every $`a\in\mathrm{Fin}\varrho`$:

```math
f_{\mathfrak s}(a)=e_a\quad\text{in }I_{\mathrm{Bessel}}.
```

On the left, $`a`$ is regarded as an element of $`\{0,\dots,\varrho\}`$ by the standard embedding, which keeps the underlying natural number. If $`\varrho=0`$, then $`\mathrm{Fin}\varrho`$ is empty and the statement is vacuous.

## Proof

By definition $`f_{\mathfrak s}`$ agrees with the left injection $`a\mapsto e_a`$ on $`\mathrm{Fin}\varrho`$ and only appends the value $`z`$ at $`\varrho`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L151-L151)

```lean
@[simp] lemma besselFrame_castSucc a : 𝔰.besselFrame a.castSucc = inl a := by simp [besselFrame]
```
