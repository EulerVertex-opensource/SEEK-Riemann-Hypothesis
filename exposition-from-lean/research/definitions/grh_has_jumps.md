---
type: definition
title: "Prescribed multiset of Hodge–Tate jumps"
status: draft
depends_on: [grh_jump, lib_hodge_tate_multiplicities, grh_hodge_tate_maps]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasJumps"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "101-101"
  statement_hash: "b8e3c31eae56"
  proof_hash: "deba711d1d5b"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j:\Gamma\to G_p`$ whose image is open. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module, and let $`\rho`$ be a representation of $`\Gamma`$ on $`T`$ by $`R`$-linear automorphisms. Fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma:R\to\mathbb C_p`$ and a finite multiset $`J`$ of integers.

For $`u\in\mathbb Z`$, let $`\mathrm{HT}_u(\rho,\gamma)`$ be the [space of Hodge–Tate maps of weight](grh_hodge_tate_maps.md) $`u`$: the $`\overline{\mathbb Q}_p`$-vector space of additive maps $`f:T\to\mathbb C_p`$ satisfying $`f(rx)=\gamma(r)f(x)`$ for all $`r\in R`$ and $`x\in T`$, and having the following property. For every $`x\in T`$ there is a neighborhood $`U`$ of $`1`$ in $`G_p`$ such that for every $`g\in\Gamma`$ with $`j(g)\in U`$,

```math
f(\rho(g)x)=\bigl(\chi(g)^{-u}\bigr)_{\mathrm{scal}}\,j(g)(f(x)).
```

Here $`\chi`$ is the $`p`$-adic cyclotomic character of $`\Gamma`$, the subscript $`\mathrm{scal}`$ takes the underlying scalar of the unit, and $`j(g)`$ acts on $`\mathbb C_p`$ by the Galois action. The [jump multiplicity](grh_jump.md) $`\mathrm{jump}(\rho,\gamma,u)`$ is the dimension of $`\mathrm{HT}_u(\rho,\gamma)`$ over $`\overline{\mathbb Q}_p`$ when this space is finite-dimensional and is $`0`$ when it is infinite-dimensional, by convention.

We say that $`\rho`$ has Hodge–Tate jumps $`J`$ at $`\gamma`$ if

```math
\forall u\in\mathbb Z,\qquad \mathrm{jump}(\rho,\gamma,u)=\mathrm{count}_J(u),
```

where $`\mathrm{count}_J(u)`$ is the number of occurrences of $`u`$ in $`J`$, including zero when $`u`$ is absent.

## Relation to the standard definition

In the setting of [Hodge–Tate multiplicities and Hodge–Tate weights](../library/fontaine_padic_galois_representations/definitions/lib_hodge_tate_multiplicities.md), take $`\Gamma=G_K`$ with $`j`$ the inclusion, $`R=E`$, $`T=V`$ and $`\gamma=\tau`$, and assume that $`V`$ is Hodge–Tate at $`\tau`$. Then $`\mathrm{jump}(\rho,\gamma,u)=m_\tau(V,u)`$ for every $`u`$ (see [the jump multiplicity](grh_jump.md)). So $`\rho`$ has Hodge–Tate jumps $`J`$ at $`\gamma`$ exactly when $`J`$ is the multiset of Hodge–Tate weights of $`V`$ at $`\tau`$, in the sign convention of that definition, in which $`\mathbb Q_p(1)`$ has weight $`-1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L101-L101)

```lean
/-- The property of a multiset J of integers that for every integer u the multiplicity of the
jump u of T at γ equals its count in J. -/
def HasJumps J := ∀ u, jump ρ γ u = Multiset.count u J
```
