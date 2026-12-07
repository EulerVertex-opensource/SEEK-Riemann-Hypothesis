---
type: lemma
title: "Equality of pure tensor chains from equality of their factors"
status: draft
source:
  kind: note
depends_on: [grh_tensor_chain_pure_smul]
uses_definitions: [grh_tensor_chain_pure, grh_tensor_chain]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.pure_congr"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "147-148"
  statement_hash: "1df3c5c4665e"
  proof_hash: "13787f69eb85"
---

## Statement

Let $`(S_j)_{j\in\mathbb N}`$ be a family of complex vector spaces. Define the [tensor chain](../definitions/grh_tensor_chain.md) by $`S^{\otimes}_{<0}=\mathbb C`$ and $`S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j}`$. For any family $`f\in\prod_{j\in\mathbb N}S_j`$, its [pure tensor chain](../definitions/grh_tensor_chain_pure.md) is defined recursively by
```math
f^{\otimes}_{<0}=1\in\mathbb C,\qquad f^{\otimes}_{< j+1}=f_j\otimes f^{\otimes}_{< j}.
```
For every $`g,h\in\prod_{j\in\mathbb N}S_j`$ and every $`m\in\mathbb N`$, if $`g_j=h_j`$ for every natural number $`j< m`$, then
```math
g^{\otimes}_{< m}=h^{\otimes}_{< m}\quad\text{in }S^{\otimes}_{< m}.
```

## Proof

Induct on $`m`$ using the recursion $`u^{\otimes}_{< j+1}=u_j\otimes u^{\otimes}_{< j}`$: both chains start at $`1\in\mathbb C`$, and each step tensors with the equal factors $`g_j=h_j`$ for $`j< m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L147-L148)

```lean
@[congr] lemma TensorChain.pure_congr {m} : (∀ j < m, g j = h j) → pure g m = pure h m := by
  simpa using pure_smul h 1 m
```
