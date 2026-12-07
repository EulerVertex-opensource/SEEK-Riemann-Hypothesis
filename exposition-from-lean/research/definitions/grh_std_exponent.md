---
type: definition
title: "Standard exponent family"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.stdExponent"
  module: "Lib.PadicHodge.WachGamma.KisinModuleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachGamma/KisinModuleDefs.lean"
  lines: "198-198"
  statement_hash: "cd13eac0d1e8"
  proof_hash: "8dbf58b5bfae"
---

## Statement

For $`l,a\in\mathbb N`$ and $`u\in\mathbb Z`$, define the standard exponent $`c_l(a,u)`$ by

```math
c_l(a,u)=
\begin{cases}
0 & \text{if } a< l,\\
-u & \text{if } a\ge l.
\end{cases}
```

Here $`l`$ is the threshold and $`a`$ is the index. The value at $`a=l`$ is $`-u`$, with negation taken in $`\mathbb Z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachGamma/KisinModuleDefs.lean#L198-L198)

```lean
/-- The exponent at φ^a E on the line of the jump u that is 0 for a < l and −u for a ≥ l. -/
@[grind] def stdExponent := if a < l then 0 else -u
```
