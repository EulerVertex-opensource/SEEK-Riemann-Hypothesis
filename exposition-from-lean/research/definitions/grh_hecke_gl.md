---
type: definition
title: "Local Hecke operator for the general linear group"
status: draft
depends_on: [lib_spherical_hecke_operators_gln]
uses_definitions: [grh_kw]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heckeGL"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "137-138"
  statement_hash: "0ba0c9057cc6"
  proof_hash: "4e3202fe2c65"
---

## Statement

Let $`E`$ be a number field, $`I`$ a finite matrix index set, and $`w`$ a finite place of $`E`$. Write $`E_w`$ for the completion at $`w`$ and $`\mathcal O_w`$ for its valuation ring. Put $`G=\mathrm{GL}_I(E_w)`$ and let $`K_w=\mathrm{GL}_I(\mathcal O_w)\subseteq G`$ be the integral subgroup at $`w`$, so that $`K_w`$ consists of the matrices whose entries and whose inverse's entries lie in $`\mathcal O_w`$.

Let $`A`$ be a commutative semiring, $`W`$ an additive commutative monoid with an $`A`$-module structure, and $`\pi\colon G\to\mathrm{End}_A(W)`$ a representation, with composition as multiplication in $`\mathrm{End}_A(W)`$. For every $`j\in\mathbb N`$, define $`D_j\subseteq G`$ by

```math
D_j=\{g\in G\mid (\forall a,b\in I,\ v_w(g_{ab})\le 1)\ \land\ (\forall a,b\in I,\ v_w((g^{-1})_{ab})\le \mathrm{exp}(1))\ \land\ v_w(\det g)=\mathrm{exp}(-j)\}.
```

Here $`v_w`$ is the multiplicative valuation on $`E_w`$, and $`\mathrm{exp}(m)`$ denotes the value corresponding to the integer $`m`$ in the multiplicatively written value group. In particular, $`-j`$ is the negative of the integer image of $`j`$. Let $`\mathbf 1_{D_j}\colon G\to A`$ take the value $`1_A`$ on $`D_j`$ and $`0_A`$ elsewhere. For each pair $`(G,K_w)`$, fix once and for all a single section $`s\colon G/K_w\to G`$ of the canonical projection $`G\to G/K_w`$ (the same section used in all operators on $`G/K_w`$, including the [partial Hecke operator](grh_partial_hecke.md)), and write $`\tilde q=s(q)`$ for each coset $`q\in G/K_w`$. The $`j`$-th Hecke operator is the $`A`$-linear endomorphism

```math
\pi(T_j)=\sum_{q\in G/K_w}^{\mathrm f}\mathbf 1_{D_j}(\tilde q)\,\pi(\tilde q).
```

The product in each summand is scalar multiplication in $`\mathrm{End}_A(W)`$. The sum adds the nonzero summands when there are finitely many and is defined to be the zero endomorphism when there are infinitely many.

## Relation to the standard definition

The set $`D_j`$ is the basic double coset $`K_w\varpi^{(j)}K_w`$ for $`j\le|I|`$ and is empty for $`j>|I|`$. For $`n=|I|\ge 1`$, $`0\le j\le n`$, $`A=\mathbb C`$, a smooth representation $`\pi`$, and a $`K_w`$-fixed vector $`v`$, the vector $`\pi(T_j)v`$ is the action of the $`j`$-th operator in [Spherical Hecke operators](../library/bump_automorphic_forms_representations/definitions/lib_spherical_hecke_operators_gln.md) $`T_j`$ of $`\mathrm{GL}_n`$ over a nonarchimedean local field. The definition here allows any commutative semiring of coefficients and any representation; on vectors that are not $`K_w`$-fixed its value can depend on the chosen coset representatives.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L137-L138)

```lean
/-- The j-th Hecke operator on a representation π of GL_n(E_w): the action (`heckeFun`) of
the indicator function of `basicDoubleCoset` j, for K = GL_n(O_w). -/
def heckeGL {A W} [CommSemiring A] [AddCommMonoid W] [Module A W] (π : Representation A
  (GL n (LocField w)) W) j := heckeFun π (Kw ..) ((basicDoubleCoset n w j).indicator 1)
```
