---
type: definition
title: "Reduction to the residue field, extended by zero"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "residueOrZero"
  module: "Lib.Weil.Unramified.HeckeGL"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Unramified/HeckeGL.lean"
  lines: "62-62"
  statement_hash: "5c663137c6d4"
  proof_hash: "da991714573d"
---

## Statement

Let $`E`$ be a number field and $`w`$ a finite place of $`E`$, corresponding to a nonzero prime ideal of its ring of integers. Write $`E_w`$ for the completion at $`w`$, $`v_w`$ for its multiplicative valuation, $`\mathcal O_w`$ for its valuation ring, and $`k_w`$ for the residue field of $`\mathcal O_w`$. Let $`\mathrm{res}_w\colon\mathcal O_w\to k_w`$ be the canonical residue map. We write $`\mathrm{red}_w\colon E_w\to k_w`$ for the reduction to the residue field, extended by zero, defined by

```math
\mathrm{red}_w(x)=
\begin{cases}
\mathrm{res}_w(x), & v_w(x)\le 1,\\
0, & v_w(x)>1.
\end{cases}
```

In the first branch, the inequality says that $`x`$ belongs to $`\mathcal O_w`$, so $`\mathrm{res}_w`$ is applied to $`x`$ as an element of that ring. The second branch assigns the zero of $`k_w`$ to every nonintegral element.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Unramified/HeckeGL.lean#L62-L62)

```lean
/-- The map from E_w to the residue field at w that reduces integral elements and sends all
others to 0. -/
def residueOrZero (x : LocField w) : ResField w := if h : v x ≤ 1 then residue _ ⟨x, h⟩ else 0
```
