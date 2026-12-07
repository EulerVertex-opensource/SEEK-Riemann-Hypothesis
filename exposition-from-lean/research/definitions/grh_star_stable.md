---
type: definition
title: "Stability of a finite set of finite places under complex conjugation"
status: draft
depends_on: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Finset.StarStable"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "92-92"
  statement_hash: "120a18f20a47"
  proof_hash: "1c167afdf0a4"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and let $`S`$ be a finite set of [finite places](grh_fin_place.md) of $`E`$, identified with nonzero prime ideals of $`\mathcal O_E`$. Write $`c`$ for complex conjugation on $`\mathcal O_E`$. For a finite place $`w`$ corresponding to a prime ideal $`\mathfrak p_w`$, write $`\overline w`$ for the finite place corresponding to the inverse image $`c^{-1}(\mathfrak p_w)`$. The set $`S`$ is stable under complex conjugation if and only if

```math
\forall w\in S,\quad \overline w\in S.
```

For $`S=\varnothing`$, this condition holds vacuously.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L92-L92)

```lean
/-- The finite set S of finite places of E is stable under complex conjugation. -/
abbrev Finset.StarStable [NumberField.IsCMField E] := Fact (∀ w ∈ S, star w ∈ S)
```
