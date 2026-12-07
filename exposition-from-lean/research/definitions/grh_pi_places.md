---
type: definition
title: "Finite places dividing the chosen algebraic integer $\\pi$"
status: draft
depends_on: [grh_data_e, grh_data_pi]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.piPlaces"
  module: "New.Columns.ColumnDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ColumnDefs.lean"
  lines: "25-26"
  statement_hash: "5e972649e32c"
  proof_hash: "e98b490f4027"
uses_definitions: [grh_fin_place]
---

## Statement

For every parameter record $`P`$ and admissible datum $`D\in\mathrm{Data}(P)`$, let $`E`$ be the [CM field attached](grh_data_e.md) to $`D`$ and let $`\mathcal O_E`$ be its ring of integers. Write $`\pi\in\mathcal O_E`$ for the [chosen nonzero algebraic integer](grh_data_pi.md) satisfying $`\pi\overline{\pi}=N`$, with complex conjugation on $`\mathcal O_E`$ and the chosen prime level $`N`$ of $`D`$ viewed in $`\mathcal O_E`$. A finite place $`w`$ of $`E`$ corresponds to a height-one prime ideal $`\mathfrak p_w`$ of $`\mathcal O_E`$. We write $`\mathcal P_{\pi}`$ for the set of finite places dividing $`\pi`$:

```math
\mathcal P_{\pi}=\{w\in\Sigma_f: (\pi)\subseteq\mathfrak p_w\},
```

where $`\Sigma_f`$ is the set of finite places of $`E`$.

Thus $`w`$ belongs to this finite set exactly when $`\pi\in\mathfrak p_w`$. The principal ideal $`(\pi)`$ is nonzero because $`\pi\ne0`$, so it has only finitely many prime ideal factors. Each place occurs once, regardless of its exponent in the ideal factorization.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ColumnDefs.lean#L25-L26)

```lean
/-- The finite set of primes w of E dividing π = `Data.π`, where ππ̄ = N (`Data.π_mul_star`). -/
def piPlaces : Finset (FinPlace D.E) :=
  (finite_factors (span_singleton_eq_bot.ne.2 D.π_ne_zero)).toFinset
```
