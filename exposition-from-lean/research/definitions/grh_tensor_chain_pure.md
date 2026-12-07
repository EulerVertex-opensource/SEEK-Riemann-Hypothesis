---
type: definition
title: "Pure tensor in the iterated tensor chain built from a sequence of vectors"
status: draft
depends_on: [grh_tensor_chain]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.pure"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "119-120"
  statement_hash: "7df4d90e050b"
  proof_hash: "c508bf22a817"
---

## Statement

Given a sequence of complex vector spaces $`S_j`$ and a section $`f`$ with $`f_j\in S_j`$ for all $`j\in\mathbb N`$, we write $`f^{\otimes}_{< j}`$ for the pure tensor $`f_{j-1}\otimes(f_{j-2}\otimes(\cdots\otimes(f_0\otimes 1)))`$ in the $`j`$-th [tensor chain](grh_tensor_chain.md) $`S^{\otimes}_{< j}`$.

**Scope.** $`(S_j)_{j\in\mathbb N}`$ is a family of $`\mathbb C`$-vector spaces, and $`f\in\prod_{j} S_j`$. Tensor products are over $`\mathbb C`$.

**Chain.** The $`\mathbb C`$-modules $`S^{\otimes}_{< j}`$ are defined recursively by
```math
S^{\otimes}_{<0}=\mathbb C,\qquad S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j}.
```

**Definition.** For each $`j\in\mathbb N`$ define the linear maps $`L_j:S^{\otimes}_{< j}\to S^{\otimes}_{< j+1}`$ by $`L_j(x)=f_j\otimes x`$. Let $`L_{j-1}\circ\cdots\circ L_0:S^{\otimes}_{<0}\to S^{\otimes}_{< j}`$ be the initial composites of $`L`$, defined by
```math
C_0=\mathrm{id},\qquad C_{j+1}=L_j\circ C_j,\qquad\text{where } C_j=L_{j-1}\circ\cdots\circ L_0.
```
Then, for each $`j`$,
```math
f^{\otimes}_{< j}=(L_{j-1}\circ\cdots\circ L_0)(1)\in S^{\otimes}_{< j}.
```
Equivalently, $`f^{\otimes}_{<0}=1\in\mathbb C`$ and $`f^{\otimes}_{< j+1}=f_j\otimes f^{\otimes}_{< j}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L119-L120)

```lean
def TensorChain.pure j :=
  compUpTo (M := (TensorChain S ·)) (TensorProduct.mk _ _ _ <| f ·) j (1 : ℂ)
```
