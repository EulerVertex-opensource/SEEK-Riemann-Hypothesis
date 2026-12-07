---
type: lemma
title: "Hadamard’s determinant inequality for complex positive semidefinite matrices"
status: draft
source:
  kind: note
depends_on: [grh_fischer_det_inequality]
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "hadamard_det_inequality"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "125-128"
---

## Statement

Let $`k \in \mathbb{N}`$ and let $`z \in M_k(\mathbb{C})`$ be a positive semidefinite complex matrix. Then

```math
|\det z| \le \prod_{i=0}^{k-1} |z_{i,i}|.
```

## Proof

We proceed by induction on $`k`$. For $`k = 0`$, both sides equal $`1`$. For $`k = m + 1`$, reindex the rows and columns of $`z`$ via the block decomposition $`\mathrm{Fin} m \oplus \mathrm{Fin} 1 \simeq \mathrm{Fin}(m+1)`$, which leaves $`\det z`$ unchanged. By [Fischer’s determinant inequality](../assets/grh_fischer_det_inequality.md) applied to this $`2 \times 2`$ block decomposition of the positive semidefinite matrix $`z`$, $`|\det z|`$ is bounded above by the product of the moduli of the determinants of the $`m \times m`$ upper-left principal submatrix and the $`1 \times 1`$ lower-right entry $`z_{m,m}`$. Both diagonal blocks are principal submatrices of $`z`$ and hence remain positive semidefinite, so applying the induction hypothesis to the $`m \times m`$ block yields the inequality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L125-L128)

```lean
lemma hadamard_det_inequality {k} {z : Matrix (Fin k) _ ℂ} (h : z.PosSemidef) : ‖z.det‖ ≤ ∏ i, ‖z i
  i‖ := by induction' k with m i <;> simp [prod_univ_add, prod_univ_zero]
           grw [← det_reindex_self (@finSumFinEquiv m 1).symm, fischer_det_inequality,
             i]; aesop; repeat apply h.submatrix
```
