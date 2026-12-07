---
type: definition
title: "Lower entry mask with matching signs"
status: draft
depends_on: [grh_entry_mask]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lowerMask"
  module: "Lib.DiscreteSeries.Holomorphic.HolomorphicExtension"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean"
  lines: "23-23"
  statement_hash: "234c0029fcea"
  proof_hash: "9d66db184249"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ assign an integer unit ($`+1`$ or $`-1`$) to each index, and let $`o\colon n\to\mathbb Z`$. We write $`\mathrm{pr}^{<}_{\varepsilon,o}`$ for the lower mask, the continuous complex-linear endomorphism of $`M_n(\mathbb C)`$ whose value on a matrix $`A`$ has entries, for every $`i,j\in n`$,

```math
\bigl(\mathrm{pr}^{<}_{\varepsilon,o}(A)\bigr)_{ij}=
\begin{cases}
A_{ij}, & o(j)< o(i)\text{ and }\varepsilon(i)=\varepsilon(j),\\
0, & \text{otherwise}.
\end{cases}
```

Each output coordinate is the corresponding input coordinate projection or the zero map, so the map preserves addition and complex scalar multiplication and is continuous in the usual finite-dimensional matrix topology.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Holomorphic/HolomorphicExtension.lean#L23-L23)

```lean
/-- The complex-linear map on matrices keeping the entries (i,j) with o_j < o_i and ε_i = ε_j
and replacing all other entries by zero. -/
@[simp] noncomputable abbrev lowerMask := entryMask fun i j ↦ o j < o i ∧ ε i = ε j
```
