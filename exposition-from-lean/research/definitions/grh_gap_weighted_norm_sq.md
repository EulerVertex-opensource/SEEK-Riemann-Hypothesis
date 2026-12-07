---
type: definition
title: "Gap-weighted squared norm of a complex matrix"
status: draft
source:
  kind: note
  location: "Appendix A, item A.597 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "gapWeightedNormSq"
  module: "New.DiscreteSeries.GaussianShape"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/DiscreteSeries/GaussianShape.lean"
  lines: "16-16"
---

## Statement

The gap-weighted squared norm is the sum over all index pairs of the squared modulus of the matrix entry, weighted by the absolute difference of the integer weights at those indices.

**Scope and conventions.** Let $`n`$ be a finite type, let $`w : n \to \mathbb{Z}`$ be an integer weight function, and let $`X \in M_{n\times n}(\mathbb{C})`$ be a complex square matrix indexed by $`n`$. The other variables ($`\varepsilon`$, $`l`$, $`\delta`$, $`T`$, $`L`$, $`A`$) do not occur in the definition. The weight difference $`w_i-w_j`$ is an integer. Its absolute value is used as a real factor. The norm $`\|X_{ij}\|`$ is the complex absolute value of the entry, because $`X_{ij}\in\mathbb{C}`$. The gap-weighted squared norm depends on the variables $`w`$ and $`X`$.

**Definition.**

```math
\mathrm{gap\,weighted\,norm\,sq}(w,X) \;:=\; \sum_{i\in n}\sum_{j\in n} |w_i - w_j|\,\|X_{ij}\|^{2} \;=\; \sum_{i,j} |w_i-w_j|\,|X_{ij}|^2 \in \mathbb{R}_{\ge 0}.
```

The outer sum runs over $`i`$ and the inner sum over $`j`$. All terms are nonnegative reals, so the value is a nonnegative real number.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/DiscreteSeries/GaussianShape.lean#L16-L16)

```lean
noncomputable abbrev gapWeightedNormSq := ∑ i, ∑ j, |w i - w j| * ‖X i j‖ ^ 2
```
