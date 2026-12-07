---
type: lemma
title: "The real multiplier of a block-diagonal unitary matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_real_multiplier]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realMultiplier_blockU"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "190-190"
  statement_hash: "12882f1c50d6"
  proof_hash: "da72f9373716"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$, and let $`T`$ be a finite index set. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ over $`\mathbb C`$ and let $`U(J_\varepsilon)=\{g\in\mathrm{GL}_{\iota}(\mathbb C):g^*J_\varepsilon g=J_\varepsilon\}`$ be the indefinite unitary group, where $`g^*`$ is the conjugate transpose. For every family $`u\colon T\to U(J_\varepsilon)`$, let $`\bigoplus_{\tau\in T}u(\tau)`$ be the block-diagonal matrix on $`T\times\iota`$ with blocks $`u(\tau)`$, viewed in $`U(J_{\widetilde\varepsilon})`$ for $`\widetilde\varepsilon(\tau,i)=\varepsilon_i`$. For any sign vector $`\eta`$ and $`g\in U(J_\eta)`$, let $`\Delta_\infty(g)`$ be the [real multiplier](../definitions/grh_real_multiplier.md), the complex conjugate of the determinant of the principal submatrix on the indices with sign $`-1`$. Then the following equality holds in $`\mathbb C`$.

```math
\Delta_\infty\Bigl(\bigoplus_{\tau\in T}u(\tau)\Bigr)
=\prod_{\tau\in T}\Delta_\infty(u(\tau)).
```

The determinant of the empty matrix and the empty product are both $`1`$.

## Proof

With $`I_-=\{i:\varepsilon_i=-1\}`$, the indices of $`\bigoplus_\tau u(\tau)`$ with sign $`-1`$ are $`T\times I_-`$, and the corresponding principal submatrix is block diagonal with blocks $`u(\tau)[I_-,I_-]`$. The determinant of a block-diagonal matrix is the product of the determinants of its blocks, and complex conjugation is multiplicative, which gives the identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L190-L190)

```lean
lemma realMultiplier_blockU : realMultiplier (blockU u) = ∏ τ, realMultiplier (u τ) := by simp
```
