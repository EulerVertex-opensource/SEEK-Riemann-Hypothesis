---
type: definition
title: "The integer 2ρᵢ from counts of r-related indices with smaller and larger levels"
status: draft
source:
  kind: note
  location: "Appendix A, item A.573 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "twoRho"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "40-40"
---

## Statement

For an index $`i`$, $`\mathrm{two\,rho}(r,i)`$ is the number of $`r`$-related indices of strictly smaller level minus the number of $`r`$-related indices of strictly larger level.

**Scope and conventions.** Let $`n`$ be a finite type. Let $`l : n \to \mathbb{Z}`$ be a level function. The variables $`J`$ and $`\varepsilon`$ are not used in this definition. Let $`r : n \to n \to \mathrm{Prop}`$ be a relation that is decidable on each pair of indices. The arguments $`r`$ and $`i`$ are the relation and the index, respectively. The count $`\#S`$ is the cardinality of a finite subset, taken over all elements of $`n`$. Decidability is needed to filter by the predicates.

**Definition.** For $`i \in n`$,

```math
\mathrm{two\,rho}(r,i) \;=\; \#\{\, j \in n \mid r(i,j) \wedge l(j) < l(i) \,\} \;-\; \#\{\, j \in n \mid r(i,j) \wedge l(i) < l(j) \,\} \;\in\; \mathbb{Z}.
```

Both cardinalities are natural numbers cast to $`\mathbb{Z}`$ before subtraction, as indicated by the displayed result type $`\mathbb{Z}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L40-L40)

```lean
def twoRho r [DecidableRel r] i := (#{j | r i j ∧ l j < l i} - #{j | r i j ∧ l i < l j} : ℤ)
```
