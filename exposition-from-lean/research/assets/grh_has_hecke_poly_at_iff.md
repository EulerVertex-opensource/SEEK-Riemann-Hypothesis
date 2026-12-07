---
type: lemma
title: "Hecke polynomials at a split place via the representation on forms"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_has_hecke_poly_at, grh_hecke_poly_2, grh_hecke_split, grh_space_forms, grh_space_2, grh_hecke_gl, grh_weyl_index, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "hasHeckePolyAt_iff"
  module: "Lib.GaloisRep.LocalGlobal.LocalTranslates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GaloisRep/LocalGlobal/LocalTranslates.lean"
  lines: "31-35"
  statement_hash: "6efa5c7bc7f6"
  proof_hash: "592de03abd20"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`I`$ be a finite index set, and put $`N=|I|`$. Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature $`1`$ indexed by $`I`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`x\in\mathrm{GL}_I(\mathbb A_E)`$, with $`x^*J_{\mathbb A_E}x`$ equal to the identity at every place. Let $`\kappa=(\lambda,e)`$ be a weight, where each infinite place $`\tau`$ is assigned a function $`\lambda_\tau\colon\mathbb N\to\mathbb N`$ and an integer $`e_\tau`$. Write $`\mathcal F=\mathcal A_\kappa(V)`$ for the [space of algebraic modular forms](../definitions/grh_space_forms.md) of that weight, and $`\pi=R_{V,\kappa}`$ for its right-translation representation of the finite adelic unitary group $`G_f`$.

Fix $`f\in\mathcal F`$, a finite place $`w`$ with $`\bar w\ne w`$, and $`P\in\mathbb C[X]`$. Let $`q_w`$ be the cardinality of the residue field at $`w`$. Let $`K_w`$ be the subgroup of $`G_f\cap\mathrm{GL}_I(\widehat{\mathcal O}_E)`$ consisting of elements whose components outside $`\{w,\bar w\}`$ are the identity. For a representation $`\rho`$ of $`G_f`$, write $`T_{w,j}^{\rho}`$ for the [Hecke operator at the split place](../definitions/grh_hecke_split.md) $`w`$, obtained by applying the [local Hecke operator](../definitions/grh_hecke_gl.md) at index $`j`$ to $`\rho\circ\iota_w`$, where $`\iota_w`$ is the split-place embedding.

The underlying function of $`f`$ [has Hecke polynomial](../definitions/grh_has_hecke_poly_at.md) $`P`$ at $`w`$ in the ambient right regular representation if and only if $`\pi(k)f=f`$ for every $`k\in K_w`$ and there exists a sequence $`t\colon\mathbb N\to\mathbb C`$ such that
```math
P(X)=\sum_{j=0}^{N}(-1)^j q_w^{\binom{j}{2}}t_j X^{N-j}
```
and $`T_{w,j}^{\pi}f=t_jf`$ for every $`j\in\mathbb N`$. Here $`\binom{j}{2}=0`$ for $`j<2`$, and the operator identities range over every natural index, including $`j>N`$.

## Proof

The inclusion of $`\mathcal F`$ into the space of functions on $`G_f`$ is injective, complex linear, and intertwines $`\pi`$ with the right regular representation. The Hecke operators at $`w`$ are finite linear combinations of translates, so the inclusion intertwines them as well. Hence $`K_w`$-invariance and the equations $`T_{w,j}f=t_jf`$ for the underlying function of $`f`$ are equivalent to $`\pi(k)f=f`$ and $`T_{w,j}^{\pi}f=t_jf`$, and the polynomial condition is the same on both sides.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GaloisRep/LocalGlobal/LocalTranslates.lean#L31-L35)

```lean
/-- A form f has Hecke polynomial P at a split place w if and only if K_w fixes f and there are
scalars t_j with T_{w,j} f = t_j f for all j and P = Σ(−1)^j q_w^{j(j−1)/2} t_j X^{n−j}. -/
lemma hasHeckePolyAt_iff {f w} hw {P} : HasHeckePolyAt f.1 w hw P ↔
  f ∈ sphericalAt (V.formTranslation κ) w ∧ ∃ t, P
  = heckePoly w.q (Fintype.card n) t ∧ ∀ j, heckeSplit (V.formTranslation κ) hw j f = t j • f := by
  simp [HasHeckePolyAt, Subtype.ext_iff]
  congr!; exact .symm (map_heckeSplit _ _ (V.forms κ).subtype)
```
