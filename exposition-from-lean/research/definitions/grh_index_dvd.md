---
type: definition
title: "Index-divisibility property for a pair of submodules relative to an element z"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "IndexDvd"
  module: "New.Core.ModuleIndex"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Core/ModuleIndex.lean"
  lines: "20-20"
  statement_hash: "65628af81468"
  proof_hash: "35ee4c78f68c"
---

## Statement

**Description.** We say that the index of $`N`$ in $`M`$ divides $`z`$, and write $`[M:N]\mid z`$, if any finite family of elements of $`M`$ can be transformed by a square matrix over $`O`$, whose determinant divides $`z`$, into a family lying in $`N`$. The symbol $`[M:N]\mid z`$ is shorthand for this property only; it does not presuppose an index of $`N`$ in $`M`$.

**Scope and conventions.** $`O`$ is a commutative ring. $`V`$ is an $`O`$-module. $`M, N \subseteq V`$ are $`O`$-submodules, and $`z \in O`$. The property depends on these data. No hypothesis such as $`N \subseteq M`$ is imposed. Here $`n`$ ranges over $`\mathbb{N}`$. The matrix $`m`$ is an $`n\times n`$ matrix with entries in $`O`$, with rows and columns indexed by $`\{0,\dots,n-1\}`$, and $`\det m\in O`$. Divisibility $`a \mid b`$ means $`\exists c \in O,\ b = a c`$.

**Definition.**

```math
[M:N]\mid z \;:\iff\; \forall n\in\mathbb{N},\ \forall \Phi:\{0,\dots,n-1\}\to V,\ \big(\forall k,\ \Phi_k\in M\big)\ \Longrightarrow\ \exists\, m\in M_n(O),\ \det m \mid z \ \wedge\ \forall i,\ \sum_{k=0}^{n-1} m_{ik}\,\Phi_k \in N .
```

The quantifier order is as follows. First $`n`$ and $`\Phi`$ are chosen. Then $`m`$ is chosen, and it may depend on $`\Phi`$. The condition $`\det m\mid z`$ and the condition that every row combination lies in $`N`$ are both required of the same $`m`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Core/ModuleIndex.lean#L20-L20)

```lean
def IndexDvd := ∀ n (Φ : Fin n → V), (∀ k, Φ k ∈ M) → ∃ m, det m ∣ z ∧ ∀ i, ∑ k, m i k • Φ k ∈ N
```
