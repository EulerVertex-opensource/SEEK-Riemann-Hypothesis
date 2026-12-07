---
type: definition
title: "Sign function on two disjoint copies of a type"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hypSigns"
  module: "Lib.Weil.MixedModel.HyperbolicSpace"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/HyperbolicSpace.lean"
  lines: "14-14"
  statement_hash: "54eac5f040b6"
  proof_hash: "182456b48516"
---

## Statement

For any set $`p`$, let $`p\sqcup p`$ be the disjoint union of two copies of $`p`$, with injections $`\iota_L`$ and $`\iota_R`$. We write $`s_p^{\pm}\colon p\sqcup p\to\mathbb Z^\times`$ for the signs of the hyperbolic space, where $`\mathbb Z^\times`$ is the group of multiplicative units of $`\mathbb Z`$, defined for every $`x\in p`$ by

```math
s_p^{\pm}(\iota_L(x))=1,\qquad
s_p^{\pm}(\iota_R(x))=-1.
```

The unit $`1`$ has integer value and inverse both equal to $`1`$. The unit $`-1`$ has integer value and inverse both equal to $`-1`$. In each case the value and inverse multiply to $`1`$ in both orders.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/HyperbolicSpace.lean#L14-L14)

```lean
/-- The sign function on two copies of p that is +1 on the first copy and −1 on the second. -/
abbrev hypSigns p : p ⊕ p → ℤˣ := 1 ⊕ᵥ -1
```
