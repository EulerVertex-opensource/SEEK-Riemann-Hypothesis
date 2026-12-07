---
type: lemma
title: "Componentwise linear maps preserve pure tensors in a tensor chain"
status: draft
source:
  kind: note
depends_on: [grh_lift_pure]
uses_definitions: [grh_tensor_chain_map, grh_tensor_chain_pure]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "TensorChain.map_pure"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "141-141"
  statement_hash: "cbcf8d1d8a36"
  proof_hash: "865ab7d12221"
---

## Statement

Let $`(S_i)_{i\in\mathbb N}`$ be a family of complex vector spaces. For every family of complex-linear endomorphisms $`t_i:S_i\to S_i`$, every family of vectors $`f_i\in S_i`$, and every $`j\in\mathbb N`$, the following identity holds. Define the tensor-chain spaces and their [pure tensors](../definitions/grh_tensor_chain_pure.md) recursively by
```math
S^{\otimes}_{<0}=\mathbb C,\qquad S^{\otimes}_{< i+1}=S_i\otimes_{\mathbb C}S^{\otimes}_{< i},\qquad f^{\otimes}_{<0}=1,\qquad f^{\otimes}_{< i+1}=f_i\otimes f^{\otimes}_{< i}.
```
Let $`t^{\otimes}_{< j}:S^{\otimes}_{< j}\to S^{\otimes}_{< j}`$ be the [induced endomorphism of the tensor chain](../definitions/grh_tensor_chain_map.md), the complex-linear map defined by $`t^{\otimes}_{<0}=\mathrm{id}_{\mathbb C}`$ and
```math
t^{\otimes}_{< i+1}(s\otimes u)=t_i(s)\otimes t^{\otimes}_{< i}(u)\qquad(s\in S_i,\ u\in S^{\otimes}_{< i}).
```
Then, with $`g=(t_i(f_i))_{i\in\mathbb N}`$,
```math
t^{\otimes}_{< j}\bigl(f^{\otimes}_{< j}\bigr)=g^{\otimes}_{< j}.
```

## Proof

Induct on $`j`$: for $`j=0`$ both sides are $`1\in\mathbb C`$, and for the step the defining rule gives $`t^{\otimes}_{< j+1}(f_j\otimes f^{\otimes}_{< j})=t_j(f_j)\otimes t^{\otimes}_{< j}(f^{\otimes}_{< j})=g_j\otimes g^{\otimes}_{< j}=g^{\otimes}_{< j+1}`$, with $`g_j=t_j(f_j)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L141-L141)

```lean
@[simp] lemma TensorChain.map_pure j : map t j (pure f j) = pure (t · (f _)) j := lift_pure ..
```
