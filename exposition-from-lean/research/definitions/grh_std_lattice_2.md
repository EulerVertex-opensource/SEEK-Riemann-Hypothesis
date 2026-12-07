---
type: definition
title: "The standard lattice of finite adelic vectors"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "stdLattice"
  module: "Lib.Weil.Construction.FiniteHeisenberg"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FiniteHeisenberg.lean"
  lines: "17-18"
  statement_hash: "5daa23551286"
  proof_hash: "9e995184db1d"
uses_definitions: [grh_af]
---

## Statement

Let $`E`$ be a number field and let $`\iota`$ be any index type. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. For each finite place $`w`$ of $`E`$, corresponding to a nonzero prime ideal of the ring of integers $`\mathcal O_E`$, let $`E_w`$ be the completion, let $`\mathcal O_w`$ be its ring of integers, and let $`\mathrm{ev}_w\colon\mathbb A_{E,f}\to E_w`$ be the component map. Write $`\Sigma_f`$ for the set of finite places of $`E`$, and define the subring of everywhere integral finite adeles by
```math
\widehat{\mathcal O}_E=\bigcap_{w\in\Sigma_f}\mathrm{ev}_w^{-1}(\mathcal O_w).
```
We write $`\widehat{\mathcal O}_E^{\,\iota}`$ for the standard lattice: the additive subgroup of the function space $`\iota\to\mathbb A_{E,f}`$ with underlying set
```math
\{v\colon\iota\to\mathbb A_{E,f}\mid \forall i\in\iota,\ v(i)\in\widehat{\mathcal O}_E\}.
```
Thus membership requires $`\mathrm{ev}_w(v(i))\in\mathcal O_w`$ for every index $`i`$ and every finite place $`w`$. The subgroup contains the zero function and is closed under pointwise addition and negation because each $`\mathcal O_w`$ is a subring and each $`\mathrm{ev}_w`$ is a ring homomorphism. If $`\iota`$ is empty, the set consists of the unique empty function.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FiniteHeisenberg.lean#L17-L18)

```lean
/-- The standard lattice Ô^ι, as an additive subgroup of the finite adelic vectors indexed by ι. -/
def _root_.stdLattice (E ι : Type _) [Field E] [NumberField E] :
    AddSubgroup (ι → 𝔸f E) := (intVectors (Ô E) ι).toAddSubgroup
```
