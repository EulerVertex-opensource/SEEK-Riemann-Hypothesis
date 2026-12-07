---
type: definition
title: "Reduction of a lattice pairing modulo a power of $p$"
status: draft
depends_on: [grh_lift_pairing, grh_crys_cocycles]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Pairing.modPairing"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "59-60"
  statement_hash: "27900b12ef48"
  proof_hash: "3c7b8b02bb45"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`O`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`Y`$ and $`L`$ be finite free $`O`$-modules with $`O`$-linear $`\Gamma`$-actions and compatible $`\mathbb Z_p`$-module structures.

Equip $`Y\otimes_O L`$ with the diagonal action, and set $`T=\mathrm{Hom}_O(Y\otimes_O L,O(1))`$ with the induced action, where $`O(1)`$ is the underlying $`O`$-module $`O`$ acted on through the cyclotomic character pulled back along $`j`$. A [pairing datum](grh_lift_pairing.md) $`P`$ consists of an exponent $`m\in\mathbb N`$, a form $`\psi\in T`$, a $`\mathbb Z_p`$-linear map $`f\colon O\to\mathbb Z_p`$, and a map $`c\colon\Gamma\to T`$ belonging to the module $`Z^1_f(T)`$ [↗](grh_crys_cocycles.md) of crystalline cocycles for the action on $`T`$. This membership means that there exists $`b\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ such that for every $`g\in\Gamma`$,
```math
1\otimes c(g)=g\cdot b-b,
```
where the tensor action uses $`j(g)`$ on $`B_{\mathrm{cris}}`$ and $`g`$ on $`T`$. The datum also requires $`p^m c(g)=g\cdot\psi-\psi`$ for every $`g\in\Gamma`$.

We write $`\langle y,\ell\rangle_P`$ for the reduced pairing, the $`\mathbb Z_p`$-bilinear map given in curried form by
```math
Y\longrightarrow \mathrm{Hom}_{\mathbb Z_p}\bigl(L,\mathbb Z_p/p^m\mathbb Z_p\bigr),\qquad
y\longmapsto\bigl(\ell\longmapsto \langle y,\ell\rangle_P=f(\psi(y\otimes_O\ell))+p^m\mathbb Z_p\bigr).
```
Here $`f`$ is applied using the underlying module identification $`O(1)=O`$. The formula curries $`\psi`$, restricts scalars in both arguments to $`\mathbb Z_p`$, and postcomposes the values with $`f`$ followed by the quotient map. For $`m=0`$ the target quotient is the zero module.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L59-L60)

```lean
/-- The Z_p-bilinear pairing Y × L → Z_p/p^m sending (y, l) to f(ψ(y ⊗ l)) modulo p^m, for the
form ψ and the functional f: O → Z_p of P. -/
def Pairing.modPairing := ((curry P.integralForm).restrictScalars₁₂ ℤ_[p] ℤ_[p]).compr₂ (Qₗ :=
  QuotSpan (p ^ P.m : ℤ_[p])) (mkQ _ ∘ₗ P.toZp)
```
