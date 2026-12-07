---
type: lemma
title: "Diagram weight under a compatible increase in ranks"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_diagram_weight, grh_rank_at, grh_schur_det_exp, grh_fits_ranks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.diagramWeight_eq_of_fitsRanks"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "140-143"
  statement_hash: "8267e55bf7f3"
  proof_hash: "dff022e32915"
---

## Statement

Let $`\Phi`$ be a finite set. For each $`\tau\in\Phi`$, let $`n_\tau`$ and $`n'_\tau`$ be finite sets with cardinalities $`r_\tau=|n_\tau|`$ and $`r'_\tau=|n'_\tau|`$, respectively. Let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Assume that for every $`\tau\in\Phi`$, $`r_\tau\le r'_\tau`$ and $`\kappa(\tau,h)=0`$ for every $`h\in\mathbb N`$ with $`r_\tau< h< r'_\tau`$; that is, $`n'`$ [fits](../definitions/grh_fits_ranks.md) $`n`$ for $`\kappa`$.

For $`(\tau,i)\in\Phi\times\mathbb N`$, let $`\delta_{(\tau,i)}`$ be the finitely supported function on $`\Phi\times\mathbb N`$ that takes the value $`1`$ at $`(\tau,i)`$ and $`0`$ elsewhere. For any $`N\colon\Phi\to\mathbb N`$, the [diagram weight](../definitions/grh_diagram_weight.md) is

```math
\lambda_{N,\kappa}=\sum_{\tau\in\Phi}\sum_{0\le h< N(\tau)}\kappa(\tau,h)\sum_{0\le i< h}\delta_{(\tau,i)}.
```

The inner indices are natural numbers, empty sums are zero, and multiplication by a natural number denotes repeated addition. Let $`e^{\mathrm{sch}}_\tau`$ be the [Schur determinant exponent](../definitions/grh_schur_det_exp.md): $`e^{\mathrm{sch}}_\tau=\kappa(\tau,r_\tau)`$ if $`r_\tau< r'_\tau`$ and $`e^{\mathrm{sch}}_\tau=0`$ otherwise. Then, as an equality of finitely supported functions $`\Phi\times\mathbb N\to\mathbb N`$,

```math
\lambda_{r',\kappa}=\lambda_{r,\kappa}+\sum_{\tau\in\Phi}e^{\mathrm{sch}}_\tau\sum_{0\le i< r_\tau}\delta_{(\tau,i)}.
```

## Proof

For each $`\tau`$, split the sum over $`h< r'_\tau`$ in $`\lambda_{r',\kappa}`$ into the part $`h< r_\tau`$, which gives $`\lambda_{r,\kappa}`$, and the part $`r_\tau\le h< r'_\tau`$. Since $`\kappa(\tau,h)=0`$ for $`r_\tau< h< r'_\tau`$, the second part is $`\kappa(\tau,r_\tau)\sum_{i< r_\tau}\delta_{(\tau,i)}=e^{\mathrm{sch}}_\tau\sum_{i< r_\tau}\delta_{(\tau,i)}`$ when $`r_\tau< r'_\tau`$, and it is empty when $`r_\tau=r'_\tau`$, where $`e^{\mathrm{sch}}_\tau=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L140-L143)

```lean
lemma PolyRep.diagramWeight_eq_of_fitsRanks : diagramWeight (rankAt n') κ =
  diagramWeight (rankAt n) κ + ∑ τ, schurDetExp n n' κ τ • (range (rankAt n τ)).sum
  (.single ⟨τ, ·⟩ 1) := .trans (sum_congr _ _ fun τ ↦ by grind [zero_smul, schurDetExp,
  sum_eq_ite (rankAt n τ), sum_range_add_sum_Ico _ (h τ).1]) sum_add_distrib
```
