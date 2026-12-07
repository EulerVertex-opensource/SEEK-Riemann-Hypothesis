---
type: definition
title: "Irreducible Character Predicate"
status: draft
depends_on: [grh_class_inner, grh_fin_mean]
uses_definitions: [grh_is_char_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsIrrChar"
  module: "Lib.General.Combinatorics.Average"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Combinatorics/Average.lean"
  lines: "93-94"
  statement_hash: "f938f79f8b0e"
  proof_hash: "7b99e70c901d"
---

## Statement

Let $`G`$ be any group with identity $`1_G`$, and let $`f\colon G\to\mathbb C`$. For $`u\colon G\to\mathbb C`$, recall the [average](grh_fin_mean.md)

```math
\mathbb E_{t\in G}u(t)=\frac{\sum_{t\in G}u(t)}{\#G},
```

where the denominator is viewed as a complex number. The sum in the numerator is over the support of $`u`$ when it is finite and is zero when the support is infinite. The value $`\#G`$ is the cardinality of $`G`$ when $`G`$ is finite and is zero when $`G`$ is infinite. Complex division by zero is defined to be zero. For $`u,v\colon G\to\mathbb C`$, set

```math
\langle u,v\rangle_G=\mathbb E_{t\in G}\overline{u(t)}\,v(t),
```

the [averaged conjugate pairing](grh_class_inner.md). We say that $`f`$ is an irreducible character of $`G`$ if the following three conditions hold.

1. $`f`$ is a character of $`G`$: there exists a finite-dimensional complex representation $`V`$ of $`G`$ whose character equals $`f`$.
2. $`\langle f,f\rangle_G=1`$.
3. For every class function $`h\colon G\to\mathbb C`$, that is, $`h(xgx^{-1})=h(g)`$ for every $`g\in G`$ and every $`x\in G`$, and for every $`y\in G`$,

```math
f(1_G)\,\mathbb E_{t\in G}\overline{f(t)}\,h(ty)=\langle f,h\rangle_G\,f(y).
```

If $`G`$ is infinite, the mean is zero for every $`u`$, so the second condition fails for every $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Combinatorics/Average.lean#L93-L94)

```lean
/-- The property that f is a character with ⟨f,f⟩ = 1 and f(1)·avg_t(conj f(t)·h(ty)) =
⟨f,h⟩·f(y) for every class function h and every y. -/
def IsIrrChar := IsChar f ∧ classInner f f = 1 ∧ ∀ h, IsClassFunction h → ∀ y, f 1 * finMean
    (fun t ↦ starRingEnd ℂ (f t) * h (t * y)) = classInner f h * f y
```
