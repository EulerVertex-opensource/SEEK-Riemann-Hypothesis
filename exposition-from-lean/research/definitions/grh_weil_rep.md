---
type: definition
title: "The Weil representation for a trivial cocycle"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.weilRep"
  module: "Lib.Weil.Construction.WeilOperators"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/WeilOperators.lean"
  lines: "68-68"
  statement_hash: "876e3f357726"
  proof_hash: "0d633a889c48"
---

## Statement

Let $`W`$ be a second-countable topological abelian group with its Borel measurable structure and an additive Haar measure $`\mu`$. Let $`H`$ be a Heisenberg structure on $`W`$, given by a continuous map $`\beta\colon W\times W\to\mathbb C`$ of modulus one that is multiplicative in each variable and satisfies $`\beta(x,x)=1`$ for every $`x\in W`$. Let $`e\colon W\to\mathbb C`$ be a vacuum for $`H`$ and $`\mu`$. Thus $`e`$ is continuous, integrable, even, and real-valued, with $`e(0)=1`$, and for all $`y,x\in W`$,

```math
\int_W e(z)\,\beta(z,y)\,\beta(z+y,x)\,e\bigl(x-(z+y)\bigr)\,d\mu(z)=e(y)e(x).
```

Let $`G`$ be a group equipped with a topology and a jointly continuous action $`(g,x)\mapsto g\cdot x`$ on $`W`$ by additive group automorphisms. Let $`A`$ be a multiplier action with trivial cocycle. It is required that each $`g\in G`$ preserves $`\beta`$ and $`\mu`$, and $`A`$ gives a continuous map $`\Delta\colon G\to\mathbb C`$ satisfying $`\Delta(1)=1`$, $`\Delta(g^{-1})=\overline{\Delta(g)}`$ for every $`g\in G`$, and, for every $`g,h\in G`$,

```math
\Delta(g)\Delta(h)\Delta((gh)^{-1})\int_W\!\int_W e(h\cdot x)e((gh)\cdot y)\,\beta(x,y)e(x+y)\,d\mu(y)\,d\mu(x)=1.
```

Let $`M`$ be the complex normed space of actual integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
v(x)=\int_W v(y)\,\beta(y,x)e(x-y)\,d\mu(y)\qquad\text{for every }x\in W,
```

with norm $`\|v\|=\int_W|v(y)|\,d\mu(y)`$. The vacuum vector in $`M`$ is the function $`e`$ itself. For $`a\in W`$, the Heisenberg operator $`\rho(a)`$ on $`M`$ is given by $`(\rho(a)u)(x)=\beta(a,x)u(x-a)`$.

We write $`\omega_A`$ for the Weil representation of $`A`$: the monoid homomorphism from $`G`$ to the bounded complex-linear endomorphisms of $`M`$, whose unit is $`\mathrm{id}_M`$ and whose multiplication is composition. It sends each $`g\in G`$ to the operator defined, for every $`v\in M`$, by

```math
\omega_A(g)v=\Delta(g)\int_W v(y)\,\rho(g\cdot y)e\,d\mu(y).
```

The last integral is the $`M`$-valued Bochner integral. The integrals follow the convention that the integral of a nonintegrable integrand is zero. The identity law is $`\omega_A(1)=\mathrm{id}_M`$. The [multiplication law](../assets/grh_weil_op_mul.md) is $`\omega_A(gh)=\omega_A(g)\circ\omega_A(h)`$ for every $`g,h\in G`$; it holds because the trivial cocycle $`c\colon G\times G\to\mathbb C`$ is identically $`1`$, giving the normalization $`c(g',1)=1`$ for every $`g'\in G`$ and the scalar factor $`c(g,h)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/WeilOperators.lean#L68-L68)

```lean
/-- The Weil representation: for an action A with trivial cocycle, the homomorphism from G to
bounded operators sending g to v ↦ Δ(g) ∫ v(y) ρ(gy)vac dμ(y). -/
def weilRep := MonoidHom.mk ⟨_, weilOp_one A⟩ (by simp [weilOp_mul])
```
