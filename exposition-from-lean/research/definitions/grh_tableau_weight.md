---
type: definition
title: "Multiplicity of a row label in a tableau at a place"
status: draft
depends_on: [grh_weyl_index_fam, grh_is_std_tableau_set]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tableauWeight"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "184-184"
  statement_hash: "a99c3780b6d0"
  proof_hash: "9aa9ce4442bb"
uses_definitions: []
---

## Statement

Let $`\Phi`$ be a set of places, let $`n_\tau`$ be a finite set of row labels for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\to(\mathbb N\to\mathbb N)`$ give the column multiplicities. Write $`r_\tau=|n_\tau|`$ and $`\mathrm{Fin}(d)=\{0,\ldots,d-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$.

A family $`i=(i_\tau)_\tau`$ in the set $`I_{n,\kappa}`$ of [families of chosen standard tableaux](grh_weyl_index_fam.md) supplies, at each $`\tau\in\Phi`$, a filling $`T_\tau`$ that belongs to the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) for fillings with row set $`n_\tau`$, height bound $`r_\tau`$, and multiplicities $`\kappa(\tau)`$. If no finite set satisfies the condition, the choice is an arbitrary finite set. The filling $`T_\tau`$ assigns a label $`T_\tau(h,j,s)\in n_\tau`$ to each position $`s\in\mathrm{Fin}(h)`$ of each column $`j\in\mathrm{Fin}(\kappa(\tau)(h))`$ of height $`h\in\mathrm{Fin}(r_\tau)`$.

For such a family $`i`$, a place $`\tau\in\Phi`$, and a label $`a\in n_\tau`$, we write $`\mathrm{wt}_i(\tau,a)`$ for the natural number

```math
\mathrm{wt}_i(\tau,a)
=\sum_{h\in\mathrm{Fin}(r_\tau)}
 \sum_{j\in\mathrm{Fin}(\kappa(\tau)(h))}
 \bigl|\{s\in\mathrm{Fin}(h):T_\tau(h,j,s)=a\}\bigr|.
```

Each occurrence of $`a`$ contributes one, and an empty sum contributes zero.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L184-L184)

```lean
/-- For a family i of fillings, a place τ and a row a, the number of entries of the filling i_τ
equal to a. -/
def tableauWeight {κ} (i : WeylIndexFam n κ) τ a := ∑ h, ∑ j, #{s | (i τ).1 h j s = a}
```
