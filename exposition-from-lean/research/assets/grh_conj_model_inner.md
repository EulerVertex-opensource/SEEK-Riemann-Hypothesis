---
type: lemma
title: "Conjugate symmetry of the vacuum model form"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_model_inner, grh_heisenberg_is_vacuum, grh_is_vacuum_model]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.conj_modelInner"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "141-142"
  statement_hash: "1e674da7941f"
  proof_hash: "4ceaecbd8c86"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a jointly continuous map $`\beta\colon W\times W\to\mathbb C`$ of modulus one that is multiplicative in each variable with respect to addition and satisfies $`\beta(x,x)=1`$ for every $`x\in W`$. Let $`\mu`$ be a measure on $`W`$ and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. This means that $`e`$ is continuous, $`\mu`$-integrable, even, and real-valued, that $`e(0)=1`$, and that for every $`y\in W`$ and every $`x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

The [vacuum model](../definitions/grh_is_vacuum_model.md) $`\mathcal S(H)`$ consists of the $`\mu`$-integrable functions $`f\colon W\to\mathbb C`$ satisfying

```math
\int_W f(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)=f(x)\qquad\text{for every }x\in W.
```

These are Bochner integrals, with the convention that a nonintegrable integrand has integral zero. On the model space let $`\langle v,w\rangle_H=\int_W\overline{v(y)}w(y)\,d\mu(y)`$ be the [model sesquilinear form](../definitions/grh_model_inner.md). Then for every $`v,w\in\mathcal S(H)`$,

```math
\overline{\langle v,w\rangle_H}=\langle w,v\rangle_H.
```

## Proof

Complex conjugation commutes with the Bochner integral, so $`\overline{\langle v,w\rangle_H}=\int_W v(y)\overline{w(y)}\,d\mu(y)=\langle w,v\rangle_H`$. This holds also under the zero convention, since $`\overline v w`$ and $`v\overline w`$ are integrable or not together.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L141-L142)

```lean
lemma conj_modelInner : conj (modelInner v w) =
  modelInner w v := by simp [← integral_conj, mul_comm]
```
