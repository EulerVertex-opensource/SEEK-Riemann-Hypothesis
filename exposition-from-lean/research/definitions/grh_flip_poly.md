---
type: definition
title: "Signed transposition of polynomial variables"
status: draft
depends_on: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "flipPoly"
  module: "Lib.Weil.DualPair.Flip"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Flip.lean"
  lines: "83-84"
  statement_hash: "e57616564e00"
  proof_hash: "8aba0e8a5b6f"
---

## Statement

Let $`E`$ be a field, let $`n`$ and $`a`$ be index sets, and let $`t\colon a\to\mathbb Z^\times`$ and $`s\colon n\to\mathbb Z^\times`$ be sign functions. Write $`I=V_E^\infty`$ for the set of infinite places of $`E`$. We write $`\mathrm{sw}_{t,s}`$ for the signed transposition of variables: the unique $`\mathbb C`$-algebra homomorphism from $`\mathbb C[X_{(\tau,i,j)}\mid (\tau,i,j)\in I\times n\times a]`$ to $`\mathbb C[Y_{(\tau,j,i)}\mid (\tau,j,i)\in I\times a\times n]`$ that fixes complex coefficients and satisfies

```math
\mathrm{sw}_{t,s}\bigl(X_{(\tau,i,j)}\bigr)= -s(i)t(j)\,Y_{(\tau,j,i)}
\qquad(\tau\in I,\ i\in n,\ j\in a).
```

The sign is computed as $`s(i)(-t(j))`$ in $`\mathbb Z^\times`$, the value at $`(i,j)`$ of the [product sign vector](grh_hom_signs.md) $`s\otimes(-t)`$, then viewed as a complex scalar via the underlying integer. The substitution keeps the infinite-place index and interchanges the two remaining indices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Flip.lean#L83-L84)

```lean
/-- The ℂ-algebra map on polynomials sending the variable X_(τ,i,j) to −s_i t_j X_(τ,j,i):
transposition with signs. -/
noncomputable def flipPoly t s := bind₁ fun p :
    InfinitePlace E × n × a ↦ (homSigns (-t) s p.2 : ℂ) • X (R := ℂ) (p.1, p.2.swap)
```
