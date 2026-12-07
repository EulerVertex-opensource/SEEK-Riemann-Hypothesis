---
type: definition
title: "The multiplicative Hall map attached to polynomial labels"
status: draft
depends_on: [grh_hall, grh_green_tau, grh_hall_green_cuspidal, grh_brauer_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "labelChar"
  module: "Lib.LocalGL.Green.FrobeniusOrbits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/FrobeniusOrbits.lean"
  lines: "43-44"
  statement_hash: "dec27d417fd7"
  proof_hash: "9b0cef3dd13a"
uses_definitions: []
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be a field equipped with a $`k`$-algebra structure, and let $`T`$ be a multiplicative character of $`K`$ with values in $`\mathbb C`$. Write $`\mathrm{Hall}(k)`$ for the [complex-valued functions on similarity classes](grh_hall.md) of endomorphisms of finite-dimensional $`k`$-vector spaces, including dimension zero. Its induction product is given on an endomorphism $`g`$ of $`V`$ by

```math
(F*H)([g])=\sum_{\substack{W\le V\\g(W)\subseteq W}}F([g|_W])H([\bar g_{V/W}]),
```

where $`\bar g_{V/W}`$ is induced by $`g`$ on $`V/W`$. The zero is the zero function, and the unit is the function equal to $`1`$ on the dimension-zero class and $`0`$ elsewhere.

For a monic irreducible polynomial $`P\in k[X]`$, put $`d=\deg P`$ and $`Q=|k|^d`$. Let $`x\in K`$ be the value of Hilbert's epsilon operator for the predicate $`P(x)=0`$, with coefficients evaluated through the given $`k`$-algebra structure. Let $`a\in\mathbb N`$ be its value for the predicate

```math
T(x)=\bigl(\exp(2\pi i/(Q-1))\bigr)^a.
```

Each epsilon value satisfies its predicate when a witness exists and is an arbitrary element of its domain otherwise. The division is complex division, with division by zero defined to be zero. Set $`\theta_x=T^a`$, using the power in the monoid of multiplicative characters. For a function $`\eta`$ on $`K`$, write $`C_\eta`$ for [Green's cuspidal class function](grh_hall_green_cuspidal.md) of $`\eta`$, defined by taking the pointwise product of the [Brauer lift](grh_brauer_lift.md) $`\beta_\eta`$ with the induction inverse of the constant function $`\mathbf{1}`$, and then multiplying by $`\mathbf{1}`$ under the induction product. Define the [Green class function](grh_green_tau.md)

```math
\tau_P=(-1)^d[C_{\theta_x}]_d,
```

where $`[\,\cdot\,]_d`$ is the dimension-$`d`$ part, which retains the function on classes of dimension $`d`$ and sets it to zero on all other classes.

We write $`\Xi_c`$ for the image of $`c\in k[X]`$ under the monoid homomorphism $`k[X]\to\mathrm{Hall}(k)`$, depending on $`T`$, given by

```math
\Xi_c=\begin{cases}
0,&c=0,\\
\displaystyle\mathop{\prod}_{P\in\mathcal P(c)}^{*}\tau_P,&c\ne0.
\end{cases}
```

Here $`\mathcal P(c)`$ is the multiset of monic irreducible factors of $`c`$, counted with multiplicity, and the product uses $`*`$. An empty product is the Hall unit, so every nonzero constant maps to that unit. As a monoid homomorphism, the map satisfies $`\Xi_1=1_{\mathrm{Hall}(k)}`$ and $`\Xi_{cc'}=\Xi_c*\Xi_{c'}`$ for all $`c,c'\in k[X]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/FrobeniusOrbits.lean#L43-L44)

```lean
/-- The multiplicative map c ↦ Ξ_c: the product, by parabolic induction, of τ_P over the monic
irreducible factors P of c with multiplicity; Ξ_0 = 0. -/
def labelChar : k[X] →* Hall k :=
    ⟨⟨fun c ↦ ite (c = 0) 0 ((normalizedFactors c).map (greenTau T)).prod, by simp⟩, by aesop⟩
```
