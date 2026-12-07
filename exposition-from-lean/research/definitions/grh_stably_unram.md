---
type: definition
title: "Stably unramified CM field (contains a primitive 5040th root of unity)"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "StablyUnram"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "231-231"
  statement_hash: "2e9cc33a8add"
  proof_hash: "2e9cc33a8add"
---

## Statement

We say that a CM field $`E`$ is *stably unramified* when it contains an element of multiplicative order exactly $`5040`$.

**Scope and conventions.** $`E`$ is a number field and a CM field, so $`E`$ is totally complex and a quadratic extension of its maximal real subfield. The definition consists of a single requirement, stated below. No root is chosen, and no further unramifiedness data is part of the definition.

It is required that

```math
\exists\, \zeta \in E \text{ such that } \zeta \text{ is a primitive } 5040\text{-th root of unity},
```

where $`\zeta`$ being a primitive $`5040`$-th root of unity means

```math
\zeta^{5040}=1 \quad\text{and}\quad \forall\, l\in\mathbb N,\ \zeta^{l}=1 \Rightarrow 5040 \mid l.
```

So $`\zeta`$ has order exactly $`5040 = 2^4\cdot 3^2\cdot 5\cdot 7`$. Mathematically, $`E`$ is stably unramified iff $`\mu_{5040}\subset E`$, equivalently $`\mathbb Q(\zeta_{5040})\subseteq E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L231-L231)

```lean
class StablyUnram [IsCMField E] where exists_primitive_root : ∃ ζ : E, IsPrimitiveRoot ζ 5040
```
