---
type: lemma
title: "Bounded linear maps on the reproducing space are determined by the vacuum translates"
status: draft
source:
  kind: note
depends_on: [grh_map_eq_integral]
uses_definitions: [grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.hom_ext"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "208-209"
  statement_hash: "ecb82fbf0f8d"
  proof_hash: "d78ac7a216ce"
---

## Statement

Let $`W`$ be a second-countable topological abelian group written additively, equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous map $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each variable with respect to addition in $`W`$ and satisfies $`|\beta(x,y)|=1`$ and $`\beta(x,x)=1`$ for all $`x,y\in W`$. Let $`\mu`$ be an additive Haar measure on $`W`$. Let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$, meaning that it is continuous, $`\mu`$-integrable, even, and real-valued, that $`e(0)=1`$, and that for every $`y,x\in W`$ in that order,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

Let $`M=\mathcal S(H)`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md), the reproducing space of pointwise defined $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
v(x)=\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)\qquad(x\in W),
```

with norm $`\|v\|=\int_W |v|\,d\mu`$. Integrals follow the convention that the integral of a nonintegrable function is zero. Write $`\varphi^\circ_H\in M`$ for the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md) with underlying function $`e`$, and let $`\varrho(y)`$ be the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) on $`M`$ given by $`(\varrho(y)v)(x)=\beta(y,x)v(x-y)`$. Let $`Y`$ be a complex Banach space and let $`L,L'\colon M\to Y`$ be bounded complex-linear maps. If

```math
L(\varrho(y)\varphi^\circ_H)=L'(\varrho(y)\varphi^\circ_H)\qquad\text{for every }y\in W,
```

then $`L=L'`$.

## Proof

By the integral formula for bounded linear maps on the vacuum model, $`L(v)=\int_W v(y)\,L(\varrho(y)\varphi^\circ_H)\,d\mu(y)`$ for every $`v\in M`$, and likewise for $`L'`$. The integrands agree pointwise by hypothesis, so $`L(v)=L'(v)`$ for every $`v\in M`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L208-L209)

```lean
/-- Two bounded linear maps from the reproducing space to a complex Banach space that agree on
all translates ρ(y)vac, y in W, are equal. -/
lemma hom_ext {L L' : Model H →L[ℂ] Y} (h : ∀ y, L (heisOp y vacElem) = L' (heisOp y vacElem)) : L =
  L' := by grind +extAll [map_eq_integral]
```
