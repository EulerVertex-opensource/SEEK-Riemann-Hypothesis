---
type: lemma
title: "The absolute norm of a finite place equals the square of its real square root, as a complex number"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "FinPlace.q_eq_sqrt_sq"
  module: "Lib.Weil.Unramified.HeckeTransfer"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeTransfer.lean"
  lines: "26-26"
---

## Statement

Let $`E`$ be a CM field equipped with a [CM type](../definitions/grh_cm_type_2.md) and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$ with absolute norm $`q_w \in \mathbb{N}`$. Then in $`\mathbb{C}`$,

```math
(q_w : \mathbb{C}) = (\sqrt{q_w})^2.
```

## Proof

Since $`q_w \in \mathbb{N}`$ is nonnegative as a real number, $`(\sqrt{q_w})^2 = q_w`$ in $`\mathbb{R}`$, and casting to $`\mathbb{C}`$ yields the equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeTransfer.lean#L26-L26)

```lean
lemma FinPlace.q_eq_sqrt_sq : (w.q : ℂ) = √w.q ^ 2 := mod_cast by simp
```
