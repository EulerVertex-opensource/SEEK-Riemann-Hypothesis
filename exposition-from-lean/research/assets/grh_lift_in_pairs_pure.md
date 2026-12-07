---
type: lemma
title: "Composite of paired steps at pure tensors equals composite of single steps"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_lift_in_pairs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "TensorChain.liftInPairs_pure"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "152-153"
  statement_hash: "78dbf6d312e5"
  proof_hash: "dac4640a0af0"
---

## Statement

Let $`(S_j)_{j\in\mathbb N}`$ and $`(M_j)_{j\in\mathbb N}`$ be families of complex vector spaces. For every $`j`$, let $`b_j\colon S_j\to\mathrm{Hom}_{\mathbb C}(M_j,M_{j+1})`$ be complex-linear, and let $`f_j\in S_j`$. Let $`b^{(2)}_i\colon S_{2i}\otimes_{\mathbb C}S_{2i+1}\to\mathrm{Hom}_{\mathbb C}(M_{2i},M_{2(i+1)})`$ be the [two-step transition map](../definitions/grh_lift_in_pairs.md), the linear map sending $`s\otimes s'`$ to $`b_{2i+1}(s')\circ b_{2i}(s)`$. For a family of linear maps $`L_j\colon M_j\to M_{j+1}`$, write $`L_{j-1}\circ\cdots\circ L_0\colon M_0\to M_j`$ for its initial composites, the empty composite at $`j=0`$ being the identity. Put $`P_i=b^{(2)}_i(f_{2i}\otimes f_{2i+1})\colon M_{2i}\to M_{2i+2}`$. Then for every $`p\in\mathbb N`$ and $`x\in M_0`$,

```math
(P_{p-1}\circ\cdots\circ P_0)(x)=\bigl(b_{2p-1}(f_{2p-1})\circ\cdots\circ b_0(f_0)\bigr)(x).
```

The left side is the composite of the first $`p`$ double steps and the right side is the composite of the first $`2p`$ single steps.

## Proof

Induct on $`p`$: for $`p=0`$ both sides are $`x`$, and for the step, evaluating the two-step transition map on a pure tensor gives $`P_p=b_{2p+1}(f_{2p+1})\circ b_{2p}(f_{2p})`$, which is exactly the composite of the two single steps added on the right-hand side when $`p`$ increases by $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L152-L153)

```lean
/-- The composite of the first p double steps (`TensorChain.liftInPairs`) at the pure tensors f_{2i}
⊗ f_{2i+1} agrees at every x with the composite of the first 2p single steps b_j(f_j). -/
lemma TensorChain.liftInPairs_pure p x : compUpTo (liftInPairs b · (f _ ⊗ₜ f _)) p x =
  compUpTo (b · (f _)) _ x := p.rec rfl fun _ ↦ congrArg (_ ∘ _)
```
