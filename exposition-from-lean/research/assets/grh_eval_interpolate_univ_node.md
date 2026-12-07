---
type: lemma
title: "Evaluation of the full Lagrange interpolant at a node"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "eval_interpolate_univ_node"
  module: "Lib.LocalGL.TraceFormula.ChangingSigns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/TraceFormula/ChangingSigns.lean"
  lines: "62-63"
---

## Statement

Let $`n`$ be a finite index set, let $`r : n \hookrightarrow \mathbb{C}`$ be an injection of nodes, let $`f : n \to \mathbb{C}`$, and let $`i \in n`$. Write $`\mathrm{univ}`$ for the full index set $`n`$. Then the Lagrange interpolating polynomial $`\mathrm{interpolate}(\mathrm{univ}, r, f) \in \mathbb{C}[X]`$ satisfies

```math
\bigl(\mathrm{interpolate}(\mathrm{univ}, r, f)\bigr)(r(i)) = f(i).
```

## Proof

Since $`r`$ is injective on the full finite set $`n`$, this is immediate from the standard node-evaluation property of Lagrange interpolation (`Lagrange.eval_interpolate_at_node`).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/TraceFormula/ChangingSigns.lean#L62-L63)

```lean
lemma eval_interpolate_univ_node (r : n ↪ ℂ) f i :
    (interpolate univ r f).eval (r i) = f i := eval_interpolate_at_node _ r.2.injOn (by simp)
```
