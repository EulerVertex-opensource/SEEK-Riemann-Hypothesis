---
type: definition
title: "The vacuum element of the reproducing space"
status: draft
depends_on: [grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.vacElem"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "103-103"
  statement_hash: "9b322c4f5685"
  proof_hash: "088d08349b61"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel measurable structure. Let $`H`$ be specified by a jointly continuous map $`\beta=\beta_H:W\times W\to\mathbb C`$ that is multiplicative in each additive variable and satisfies $`|\beta(x,y)|=1`$ and $`\beta(x,x)=1`$ for all $`x,y\in W`$. Let $`\mu`$ be a measure on $`W`$ and let $`e:W\to\mathbb C`$ be a vacuum for $`(H,\mu)`$. Thus $`e`$ is continuous and $`\mu`$-integrable, $`e(0)=1`$, and $`e(-x)=e(x)`$ and $`\overline{e(x)}=e(x)`$ for every $`x\in W`$. For every $`y\in W`$ and then every $`x\in W`$, it satisfies

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

We write $`\varphi^\circ_H`$ for the vacuum element: the element of the [vacuum model](grh_is_vacuum_model.md) $`\mathcal S(H)`$ whose underlying pointwise function is $`e`$. An element of this model is a function $`v:W\to\mathbb C`$ that is $`\mu`$-integrable and satisfies the identity

```math
\int_W v(z)\,\beta(z,x)\,e(x-z)\,d\mu(z)=v(x)\qquad\text{for every }x\in W.
```

For $`\varphi^\circ_H`$, integrability is the integrability axiom for $`e`$. The reproducing identity is the vacuum identity at $`y=0`$. Multiplicativity gives $`\beta(z,0)=\beta(z,0)^2`$, and unit modulus gives $`\beta(z,0)\ne 0`$, so $`\beta(z,0)=1`$. Together with $`e(0)=1`$, this specialization gives the required identity for every $`x\in W`$. The integrals are Bochner integrals, with the value zero on nonintegrable integrands. The model's reproducing integrand $`z\mapsto v(z)\beta(z,x)e(x-z)`$ [is integrable for every integrable](../assets/grh_integrable_mul_kernel.md) $`v`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L103-L103)

```lean
/-- The function e itself, viewed as an element of the reproducing space it defines. -/
def vacElem : Model H := ⟨e, he.6, by simpa [he.2] using he.5 0⟩
```
