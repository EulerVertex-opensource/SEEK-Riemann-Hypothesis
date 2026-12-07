---
type: lemma
title: "Expansion of matrix functions in additive trace characters"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "exists_sum_smul_addChar_trace_eq"
  module: "Lib.Weil.GaussSum.LocalHomUnit"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/LocalHomUnit.lean"
  lines: "64-66"
---

## Statement

Let $`R`$ be a finite commutative ring, let $`\psi : R \to \mathbb{C}^\times`$ be a primitive additive character of $`R`$, let $`N`$ and $`a`$ be finite index sets, and let $`f : M_{N \times a}(R) \to \mathbb{C}`$ be any function. Then there exists a coefficient function $`c : M_{a \times N}(R) \to \mathbb{C}`$ such that for all $`y \in M_{N \times a}(R)`$,

```math
\sum_{u \in M_{a \times N}(R)} c(u)\,\psi(\mathrm{tr}(y u)) = f(y).
```

## Proof

Define $`g(t) = f(-t) / |M_{a \times N}(R)|`$ for $`t \in M_{N \times a}(R)`$. The denominator is positive because the matrix space contains the zero matrix. Take $`c = \mathrm{matrixFourier}_\psi(g)`$, given by the following sum for $`u \in M_{a \times N}(R)`$. [Lean definition of `matrixFourier`, lines 31–32](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L31-L32)

```math
c(u) = \sum_{t \in M_{N \times a}(R)} g(t)\,\psi(\mathrm{tr}(ut)).
```

Applying [matrix Fourier inversion (`matrixFourier_matrixFourier`), lines 56–59](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L56-L59) to $`g`$ gives

```math
\sum_{u \in M_{a \times N}(R)} c(u)\,\psi(\mathrm{tr}(yu)) = \mathrm{matrixFourier}_\psi(\mathrm{matrixFourier}_\psi(g))(y) = g(-y)\,|M_{a \times N}(R)| = f(y).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/LocalHomUnit.lean#L64-L66)

```lean
lemma exists_sum_smul_addChar_trace_eq : ∃ c : Matrix a N R → ℂ, ∑ u, c u • (ψ <| trace <| · * u) =
  f := ⟨_, funext (by simpa using!
  matrixFourier_matrixFourier hψ fun t ↦ f (-t) / Fintype.card (Matrix a N R))⟩
```
