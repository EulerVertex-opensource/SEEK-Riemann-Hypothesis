---
type: definition
title: "Complex conjugation predicate for an element of a type with a scalar action on Ω"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsComplexConj"
  module: "Lib.ClassField.Places.GaloisDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/GaloisDefs.lean"
  lines: "25-25"
  statement_hash: "3761e8cc256d"
  proof_hash: "28938837e22c"
---

## Statement

Let $`\Omega=\overline{\mathbb Q}`$ be the fixed algebraic closure of $`\mathbb Q`$, which is an algebraically closed field of characteristic zero. Let $`\Gamma`$ be any set with a scalar operation $`\Gamma\times\Omega\to\Omega`$, written $`c\cdot x`$. Only the operation itself is assumed, so no group, monoid or action axioms are required. For $`c\in\Gamma`$, we say that $`c`$ is a complex conjugation if there exists a unital ring homomorphism $`j\colon\Omega\to\mathbb C`$, which is a field embedding, such that for every $`x\in\Omega`$, $`j(c\cdot x)=\overline{j(x)}`$, where $`z\mapsto\bar z`$ is complex conjugation on $`\mathbb C`$. Equivalently, $`j\circ(x\mapsto c\cdot x)=\overline{(\,\cdot\,)}\circ j`$ as maps $`\Omega\to\mathbb C`$. The quantifier order is $`\exists j,\ \forall x`$, so $`j`$ is chosen first and may depend on $`c`$, but not on $`x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/GaloisDefs.lean#L25-L25)

```lean
/-- The element c of Γ is a complex conjugation: for some embedding j : Ω → ℂ, j(cx) is the
complex conjugate of j(x) for all x. -/
def IsComplexConj {Γ} [SMul Γ Ω] (c : Γ) := ∃ j : Ω →+* ℂ, ∀ x, j (c • x) = star (j x)
```
