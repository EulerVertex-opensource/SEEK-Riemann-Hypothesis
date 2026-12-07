---
type: definition
title: "Split finite places of E away from the chosen places and their conjugates"
status: draft
depends_on: [grh_data_chosen, grh_tower_deg, grh_pi_g_bar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsSplitOffLevel"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "117-117"
  statement_hash: "166b59d4400b"
  proof_hash: "54d45ee98112"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Let $`E=K(\zeta)`$ be the coefficient field of $`D`$, the cyclotomic extension of the imaginary quadratic field $`K=\mathbb Q(i\sqrt d)`$ by a primitive $`N_1`$-th root of unity, with $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$ (the [tower degree](grh_tower_deg.md) at $`s`$). It is a CM number field. Let $`\Sigma_f`$ be the set of finite places of $`E`$, meaning nonzero prime ideals of $`\mathcal O_E`$. Complex conjugation acts on $`\Sigma_f`$; write $`\bar w`$ for the conjugate of $`w`$. Let $`C\subseteq\Sigma_f`$ be the set of [chosen places](grh_data_chosen.md) of $`D`$. This is the set of all chosen places $`w`$ lying over $`g_0`$ or $`g_1`$, namely the primes of $`E`$ containing both $`\overline{\pi_G}`$ [↗](grh_pi_g_bar.md) and the image of $`g_i`$ in $`\mathcal O_E`$, taken over $`i\in\{0,1\}`$. Its conjugation closure is $`C\cup\overline C=\{w : w\in C\text{ or }\bar w\in C\}`$, where $`\overline C=\{w:\bar w\in C\}`$. We say that a finite place $`w\in\Sigma_f`$ is split and off the level of $`D`$ if $`w`$ is split and $`w\notin C\cup\overline C`$. Here $`w`$ is split means $`\bar w\ne w`$, so the condition unfolds to $`\bar w\ne w`$, $`w\notin C`$ and $`\bar w\notin C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L117-L117)

```lean
/-- w is a split place (w̄ ≠ w), and neither w nor w̄ is one of the chosen places over g. -/
def Data.IsSplitOffLevel w := w.IsSplit ∧ w ∉ (Set.range D.chosen).conjClosure
```
