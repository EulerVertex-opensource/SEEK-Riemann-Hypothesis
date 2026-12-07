---
type: definition
title: "The vacuum model of a Heisenberg pairing"
status: draft
depends_on: [grh_model_submodule]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.Model"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "35-35"
  statement_hash: "18f61234cf4a"
  proof_hash: "a2d46e827881"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, and let $`\mu`$ be a measure on $`W`$. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous pairing $`\beta\colon W\times W\to\mathbb C`$ satisfying, for all $`x,x',y,y'\in W`$,

```math
\begin{aligned}
\beta(x+x',y)&=\beta(x,y)\beta(x',y),\\
\beta(x,y+y')&=\beta(x,y)\beta(x,y'),\\
\beta(x,x)&=1,\qquad |\beta(x,y)|=1.
\end{aligned}
```

Let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. For every $`y\in W`$ and every $`x\in W`$, it satisfies

```math
\int_W e(z)\bigl(\beta(z,y)\bigl(\beta(z+y,x)e(x-(z+y))\bigr)\bigr)\,d\mu(z)=e(y)e(x).
```

We write $`\mathcal S(H)`$ for the vacuum model: the [reproducing subspace](grh_model_submodule.md) of the space of functions $`W\to\mathbb C`$, regarded as a complex vector space in its own right. An element is a function $`v\colon W\to\mathbb C`$ such that $`v`$ is $`\mu`$-integrable and, for every $`x\in W`$,

```math
\int_W v(y)\bigl(\beta(y,x)e(x-y)\bigr)\,d\mu(y)=v(x).
```

The vector-space operations are pointwise, and the reproducing identity holds at every point of $`W`$. The integrals are Bochner integrals, with value zero for a nonintegrable integrand. For each $`x`$, [integrability](../assets/grh_integrable_mul_kernel.md) of $`v`$ ensures integrability of the reproducing integrand $`y\mapsto v(y)\beta(y,x)e(x-y)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L35-L35)

```lean
/-- The space of integrable v with v(x) = ∫ v(y) β(y,x) e(x−y) dμ(y), as a type; it carries the
L¹ norm. -/
def IsVacuum.Model := ↥he.modelSubmodule
```
