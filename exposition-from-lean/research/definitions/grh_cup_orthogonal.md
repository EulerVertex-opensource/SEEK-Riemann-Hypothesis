---
type: definition
title: "Cup-orthogonal submodule for a family of Galois lattices"
status: draft
depends_on: [grh_lift_pairing, grh_cup_bounds, grh_mod_pairing, lib_amax_bmax, grh_zmod_pow_to_units]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.cupOrthogonal"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "72-75"
  statement_hash: "30926c7c3056"
  proof_hash: "ae395aa43d96"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`\Gamma`$ be a group equipped with a topology and a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. A Galois lattice $`T`$ here consists of a finite free $`O`$-module, a compatible $`\mathbb Z_p`$-module structure forming a scalar tower with $`O`$, and an $`O`$-linear representation $`\rho_T`$ of $`\Gamma`$. Write $`T`$ also for its underlying module. Fix a predicate $`\mathcal Q`$ on these lattices and a lattice $`L`$.

For each lattice $`T`$, let $`Z^1_f(T)`$ be the set of functions $`a\colon\Gamma\to T`$ for which there exists $`u\in B\otimes_{\mathbb Z_p}T`$ such that $`1\otimes a(g)=g\cdot u-u`$ for every $`g\in\Gamma`$. Here $`B=B_{\mathrm{cris}}`$ is [Colmez’s period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$, and the diagonal action uses $`j(g)`$ on $`B`$ and $`\rho_T(g)`$ on $`T`$.

A [pairing](grh_lift_pairing.md) $`P`$ of $`Y`$ and $`L`$ consists of $`m\in\mathbb N`$ (including $`0`$), an $`O`$-linear form $`\psi\colon Y\otimes_O L\to O(1)`$, a $`\mathbb Z_p`$-linear map $`f\colon O\to\mathbb Z_p`$, and $`d\in Z^1_f((Y\otimes_O L)^\vee(1))`$. The pairing satisfies $`p^m d(g)=g\cdot\psi-\psi`$ for every $`g\in\Gamma`$, with the induced action on the twisted dual $`\mathrm{Hom}_O(Y\otimes_O L,O(1))`$. The twist $`O(1)`$ has underlying module $`O`$ and action through the cyclotomic character via $`j`$. Put $`\langle y,\ell\rangle_P=f(\psi(y\otimes\ell))\bmod p^m`$, the [reduction](grh_mod_pairing.md) of $`P`$ modulo $`p^m`$, a $`\mathbb Z_p`$-bilinear map to $`\mathbb Z_p/p^m\mathbb Z_p`$. Let $`a\mapsto\zeta_{p^m}^{a}`$ be the [chosen homomorphism](grh_zmod_pow_to_units.md) from the additive group of this quotient into $`\overline{\mathbb Q}_p^\times`$, equipped with the discrete topology.

We write $`L^{\perp_{\mathcal Q}}`$ for the cup-orthogonal submodule: the $`O`$-submodule of all functions $`\Gamma\to L`$, with pointwise operations, consisting of the functions $`c`$ satisfying the following condition. For every lattice $`Y`$ and every pairing $`P`$ of $`Y`$ and $`L`$, if $`\mathcal Q(Y)`$ holds, then for every $`a\in Z^1_f(Y)`$ the cup product of $`a`$ and $`c`$ under $`P`$ is a [continuous coboundary](grh_cup_bounds.md), that is, there exists a continuous function $`v\colon\Gamma\to\overline{\mathbb Q}_p^\times`$ such that for all $`g,h\in\Gamma`$,

```math
\zeta_{p^m}^{\langle a(g),\,\rho_L(g)c(h)\rangle_P}
= j(g)\bigl(v(h)\bigr)\,v(gh)^{-1}\,v(g).
```

The submodule uses the pointwise zero and addition. It contains zero and is closed under addition by bilinearity and the subgroup property of the coboundaries. For $`o\in O`$, the identity $`\langle y,o\ell\rangle_P=\langle oy,\ell\rangle_P`$ reduces the test for $`oc`$ against $`a`$ to the test for $`c`$ against $`oa\in Z^1_f(Y)`$, giving closure under pointwise $`O`$-scalar multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L72-L75)

```lean
/-- The O-module L^{⊥𝒬} of functions c: Γ → L whose cup product with every a in Z_f(Y) bounds
(`Lift.Pairing.CupBounds`), for all Y in 𝒬, m and pairings `Lift.Pairing` of Y and L. -/
def cupOrthogonal [TopologicalSpace Γ] (𝒬 : GalLattice O Γ → Prop) L :=
  Submodule.mk ⟨⟨{c | ∀ Y (P : Pairing Y L), 𝒬 Y → ∀ a ∈ crysCocycles Y.ρ,
  P.CupBounds a c}, by simp_all [← Pi.add_def, add_mem]⟩, by simp [← Pi.zero_def]⟩ fun (o : O) ↦
  (fun _ ↦ by simpa [Pairing.modPairing] using · · · · _ ∘ smul_mem _ o)
```
