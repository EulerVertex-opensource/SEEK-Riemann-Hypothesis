---
type: definition
title: "Rational order normalized on the base field"
status: draft
depends_on: [grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ordRat"
  module: "Lib.ClassField.Places.LocalDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/LocalDefs.lean"
  lines: "67-68"
  statement_hash: "f9b60378d6fd"
  proof_hash: "774f93837494"
---

## Statement

Let $`K`$ and $`\Omega`$ be fields with a $`K`$-algebra structure on $`\Omega`$, and let $`A`$ be a valuation subring of $`\Omega`$. Write $`\iota\colon K\to\Omega`$ for the algebra map and $`\lvert\cdot\rvert_A`$ for the multiplicative valuation of $`\Omega`$ attached to $`A`$, and also $`\lvert t\rvert_A=\lvert\iota(t)\rvert_A`$ for $`t\in K`$, the valuation via the algebra map. An element $`\pi\in K`$ is a uniformiser for $`A`$ if, for every $`t\in K`$,

```math
\lvert t\rvert_A<1\quad\Longleftrightarrow\quad\lvert t\rvert_A\le\lvert\pi\rvert_A.
```

Write $`\Omega^\times`$ for [the unit group written additively](grh_discrete_units.md) and equipped with the discrete topology. We write $`\mathrm{ord}_A\colon\Omega^\times\to\mathbb Q`$ for an additive homomorphism chosen among the additive homomorphisms $`f\colon\Omega^\times\to\mathbb Q`$ satisfying the condition below. Additivity means that $`f`$ sends the unit $`1`$ to $`0`$ and products of units to sums. The condition is that for every $`\pi\in K^\times`$ that is a uniformiser for $`A`$, every $`x\in\Omega^\times`$, every $`n\in\mathbb N`$, and every $`a\in\mathbb Z`$,

```math
\lvert x\rvert_A^n=\lvert\pi\rvert_A^a\quad\Longleftrightarrow\quad n\,f(x)=a\ \text{ in }\mathbb Q,
```

where $`x`$ is viewed as an element of $`\Omega`$ on the left. The exponent $`a`$ on the left is an integer exponent. If some homomorphism satisfies the condition, $`\mathrm{ord}_A`$ is one that does. Otherwise $`\mathrm{ord}_A`$ is an unspecified additive homomorphism $`\Omega^\times\to\mathbb Q`$. If there are no uniformisers in $`K^\times`$, the condition is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/LocalDefs.lean#L67-L68)

```lean
/-- The order normalised on K: a chosen additive f : Ω^× → ℚ with n f(x) = a exactly when x^n
and π^a have equal valuation, for uniformisers π of K. -/
def ordRat := epsilon fun f : DiscreteUnits Ω →+ ℚ ↦ ∀ π : Kˣ, IsUniformiser A π.1 →
  ∀ x (n : ℕ) (a : ℤ), A.valuation x.toMul ^ n = valuationVia K A π ^ a ↔ n * f x = a
```
