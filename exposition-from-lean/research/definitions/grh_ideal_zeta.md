---
type: definition
title: "Ideal zeta sum of a subring"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "idealZeta"
  module: "Lib.SiegelWeil.Mass.TorusMajorant"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Mass/TorusMajorant.lean"
  lines: "48-48"
  statement_hash: "df0c719d58d7"
  proof_hash: "c894d7f039e4"
---

## Statement

Let $`A`$ be a commutative ring and $`R\subseteq A`$ a subring. For each $`s\in\mathbb N`$ (including $`0`$), we write $`\zeta_R(s)\in[0,\infty]`$ for the ideal zeta sum

```math
\zeta_R(s)=\sum_{\substack{I\text{ ideal of }R\\ R/I\text{ finite}}}\left(\frac{1}{|R/I|}\right)^s.
```

Here the cardinality of $`R/I`$ is taken as a natural number, with value $`0`$ when the quotient is infinite. Since every quotient contains its zero class, the condition that this cardinality is nonzero selects exactly the finite quotients. Each cardinality is viewed in $`[0,\infty]`$ before taking its reciprocal and raising it to the natural-number power $`s`$. The sum is the supremum of the finite partial sums in $`[0,\infty]`$ and may equal $`\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Mass/TorusMajorant.lean#L48-L48)

```lean
/-- The ideal zeta sum ∑ [R : I]^(−s) over the ideals I of finite index in R, for a natural
number s, with values in [0, ∞]. -/
noncomputable def idealZeta s := ∑' I : {I : Ideal R // I.cardQuot ≠ 0}, (I.1.cardQuot : ℝ≥0∞)⁻¹ ^ s
```
