---
type: definition
title: "Grid-Level Generator"
status: draft
depends_on: [grh_pi_g_bar, grh_data_b1, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridLevelGen"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "120-120"
  statement_hash: "addc55119184"
  proof_hash: "e48b5743053a"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an [admissible data record](grh_data_2.md) for $`P`$. Let $`s`$ be the exponent of $`D`$, $`N_1=N_1(s)`$, $`K`$ the quadratic field of $`P`$, and $`E=K(\zeta_{N_1})`$. Let $`\iota\colon\mathcal O_K\to\mathcal O_E`$ be the canonical ring map and let $`\pi_G\in\mathcal O_K`$ be the level element of $`D`$. We write $`\overline{\pi_G}^{\,b_1}`$ for the grid-level generator, the following element of the ring of integers $`\mathcal O_E`$, where the bar denotes CM complex conjugation in $`E`$ and $`\overline{\pi_G}`$ is the [complex conjugate of the image](grh_pi_g_bar.md) of $`\pi_G`$ in $`\mathcal O_E`$:

```math
\overline{\pi_G}^{\,b_1}=\bigl(\overline{\iota(\pi_G)}\bigr)^{b_1}.
```

The [exponent](grh_data_b1.md) $`b_1`$ of $`D`$ is a natural number. For the real scales $`x`$ and $`b`$ of $`D`$, where $`x`$ is the exponential of the stored logarithm $`\log x`$, it is defined by

```math
R_D(t)=N_1\max\{0,\lceil t/N_1\rceil\},\qquad a=R_D(xb),\qquad b_1=R_D(a/x).
```

The quotients in these formulas are real, with natural numbers viewed as reals where needed. The maximum with zero makes the rounded value a natural number.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L120-L120)

```lean
/-- The integer π̄^{b₁} of E, with π̄ = `Data.piGBar`. -/
noncomputable abbrev gridLevelGen := D.piGBar ^ D.b₁
```
