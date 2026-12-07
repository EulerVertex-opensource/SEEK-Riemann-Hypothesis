---
type: lemma
title: "Injectivity of the Bessel frame index map"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_frame, grh_shape_2, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselFrame_injective"
  module: "Lib.Adelic.Witt.FrameAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/FrameAction.lean"
  lines: "157-157"
  statement_hash: "9def1e62423e"
  proof_hash: "a28882c2cf68"
---

## Statement

For every [shape](../definitions/grh_shape_2.md) $`\mathfrak{s}=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite set, and $`k_0\in\kappa`$, the [Bessel frame](../definitions/grh_bessel_frame.md) $`f_{\mathfrak s}`$ from $`\{0,\dots,\varrho\}`$ to the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\mathrm{Fin}\varrho\sqcup((\kappa\sqcup\{*\})\sqcup\mathrm{Fin}\varrho)`$ is injective. Here $`\mathrm{Fin}\varrho=\{0,\ldots,\varrho-1\}`$, with $`\mathrm{Fin}0=\varnothing`$. The map sends $`i<\varrho`$ to the outer left summand at index $`i`$ and sends $`\varrho`$ to the index of $`*`$ in the middle summand.

## Proof

The values at $`i<\varrho`$ are the distinct indices $`i`$ of the first summand, and the value at $`\varrho`$ lies in the middle summand, which is disjoint from the first.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/FrameAction.lean#L157-L157)

```lean
lemma besselFrame_injective : 𝔰.besselFrame.Injective := by simp [Injective]
```
