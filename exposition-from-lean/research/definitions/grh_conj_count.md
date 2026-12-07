---
type: definition
title: "Counting conjugators in the kernel of a group homomorphism"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "conjCount"
  module: "Lib.LocalGL.Shintani.LabelCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Shintani/LabelCharacters.lean"
  lines: "27-27"
  statement_hash: "53ae77862955"
  proof_hash: "c46739dcdfa5"
---

## Statement

Let $`E`$ be a finite group, let $`\Gamma`$ be a group, and let $`\pi\colon E\to\Gamma`$ be a group homomorphism. For $`s,t\in E`$, we write $`\#\{x\in\ker\pi:xtx^{-1}=s\}`$ for the complex number

```math
\#\{x\in\ker\pi:xtx^{-1}=s\}
=\sum_{x\in E}
\begin{cases}
1 & \text{if } \pi(x)=1_{\Gamma}\text{ and }xtx^{-1}=s,\\
0 & \text{otherwise},
\end{cases}
```

where the summands are in $`\mathbb C`$. Thus $`\#\{x\in\ker\pi:xtx^{-1}=s\}`$ is the number, viewed in $`\mathbb C`$, of elements of $`\ker\pi`$ that conjugate $`t`$ to $`s`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Shintani/LabelCharacters.lean#L27-L27)

```lean
/-- The number of x in the kernel of π with xtx⁻¹ = s, as a complex number. -/
noncomputable def conjCount s t := ∑ x, ite (π x = 1 ∧ x * t * x⁻¹ = s) (1 : ℂ) 0
```
