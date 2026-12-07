---
type: definition
title: "Iterated tensor-chain lift of a vector along a family of bilinear maps"
status: draft
depends_on: [grh_tensor_chain]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.lift"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "129-130"
  statement_hash: "e4cc9b1b47fe"
  proof_hash: "ae4bfb0ae207"
---

## Statement

**Description.** Given a vector $`x\in M_0`$ and bilinear maps $`b_j`$, the tensor-chain lift builds, for each $`j`$, a $`\mathbb{C}`$-linear map $`\ell^x_j`$ from the $`j`$-fold [tensor chain](grh_tensor_chain.md) $`S^{\otimes}_{< j}`$ to $`M_j`$.

**Scope and conventions.** All modules are over $`\mathbb{C}`$. Fixed data: $`S_j`$ ($`j\in\mathbb{N}`$) are $`\mathbb{C}`$-vector spaces; $`M_j`$ are $`\mathbb{C}`$-vector spaces; and for each $`j`$ a $`\mathbb{C}`$-bilinear map
```math
b_j : S_j \to \mathrm{Hom}_{\mathbb{C}}(M_j, M_{j+1}),
```
i.e. $`b_j(s)(m)\in M_{j+1}`$ is linear in $`s`$ and in $`m`$. The tensor chain $`S^{\otimes}_{< j}`$ is defined by
```math
S^{\otimes}_{<0}=\mathbb{C},\qquad S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb{C}} S^{\otimes}_{< j} .
```

**Definition.** For $`x\in M_0`$, we write $`\ell^x_j : S^{\otimes}_{< j}\to M_j`$ for the $`\mathbb{C}`$-linear maps defined by recursion on $`j`$:
```math
\ell^x_0(c)=c\cdot x\quad(c\in\mathbb{C}),
```
(the map $`\mathbb{C}\to M_0`$, $`c\mapsto c x`$), and
```math
\ell^x_{j+1}=\text{the linear map on } S_j\otimes S^{\otimes}_{< j} \text{ induced by the bilinear map } (s,t)\mapsto b_j(s)\bigl(\ell^x_j(t)\bigr),
```
where this bilinear map $`S_j\times S^{\otimes}_{< j}\to M_{j+1}`$ is $`b_j`$ with its second argument precomposed with $`\ell^x_j`$. Hence $`\ell^x_{j+1}`$ is the unique linear map $`S_j\otimes S^{\otimes}_{< j}\to M_{j+1}`$ with
```math
\ell^x_{j+1}(s\otimes t)=b_j(s)\bigl(\ell^x_j(t)\bigr)\quad(s\in S_j,\ t\in S^{\otimes}_{< j}).
```
In particular $`\ell^x_1(s\otimes c)=c\,b_0(s)(x)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L129-L130)

```lean
def TensorChain.lift (x : M 0) : ∀ j, TensorChain S j →ₗ[ℂ] M j
  | 0 => .toSpanSingleton _ _ x | j + 1 => TensorProduct.lift ((b j).compl₂ (lift x j))
```
