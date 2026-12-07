---
type: lemma
title: "Schur matrices of entrywise integral families are nonexpansive"
status: draft
source:
  kind: note
depends_on: [grh_schur_map]
uses_definitions: [grh_fits_ranks, grh_schur_2, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_schur_mulVec_le"
  module: "Lib.GLn.Dual.ClassSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/Dual/ClassSum.lean"
  lines: "26-28"
  statement_hash: "e34818ea4ae1"
  proof_hash: "3c65fa68a0bd"
---

## Statement

Let $`\Phi`$, $`N`$, and $`n`$ be finite sets, let $`L`$ be an ultrametric normed field, and let $`k_p\colon\Phi\to\mathbb N\to\mathbb N`$. Assume that for every $`\tau\in\Phi`$ one has $`|N|\le |n|`$ and $`k_p(\tau,h)=0`$ for every natural number $`h`$ with $`|N|< h<|n|`$.

For $`D=N,n`$, write $`I_D=I_{\tau\mapsto D,k_p}`$ for the set of [families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md) for the constant row family $`\tau\mapsto D`$. An element of $`I_D`$ chooses, for each $`\tau`$, a filling from the selected standard tableau set with row set $`D`$, heights $`h<|D|`$, and multiplicities $`k_p(\tau,h)`$. Let $`A=(A_\tau)_{\tau\in\Phi}`$ be a family of $`n\times N`$ matrices over $`L`$ such that $`\|A_\tau(i,j)\|\le 1`$ for all $`\tau\in\Phi`$, $`i\in n`$, and $`j\in N`$. Then for every $`v\colon I_N\to L`$, the [Schur matrix](../definitions/grh_schur_2.md) $`S_{k_p}(A)`$, with rows indexed by $`I_n`$ and columns indexed by $`I_N`$, satisfies

```math
\bigl\|S_{k_p}(A)v\bigr\|_\infty\le \|v\|_\infty.
```

The vector norms are the supremum norms, with value zero on an empty index set.

## Proof

By the ultrametric inequality the elements of norm at most $`1`$ form a subring $`\mathcal O`$ of $`L`$, and [Schur matrices commute with extension of coefficients](./grh_schur_map.md) (the rank hypotheses say that $`\tau\mapsto n`$ fits $`\tau\mapsto N`$ for $`k_p`$), so $`S_{k_p}(A)`$ is the image of a Schur matrix over $`\mathcal O`$ and all its entries have norm at most $`1`$. The ultrametric inequality then bounds each coordinate of $`S_{k_p}(A)v`$ by $`\|v\|_\infty`$, also when an index set is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/Dual/ClassSum.lean#L26-L28)

```lean
lemma norm_schur_mulVec_le (F : FitsRanks N n kp) {A : _ → Matrix n N L} (h : ∀ τ i j, ‖A τ i
  j‖ ≤ 1) v : ‖schur kp A *ᵥ v‖ ≤ ‖v‖ := one_mul ‖v‖ ▸ norm_mulVec_le (congr($(schur_map F
  (⟨_, h · · ·⟩) NormedField.valuation.integer.subtype) · · ∈ _).ge (Subtype.prop _)) v
```
