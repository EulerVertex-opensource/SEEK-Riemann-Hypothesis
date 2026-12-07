---
type: lemma
title: "Pointwise scalar multiplication in the vacuum model"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_is_vacuum, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.smul_apply"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "59-59"
  statement_hash: "dbcfee0c6e6b"
  proof_hash: "1eb2546ea00f"
---

## Statement

Let $`W`$ be an abelian group with a second-countable topology for which addition and negation are continuous, equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous map $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each variable with respect to addition in $`W`$, satisfies $`|\beta(x,y)|=1`$ for all $`x,y\in W`$, and satisfies $`\beta(x,x)=1`$ for all $`x\in W`$.

Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous, $`\mu`$-integrable, even, and real-valued, with $`e(0)=1`$. For every $`y\in W`$ and then every $`x\in W`$, it satisfies

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

Write $`\mathcal S(H)`$ for the [vacuum model](../definitions/grh_is_vacuum_model.md), the complex subspace of actual functions $`v\colon W\to\mathbb C`$ that are $`\mu`$-integrable and satisfy

```math
\int_W v(y)\,\beta(y,t)\,e(t-y)\,d\mu(y)=v(t)
\qquad\text{for every }t\in W.
```

The integrals are Bochner integrals, with value zero for a nonintegrable integrand. For every $`x\in W`$, every $`v\in\mathcal S(H)`$, and every $`c\in\mathbb C`$,

```math
(c\cdot v)(x)=c\,v(x).
```

## Proof

Scalar multiplication on $`\mathcal S(H)`$ is inherited from the space of all functions $`W\to\mathbb C`$, where it is pointwise.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L59-L59)

```lean
@[simp] lemma smul_apply c : (c • v) x = c * v x := rfl
```
