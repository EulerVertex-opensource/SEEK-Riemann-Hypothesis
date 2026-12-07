---
type: lemma
title: "Pointwise extensionality of the vacuum model"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_vacuum_model, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.ext"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "63-63"
  statement_hash: "af223c35e686"
  proof_hash: "0968b7aa8b8f"
---

## Statement

Let $`W`$ be an additive abelian group with a topology, and let $`H`$ be a Heisenberg structure on $`W`$. Its function $`\beta\colon W\times W\to\mathbb C`$ is continuous, multiplicative in each variable with respect to addition on $`W`$, and satisfies $`|\beta(x,y)|=1`$ and $`\beta(x,x)=1`$ for all $`x,y\in W`$. Assume $`W`$ is a second-countable topological group with its Borel measurable structure. Let $`\mu`$ be a measure on $`W`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$, and for every $`y,x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

The integrals are Bochner integrals, with the convention that a nonintegrable integrand has integral zero. Let $`v,w`$ belong to the [vacuum model](../definitions/grh_is_vacuum_model.md) $`\mathcal S(H)`$, whose elements are the $`\mu`$-integrable functions $`f\colon W\to\mathbb C`$ satisfying

```math
\int_W f(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)=f(x)\qquad\text{for every }x\in W.
```

If the underlying functions satisfy $`v(x)=w(x)`$ for every $`x\in W`$, then $`v=w`$ as elements of $`\mathcal S(H)`$.

## Proof

An element of $`\mathcal S(H)`$ is determined by its underlying function, and functions that agree at every point of $`W`$ are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L63-L63)

```lean
@[ext] lemma ext {v w : Model H} : (∀ x, v x = w x) → v = w := Subtype.ext ∘ funext
```
