---
type: definition
title: "Image of the quadratic integer in the cyclotomic extension"
status: draft
depends_on: [grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.c₀InE"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "268-268"
  statement_hash: "27fdcffd1dd5"
  proof_hash: "23f84b925344"
uses_definitions: []
---

## Statement

Let $`P`$ consist of natural numbers $`N_0`$ and $`d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$. Put $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$, where $`\sqrt d`$ is the nonnegative real square root, and let $`E=E(P,s)`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive root of unity of order $`N_1=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](grh_tower_deg.md) of $`s`$. Write $`\mathcal O_F`$ for the ring of integers of a number field $`F`$, and let $`\iota\colon\mathcal O_K\hookrightarrow\mathcal O_E`$ be the inclusion induced by the specified $`K`$-algebra structure on $`E`$.

The parameter conditions give $`d\equiv 3\pmod 4`$. The element $`c_0=(1+i\sqrt d)/2`$ of $`\mathcal O_K`$ is represented with the monic integral polynomial $`X^2-X+\lfloor(d+1)/4\rfloor`$, whose constant term is computed by division in $`\mathbb N`$ and then viewed as an integer. The image of $`c_0`$ in $`\mathcal O_E`$ is the element

```math
\iota(c_0)=\iota\!\left(\frac{1+i\sqrt d}{2}\right)\in\mathcal O_E.
```

Since the inclusion $`\iota`$ is silent, we denote this element of $`\mathcal O_E`$ again by $`c_0`$, and write $`\iota(c_0)`$ only where the map must be shown.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L268-L268)

```lean
/-- The image of c₀ = (1+√−d)/2 under the inclusion of the ring of integers of K into that of E. -/
abbrev c₀InE P s : 𝓞 (E P s) := c₀ P.d
```
