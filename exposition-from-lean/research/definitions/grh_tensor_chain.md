---
type: definition
title: "Iterated tensor chain of complex vector spaces"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "115-115"
  statement_hash: "028ce45f656e"
  proof_hash: "028ce45f656e"
---

## Statement

The tensor chain $`S^{\otimes}_{< j}`$ is the recursively defined sequence of complex vector spaces obtained by tensoring the given spaces $`S_j`$ one after another onto $`\mathbb{C}`$.

**Scope and conventions.** Fix a family $`(S_j)_{j\in\mathbb{N}}`$ of complex vector spaces. All tensor products are over $`\mathbb{C}`$. The spaces $`S^{\otimes}_{< j}`$ are regarded as objects of the category of $`\mathbb{C}`$-modules.

**Definition.** We write $`S^{\otimes}_{< j}`$, for $`j\in\mathbb N`$, for the $`\mathbb C`$-modules defined by recursion on $`j`$:

```math
S^{\otimes}_{<0}=\mathbb{C},\qquad S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb{C}}S^{\otimes}_{< j}.
```

In particular, $`S^{\otimes}_{< j}`$ is, up to the canonical associativity and unit isomorphisms, $`S_{j-1}\otimes S_{j-2}\otimes\cdots\otimes S_0\otimes\mathbb{C}`$. The new factor $`S_j`$ is placed on the left of the previous chain. The object at stage $`0`$ is $`\mathbb{C}`$ viewed as a module over itself.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L115-L115)

```lean
def TensorChain : ℕ → ModuleCat ℂ | 0 => .of ℂ ℂ | j + 1 => .of ℂ (S j ⊗[ℂ] TensorChain j)
```
