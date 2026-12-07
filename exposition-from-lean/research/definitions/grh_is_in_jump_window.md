---
type: definition
title: "Membership in a low window or a signed far window"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.IsInJumpWindow"
  module: "New.Lift.CokernelKillers"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Lift/CokernelKillers.lean"
  lines: "17-18"
  statement_hash: "a87c5774feff"
  proof_hash: "6a4775d5b27e"
---

## Statement

Let $`\eta,b,W\in\mathbb N`$, let $`\varepsilon\in\mathbb Z^\times`$ be a unit, and let $`U\subseteq\mathbb Z`$ be a finite set. Write $`e\in\{-1,1\}`$ for the integer $`\varepsilon`$. We say that $`U`$ lies in the jump window $`(\eta,\varepsilon,b,W)`$ if every $`u\in U`$ satisfies

```math
(-\eta\le u\le\eta)\quad\lor\quad(e=1\ \land\ b\le u\le b+W)\quad\lor\quad(e=-1\ \land\ b\le -u\le b+W).
```

All inequalities are in $`\mathbb Z`$, with $`\eta,b,W`$ viewed as integers. Both endpoints of each window are included, and the condition holds vacuously when $`U`$ is empty.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Lift/CokernelKillers.lean#L17-L18)

```lean
/-- The condition that the finite set U of integers lies in [−η, η] ∪ ε·[b, b + W], the union of
a low and a far window, for a sign ε. -/
abbrev IsInJumpWindow (η : ℕ) (ε : ℤˣ) (b W : ℕ) (U : Finset ℤ) := ∀ u ∈ U, -η ≤ u ∧ u ≤ η ∨
  ε.1 = 1 ∧ b ≤ u ∧ u ≤ b + W ∨ ε.1 = -1 ∧ b ≤ -u ∧ -u ≤ b + W
```
