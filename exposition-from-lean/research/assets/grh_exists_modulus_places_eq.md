---
type: lemma
title: "A modulus with a prescribed finite set of places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2, grh_fin_place, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "exists_modulus_places_eq"
  module: "Lib.Weil.Lift.Staircase"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Staircase.lean"
  lines: "127-130"
  statement_hash: "8961daad931a"
  proof_hash: "9d64a0356aae"
---

## Statement

Let $`E`$ be a CM number field with ring of integers $`\mathcal O_E`$. Let $`\iota`$ be a finite index set and $`w\colon\iota\to\Sigma_f`$ a family of finite places. Identify each finite place with its nonzero prime ideal in $`\mathcal O_E`$, and write $`\overline{\mathfrak p}`$ for the conjugate of a finite place $`\mathfrak p`$. Suppose that $`\overline{w(i)}\ne w(j)`$ for every $`i,j\in\iota`$. Then there exists a [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$ such that

```math
\mathrm{places}(\mathfrak m)=\{w(i):i\in\iota\}
\qquad\text{and}\qquad
\bigcap_{i\in\iota}w(i)\subseteq\mathfrak m.
```

Here a modulus consists of a nonzero ideal, also denoted $`\mathfrak m`$, such that, for every finite place $`\mathfrak p`$, containment in $`\mathfrak p`$ implies failure of containment in $`\overline{\mathfrak p}`$. Its set of places $`\mathrm{places}(\mathfrak m)`$ consists of the finite places containing its ideal. The empty intersection is the unit ideal.

## Proof

Take $`\mathfrak m=\bigcap_{i\in\iota}w(i)`$, which is nonzero because it contains the product of the $`w(i)`$ (the unit ideal for empty $`\iota`$). A finite place contains $`\mathfrak m`$ exactly when it contains this product, that is, when it is one of the $`w(i)`$; so $`\mathrm{places}(\mathfrak m)=\{w(i):i\in\iota\}`$, and the hypothesis $`\overline{w(i)}\neq w(j)`$ gives the conjugation condition for a modulus.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Staircase.lean#L127-L130)

```lean
lemma exists_modulus_places_eq (hw : ∀ i j, star (w i) ≠ w j) : ∃ 𝔪, places 𝔪 = Set.range w ∧
  univ.inf (w · |>.1) ≤ 𝔪.ideal := have h (u : FinPlace E) := u.2.inf_le'.trans
                                     (u.2.prod_le.symm.trans (prod_places_le_iff (u := w)))
  ⟨⟨_, mt (isPrime_bot.inf_le'.1 ·.le) (by simp [(w _).3]), by grind⟩, Set.ext h, le_rfl⟩
```
