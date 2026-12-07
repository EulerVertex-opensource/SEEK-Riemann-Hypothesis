---
type: definition
title: "The space of Hodge–Tate maps of weight $u$"
status: draft
depends_on: [lib_hodge_tate_multiplicities]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hodgeTateMaps"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "90-93"
  statement_hash: "19b427863f33"
  proof_hash: "235b30a41e3e"
---

## Statement

Let $`p`$ be prime and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, let $`T`$ be an $`R`$-module, and let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$. Fix a $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon R\to\mathbb C_p`$ and an integer $`u`$. Write $`\chi=\chi_{G_p}\circ j\colon\Gamma\to\mathbb Z_p^\times`$, where $`\chi_{G_p}`$ is the $`p`$-adic cyclotomic character.

We write $`\mathrm{HT}_u(\rho,\gamma)`$, the space of Hodge–Tate maps of weight $`u`$, for the $`\overline{\mathbb Q}_p`$-linear subspace of the additive maps $`f\colon T\to\mathbb C_p`$ satisfying $`f(rx)=\gamma(r)f(x)`$ for all $`r\in R`$ and $`x\in T`$ defined by the following condition: for every $`x\in T`$ there exists a neighborhood $`U_x`$ of $`1`$ in $`G_p`$ such that for every $`g\in\Gamma`$ with $`j(g)\in U_x`$,

```math
f(\rho(g)x)=\chi(g)^{-u}\,j(g)(f(x)).
```

Here $`j(g)`$ acts on $`\mathbb C_p`$ by the extended Galois action. The integer power is taken in $`\mathbb Z_p^\times`$, and the resulting unit acts by its underlying $`\mathbb Z_p`$ scalar. In other words, for each $`x`$ the identity holds eventually along the pullback by $`j`$ of the neighborhood filter of $`1`$ in $`G_p`$.

The subspace contains the zero map and uses pointwise addition and pointwise $`\overline{\mathbb Q}_p`$-scalar multiplication through $`\overline{\mathbb Q}_p\subset\mathbb C_p`$. For a sum, at each $`x`$ one intersects the two neighborhoods on which the defining equation holds and uses additivity of the Galois action. For a scalar multiple by $`c\in\overline{\mathbb Q}_p`$, one intersects the neighborhood for $`f`$ at $`x`$ with a neighborhood of $`1`$ on which $`j(g)`$ fixes $`c`$, which exists because $`c`$ is algebraic over $`\mathbb Q_p`$. On this intersection, $`j(g)(c f(x))=c\,j(g)(f(x))`$, giving the defining equation for $`cf`$.

## Relation to the standard definition

Take $`\Gamma=G_K`$ for a finite extension $`K`$ of $`\mathbb Q_p`$ in $`\overline{\mathbb Q}_p`$, with $`j`$ the inclusion, $`R=E`$ a finite extension of $`\mathbb Q_p`$, $`T=V`$ a finite-dimensional continuous $`E`$-linear representation, and $`\gamma=\tau`$ a field embedding $`E\to\overline{\mathbb Q}_p\subset\mathbb C_p`$. Then $`\mathrm{HT}_u(\rho,\gamma)`$ is the union, over the finite extensions $`L`$ of $`K`$ containing $`\tau(E)`$, of the spaces of maps $`f`$ with $`f(ev)=\tau(e)f(v)`$ and $`f(gv)=\chi(g)^{-u}g(f(v))`$ for $`g\in G_L`$ in [Hodge–Tate multiplicities and Hodge–Tate weights](../library/fontaine_padic_galois_representations/definitions/lib_hodge_tate_multiplicities.md). The neighbourhood $`U_x`$ may depend on $`x`$, but it suffices to intersect the neighbourhoods for an $`E`$-basis of $`V`$ with some $`G_L`$, $`L\supseteq\tau(E)`$. So when $`V`$ is Hodge–Tate at $`\tau`$, that definition gives $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)=m_\tau(V,u)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L90-L93)

```lean
/-- For γ from R to C_p and integer u, the Q̄_p-space of γ-semilinear f: T→C_p with, for each x,
f(gx) = χ(g)^(−u)·g f(x) for g near 1. -/
def hodgeTateMaps : Submodule (PadicAlgCl p) (T →ₛₗ[toRingHom γ] ℂ_[p]) :=
  ⟨⟨⟨{f | ∀ x, ∀ᶠ g in _, f (ρ g x) = (χ g ^ (-u)).1 • toGp g • f x}, fun h k x ↦
  (h x).mp ((k x).mp (by simp_all))⟩, by simp⟩, fun c _ h x ↦ (h x).mp
  ((eventually_nearOne_apply_eq Γ c).mp (by simp_all [Algebra.smul_def c, ← PadicComplex.coe_eq]))⟩
```
