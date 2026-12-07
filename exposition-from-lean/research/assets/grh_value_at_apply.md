---
type: lemma
title: "Point evaluation in the vacuum model"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_model_eval, grh_heisenberg_is_vacuum, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.valueAt_apply"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "123-123"
  statement_hash: "d22bc2a4e6fa"
  proof_hash: "751889ea0bef"
---

## Statement

Let $`W`$ be an abelian group with a topology, and let $`H`$ be a Heisenberg structure on $`W`$. Its pairing $`\beta_H\colon W\times W\to\mathbb C`$ is continuous, takes values of modulus one, is multiplicative in each variable with respect to addition in $`W`$, and satisfies $`\beta_H(t,t)=1`$ for every $`t\in W`$. Equip $`W`$ with a measurable structure. Assume that $`W`$ is a second-countable topological group and that its measurable structure is its Borel $`\sigma`$-algebra. Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous, $`\mu`$-integrable, even, and real-valued, with $`e(0)=1`$, and for every $`y\in W`$ and then every $`t\in W`$ it satisfies
```math
\int_W e(z)\,\beta_H(z,y)\,\beta_H(z+y,t)\,e(t-(z+y))\,d\mu(z)=e(y)e(t).
```
The [vacuum model](../definitions/grh_is_vacuum_model.md) $`\mathcal S(H)`$ consists of the actual $`\mu`$-integrable functions $`f\colon W\to\mathbb C`$ satisfying
```math
\int_W f(y)\,\beta_H(y,t)\,e(t-y)\,d\mu(y)=f(t)\qquad\text{for every }t\in W,
```
and carries the induced $`L^1(\mu)`$ norm. For every $`x\in W`$ and every $`v\in\mathcal S(H)`$, the [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_x\colon\mathcal S(H)\to\mathbb C`$, a continuous complex-linear functional, satisfies
```math
\mathrm{ev}_x(v)=v(x),
```
where $`v(x)`$ is the value of the underlying function of $`v`$ at $`x`$.

## Proof

This is the definition of $`\mathrm{ev}_x`$ as evaluation of the underlying function at $`x`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L123-L123)

```lean
@[simp] lemma valueAt_apply : modelEval x v = v x := rfl
```
