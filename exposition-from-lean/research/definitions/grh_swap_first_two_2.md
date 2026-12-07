---
type: definition
title: "Exchanging the first two summands of a disjoint union"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "swapFirstTwo"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "85-86"
  statement_hash: "bab4c6b64b23"
  proof_hash: "0bfd82e48e9c"
---

## Statement

For sets $`a,b,n`$, we write $`a\sqcup(n\sqcup b)\cong n\sqcup(a\sqcup b)`$ for the bijection given below. No finiteness or nonemptiness assumptions are required. Write $`\iota_L`$ and $`\iota_R`$ for the left and right injections into the disjoint union at each level.

The forward map $`f`$ is given, for $`x\in a`$, $`y\in n`$, and $`z\in b`$, by

```math
\begin{aligned}
f(\iota_L x)&=\iota_R(\iota_L x),\\
f(\iota_R(\iota_L y))&=\iota_L y,\\
f(\iota_R(\iota_R z))&=\iota_R(\iota_R z).
\end{aligned}
```

The inverse map $`g`$ is given by

```math
\begin{aligned}
g(\iota_L y)&=\iota_R(\iota_L y),\\
g(\iota_R(\iota_L x))&=\iota_L x,\\
g(\iota_R(\iota_R z))&=\iota_R(\iota_R z).
\end{aligned}
```

The two maps are mutually inverse: $`g(f(u))=u`$ for every $`u\in a\sqcup(n\sqcup b)`$ and $`f(g(v))=v`$ for every $`v\in n\sqcup(a\sqcup b)`$. The bijection is the composite of the inverse associativity bijection, the exchange of $`a`$ and $`n`$ on the left summand together with the identity on $`b`$, and the associativity bijection that restores right parentheses.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L85-L86)

```lean
/-- The bijection a⊕(n⊕b) → n⊕(a⊕b) that exchanges the first two summands. -/
def swapFirstTwo : a ⊕ n ⊕ b ≃ n ⊕ a ⊕ b := (sumAssoc ..).symm.trans
    (((sumComm ..).sumCongr (.refl _)).trans (sumAssoc ..))
```
