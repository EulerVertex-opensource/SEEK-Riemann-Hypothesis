---
type: lemma
title: "Negating the weight in the product of principal minors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weight_minors]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightMinors_neg"
  module: "Lib.General.LinearAlgebra.ExpSurjective"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExpSurjective.lean"
  lines: "30-31"
  statement_hash: "800346c0fdc4"
  proof_hash: "1dcfdbdcdc72"
---

## Statement

Let $`n`$ be a finite index type and let $`x`$ be an $`n\times n`$ complex matrix with $`\det x\ne 0`$. Then for every weight function $`w\colon n\to\mathbb Z`$,

```math
m_{-w}(x)=m_w(x^{-1}).
```

Here $`(-w)(i)=-w(i)`$. For a weight function $`v`$ and an invertible matrix $`g`$, the [weight minors](../definitions/grh_weight_minors.md) $`m_v(g)`$ are the product over $`t\in\mathbb Z`$ of the principal minor on $`\{i\in n:v(i)\ge t\}`$, divided by $`\det g`$ in each factor with $`t\le 0`$. The empty principal minor is $`1`$, and the product includes only finitely many factors different from $`1`$.

## Proof

For $`t\in\mathbb Z`$ put $`s=1-t`$. Since the weights are integers, $`\{i:-w(i)\ge t\}`$ is the complement of $`\{i:w(i)\ge s\}`$. Jacobi's complementary minor identity, $`\Delta_{n\setminus B}(x)=\det x\cdot\Delta_B(x^{-1})`$, together with $`\det(x^{-1})=(\det x)^{-1}`$ shows that the factor of $`m_{-w}(x)`$ at $`t`$ equals the factor of $`m_w(x^{-1})`$ at $`s`$: the normalizations match because $`t\le0`$ exactly when $`s\ge1`$. Reindexing the finite product by the involution $`t\mapsto1-t`$ gives the claim.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExpSurjective.lean#L30-L31)

```lean
lemma weightMinors_neg w : weightMinors (-w) x = weightMinors w x⁻¹ := .trans
  (by simp_all [weightMinors, jacobi_complementary_minor]; grind) (finprod_comp_equiv (.subLeft 1))
```
