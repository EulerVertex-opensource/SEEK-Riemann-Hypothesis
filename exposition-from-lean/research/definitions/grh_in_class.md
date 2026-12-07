---
type: definition
title: "Class of Galois lattices with prescribed period, Hodge–Tate jump, and inertia conditions"
status: draft
depends_on: [grh_is_admissible_2, grh_jump, grh_is_killed_by, grh_is_pot_crys, grh_hodge_tate_maps, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.InClass"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "41-42"
  statement_hash: "ade3a1b157d5"
  proof_hash: "e323c169e45d"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`F`$ be a filter on $`\Gamma`$, let $`K(s,Q)`$ be a predicate on $`\Gamma\times O[X]`$, and let $`U`$ assign a finite subset $`U(g)\subseteq\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`g\colon O\to\mathbb C_p`$. Let $`Y`$ be a Galois lattice with underlying finite free $`O`$-module $`T`$, compatible $`\mathbb Z_p`$-module structure, and $`O`$-linear representation $`\rho\colon\Gamma\to\mathrm{Aut}_O(T)`$.

Write $`B=B_{\mathrm{cris}}`$ for the period ring $`B^+[1/\mu]`$ used here, and write $`W=B\otimes_{\mathbb Z_p}T`$. For $`h\in\Gamma`$, let $`A_h`$ be the $`\mathbb Z_p`$-linear map on $`W`$ given by $`b\otimes t\mapsto j(h)(b)\otimes\rho(h)t`$. Let $`N=j^*(\mathcal N_{G_p}(1))`$ be the pullback of the neighborhood filter at the identity. Define

```math
D_{\mathrm{pcris}}(\rho)=\{d\in W\mid A_h d=d\text{ for }N\text{-almost every }h\}.
```

Thus $`d\in D_{\mathrm{pcris}}(\rho)`$ means there is a neighborhood $`V`$ of $`1`$ in $`G_p`$ such that $`A_h d=d`$ for every $`h`$ with $`j(h)\in V`$. The representation is [potentially crystalline](grh_is_pot_crys.md) in the sense of this definition when $`D_{\mathrm{pcris}}(\rho)`$ spans $`W`$ over $`B`$.

We say that $`Y`$ lies in the class $`(F,K,U)`$ if all three conditions hold.

1. The elements $`d\in W`$ fixed by $`A_h`$ for $`(N\vee F)`$-almost every $`h`$ span $`W`$ over $`B`$, that is, $`\rho`$ is [admissible](grh_is_admissible_2.md) along $`N\vee F`$. For each such $`d`$, the relation $`A_h d=d`$ holds both for $`N`$-almost every $`h`$ and for $`F`$-almost every $`h`$.
2. For every $`\mathbb Z_p`$-algebra homomorphism $`g\colon O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, if the [jump multiplicity](grh_jump.md) $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,g)`$ is nonzero, then $`u\in U(g)`$. Here $`\mathrm{HT}_u(\rho,g)`$ [↗](grh_hodge_tate_maps.md) is the space of $`g`$-semilinear maps $`f\colon T\to\mathbb C_p`$ satisfying, for each $`t\in T`$ and for $`N`$-almost every $`h\in\Gamma`$,

   $`\displaystyle f(\rho(h)t)=\chi(h)^{-u}\,j(h)\bigl(f(t)\bigr),`$

   where $`\chi`$ is the cyclotomic character on $`\Gamma`$. The eventual condition may depend on $`t`$. The dimension is taken with the convention that it is zero when the space is infinite-dimensional.
3. For every $`s\in\Gamma`$ and every $`Q\in O[X]`$, if $`K(s,Q)`$ holds and $`j(s)`$ lies in the inertia group of the valuation ring of $`\overline{\mathbb Q}_p`$, then $`\rho`$ is potentially crystalline and $`Q`$ evaluates to zero at $`\beta_{s,0}`$ as an endomorphism of $`W`$. Here $`\beta_{s,0}`$ [↗](grh_linear_frob.md) is the chosen $`B`$-linear endomorphism of $`W`$ satisfying $`\beta_{s,0}(d)=A_s d`$ for every $`d\in D_{\mathrm{pcris}}(\rho)`$, with an arbitrary $`B`$-linear endomorphism chosen if no such extension exists. In the polynomial evaluation, each coefficient $`a\in O`$ acts by the $`B`$-linear map $`c(a)\colon b\otimes t\mapsto b\otimes(at)`$. Thus for $`Q(X)=\sum_i a_iX^i`$ the required equality is

   $`\displaystyle \sum_i c(a_i)\circ\beta_{s,0}^{\,i}=0\qquad\text{in }\mathrm{End}_B(W).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L41-L42)

```lean
/-- Y is admissible for periods fixed both near 1 and F-almost everywhere, has jumps in U(g) at
each embedding g, and Q kills (s, 0) whenever K(s, Q) and j(s) is in inertia. -/
def InClass := IsAdmissible Y.ρ (nearOne Γ ⊔ F) ∧ (∀ g u, jump Y.ρ g u ≠ 0 → u ∈ U g) ∧
  ∀ s Q, K s Q → IsWeilPair (toGp s) 0 → IsKilledBy Y.ρ s 0 Q
```
