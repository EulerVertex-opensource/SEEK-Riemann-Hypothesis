---
type: definition
title: "Integer Harish–Chandra parameter in rank $N$"
status: draft
depends_on: [grh_diagram_weight]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hcParameter"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "37-37"
  statement_hash: "092517cd275e"
  proof_hash: "e721e4e3b0d7"
---

## Statement

Let $`\Phi`$ be a finite set, $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$, and $`e\colon\Phi\to\mathbb Z`$. For $`N\in\mathbb N`$, $`w\in\Phi`$, and $`p\in\mathbb N`$, we write $`l_{\kappa,e}(w,p)`$ (in rank $`N`$) for the integer

```math
l_{\kappa,e}(w,p)
=2\left(e(w)+\sum_{\substack{h\in\mathbb N\\p< h< N}}\kappa(w,h)\right)+N-1-2p.
```

The sum is the value $`\lambda_{N,\kappa}(w,p)`$ of the [diagram weight](grh_diagram_weight.md) at $`(w,p)`$ with the constant bound $`N`$ at every index of $`\Phi`$. The sum, $`N`$, and $`p`$ are viewed as integers in the displayed formula, so the subtractions are in $`\mathbb Z`$. The index $`p`$ is counted from zero and may be any natural number. The sum is zero when its index set is empty, including when $`N=0`$ or $`p\ge N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L37-L37)

```lean
/-- The integer 2λ_p + N − 1 − 2p, entry p (counted from 0) of twice λ + ρ in rank N, where λ_p
= e_w + Σ_{p<h<N} κ_w(h) at the place w. -/
def hcParameter N w p := 2 * (e w + diagramWeight (fun _ ↦ N) κ (w, p)) + N - 1 - 2 * p
```
