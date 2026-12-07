---
type: lemma
title: "Evaluation of a tensor-chain lift on a pure tensor"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_tensor_chain_pure, grh_tensor_chain_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TensorChain.lift_pure"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "134-135"
  statement_hash: "50286e977808"
  proof_hash: "247f2220b1a4"
---

## Statement

Let $`(S_i)_{i\in\mathbb N}`$ and $`(M_i)_{i\in\mathbb N}`$ be families of complex vector spaces. For each $`i\in\mathbb N`$, let $`b_i\colon S_i\to\mathrm{Hom}_{\mathbb C}(M_i,M_{i+1})`$ be complex-linear, and choose a family $`f=(f_i)_{i\in\mathbb N}`$ with $`f_i\in S_i`$. For every $`x\in M_0`$ and every $`j\in\mathbb N`$, let $`S^{\otimes}_{<0}=\mathbb C`$ and $`S^{\otimes}_{< i+1}=S_i\otimes_{\mathbb C}S^{\otimes}_{< i}`$. The [pure tensors](../definitions/grh_tensor_chain_pure.md) $`f^{\otimes}_{< i}\in S^{\otimes}_{< i}`$ are given by $`f^{\otimes}_{<0}=1`$ and $`f^{\otimes}_{< i+1}=f_i\otimes f^{\otimes}_{< i}`$. Write $`\ell^x_i\colon S^{\otimes}_{< i}\to M_i`$ for the [tensor-chain lift](../definitions/grh_tensor_chain_lift.md), defined by $`\ell^x_0(c)=cx`$ and by linear extension of $`\ell^x_{i+1}(s\otimes u)=b_i(s)(\ell^x_i(u))`$ for $`s\in S_i`$ and $`u\in S^{\otimes}_{< i}`$. Then

```math
\ell^x_j(f^{\otimes}_{< j})=\bigl(b_{j-1}(f_{j-1})\circ\cdots\circ b_0(f_0)\bigr)(x).
```

For $`j=0`$, the composite on the right is the identity on $`M_0`$.

## Proof

Induct on $`j`$: for $`j=0`$ both sides are $`1\cdot x=x`$, and for the step, $`\ell^x_{j+1}(f_j\otimes f^{\otimes}_{< j})=b_j(f_j)(\ell^x_j(f^{\otimes}_{< j}))`$ by the defining rule on pure tensors, which by the induction hypothesis is the next initial composite applied to $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L134-L135)

```lean
/-- For bilinear maps b_i : S_i × M_i → M_{i+1}, f_i in S_i and x in M_0, the map `TensorChain.lift`
b x j takes the pure tensor f_{j−1} ⊗ ⋯ ⊗ f_0 to (b_{j−1}(f_{j−1}) ∘ ⋯ ∘ b_0(f_0))(x). -/
@[simp] lemma TensorChain.lift_pure x j :
    lift b x j (pure f j) = compUpTo (b · (f _)) j x := j.rec (one_smul ..) fun _ ↦ congrArg _
```
