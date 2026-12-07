---
type: definition
title: "Initial composites of a sequence of linear maps"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "compUpTo"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "89-90"
---

## Statement

Let $`R`$ be a commutative ring, let $`(M_j)_{j \in \mathbb{N}}`$ be a sequence of $`R`$-modules, and let $`L_j : M_j \to_R M_{j+1}`$ ($`j \in \mathbb{N}`$) be $`R`$-linear maps. For each $`j \in \mathbb{N}`$, the initial composite $`\mathrm{compUpTo}(L, j) : M_0 \to_R M_j`$ is defined recursively by $`\mathrm{compUpTo}(L, 0) = \mathrm{id}_{M_0}`$ and $`\mathrm{compUpTo}(L, j + 1) = L_j \circ \mathrm{compUpTo}(L, j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L89-L90)

```lean
def compUpTo {M : ℕ → _} [∀ j, AddCommGroup (M j)] [∀ j, Module R (M j)]
    (L : ∀ j, M j →ₗ[R] M (j + 1)) : ∀ j, M 0 →ₗ[R] M j | 0 => .id | j + 1 => L j ∘ₗ compUpTo L j
```
