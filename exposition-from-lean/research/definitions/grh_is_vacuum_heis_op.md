---
type: definition
title: "Heisenberg operator on the vacuum reproducing space"
status: draft
depends_on: [grh_is_vacuum_model, grh_is_vacuum_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.heisOp"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "100-100"
  statement_hash: "bfbd296a1a47"
  proof_hash: "5a86c5d5a387"
---

## Statement

Let $`W`$ be an additive abelian group with a topology, and let $`H`$ be a Heisenberg structure on $`W`$. Its defining map $`\beta\colon W\times W\to\mathbb C`$ is jointly continuous and satisfies, for all $`x,x',y,y'\in W`$,

```math
\beta(x+x',y)=\beta(x,y)\beta(x',y),\qquad
\beta(x,y+y')=\beta(x,y)\beta(x,y'),\qquad
\beta(x,x)=1,\qquad |\beta(x,y)|=1.
```

Assume that $`W`$ is a second-countable topological additive group equipped with its Borel $`\sigma`$-algebra. Let $`\mu`$ be an additive Haar measure on $`W`$. Let $`e\colon W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. This means that $`e`$ is continuous, $`\mu`$-integrable, even and real-valued, that $`e(0)=1`$, and that for every $`y\in W`$ and then every $`x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

The [vacuum model](grh_is_vacuum_model.md) $`M=\mathcal S(H)`$ consists of the $`\mu`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying, for every $`t\in W`$,

```math
\int_W v(y)\,\beta(y,t)\,e(t-y)\,d\mu(y)=v(t).
```

The integrals are Bochner integrals, with the convention that a nonintegrable integrand has integral zero. The elements of $`M`$ are pointwise functions, with pointwise vector space operations and norm $`\|v\|_M=\int_W |v(z)|\,d\mu(z)`$.

For each $`x\in W`$, we write $`\varrho(x)\colon M\to M`$ for the Heisenberg operator: the continuous complex-linear endomorphism given by the value at $`x`$ of the [Heisenberg representation](grh_is_vacuum_heis_rep.md) $`\varrho`$ on $`M`$. Its action on every $`v\in M`$ at every $`z\in W`$ is

```math
(\varrho(x)v)(z)=\beta(x,z)\,v(z-x).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L100-L100)

```lean
/-- For x in W, the Heisenberg operator on the reproducing space of the vacuum: it sends v to
the function z ↦ β(x,z) v(z−x). -/
abbrev heisOp : Model H →L[ℂ] Model H := heisRep.ρ x
```
