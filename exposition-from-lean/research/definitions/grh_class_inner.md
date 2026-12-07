---
type: definition
title: "Averaged conjugate pairing of complex-valued functions"
status: draft
depends_on: [grh_fin_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "classInner"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "78-78"
  statement_hash: "754aaa608dc3"
  proof_hash: "71490a9eb484"
---

## Statement

For any set $`G`$ and functions $`f,h\colon G\to\mathbb C`$, we write $`\langle f,h\rangle_G`$ for the complex number
```math
\langle f,h\rangle_G=\frac{\sum_{g\in G}\overline{f(g)}\,h(g)}{\#G}.
```
Here $`\overline{f(g)}`$ is complex conjugation. The numerator is the sum over the support of $`g\mapsto\overline{f(g)}h(g)`$, with the convention that it is $`0`$ when the support is infinite. The denominator $`\#G`$ is the cardinality of $`G`$ as a natural number, with $`\#G=0`$ when $`G`$ is infinite, viewed in $`\mathbb C`$. Equivalently, $`\langle f,h\rangle_G=\mathbb E_{g\in G}\overline{f(g)}h(g)`$ is the [average](grh_fin_mean.md) of $`\overline{f(g)}h(g)`$ over $`G`$. When $`G`$ is finite and nonempty, the numerator is the ordinary sum over all elements of $`G`$, so the quotient is the average of $`\overline{f(g)}h(g)`$. When $`G`$ is empty or infinite, $`\#G=0`$ and, with the convention that division by zero gives zero, the value is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L78-L78)

```lean
/-- The inner product ⟨f, h⟩ of complex functions on a finite set: the average over g of conj
f(g) · h(g). -/
noncomputable def classInner := finMean fun g ↦ starRingEnd ℂ (f g) * h g
```
