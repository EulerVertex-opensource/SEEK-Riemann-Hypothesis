---
type: definition
title: "Modulus of a CM number field"
status: draft
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "19-22"
  statement_hash: "8ba8ca5fdf52"
  proof_hash: "7c97253591de"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$, and let $`\Sigma_f`$ be its set of finite places. A modulus of $`E`$, denoted $`\mathfrak m`$, consists of an ideal of $`\mathcal O_E`$, also denoted $`\mathfrak m`$. It is required that $`\mathfrak m\ne(0)`$ and that, for each finite place $`w\in\Sigma_f`$, the implication

```math
\mathfrak m\subseteq\mathfrak p_w\ \Longrightarrow\ \mathfrak m\not\subseteq\overline{\mathfrak p_w}
```

holds. Here $`\mathfrak p_w`$ is the nonzero prime ideal corresponding to $`w`$, and $`\overline{\mathfrak p_w}`$ is its complex conjugate. Thus no finite prime and its conjugate both divide $`\mathfrak m`$. In particular, a prime fixed by complex conjugation cannot divide $`\mathfrak m`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L19-L22)

```lean
/-- A modulus: a nonzero ideal of O_E prime to its complex conjugate, that is, never divisible
by both w and w̄. -/
structure Modulus E [Field E] [NumberField E] [IsCMField E] where
  ideal : Ideal (𝓞 E)
  ne_bot : ideal ≠ ⊥
  not_le_star (w : FinPlace E) : ideal ≤ w → ¬ideal ≤ star w
```
