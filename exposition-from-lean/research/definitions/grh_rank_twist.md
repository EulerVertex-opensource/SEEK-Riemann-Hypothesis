---
type: definition
title: "Rank twist of an automorphic character of the norm-one torus"
status: draft
depends_on: [grh_upsilon_u1, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "rankTwist"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "287-287"
  statement_hash: "510c6f4dd198"
  proof_hash: "d57a47fccc99"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$, and let $`\upsilon`$ be the splitting character supplied by that datum. Write $`U(1)(\mathbb A)`$ for the group of ideles $`x`$ of $`E`$ satisfying $`x\overline{x}=1`$, and $`\upsilon_{U(1)}`$ for the [restriction](grh_upsilon_u1.md) of $`\upsilon`$ to $`U(1)(\mathbb A)`$. Let $`a`$ be a continuous homomorphism from $`U(1)(\mathbb A)`$ to the complex unit circle that is trivial on the elements in the diagonal image of $`E^\times`$. The diagonal map uses the complex embeddings chosen by the CM type at the infinite places. For a finite index set $`n`$, the rank twist of $`a`$ by $`n`$, denoted $`a\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}`$, is the character of the same kind given by

```math
\bigl(a\,\upsilon_{U(1)}^{\lfloor |n|/2\rfloor}\bigr)(x)
= a(x)\,\bigl(\upsilon_{U(1)}(x)\bigr)^{\lfloor |n|/2\rfloor}
\qquad (x\in U(1)(\mathbb A)).
```

Multiplication and powers are pointwise. The exponent is the natural-number quotient of the cardinality $`|n|`$ by $`2`$. For $`|n|=0`$ or $`1`$, the power is the trivial character and the twist equals $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L287-L287)

```lean
/-- For a character a of [U(1)] and a finite index set of size n, the character a·υ^⌊n/2⌋ of
[U(1)], υ restricted to norm-one ideles. -/
def rankTwist n [Fintype n] := a * WeilData.upsilonU1 ^ (Fintype.card n / 2)
```
