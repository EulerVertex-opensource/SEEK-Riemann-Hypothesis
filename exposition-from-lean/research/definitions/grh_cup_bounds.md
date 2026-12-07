---
type: definition
title: "Continuous coboundary condition for the cup product"
status: draft
depends_on: [grh_zmod_pow_to_units, grh_mod_pairing, grh_b2, grh_crys_cocycles, grh_root_pow_hom]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Pairing.CupBounds"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "64-65"
  statement_hash: "26a228e5a635"
  proof_hash: "84c74662f2b0"
uses_definitions: []
---

## Statement

Let $`p`$ be prime, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`\Gamma`$ be a group equipped with a topology and a group homomorphism $`j\colon\Gamma\to\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`Y`$ and $`L`$ be finite free $`O`$-modules with compatible $`\mathbb Z_p`$-module structures and $`O`$-linear $`\Gamma`$-actions $`\rho_Y`$ and $`\rho_L`$.

Fix a pairing datum $`P`$ on $`Y`$ and $`L`$. It consists of $`m\in\mathbb N`$, an $`O`$-linear form $`\psi\colon Y\otimes_O L\to O(1)`$, a $`\mathbb Z_p`$-linear functional $`f\colon O\to\mathbb Z_p`$, and a map $`\kappa\colon\Gamma\to T`$ in the module $`Z^1_f(T)`$ [↗](grh_crys_cocycles.md) of crystalline cocycles, where $`T=\mathrm{Hom}_O(Y\otimes_O L,O(1))`$. Here $`T`$ has the action induced by the diagonal action on the tensor product and the cyclotomic action on $`O(1)`$ through $`j`$. Membership in $`Z^1_f(T)`$ means there exists $`v\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ such that $`1\otimes\kappa(g)=g\cdot v-v`$ for every $`g\in\Gamma`$, using the action through $`j`$ on $`B_{\mathrm{cris}}`$. The datum also requires $`p^m\kappa(g)=g\cdot\psi-\psi`$ for every $`g\in\Gamma`$.

Using the underlying $`O`$-module of $`O(1)`$, let $`\langle\cdot,\cdot\rangle_P\colon Y\times L\to\mathbb Z_p/p^m\mathbb Z_p`$ be the [reduction of the pairing modulo](grh_mod_pairing.md) $`p^m`$, the $`\mathbb Z_p`$-bilinear map $`\langle y,\ell\rangle_P=f(\psi(y\otimes\ell))\bmod p^m`$. Let $`a\mapsto\zeta_{p^m}^{a}`$ be the [chosen embedding](grh_zmod_pow_to_units.md) of $`\mathbb Z_p/p^m\mathbb Z_p`$ into $`\overline{\mathbb Q}_p^{\times}`$, the composite of the reduction to $`\mathbb Z/p^m\mathbb Z`$ and the [chosen homomorphism](grh_root_pow_hom.md) $`k\mapsto\zeta_{p^m}^{k}`$ into $`\overline{\mathbb Q}_p^{\times}`$ with image the $`p^m`$-th roots of unity. Give $`\overline{\mathbb Q}_p^{\times}`$ the discrete topology and let $`\Gamma`$ act on it through $`j`$. This coefficient group is written multiplicatively.

For arbitrary maps $`a\colon\Gamma\to Y`$ and $`c\colon\Gamma\to L`$, we say that the cup product of $`a`$ and $`c`$ under $`P`$ is a continuous coboundary if there exists a continuous map $`u\colon\Gamma\to\overline{\mathbb Q}_p^{\times}`$ such that for every $`g,h\in\Gamma`$,

```math
\zeta_{p^m}^{\langle a(g),\,\rho_L(g)c(h)\rangle_P}
= j(g)\bigl(u(h)\bigr)\,u(gh)^{-1}\,u(g).
```

The convention includes $`m=0`$, when the quotient is zero and the embedding sends its sole element to $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L64-L65)

```lean
/-- The cup product (g, h) ↦ b(a(g), g·c(h)), with b the `modPairing` of P and Z/p^m(1) ⊂ Q̄_p^×,
is the coboundary of a continuous cochain Γ → Q̄_p^×. -/
def Pairing.CupBounds [TopologicalSpace Γ] (a c : Γ → _) :=
  (fun q ↦ zmodPowToUnits _ (P.modPairing (a q.1) (L.ρ q.1 (c q.2)))) ∈ B2 (unitsRep.comp toGp)
```
