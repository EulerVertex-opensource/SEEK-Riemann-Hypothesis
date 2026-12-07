---
type: definition
title: "Orthogonal Sum of Heisenberg Data with Factor Vacua"
status: draft
depends_on: [grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.OrthogonalSum"
  module: "Lib.Weil.Construction.OrthogonalSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/OrthogonalSum.lean"
  lines: "23-26"
  statement_hash: "a403021e4277"
  proof_hash: "38800d4bd2bb"
---

## Statement

Let $`W`$, $`W_1`$, and $`W_2`$ be abelian groups written additively, each equipped with a topology. For each $`i\in\{1,2\}`$, equip $`W_i`$ with a measurable space structure and fix a measure $`\mu_i`$ on it and a function $`e_i\colon W_i\to\mathbb C`$. Let $`H`$, $`H_1`$, and $`H_2`$ be Heisenberg data on $`W`$, $`W_1`$, and $`W_2`$, respectively, and let $`e\colon W\to\mathbb C`$. Write $`\beta`$, $`\beta_1`$, and $`\beta_2`$ for their bicharacters. Each bicharacter is a jointly continuous complex-valued function on the square of its group, multiplicative with respect to addition in each argument, of modulus one everywhere, and equal to $`1`$ on the diagonal.

Assume that each $`e_i`$ is a [vacuum](grh_heisenberg_is_vacuum.md) for $`(H_i,\mu_i)`$. This means that $`e_i`$ is continuous, $`\mu_i`$-integrable, even, and real-valued as a complex-valued function, with $`e_i(0)=1`$, and that for all $`y,x\in W_i`$,

```math
\int_{W_i} e_i(z)\,\beta_i(z,y)\,\beta_i(z+y,x)\,e_i\bigl(x-(z+y)\bigr)\,d\mu_i(z)=e_i(y)e_i(x).
```

The integral follows the convention that the integral of a nonintegrable function is zero.

An orthogonal sum $`S`$ of $`(H_1,e_1)`$ and $`(H_2,e_2)`$ into $`(H,e)`$ consists of an additive bijection $`\varphi=\varphi_S\colon W_1\times W_2\to W`$ that is continuous and has a continuous inverse, and it is required that the following two identities hold. For every $`x=(x_1,x_2)`$ and $`y=(y_1,y_2)`$ in $`W_1\times W_2`$,

```math
\beta\bigl(\varphi(x),\varphi(y)\bigr)=\beta_1(x_1,y_1)\,\beta_2(x_2,y_2).
```

For every $`x=(x_1,x_2)`$ in $`W_1\times W_2`$,

```math
e\bigl(\varphi(x)\bigr)=e_1(x_1)e_2(x_2).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/OrthogonalSum.lean#L23-L26)

```lean
/-- An isomorphism φ: W₁ × W₂ → W of topological groups under which the bicharacter of H and the
function e are the products of those of the factors (β₁β₂, e₁e₂). -/
structure OrthogonalSum H H₁ H₂ (e : W → ℂ) [IsVacuum H₁ μ₁ e₁] [IsVacuum H₂ μ₂ e₂] where
  equiv : W₁ × W₂ ≃ₜ+ W
  beta_equiv x y : β H (equiv x) (equiv y) = β H₁ x.1 y.1 * β H₂ x.2 y.2
  vac_equiv x : e (equiv x) = e₁ x.1 * e₂ x.2
```
