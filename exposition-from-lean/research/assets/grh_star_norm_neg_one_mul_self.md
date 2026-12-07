---
type: lemma
title: "The chosen norm −1 element ε of the integral finite adeles satisfies ε̄ε = −1 in the finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_stably_unram, grh_norm_neg_one, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "star_normNegOne_mul_self"
  module: "Lib.Adelic.Witt.SpaceOperations"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Witt/SpaceOperations.lean"
  lines: "186-187"
  statement_hash: "77dd26170974"
  proof_hash: "0dd2053cdc35"
---

## Statement

Let $`E`$ be a CM number field that is [stably unramified](../definitions/grh_stably_unram.md), meaning that $`E`$ contains a primitive $`5040`$th root of unity. Let $`\mathbb A_{E,f}`$ be its ring of finite adeles, with the involution $`a\mapsto\bar a`$ obtained by extending the complex conjugation $`c`$ of $`E`$: it is the induced map $`c_{\mathbb A_f}`$, constructed using density of $`E`$ in $`\mathbb A_{E,f}`$. Let $`\varepsilon\in\widehat{\mathcal O}_E^\times`$ be the [chosen integral finite adele unit of norm](../definitions/grh_norm_neg_one.md) $`-1`$, and view $`\varepsilon`$ as a finite adele. Then $`\bar\varepsilon\,\varepsilon=-1`$ in $`\mathbb A_{E,f}`$.

## Proof

By the result on norms of conjugation-invariant integral finite adelic units, which uses that $`E`$ is stably unramified, there is $`x\in\widehat{\mathcal O}_E^\times`$ with $`\bar x\,x=-1`$. By definition $`\varepsilon`$ is the unit with underlying element such an $`x`$, and conjugation on $`\widehat{\mathcal O}_E`$ is the restriction of conjugation on $`\mathbb A_{E,f}`$. So the claim is the defining property of this witness.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Witt/SpaceOperations.lean#L186-L187)

```lean
/-- For stably unramified E, the chosen unit ε = `Weil.normNegOne` of Ô satisfies ε̄ε = −1 in the
finite adeles of E. -/
@[simp] lemma star_normNegOne_mul_self [StablyUnram E] :
    star Weil.normNegOne.1.1 * Weil.normNegOne.1.1 = (-1 : 𝔸f E) := by simp [Weil.normNegOne]; grind
```
