---
type: definition
title: "Continuous point evaluation on the Heisenberg model"
status: draft
depends_on: [grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.modelEval"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "105-105"
  statement_hash: "6bf55911160c"
  proof_hash: "bce1a185ef57"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra, and let $`\mu`$ be a measure on $`W`$. Let $`H`$ be a Heisenberg structure on $`W`$, given by a jointly continuous function $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each variable with respect to addition in $`W`$ and satisfies $`|\beta(u,v)|=1`$ and $`\beta(u,u)=1`$ for all $`u,v\in W`$.

Let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and $`e(-u)=e(u)`$ and $`\overline{e(u)}=e(u)`$ for every $`u\in W`$. For every $`a\in W`$ and every $`b\in W`$, it satisfies

```math
\int_W e(z)\,\beta(z,a)\,\beta(z+a,b)\,e\bigl(b-(z+a)\bigr)\,d\mu(z)=e(a)e(b).
```

Write $`\mathcal S(H)`$ for the [vacuum model](grh_is_vacuum_model.md), the complex vector space of $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
\int_W v(y)\,\beta(y,t)\,e(t-y)\,d\mu(y)=v(t)\qquad\text{for every }t\in W.
```

The vector space operations are pointwise, and the norm is $`\|v\|=\int_W |v(y)|\,d\mu(y)`$. For each $`x\in W`$, we write $`\mathrm{ev}_x`$ for the point evaluation at $`x`$, the continuous complex-linear map

```math
\mathrm{ev}_x\colon \mathcal S(H)\longrightarrow\mathbb C,\qquad v\longmapsto v(x).
```

The underlying linear map is pointwise evaluation, which preserves addition and complex scalar multiplication. Continuity follows from the bound $`|v(x)|\le \|v\|`$ for every $`v\in\mathcal S(H)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L105-L105)

```lean
def modelEval : Model H →L[ℂ] ℂ := mkContinuous (by use! (· x) <;> simp) 1 (by simp [coe])
```
