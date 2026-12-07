---
type: definition
title: "Endomorphisms induced on a tensor chain"
status: draft
depends_on: [grh_tensor_chain]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.map"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "139-139"
  statement_hash: "401ae92d7ab7"
  proof_hash: "6ed2e5a8624a"
---

## Statement

Given complex vector spaces $`S_j`$ for every $`j\in\mathbb N`$ and complex-linear endomorphisms $`t_j:S_j\to S_j`$, this definition applies the corresponding endomorphism to each factor of the [tensor chain](grh_tensor_chain.md).

With the precise parenthesization
```math
S^{\otimes}_{<0}=\mathbb C,\qquad S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j},
```
we write $`t^{\otimes}_{< j}:S^{\otimes}_{< j}\to S^{\otimes}_{< j}`$ for the family of complex-linear maps defined recursively by
```math
t^{\otimes}_{<0}(c)=c\quad(c\in\mathbb C),\qquad
t^{\otimes}_{< j+1}(s\otimes u)=t_j(s)\otimes t^{\otimes}_{< j}(u)
\quad(j\in\mathbb N,\ s\in S_j,\ u\in S^{\otimes}_{< j}),
```
where the successor formula extends uniquely by complex linearity to the tensor product. Thus the degree-zero map is the identity on $`\mathbb C`$, and the terminal scalar factor in the recursively defined tensor chain is retained.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L139-L139)

```lean
def TensorChain.map := lift (M := (TensorChain S ·)) (TensorProduct.mk .. ∘ₗ t ·) (1 : ℂ)
```
