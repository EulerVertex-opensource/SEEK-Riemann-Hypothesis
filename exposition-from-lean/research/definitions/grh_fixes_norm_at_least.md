---
type: definition
title: "Fixing nonzero frame vectors at places of prescribed norm product"
status: draft
depends_on: [grh_vector_fixer, grh_g_res, grh_split_gram, grh_lat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.FixesNormAtLeast"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "33-34"
  statement_hash: "392d50bccfd1"
  proof_hash: "413d51ae23dc"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`\mathfrak s`$ be a shape with $`\varrho`$ hyperbolic planes and middle index set $`\kappa\sqcup\{z\}`$, and let $`S`$ be a filling datum of shape $`\mathfrak s`$ over $`E`$. For $`i\in\{0,1\}`$, write $`g_i`$ for the $`i`$-th level prime of $`S`$ and $`\mathcal P_i`$ for the set of chosen places of $`S`$ over $`g_i`$. Each $`w\in\mathcal P_i`$ has norm $`g_i`$. Write $`k_w`$ for the residue field of the ring of integers of the completion $`E_w`$ and $`B`$ for the full basis index set $`\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, with the two copies of $`\{0,\ldots,\varrho-1\}`$ distinguished. Let $`s=(s_{i,w})_{i\in\{0,1\},\,w\in\mathcal P_i}`$ belong to the [residue-field group](grh_g_res.md) $`\mathsf G_S=\prod_{i\in\{0,1\}}\prod_{w\in\mathcal P_i}\mathrm{GL}_{B}(k_w)`$ and let $`x\in\mathbb N`$.

Let $`M_w`$ be the matrix over $`k_w`$ whose columns are the standard basis vectors indexed by the frame $`(e_1,\ldots,e_{\varrho},z)`$ in the full basis. Let $`J_w=J_{T^{\mathrm{lat}}_{S,k_w}}`$ be the invertible lattice Gram matrix: the [split Gram matrix](grh_split_gram.md) whose middle block is the [middle Gram matrix in the lattice basis](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,k_w}`$ over $`k_w`$. Define the two actions by

```math
T_{i,w,\mathrm{false}}=s_{i,w},\qquad T_{i,w,\mathrm{true}}=J_w^{-1}(s_{i,w}^{-1})^{\mathsf T}J_w.
```

The Boolean value $`\mathrm{false}`$ selects the action at the chosen place $`w`$, and $`\mathrm{true}`$ selects the inverse-adjoint action representing the conjugate place.

We say that $`s`$ fixes frame vectors at norm at least $`x`$ when there exists a finite subset $`A\subseteq (\bigsqcup_{i\in\{0,1\}}\mathcal P_i)\times\{\mathrm{false},\mathrm{true}\}`$ such that

```math
x\le \prod_{((i,w),\epsilon)\in A}g_i
\quad\text{and}\quad
\forall ((i,w),\epsilon)\in A\;\exists v\in k_w^{\{0,\ldots,\varrho\}}\setminus\{0\},\qquad T_{i,w,\epsilon}M_wv=M_wv.
```

Each selected pair contributes one factor $`g_i`$. If both Boolean values are selected for the same $`(i,w)`$, that place contributes two factors, and the vector may be chosen independently for each value. The empty set has product $`1`$ and imposes no vector condition, so the predicate holds for every $`s`$ when $`x\le 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L33-L34)

```lean
/-- For some finite set of primes w or w̄ above g with product of norms at least x, s fixes
modulo each a nonzero vector of the span of the frame. -/
def Filling.FixesNormAtLeast s x := ∃ A : Finset ((Σ i, S.chosenPlaces i) × _), x ≤ ∏ p ∈ A,
  S.levelPrime p.1.1 ∧ ∀ p ∈ A, ∃ v, s ∈ S.vectorFixer p.1.2 (p.2, v)
```
