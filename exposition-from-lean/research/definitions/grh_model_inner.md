---
type: definition
title: "Bounded sesquilinear form on the vacuum reproducing space"
status: draft
depends_on: [grh_is_vacuum_model, grh_kernel_integral, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.modelInner"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "120-121"
  statement_hash: "5d407d1c0a47"
  proof_hash: "af9be4acb357"
---

## Statement

Let $`W`$ be a second-countable abelian topological group, written additively and equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be specified by a jointly continuous function $`\beta\colon W\times W\to\mathbb C`$ of modulus one, multiplicative in each argument with respect to addition on $`W`$, and satisfying $`\beta(x,x)=1`$ for all $`x\in W`$. Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be continuous and $`\mu`$-integrable, with $`e(0)=1`$, $`e(-x)=e(x)`$, and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. Assume that for every $`y\in W`$ and every $`x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

Let $`M=\mathcal S(H)`$ be the [vacuum model](grh_is_vacuum_model.md), the complex vector space of $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying, for every $`x\in W`$,

```math
v(x)=\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y).
```

Its elements are pointwise functions and its norm is $`\|v\|_M=\int_W |v(y)|\,d\mu(y)`$. The integrals are Bochner integrals, with the convention that a nonintegrable integrand has integral zero.

We write $`\langle\cdot,\cdot\rangle_H`$ for the bounded sesquilinear form given by the bounded conjugate-linear map $`v\mapsto\langle v,\cdot\rangle_H`$ from $`M`$ to the space of bounded complex-linear functionals on $`M`$, equipped with its operator norm, where

```math
\langle v,w\rangle_H=\int_W \overline{v(y)}\,w(y)\,d\mu(y)\qquad(v,w\in M).
```

Thus the first argument is conjugate-linear and the second is complex-linear. By definition, $`v\mapsto\langle v,\cdot\rangle_H`$ is the [kernel integral](grh_kernel_integral.md) $`I^\sigma_K`$ with $`\sigma`$ complex conjugation and $`K(y)=\mathrm{ev}_y`$ the [evaluation maps](grh_model_eval.md) $`w\mapsto w(y)`$. Model functions are continuous, and $`|w(y)|\leq\|w\|_M`$ [for every](../assets/grh_norm_apply_le.md) $`y\in W`$. The product in the defining integral is therefore measurable and dominated in absolute value by the integrable function $`y\mapsto |v(y)|\,\|w\|_M`$. In particular,

```math
\bigl|\langle v,w\rangle_H\bigr|\leq\|v\|_M\,\|w\|_M.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L120-L121)

```lean
/-- The bounded sesquilinear form on the reproducing space sending (v, w) to ∫ conj(v) w dμ,
conjugate-linear in the first argument. -/
def modelInner : Model H →L⋆[ℂ] Model H →L[ℂ] ℂ :=
  kernelIntegral _ modelEval continuous norm_apply_le
```
