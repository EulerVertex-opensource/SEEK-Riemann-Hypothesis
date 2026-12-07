---
type: definition
title: "Normalized extension of a function on matrices"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "nextDatum"
  module: "New.Exchange.SquareLawFourier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/SquareLawFourier.lean"
  lines: "81-82"
  statement_hash: "bae3d744320c"
  proof_hash: "e4421bf40e47"
---

## Statement

Let $`R`$ be a finite commutative ring, let $`b`$ and $`n`$ be finite index sets, and let $`a`$ be any index set. Write $`\mathrm{Mat}_{u,v}(R)`$ for the matrices over $`R`$ with row index set $`u`$ and column index set $`v`$. Given a function $`p\colon\mathrm{Mat}_{n,a}(R)\to\mathbb C`$, we write $`\mathrm{ext}(p)\colon\mathrm{Mat}_{n\sqcup b,\,a\sqcup b}(R)\to\mathbb C`$ for the normalized extension defined below. For a matrix $`y`$ in this domain, write $`y_{11},y_{12},y_{21},y_{22}`$ for its four blocks, with respective row and column index sets $`(n,a)`$, $`(n,b)`$, $`(b,a)`$, and $`(b,b)`$. Then

```math
\mathrm{ext}(p)(y)=
\begin{cases}
\dfrac{p(-y_{11})}{\lvert\mathrm{Mat}_{n,b}(R)\rvert}, & \text{if }y_{22}=I_b\text{ and }y_{21}=0,\\
0, & \text{otherwise}.
\end{cases}
```

Here $`I_b`$ is the identity matrix indexed by $`b`$, $`0`$ in the block condition is the zero matrix, and $`-y_{11}`$ is entrywise negation. The denominator is the cardinality of the finite set of $`n`$-by-$`b`$ matrices over $`R`$, viewed as a complex number. The upper-right block $`y_{12}`$ is unrestricted.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/SquareLawFourier.lean#L81-L82)

```lean
/-- From p on n×a matrices, the function on (n⊕b)×(a⊕b) matrices sending [[y,*],[0,1]] to p(−y)
divided by the number of n×b matrices, and other matrices to 0. -/
def nextDatum (p : _ → ℂ) (y : Matrix (n ⊕ b) (a ⊕ b) R) := if y.toBlocks₂₂ = 1 ∧
  y.toBlocks₂₁ = 0 then p (-y.toBlocks₁₁) / card (Matrix n b R) else 0
```
