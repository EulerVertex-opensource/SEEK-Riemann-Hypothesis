---
type: lemma
title: "Continuous linear maps commute with the integrated Heisenberg action"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_heisenberg_is_vacuum, grh_heisenberg_rep, grh_rep_integrated]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.Rep.map_integrated_eq_integral"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "182-183"
  statement_hash: "3b3bd6f0c11c"
  proof_hash: "7dbb704d3eaa"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous pairing $`\beta:W\times W\to\mathbb C`$ that is multiplicative in each variable, has modulus one, and satisfies $`\beta(x,x)=1`$ for every $`x\in W`$. Let $`\mu`$ be a measure on $`W`$ and let $`e:W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous, $`\mu`$-integrable, even, and real-valued, with $`e(0)=1`$, and for every $`y,x\in W`$ it satisfies

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

Let $`X`$ and $`Y`$ be complex normed spaces with $`X`$ complete. Let $`\varrho`$ be a [representation](../definitions/grh_heisenberg_rep.md) of $`H`$ on $`X`$, given by continuous complex-linear maps $`\varrho(y):X\to X`$ for $`y\in W`$. The evaluation map $`(y,u)\mapsto\varrho(y)u`$ is jointly continuous, and for all $`y,z\in W`$ and $`u\in X`$ one has $`\|\varrho(y)u\|=\|u\|`$ and $`\varrho(y)\varrho(z)u=\beta(y,z)\varrho(y+z)u`$. Let $`T:X\to Y`$ be continuous and complex-linear. Let $`v:W\to\mathbb C`$ be a $`\mu`$-integrable function in the vacuum model, so that for every $`x\in W`$,

```math
\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)=v(x).
```

Let $`f\in X`$ and assume that $`Y`$ is complete. Write $`I_\varrho(v)`$ for the integrated operator given by the [integrated form](../definitions/grh_rep_integrated.md) of $`\varrho`$. Then

```math
T\bigl(I_\varrho(v)f\bigr)=\int_W v(y)\,T\bigl(\varrho(y)f\bigr)\,d\mu(y).
```

The integrals are Bochner integrals, with value zero for a nonintegrable integrand.

## Proof

The function $`y\mapsto v(y)\,\varrho(y)f`$ is strongly measurable with norm $`|v(y)|\,\|f\|`$, hence Bochner integrable, and $`I_\varrho(v)f`$ is its integral by definition. A continuous linear map commutes with the Bochner integral of an integrable function, which gives the formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L182-L183)

```lean
lemma Rep.map_integrated_eq_integral : T (R.integrated v f) = ∫ y, v y • T (R.ρ y f) ∂μ := by
  erw [← T.integral_comp_comm (v.2.1.smul_bdd ‖f‖ (by fun_prop) _)] <;> simp
```
