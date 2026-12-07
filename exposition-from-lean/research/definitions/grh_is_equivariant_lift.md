---
type: definition
title: "Equivariant lifts to adelic unitary automorphic functions"
status: draft
depends_on: [grh_supported_on, lib_unitary_group_hermitian_adelic, grh_split_tame_char, grh_space_2, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsEquivariantLift"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "150-156"
  statement_hash: "d1213b836299"
  proof_hash: "dd8370696a12"
uses_definitions: [grh_kf, grh_loc_prod_2]
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`m`$ be a finite row index set, let $`b`$ be any column index set, and let $`r\colon m\to\mathbb Z^\times`$ be a sign vector. Let $`\mu`$ be an integer-valued function on the infinite places of $`E`$, and let $`\mathfrak c`$ be a [split tame character](grh_split_tame_char.md) of weight $`\mu`$. Write $`S`$ for its nonempty finite set of finite places, disjoint from its conjugate $`\bar S`$, and put $`R=\prod_{w\in S}E_w`$, the product of the completions $`E_w`$ at $`w\in S`$.

Let $`X`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md), indexed by $`(m,r)`$. Thus $`X`$ specifies a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`a`$ such that $`a^*J_{\mathbb A}a`$ is $`\mathrm{diag}(r)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$, and $`*`$ denotes conjugate transpose. Write $`G=G_\infty\times G_f`$, with $`G_\infty`$ the product over the infinite places of the complex unitary groups of $`\mathrm{diag}(r)`$ and $`G_f`$ the finite adelic unitary group of the identity form. Let $`\Gamma_X=a^{-1}U(J)(E)a\subseteq G`$, using the adelic embedding of the rational unitary group.

Let $`\rho`$ be a multiplicative character of $`R`$ with values in $`\mathbb C`$, so that $`\rho`$ vanishes on nonunits. Let $`M`$ be a complex linear subspace of all functions $`\mathrm{Mat}_{m\times b}(R)\to\mathbb C`$, and let

```math
\mathcal D\colon \bigl(\mathrm{Mat}_{m\times b}(R)\to\mathbb C\bigr)\longrightarrow (G\to\mathbb C)
```

be complex-linear. For $`g\in G_f`$, let $`g_S\in\mathrm{GL}_m(R)`$ be the matrix obtained by taking the components of $`g`$ at $`S`$. Write $`g_w`$ for its component at a finite place $`w`$ when referring to $`g`$ itself, and let $`K_f=G_f\cap\mathrm{GL}_m(\widehat{\mathcal O}_E)`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), where $`\widehat{\mathcal O}_E`$ is the ring of finite adeles integral at every finite place.

We say that $`\mathcal D`$ is an equivariant lift on $`M`$ for $`(\mathfrak c,X,\rho)`$ if the following four conditions hold.

1. Every $`\Psi\in M`$ is locally constant and compactly supported (see Schwartz–Bruhat functions). If $`\Psi(Y)\ne 0`$, there is a matrix $`L\in\mathrm{Mat}_{b\times m}(R)`$ with $`LY=I_b`$, that is, $`Y`$ has a left inverse over $`R`$.
2. For every $`\Psi\in M`$, the function $`\mathcal D\Psi`$ is continuous on $`G`$ and satisfies $`(\mathcal D\Psi)(\gamma x)=(\mathcal D\Psi)(x)`$ for every $`\gamma\in\Gamma_X`$ and every $`x\in G`$; that is, $`\mathcal D\Psi`$ is automorphic.
3. For every $`\Psi\in M`$ and every $`g\in G_f`$ with $`g_w=1`$ at all $`w\notin S\cup\bar S`$ (that is, $`g\in G_{f,S}`$, the [subgroup supported](grh_supported_on.md) on $`S`$ and its conjugate), define $`\Phi(Y)=\Psi(g_SY)`$. Then $`\Phi\in M`$, and for every $`x\in G`$,

   $`\displaystyle (\mathcal D\Phi)\bigl(x(1,g)\bigr)=\rho\bigl(\det g_S\bigr)(\mathcal D\Psi)(x).`$

4. For every $`\Psi\in M`$, every $`k\in K_f`$ with $`k_w=1`$ for all $`w\in S`$ (that is, $`k\in G_f^{S}`$, the subgroup trivial at $`S`$), and every $`x\in G`$,

   $`\displaystyle (\mathcal D\Psi)\bigl(x(1,k)\bigr)=(\mathcal D\Psi)(x).`$

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L150-L156)

```lean
/-- 𝒟 maps a GL_m-stable space M of Schwartz–Bruhat functions at S, supported on matrices with a
left inverse, to automorphic functions on
U(X), equivariantly at S up to ρ(det), with values fixed by K₀ away from S. -/
structure IsEquivariantLift X (ρ : MulChar (LocProd 𝔠.S) ℂ) (M :
  Submodule ℂ (Matrix m b (LocProd 𝔠.S) → ℂ)) (𝒟 : (_ → ℂ) →ₗ[ℂ] G E r → ℂ) where
  le_schwartzBruhat : M ≤ schwartzBruhat HasLeftInv
  isAutFunction {Ψ} : Ψ ∈ M → _root_.IsAutFunction X (𝒟 Ψ)
  law_on {Ψ} : Ψ ∈ M → ∀ g ∈ Gf.supportedOn m 𝔠.S, let Φ := (Ψ <| (atPlaces 𝔠.S g).1 * ·); Φ ∈ M ∧
      ∀ x, 𝒟 Φ (x * g) = ρ (atPlaces _ g).1.det * 𝒟 Ψ x
  law_off : ∀ᵉ (Ψ ∈ M) (k ∈ Kf .. ⊓ Gf.trivialOn m 𝔠.S) (x), 𝒟 Ψ (x * (1, k)) = 𝒟 Ψ x
```
