---
type: definition
title: "Normalized Haar measure on the compact unitary subgroup"
status: draft
depends_on: []
uses_definitions: [grh_max_compact_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "haarK"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "59-59"
  statement_hash: "ce22c32dae2b"
  proof_hash: "6a5a59621da8"
---

## Statement

Let $`n`$ be a finite index set and let $`\varepsilon\colon n\to\mathbb Z^\times=\{-1,1\}`$. Write $`D_\varepsilon=\mathrm{diag}(\varepsilon_i)_{i\in n}`$, with the diagonal entries viewed in $`\mathbb C`$. For a complex matrix $`J`$ indexed by $`n\times n`$, set $`\mathrm U(J)=\{g\in\mathrm{GL}_n(\mathbb C):g^*Jg=J\}`$, where $`g^*`$ is the conjugate transpose. Let $`K_\varepsilon=\mathrm U(D_\varepsilon)\cap\mathrm U(I)`$ be the maximal compact subgroup, viewed as a compact subgroup of $`\mathrm U(D_\varepsilon)`$, with $`I`$ the identity matrix. We write $`dk_\varepsilon`$ for the Haar measure on $`K_\varepsilon`$ normalized by $`dk_\varepsilon(K_\varepsilon)=1`$; the compact set used for the normalization is the whole of $`K_\varepsilon`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L59-L59)

```lean
/-- The Haar measure of total mass one on the compact group K=U(diag ε)∩U(n). -/
def haarK (ε : n → ℤˣ) : MeasureTheory.Measure (maxCompactU ε) := .haarMeasure ⊤
```
