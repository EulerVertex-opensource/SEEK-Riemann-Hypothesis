---
type: definition
title: "Chosen integral finite adele unit of norm −1"
status: draft
depends_on: [grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Weil.normNegOne"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "180-182"
  statement_hash: "afe027dbd742"
  proof_hash: "877942cfea12"
---

## Statement

Let $`E`$ be a CM number field that is [stably unramified](grh_stably_unram.md), meaning that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\widehat{\mathcal O}_E`$ be the subring of the finite adele ring $`\mathbb A_{E,f}`$ consisting of the adeles integral at every finite place of $`E`$. Write $`\bar a`$ for the involution on finite adeles induced by CM conjugation. This involution preserves $`\widehat{\mathcal O}_E`$.

Apply the [existence of norms for conjugation-invariant integral finite adelic units](../assets/grh_exists_norm_eq_ud4.md) to $`u=-1\in\mathbb A_{E,f}`$. Conjugation fixes $`-1`$, and its component at every finite place has multiplicative valuation $`1`$. Take the witness selected by this application and write $`\varepsilon\in\widehat{\mathcal O}_E`$ for its underlying integral finite adele. It satisfies
```math
\bar\varepsilon\varepsilon=-1.
```
The chosen integral finite adele unit of norm $`-1`$, again denoted $`\varepsilon`$, is the unit in $`\widehat{\mathcal O}_E^\times`$ whose value is $`\varepsilon`$ and whose inverse is $`-\bar\varepsilon`$. Its two inverse identities are
```math
\varepsilon(-\bar\varepsilon)=1,\qquad (-\bar\varepsilon)\varepsilon=1.
```
They hold in $`\widehat{\mathcal O}_E`$ because the norm identity holds in the ambient finite adele ring, multiplication is commutative, and the subring inclusion is injective.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L180-L182)

```lean
/-- The chosen element of norm −1 of Ô, the finite part of `normNegOneIdele`, as a unit with inverse
minus its conjugate. -/
def Weil.normNegOne [StablyUnram E] :
  (Ô E)ˣ := have e := exists_norm_eq_Ô (u := -1) (by simp) (by simp)
  .mkOfMulEqOne e.choose (-star e.choose.1) (by ext1; simp; grind)
```
