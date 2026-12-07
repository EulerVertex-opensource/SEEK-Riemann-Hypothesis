---
type: definition
title: "Dyadic sum of a finite family of vectors against an orthonormal basis"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "dyadSum"
  module: "New.Heights.OneDeterminant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Heights/OneDeterminant.lean"
  lines: "58-58"
  statement_hash: "85384246246a"
  proof_hash: "97f03bdb5b53"
---

## Statement

The dyadic sum of a finite family of vectors $`v : n \to H`$ is the sum over $`x \in n`$ of the pure tensor whose first factor is the Euclidean vector of conjugated $`b`$-coordinates of $`v_x`$ and whose second factor is $`v_x`$.

**Scope and conventions.** $`H`$ is a complex inner product space. $`n`$ and $`m`$ are finite index sets. $`b = (b_i)_{i\in m}`$ is an orthonormal basis of $`H`$ indexed by $`m`$. The inner product $`\langle\cdot,\cdot\rangle_{\mathbb C}`$ is conjugate-linear in the first argument and linear in the second. $`\mathbb C^m`$ denotes the space of functions $`m\to\mathbb C`$ with the standard inner product.

**Definition.** For $`v : n \to H`$, we write

```math
\mathsf D_b(v)\;=\;\sum_{x\in n}\big(i\mapsto \langle v_x,\, b_i\rangle_{\mathbb C}\big)\otimes_{\mathbb C} v_x
```

```math
\in\ \mathbb C^m\ \otimes_{\mathbb C}\ H .
```

Since $`\langle v_x,b_i\rangle=\overline{\langle b_i,v_x\rangle}`$, the first factor has $`i`$-th coordinate $`\overline{\langle b_i,v_x\rangle}`$, the complex conjugate of the $`i`$-th $`b`$-coordinate of $`v_x`$. Equivalently, $`\mathsf D_b(v)=\sum_{x}\sum_{i}\overline{\langle b_i,v_x\rangle}\,e_i\otimes v_x`$, where $`(e_i)`$ is the standard basis of $`\mathbb C^m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Heights/OneDeterminant.lean#L58-L58)

```lean
noncomputable def dyadSum (v : n → H) := ∑ x, toLp 2 (⟪v x, b ·⟫_ℂ) ⊗ₜ[ℂ] v x
```
