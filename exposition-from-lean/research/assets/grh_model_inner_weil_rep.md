---
type: lemma
title: "The Weil representation preserves the model sesquilinear form"
status: draft
source:
  kind: note
depends_on: [grh_conj_model_inner, grh_weil_op_mul]
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum, grh_is_vacuum_model, grh_model_inner, grh_weil_rep, grh_is_vacuum_vac_elem, grh_is_vacuum_heis_op]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.modelInner_weilRep"
  module: "Lib.Weil.Construction.WeilOperators"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/WeilOperators.lean"
  lines: "70-71"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively, with its Borel $`\sigma`$-algebra and an additive Haar measure $`\mu`$. Let $`H`$ be a [Heisenberg structure](../definitions/grh_heisenberg_2.md) on $`W`$ with bicharacter $`\beta=\beta_H`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Let $`G`$ be a topological group acting jointly continuously on $`W`$ by additive automorphisms, and let $`A`$ be a multiplier action of $`G`$ for $`(H,\mu,e)`$ with cocycle identically $`1`$: each $`g\in G`$ preserves $`\beta`$ and $`\mu`$, and $`A`$ provides a continuous multiplier $`\Delta\colon G\to\mathbb C`$ with $`\Delta(1)=1`$, $`\Delta(g^{-1})=\overline{\Delta(g)}`$ and, for all $`g,h\in G`$,

```math
\Delta(g)\Delta(h)\Delta((gh)^{-1})\int_W\left(\int_W e(h\cdot x)\,e((gh)\cdot y)\,\beta(x,y)\,e(x+y)\,d\mu(y)\right)d\mu(x)=1,
```

with the convention that the integral of a nonintegrable function is $`0`$. Let $`\mathcal S(H)`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md), $`\langle\cdot,\cdot\rangle_H`$ its [bounded sesquilinear form](../definitions/grh_model_inner.md), and $`\omega_A`$ the [Weil representation](../definitions/grh_weil_rep.md) of $`A`$ on $`\mathcal S(H)`$. Then for every $`g\in G`$ and all $`v,w\in\mathcal S(H)`$,

```math
\langle\omega_A(g)v,\omega_A(g)w\rangle_H=\langle v,w\rangle_H.
```

## Proof

Write $`M=\mathcal S(H)`$, $`\varphi^\circ=\varphi^\circ_H`$ for the [vacuum element](../definitions/grh_is_vacuum_vac_elem.md), $`\varrho`$ for the [Heisenberg operators](../definitions/grh_is_vacuum_heis_op.md) and $`\omega=\omega_A`$, so that $`\omega(g)v=\Delta(g)\int_W v(y)\,\varrho(g\cdot y)\varphi^\circ\,d\mu(y)`$.

**Step 1.** For $`w\in M`$ and $`a\in W`$, $`\langle w,\varrho(a)\varphi^\circ\rangle_H=\overline{w(a)}`$. Indeed, since $`|\beta|=1`$ gives $`\overline{\beta(a,x)}=\beta(a,x)^{-1}=\beta(x,a)`$, and $`e`$ is real and even,

```math
\overline{\langle w,\varrho(a)\varphi^\circ\rangle_H}=\int_W w(x)\,\overline{\beta(a,x)}\,e(x-a)\,d\mu(x)=\int_W w(x)\,\beta(x,a)\,e(a-x)\,d\mu(x)=w(a)
```

by the reproducing identity of $`w`$ at $`a`$.

**Step 2.** For $`v,w\in M`$ and $`g\in G`$, $`\langle\omega(g)v,w\rangle_H=\langle v,\omega(g^{-1})w\rangle_H`$. The functional $`u\mapsto\langle w,u\rangle_H`$ is bounded and complex-linear, so it commutes with the Bochner integral defining $`\omega(g)v`$; by Step 1,

```math
\langle w,\omega(g)v\rangle_H=\Delta(g)\int_W v(y)\,\overline{w(g\cdot y)}\,d\mu(y),
```

the integrand being integrable because $`v`$ is integrable and $`|w(x)|\le\|w\|`$. By [conjugate symmetry](grh_conj_model_inner.md), $`\langle\omega(g)v,w\rangle_H=\overline{\Delta(g)}\int_W\overline{v(y)}\,w(g\cdot y)\,d\mu(y)`$. The same formula with the roles of $`v`$ and $`w`$ exchanged and $`g`$ replaced by $`g^{-1}`$ gives

```math
\langle v,\omega(g^{-1})w\rangle_H=\Delta(g^{-1})\int_W w(y)\,\overline{v(g^{-1}\cdot y)}\,d\mu(y)=\overline{\Delta(g)}\int_W w(g\cdot y)\,\overline{v(y)}\,d\mu(y),
```

where we used $`\Delta(g^{-1})=\overline{\Delta(g)}`$ and the substitution $`y\mapsto g\cdot y`$, which preserves $`\mu`$. The two expressions agree.

**Step 3.** By Step 2 applied to $`v`$ and $`\omega(g)w`$, and since $`\omega`$ is a monoid homomorphism (the [Weil representation](../definitions/grh_weil_rep.md), whose multiplicativity is the [multiplication law](grh_weil_op_mul.md) for the trivial cocycle),

```math
\langle\omega(g)v,\omega(g)w\rangle_H=\langle v,\omega(g^{-1})\omega(g)w\rangle_H=\langle v,\omega(1)w\rangle_H=\langle v,w\rangle_H .
```

## Formalization

```lean
lemma modelInner_weilRep : modelInner (weilRep A g v) (weilRep A g w) =
  modelInner v w
```
