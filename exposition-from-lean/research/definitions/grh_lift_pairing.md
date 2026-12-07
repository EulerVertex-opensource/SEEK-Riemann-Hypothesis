---
type: definition
title: "Pairing of Galois lattices modulo a power of p"
status: draft
depends_on: [grh_crys_cocycles, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Pairing"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "51-53"
  statement_hash: "e25ac381b408"
  proof_hash: "5dce85e74257"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`Y`$ and $`L`$ be Galois lattices, that is, finite free $`O`$-modules with compatible $`\mathbb Z_p`$-module structures and $`O`$-linear representations of $`\Gamma`$.

Give $`M=Y\otimes_O L`$ the diagonal action (the tensor product of Galois lattices). Write $`O(1)`$ for $`O`$ with $`g\in\Gamma`$ acting by multiplication by $`\chi(g)`$ via the algebra map $`\mathbb Z_p\to O`$, where $`\chi`$ is the $`p`$-adic cyclotomic character composed with $`j`$. Put $`T=\mathrm{Hom}_O(M,O(1))`$ with the induced action, given by $`(g\cdot\psi)(v)=g\cdot\bigl(\psi(g^{-1}\cdot v)\bigr)`$ for $`v\in M`$.

A pairing $`P`$ of $`Y`$ and $`L`$ consists of the following data:

- A natural number $`m`$, which may be zero.
- An integral form $`\psi\in T`$, that is, an $`O`$-linear map $`Y\otimes_O L\to O(1)`$.
- A $`\mathbb Z_p`$-linear map $`f\colon O\to\mathbb Z_p`$.
- An element $`c`$ of the module $`Z^1_f(T)`$ [↗](grh_crys_cocycles.md) of crystalline cocycles, the $`O`$-submodule of maps $`\Gamma\to T`$ consisting of those $`c`$ for which there exists $`y\in B\otimes_{\mathbb Z_p}T`$ such that, for every $`g\in\Gamma`$,

  $`\displaystyle 1\otimes c(g)=g\cdot y-y.`$

  Here $`B=B_{\mathrm{cris}}`$ is [Colmez’s period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}=B^+[1/\mu]`$, and the action on the tensor product is given by $`g\cdot(b\otimes t)=(j(g)\cdot b)\otimes(g\cdot t)`$.

It is required that for every $`g\in\Gamma`$,
```math
p^m\cdot c(g)=g\cdot\psi-\psi
```
in $`T`$, where the left-hand side uses natural-number scalar multiplication, or equivalently multiplication by the image of $`p^m`$ in $`O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L51-L53)

```lean
/-- A pairing of Y and L modulo p^m: an O-linear ψ: Y ⊗ L → O(1) with gψ − ψ = p^m c(g) for a
crystalline cocycle c, and a Z_p-linear f: O → Z_p. -/
structure Pairing where
  (m) (integralForm) (toZp : Dual ℤ_[p] O) (thirdClass : crysCocycles (Y.tensor L).tateDual.ρ)
  pow_smul_thirdClass g : p ^ m • thirdClass.1 g = ρ _ g integralForm - integralForm
```
