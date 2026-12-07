---
type: definition
title: "Neighbour vector condition"
status: draft
depends_on: [grh_norm_neg_one, grh_weil_data]
uses_definitions: [grh_af, grh_stably_unram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsNeighbourVector"
  module: "New.Seesaw.AdmissibleEvaluation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/AdmissibleEvaluation.lean"
  lines: "60-62"
  statement_hash: "494dcc4de1c2"
  proof_hash: "3c2ac6b3eb4d"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](grh_weil_data.md). Write $`\mathbb A_{E,f}`$ for its ring of finite adeles and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Write $`\bar z`$ for the involution on finite adeles induced by CM conjugation. The Weil datum requires $`E`$ to contain a primitive $`5040`$th root of unity, so $`E`$ is [stably unramified](grh_stably_unram.md). Let $`\eta`$ be the [chosen unit](grh_norm_neg_one.md) of $`\widehat{\mathcal O}_E`$ of norm $`-1`$, so that $`\bar\eta\eta=-1`$, viewed as a finite adele.

For sets $`X`$ and $`q`$, set $`I=(X\sqcup\{*\})\sqcup(q\sqcup\{*\})`$, where each copy of $`\{*\}`$ is a singleton. Let $`e`$ and $`e''`$ be the images in $`I`$ of the singleton of the first and of the second summand, respectively. Given $`\pi\in\mathbb A_{E,f}^\times`$, $`\delta,c\in\mathbb A_{E,f}`$, and $`x:I\to\mathbb A_{E,f}`$, we say that $`x`$ is a neighbour vector for $`(\pi,\delta,c)`$ exactly when all of the following conditions hold.

- Multiplication by $`\delta`$ fixes $`c`$, so $`\delta c=c`$.
- For every $`i\in I`$ with $`i\ne e`$ and $`i\ne e''`$, one has $`x(i)\in\widehat{\mathcal O}_E`$.
- For every $`i\in I`$, one has $`\bar\pi\,x(i)\in\widehat{\mathcal O}_E`$.
- At the first distinguished index, $`c-\pi^{-1}x(e)\in\widehat{\mathcal O}_E`$.
- At the second distinguished index, $`\bar\eta\,c-\pi^{-1}x(e'')\in\widehat{\mathcal O}_E`$.

The last two conditions are congruences modulo the additive subgroup $`\widehat{\mathcal O}_E`$. Here $`\pi^{-1}`$ is the multiplicative inverse of the given unit, viewed in $`\mathbb A_{E,f}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/AdmissibleEvaluation.lean#L60-L62)

```lean
/-- The condition δc = c, π̄x integral, x integral off the two last indices e, e'', and x_e/π ≡
c, x_{e''}/π ≡ ε̄c modulo Ô, with ε = `Weil.normNegOne`. -/
def IsNeighbourVector (π : (𝔸f E)ˣ) (δ : 𝔸f E) c (x : (X ⊕ _) ⊕ q ⊕ _ → _) := δ * c = c ∧
    (∀ i ≠ .inl (.inr ()), i ≠ .inr (.inr ()) → x i ∈ Ô E) ∧ (∀ i, star ↑π * x i ∈ Ô E) ∧ c - π⁻¹ *
    x (.inl (.inr ())) ∈ Ô E ∧ star normNegOne.1.1 * c - π⁻¹.1 * x (.inr (.inr ())) ∈ Ô E
```
