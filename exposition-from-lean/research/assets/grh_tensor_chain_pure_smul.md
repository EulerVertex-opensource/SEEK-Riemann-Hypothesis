---
type: lemma
title: "Rescaling the factors of a pure tensor in a tensor chain"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_tensor_chain_pure, grh_tensor_chain]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TensorChain.pure_smul"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "143-145"
  statement_hash: "abb5530b75fd"
  proof_hash: "e44f07a2f882"
---

## Statement

Let $`(S_j)_{j\in\mathbb N}`$ be a family of complex vector spaces. Put $`S^{\otimes}_{<0}=\mathbb C`$ and $`S^{\otimes}_{< j+1}=S_j\otimes_{\mathbb C}S^{\otimes}_{< j}`$, the [tensor chain](../definitions/grh_tensor_chain.md). For $`u\in\prod_j S_j`$, the [pure tensor](../definitions/grh_tensor_chain_pure.md) $`u^{\otimes}_{< j}\in S^{\otimes}_{< j}`$ is $`(L_{j-1}\circ\cdots\circ L_0)(1)`$, where $`L_i\colon S^{\otimes}_{< i}\to S^{\otimes}_{< i+1}`$ is $`v\mapsto u_i\otimes v`$. Thus $`u^{\otimes}_{<0}=1`$ and $`u^{\otimes}_{< j+1}=u_j\otimes u^{\otimes}_{< j}`$. Let $`f,g\in\prod_j S_j`$, $`c\colon\mathbb N\to\mathbb C`$ and $`m\in\mathbb N`$. If $`g_j=c_jf_j`$ for all $`j< m`$, then

```math
g^{\otimes}_{< m}=\Bigl(\prod_{j< m}c_j\Bigr)f^{\otimes}_{< m}\quad\text{in }S^{\otimes}_{< m}.
```

## Proof

Induct on $`m`$ using the recursion $`u^{\otimes}_{< m+1}=u_m\otimes u^{\otimes}_{< m}`$: for $`m=0`$ both sides are $`1`$, and for the step, $`(c_mf_m)\otimes\bigl((\prod_{j< m}c_j)f^{\otimes}_{< m}\bigr)=(\prod_{j< m+1}c_j)(f_m\otimes f^{\otimes}_{< m})`$ by bilinearity of the tensor product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L143-L145)

```lean
lemma TensorChain.pure_smul (c : ℕ → ℂ) m : (∀ j < m, g j = c j • f j) → pure g m =
  (range m).prod c • pure f m := m.rec (by aesop) fun m i h ↦ by
  erw [prod_range_succ_comm, ← smul_tmul_smul, ← h, ← i] <;> bound
```
