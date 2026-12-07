---
type: definition
title: "Reindexing isomorphism of unitary groups"
status: draft
depends_on: [grh_reindex_gl]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "U.reindex"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "136-137"
  statement_hash: "7ef47ae778e8"
  proof_hash: "dd09b2f7a3b0"
---

## Statement

Let $`m`$ and $`n`$ be finite index sets, let $`R`$ be a commutative ring with involution $`\star`$, and let $`e\colon m\to n`$ be a bijection. Let $`J`$ be an $`m\times m`$ matrix over $`R`$ and $`J'`$ an $`n\times n`$ matrix over $`R`$. Assume that $`J'_{ab}=J_{e^{-1}(a),e^{-1}(b)}`$ for all $`a,b\in n`$.

For a matrix $`K`$ indexed by $`I\times I`$, write $`U(K)=\{g\in\mathrm{GL}_I(R)\mid g^\dagger K g=K\}`$, where $`\mathrm{GL}_I(R)`$ is the group of units of the matrix ring and $`(g^\dagger)_{ij}=\star(g_{ji})`$. We write $`e_*\colon U(J)\to U(J')`$ for the multiplicative isomorphism with forward and inverse maps given by

```math
(e_*g)_{ab}=g_{e^{-1}(a),e^{-1}(b)}\quad(a,b\in n),\qquad
(e_*^{-1}k)_{ij}=k_{e(i),e(j)}\quad(i,j\in m).
```

Relabelling commutes with conjugate transpose and preserves matrix multiplication by reindexing its finite sum. It therefore carries the equation $`g^\dagger Jg=J`$ to the defining equation for $`U(J')`$, and reverse relabelling carries that equation back. The two formulas undo one another, and multiplication is preserved by $`e_*`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L136-L137)

```lean
/-- For a bijection e of index sets carrying the matrix J to J', the group isomorphism U(J) ≅
U(J') relabelling rows and columns along e. -/
def U.reindex (e : m ≃ n) {J : Matrix m m R} {J'} (h : J.submatrix e.symm e.symm = J' := by simp) :
    U J ≃* U J' := ⟨(reindexGL e).subtypeEquiv (h ▸ by simp [← ext_iff, reindex_equiv e]), by simp⟩
```
