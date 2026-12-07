---
type: definition
title: "Absence of nonzero multiples near $0$, $b$, and $-b$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.NoMultipleNear"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "30-30"
  statement_hash: "6131a48ca18d"
  proof_hash: "bb88f774b4b2"
---

## Statement

For $`p,n\in\mathbb N`$ and $`b\in\mathbb Z`$, let $`W_n(i)=([-n,n]\cap\mathbb Z)\cup([i-n,i+n]\cap\mathbb Z)`$ for each $`i\in\mathbb Z`$. Both intervals include their endpoints, and $`n`$ is viewed as an integer. We say that no nonzero multiple of $`p`$ lies within $`n`$ of $`0`$, $`b`$ or $`-b`$ if

```math
\forall y\in W_n(b)\cup W_n(-b),\qquad p\mid y\ \Longrightarrow\ y=0.
```

Divisibility is in $`\mathbb Z`$, with $`p`$ viewed as an integer. The definition applies to every natural number $`p`$, including $`p=0`$, for which the condition holds because $`0\mid y`$ exactly when $`y=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L30-L30)

```lean
/-- The prime-to-p gap condition: p divides no nonzero integer within distance n of 0, b or −b. -/
def NoMultipleNear (p n : ℕ) b := ∀ y ∈ twoWindows n b ∪ twoWindows n (-b), ↑p ∣ y → y = 0
```
