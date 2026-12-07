---
type: lemma
title: "Integral adelic matrices with operator-norm bounds under multiplication and subtraction"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_int_bounded]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Reduction.IsIntBounded.mul_and_sub"
  module: "Lib.Adelic.CuspForms.CuspStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/CuspStep.lean"
  lines: "53-55"
  statement_hash: "2e794776a7e1"
  proof_hash: "7eebcc04e26d"
---

## Statement

Let $`n`$ be a finite index type and let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`V_E^\infty`$ is the set of infinite places and $`\mathbb A_{E,f}`$ is the ring of finite adeles. For $`c\in M_n(\mathbb A_E)`$ and $`s\in\mathbb R`$, say that $`c`$ is [integrally bounded](../definitions/grh_is_int_bounded.md) by $`s`$ if its finite component is entrywise integral at every finite place and $`\|c_w\|_{\mathrm{op}}\le s`$ at every infinite place $`w`$. Here $`c_w`$ is the complex matrix obtained by evaluating each entry at $`w`$, and the operator norm is induced by the Euclidean norm on $`\mathbb C^n`$. For every $`r\in\mathbb R`$, every $`a,b\in M_n(\mathbb A_E)`$, and every $`t\in\mathbb R`$, if $`a`$ is integrally bounded by $`r`$ and $`b`$ is integrally bounded by $`t`$, then $`ab`$ is integrally bounded by $`rt`$ and $`a-b`$ is integrally bounded by $`r+t`$.

## Proof

Finite projection and evaluation at infinite places are ring homomorphisms applied entrywise, so they commute with products and differences of matrices. Integral matrices form a ring, and the operator norm is submultiplicative and satisfies the triangle inequality, giving $`\|(ab)_w\|_{\mathrm{op}}\le rt`$ (note $`r,t\ge0`$) and $`\|(a-b)_w\|_{\mathrm{op}}\le r+t`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/CuspStep.lean#L53-L55)

```lean
lemma IsIntBounded.mul_and_sub {b t} (h : IsIntBounded r a) : IsIntBounded t b →
  IsIntBounded (r * t) (a * b) ∧ IsIntBounded (r + t) (a - b) := by
  grind [IsIntBounded, mul_mem, sub_mem, norm_mul_le_of_le, norm_sub_le]
```
