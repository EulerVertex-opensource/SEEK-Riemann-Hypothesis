---
type: lemma
title: "Multiplication of finite Kronecker products"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_kronecker_pi]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "kroneckerPi_mul"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "29-30"
---

## Statement

Let $`R`$ be a commutative ring, let $`S`$ be a finite index set, and for each $`s \in S`$ let $`a_s, b_s, c_s`$ be index types with $`b_s`$ finite, and let $`A_s \in M_{a_s \times b_s}(R)`$ and $`B_s \in M_{b_s \times c_s}(R)`$. Then the [Kronecker product](../definitions/grh_kronecker_pi.md) is multiplicative:

```math
\mathrm{kroneckerPi}(s \mapsto A_s B_s) = \mathrm{kroneckerPi}(A) \cdot \mathrm{kroneckerPi}(B).
```

## Proof

For any row index $`\beta \in \prod_s a_s`$ and column index $`\alpha \in \prod_s c_s`$, the $`(\beta, \alpha)`$-entry of the left-hand side is $`\prod_{s \in S} \sum_{\gamma_s \in b_s} (A_s)_{\beta(s), \gamma_s} (B_s)_{\gamma_s, \alpha(s)}`$. Expanding the product of sums as a sum over all tuples $`\gamma \in \prod_{s \in S} b_s`$ (by `Finset.prod_univ_sum`) yields $`\sum_{\gamma} \bigl(\prod_s (A_s)_{\beta(s), \gamma(s)}\bigr)\bigl(\prod_s (B_s)_{\gamma(s), \alpha(s)}\bigr)`$, which is the $`(\beta, \alpha)`$-entry of $`\mathrm{kroneckerPi}(A) \cdot \mathrm{kroneckerPi}(B)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L29-L30)

```lean
lemma kroneckerPi_mul [∀ s, Fintype (b s)] (B : ∀ s, Matrix (b s) (c s) R) : kroneckerPi (fun s ↦
  A s * B s) = kroneckerPi A * kroneckerPi B := (by simp [kroneckerPi, entrywise, prod_univ_sum])
```
