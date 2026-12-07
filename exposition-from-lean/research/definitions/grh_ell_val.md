---
type: definition
title: "Truncated logarithmic ℓ-adic valuation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ellVal"
  module: "Lib.ClassField.Places.SelmerDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/SelmerDefs.lean"
  lines: "26-26"
  statement_hash: "137421a8007a"
  proof_hash: "480caef74c30"
---

## Statement

Let $`\ell\in\mathbb N`$ be prime, and write $`\|\cdot\|`$ for the given norm on the algebraic closure $`\overline{\mathbb Q}_\ell`$ of $`\mathbb Q_\ell`$. We write $`v_\ell^+\colon\overline{\mathbb Q}_\ell\to[0,+\infty]`$ for the function

```math
v_\ell^+(x)=
\begin{cases}
+\infty & \text{if }\|x\|=0,\\
\max\{0,-\log_\ell(\|x\|)\} & \text{if }\|x\|>0.
\end{cases}
```

In the second branch, $`\ell`$ is viewed as a real logarithm base and the resulting nonnegative real is included in $`[0,+\infty]`$. The value is $`+\infty`$ at zero and $`0`$ whenever $`\|x\|\ge 1`$. The normalization is $`v_\ell^+(\ell)=1`$, with $`\ell`$ viewed as an element of $`\overline{\mathbb Q}_\ell`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/SelmerDefs.lean#L26-L26)

```lean
/-- The valuation −log_ℓ|x| in [0, ∞], normalised by v(ℓ) = 1; it is ∞ at 0, and 0 for |x| ≥ 1. -/
def ellVal (x : PadicAlgCl ℓ) := ite (‖x‖ = 0) ⊤ (ENNReal.ofReal (-.logb ℓ ‖x‖))
```
