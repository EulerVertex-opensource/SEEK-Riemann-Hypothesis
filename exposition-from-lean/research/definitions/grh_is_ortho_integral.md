---
type: definition
title: "Orthonormal columns at infinite places and integral entries at finite places"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsOrthoIntegral"
  module: "Lib.Weil.MixedModel.HyperbolicSpace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/HyperbolicSpace.lean"
  lines: "34-36"
  statement_hash: "6f0b9271c5fa"
  proof_hash: "81dee779eee2"
---

## Statement

Let $`E`$ be a number field, let $`m`$ be a finite index set, and let $`n`$ be any index set. Let $`M`$ be an $`m\times n`$ matrix over $`\mathbb A(E)=(V_E^\infty\to\mathbb C)\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$ and $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. For each infinite place $`w`$, let $`M_w`$ be the complex matrix obtained by evaluating the first component of each entry at $`w`$. Write $`M_{ik,f}`$ for the second component of the entry $`M_{ik}`$.

We say that $`M`$ is orthonormal at infinity and integral if both of the following conditions hold:

1. For every infinite place $`w`$ of $`E`$, $`M_w^*M_w=I_n`$, where $`M_w^*`$ is the complex conjugate transpose and $`I_n`$ is the $`n\times n`$ identity matrix. The product sums over the finite row index set $`m`$.
2. For every $`i\in m`$ and $`k\in n`$, $`M_{ik,f}\in\widehat{\mathcal O}_E`$, the subring of finite adeles whose component at every finite place $`v`$ lies in the valuation ring of the completion $`E_v`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/HyperbolicSpace.lean#L34-L36)

```lean
/-- The condition on an adelic matrix M that M_τ* M_τ = 1 at every infinite place τ and that all
entries have integral finite part. -/
@[local simp] def IsOrthoIntegral {E : Type _} [Field E] [NumberField E] {n m : Type _} [Fintype m]
    (M : Matrix m n _) := (∀ w,
  (M.map (evalInf w))ᴴ * M.map (evalInf w) = 1) ∧ ∀ i k, (M i k).2 ∈ Ô E
```
