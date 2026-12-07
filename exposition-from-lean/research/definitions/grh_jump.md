---
type: definition
title: "Multiplicity of a Hodge–Tate jump"
status: draft
depends_on: [grh_hodge_tate_maps, lib_hodge_tate_multiplicities]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "jump"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "97-97"
  statement_hash: "b8cb9701bfdd"
  proof_hash: "26d0e678203c"
---

## Statement

Let $`p`$ be prime, let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`T`$ be an $`R`$-module. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open in $`G_p`$. Fix an $`R`$-linear representation $`\rho`$ of $`\Gamma`$ on $`T`$, a $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon R\to\mathbb C_p`$, and an integer $`u`$.

Write $`\chi\colon\Gamma\to\mathbb Z_p^\times`$ for the $`p`$-adic cyclotomic character of $`G_p`$ composed with $`j`$. Let $`\mathrm{HT}_u(\rho,\gamma)`$ [↗](grh_hodge_tate_maps.md) be the $`\overline{\mathbb Q}_p`$-vector subspace, with pointwise scalar multiplication, of the additive maps $`f\colon T\to\mathbb C_p`$ satisfying $`f(rx)=\gamma(r)f(x)`$ for every $`r\in R`$ and $`x\in T`$, and the following condition. For every $`x\in T`$ there is a neighborhood $`U_x`$ of the identity in $`G_p`$ such that for every $`g\in\Gamma`$ with $`j(g)\in U_x`$,
```math
f(\rho(g)x)=\chi(g)^{-u}\,j(g)(f(x)).
```
Here $`j(g)`$ acts on $`\mathbb C_p`$, and $`\chi(g)^{-u}`$ is taken in $`\mathbb Z_p^\times`$ and then viewed as a scalar in $`\mathbb C_p`$.

The multiplicity of the Hodge–Tate jump $`u`$, denoted $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)\in\mathbb N`$, is the dimension of $`\mathrm{HT}_u(\rho,\gamma)`$ over $`\overline{\mathbb Q}_p`$ when that space is finite-dimensional, with the convention that it is $`0`$ when the space is infinite-dimensional.

## Relation to the standard definition

In the setting of [Hodge–Tate multiplicities and Hodge–Tate weights](../library/fontaine_padic_galois_representations/definitions/lib_hodge_tate_multiplicities.md), take $`\Gamma=G_K`$ with $`j`$ the inclusion, $`R=E`$, $`T=V`$ and $`\gamma=\tau`$. Then $`\mathrm{HT}_u(\rho,\gamma)`$ is the $`\overline{\mathbb Q}_p`$-space of maps described at the end of that definition (see [the space of Hodge–Tate maps](grh_hodge_tate_maps.md)). Hence, whenever $`V`$ is Hodge–Tate at $`\tau`$, the jump multiplicity $`\dim_{\overline{\mathbb Q}_p}\mathrm{HT}_u(\rho,\gamma)`$ is the Hodge–Tate multiplicity $`m_\tau(V,u)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L97-L97)

```lean
/-- The multiplicity of the Hodge–Tate jump u at γ: the dimension over Q̄_p (zero if infinite)
of the space `hodgeTateMaps`. -/
def jump := finrank (PadicAlgCl p) (hodgeTateMaps ρ γ u)
```
