---
type: lemma
title: "Integral formula for bounded linear maps on the vacuum reproducing space"
status: draft
source:
  kind: note
depends_on: [grh_map_integrated_eq_integral, grh_weil_model_complete_schwartz_bruhat, grh_norm_apply_le]
uses_definitions: [grh_is_vacuum_model, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_is_vacuum_heis_rep, grh_rep_integrated, grh_model_eval, grh_kernel_integral]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.map_eq_integral"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "203-204"
  statement_hash: "183e0525e09f"
  proof_hash: "7fbe10b6fccb"
---

## Statement

Let $`W`$ be a second-countable topological abelian group equipped with its Borel $`\sigma`$-algebra. Let $`H`$ be a Heisenberg structure on $`W`$, given by a jointly continuous map $`\beta\colon W\times W\to\mathbb C`$ that is multiplicative in each additive variable and satisfies $`|\beta(x,y)|=1`$ and $`\beta(x,x)=1`$ for all $`x,y\in W`$. Let $`\mu`$ be an additive Haar measure on $`W`$. Let $`e\colon W\to\mathbb C`$ be a continuous, $`\mu`$-integrable, even, real-valued function with $`e(0)=1`$ such that, for every $`y\in W`$ and every $`x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e(x-(z+y))\,d\mu(z)=e(y)e(x).
```

Write $`M=\mathcal S(H)`$ for the [vacuum model](../definitions/grh_is_vacuum_model.md), the reproducing space of $`\mu`$-integrable functions $`u\colon W\to\mathbb C`$ satisfying, at every $`x\in W`$,

```math
u(x)=\int_W u(y)\,\beta(y,x)\,e(x-y)\,d\mu(y).
```

Equip $`M`$ with the norm $`\|u\|_M=\int_W |u(x)|\,d\mu(x)`$. Let $`\varphi^\circ_H\in M`$ be the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md), represented by $`e`$, and let the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) $`\varrho(y)`$ act on $`M`$ by $`(\varrho(y)u)(x)=\beta(y,x)u(x-y)`$ for $`x,y\in W`$. Let $`Y`$ be a complex Banach space. Then for every $`v\in M`$ and every bounded complex-linear map $`T\colon M\to Y`$,

```math
T(v)=\int_W v(y)\,T\bigl(\varrho(y)\varphi^\circ_H\bigr)\,d\mu(y),
```

where the integral is a $`Y`$-valued Bochner integral.

## Proof

Because $`W`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`H`$ is a Heisenberg structure on $`W`$, $`\mu`$ is an additive Haar measure on $`W`$, and $`e`$ is a vacuum for $`(H,\mu)`$, the vacuum model $`M`$ is complete for $`\|\cdot\|_M`$ by part 1 of [completeness of the vacuum model](grh_weil_model_complete_schwartz_bruhat.md). Under the same hypotheses, the operators $`\varrho(y)`$ form the [Heisenberg representation](../definitions/grh_is_vacuum_heis_rep.md) $`\varrho`$ of $`H`$ on $`M`$, which is jointly continuous and isometric, and we write $`I_\varrho`$ for its [integrated form](../definitions/grh_rep_integrated.md).

For each $`x\in W`$, the [point evaluation](../definitions/grh_model_eval.md) $`\mathrm{ev}_x\colon M\to\mathbb C`$, $`\mathrm{ev}_x(u)=u(x)`$, is complex-linear and continuous, since $`|u(x)|\le\|u\|_M`$ for every $`u\in M`$ by the [pointwise evaluation bound](grh_norm_apply_le.md). Since both $`M`$ and $`\mathbb C`$ are complete, [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) applied to $`\varrho`$, $`\mathrm{ev}_x`$, $`v\in M`$, and $`\varphi^\circ_H\in M`$ gives, for every $`x\in W`$,

```math
\bigl(I_\varrho(v)\varphi^\circ_H\bigr)(x)
=\mathrm{ev}_x\bigl(I_\varrho(v)\varphi^\circ_H\bigr)
=\int_W v(y)\,\mathrm{ev}_x\bigl(\varrho(y)\varphi^\circ_H\bigr)\,d\mu(y)
=\int_W v(y)\,\beta(y,x)\,e(x-y)\,d\mu(y)
=v(x),
```

using $`(\varrho(y)\varphi^\circ_H)(x)=\beta(y,x)\varphi^\circ_H(x-y)=\beta(y,x)e(x-y)`$ and the reproducing identity for $`v\in M`$. Because elements of $`M`$ are pointwise functions on $`W`$, this yields $`I_\varrho(v)\varphi^\circ_H=v`$.

Set $`g(y)=v(y)\,\varrho(y)\varphi^\circ_H`$. The [kernel integral](../definitions/grh_kernel_integral.md) defining $`I_\varrho`$ uses the identity on $`\mathbb C`$ and the operator family $`\varrho`$. The vacuum orbit is continuous, and each $`\varrho(y)`$ is an isometry. Thus the kernel integral gives Bochner integrability of $`g`$ in $`M`$, with $`\|g(y)\|_M=|v(y)|\,\|\varphi^\circ_H\|_M`$. Since $`T`$ is continuous, $`T\circ g`$ is almost everywhere strongly measurable. Its norm is bounded by $`\|T\|\,\|g(y)\|_M`$, an integrable function. Hence $`T(g(y))=v(y)\,T(\varrho(y)\varphi^\circ_H)`$ is Bochner integrable in $`Y`$.

Applying [commutation of continuous linear maps with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) once more to the given bounded complex-linear map $`T\colon M\to Y`$ between the complete spaces $`M`$ and $`Y`$, with the same representation $`\varrho`$ and vectors $`v,\varphi^\circ_H\in M`$, we conclude that

```math
T(v)=T\bigl(I_\varrho(v)\varphi^\circ_H\bigr)=\int_W v(y)\,T\bigl(\varrho(y)\varphi^\circ_H\bigr)\,d\mu(y).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Model.lean#L203-L204)

```lean
/-- For a bounded linear map T from the reproducing space to a complex Banach space and any v in
that space, Tv = ∫ v(y) T(ρ(y)vac) dμ(y). -/
lemma map_eq_integral (T : Model H →L[ℂ] Y) : T v = ∫ y, v y •
  T (heisOp y vacElem) ∂μ := by rw [← Rep.map_integrated_eq_integral, integrated_vacElem]
```
