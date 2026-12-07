---
type: definition
title: "A conjugate self-dual column of level $S$"
status: draft
depends_on: [grh_is_conj_self_dual, grh_is_finite_type_at, grh_has_jumps_at, grh_is_good_at, grh_padic_iso, grh_conj_gal_2, grh_induces_place, grh_is_pot_crys, grh_is_crystalline]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsColumn"
  module: "New.Selmer.AptTupleDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/AptTupleDefs.lean"
  lines: "43-45"
  statement_hash: "74f472faa00c"
  proof_hash: "96ca47db8d84"
uses_definitions: [grh_closure_place, grh_is_place_over_2]
---

## Statement

Let $`\ell`$ be a prime natural number, let $`P`$ be a parameter record, and let $`D`$ be admissible data for $`P`$. Let $`E`$ be the CM field of $`D`$, with its designated embedding $`i_E\colon E\hookrightarrow\Omega`$ into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Write $`k=\overline{\mathbb Q}_\ell`$ and fix the [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell\colon\mathbb C\xrightarrow{\sim}k`$. Let $`n`$ be a finite index set, $`t\in\mathbb N`$, and $`J`$ a function assigning a multiset of integers to each ring homomorphism $`E\to\mathbb C`$. Let $`S`$ be a set of finite places of $`E`$, identified with the nonzero prime ideals of $`\mathcal O_E`$, and let $`R\colon G_E\to\mathrm{GL}_n(k)`$ be a group homomorphism, where $`G_E=\mathrm{Gal}(\Omega/E)`$ and the matrices have rows and columns indexed by $`n`$.

We say that $`R`$ is a conjugate self-dual column of level $`S`$ (for $`t`$ and $`J`$) if the following two conditions hold.

1. $`R`$ is [conjugate self-dual](grh_is_conj_self_dual.md) of weight $`t`$. This requires $`R`$ to be continuous and its trace form to be nondegenerate on the $`k`$-linear span of $`R(G_E)`$. Explicitly, any $`X`$ in that span with $`\mathrm{tr}(XR(\sigma))=0`$ for every $`\sigma\in G_E`$ must be zero. It also requires, for every $`\sigma\in G_E`$,

   $`\displaystyle \mathrm{tr}R(\sigma^{\mathsf c})=\chi_\ell(\sigma)^{-\max(t-1,0)}\mathrm{tr}R(\sigma^{-1}),`$

   where $`\sigma^{\mathsf c}=\mathsf c\sigma\mathsf c`$ is [conjugation](grh_conj_gal_2.md) by the chosen complex conjugation $`\mathsf c`$ on $`\Omega`$ and $`\chi_\ell`$ is the $`\ell`$-adic cyclotomic character with values viewed in $`k`$. The subtraction in the exponent is truncated at zero, so the cyclotomic factor is $`1`$ for both $`t=0`$ and $`t=1`$.

2. The local conditions use the sets

```math
L_\ell=\{v:\ell\in v\},\qquad L_g=\{v:\exists i\in\{0,1\},\ g_i\in v\},
```

where $`g_0,g_1`$ are the two level primes of $`D`$ and the integers in these membership tests are viewed in $`\mathcal O_E`$. For every finite place $`v\notin S\setminus(L_\ell\cup L_g)`$ and then for every valuation subring $`A\in\mathrm{Spv}(\Omega)`$ lying over $`v`$, one requires

```math
R\text{ is of finite type at }A\ \land\ R\text{ has Hodge–Tate jumps }J\text{ at }A\ \land\ \bigl(v\notin L_g\ \Longrightarrow\ R\text{ is good at }A\bigr).
```

Here $`\mathrm{Spv}(\Omega)`$ is the set of valuation subrings of $`\Omega`$, which includes the trivial valuation subring $`\Omega`$. Lying over $`v`$ means that for every $`x\in\mathcal O_E`$, one has $`|i_E(x)|_A<1`$ if and only if $`x\in v`$, where $`|\cdot|_A`$ denotes the multiplicative valuation attached to $`A`$. Write $`I_A`$ for the inertia subgroup of $`G_E`$ at $`A`$ and $`R_A`$ for the restriction to the decomposition subgroup at $`A`$, acting on $`k^n`$. An $`\ell`$-adic embedding inducing $`A`$, $`M\in\mathrm{Emb}_\ell(A)`$, comprises an embedding $`e_M\colon\Omega\to k`$ and a compatible open embedding of the decomposition subgroup into $`G_\ell=\mathrm{Gal}(k/\mathbb Q_\ell)`$, such that the pair [induces](grh_induces_place.md) $`A`$ and identifies the decomposition subgroup with a decomposition group in $`G_\ell`$.

- $`R`$ [is of finite type](grh_is_finite_type_at.md) at $`A`$ means that if $`|\ell|_A=1`$, then $`R(\sigma)=1`$ for every $`\sigma\in I_A`$ in some neighborhood of the identity in $`G_E`$. It also requires $`R_A`$ to be [potentially crystalline](grh_is_pot_crys.md) for every $`M\in\mathrm{Emb}_\ell(A)`$.
- $`R`$ [has Hodge–Tate jumps](grh_has_jumps_at.md) $`J`$ at $`A`$ means that for every such $`M`$, every coefficient embedding $`\gamma\colon k\to\mathbb C_\ell`$, and every $`h\in G_\ell`$ such that $`\gamma(x)`$ is the image of $`h(x)`$ in $`\mathbb C_\ell`$ for all $`x\in k`$, the following equality holds for every $`u\in\mathbb Z`$:

```math
\mathrm{mult}_u J\bigl(\iota_\ell^{-1}\circ h^{-1}\circ e_M\circ i_E\bigr)
=\mathrm{jump}(R_A,\gamma,u).
```

Here $`\mathrm{mult}_u`$ counts occurrences of $`u`$ and $`\mathrm{jump}`$ is the formal Hodge–Tate jump multiplicity for the local representation with the data of $`M`$.
- $`R`$ [is good](grh_is_good_at.md) at $`A`$ means that if $`|\ell|_A=1`$, then $`R(\sigma)=1`$ for every $`\sigma\in I_A`$. It also requires $`R_A`$ to be [crystalline](grh_is_crystalline.md) for every $`M\in\mathrm{Emb}_\ell(A)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/AptTupleDefs.lean#L43-L45)

```lean
/-- A column of level S: R satisfies `IsConjSelfDual`; at places off S or above ℓg it is
potentially crystalline (finite on inertia off ℓ) with jumps J, and crystalline (unramified
off ℓ) if the place is prime to g. -/
structure IsColumn extends IsConjSelfDual t R where
  local_conditions : ∀ v ∉ S \ (placesDividing _ ℓ ∪ placesAboveG D), ∀ ⦃A : ClosurePlace⦄,
    IsPlaceOver A v → IsFiniteTypeAt R A ∧ HasJumpsAt R A J ∧ (v ∉ placesAboveG D → IsGoodAt R A)
```
