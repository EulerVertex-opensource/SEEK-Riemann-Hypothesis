---
type: lemma
title: "Weil invariance of projection-fixed vectors under supported lattice stabilizers"
status: draft
source:
  kind: note
depends_on: [grh_omega_proj_on, grh_fin_multiplier_eq_one_of_mem, grh_proj_on_omega, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_space_omega, grh_weil_data, grh_space_2, grh_proj_on, grh_supported_on, grh_fin_multiplier, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ω_of_mem_Kf"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "205-206"
  statement_hash: "9c4df13cadf9"
  proof_hash: "8a84c826dcd8"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index type, let $`s\colon n\to\mathbb Z^\times`$ be a sign vector, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Let $`S`$ be any set of finite places of $`E`$, let $`g\in G_f(E,n)`$ be a finite adelic unitary matrix for the identity form, and let $`f\in\mathcal S(V)`$ be a vector in the adelic Heisenberg Banach model. Write $`P^S_V`$ for the [finite-place averaging operator](../definitions/grh_proj_on.md), the strong average over the standard lattice $`\widehat{\mathcal O}_E^n`$ of the finite Heisenberg operators evaluated on the part of the lattice variable above $`S\cup\overline S`$. Suppose $`g_w=1`$ at every finite place $`w`$ outside $`S\cup\overline S`$, where $`\overline S`$ is the set of conjugates of places in $`S`$. Suppose $`P^S_V f=f`$ and $`g\in K_0(E,n)`$, where $`K_0(E,n)=G_f(E,n)\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$ is the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md), the stabilizer of the standard lattice. Then the [Weil representation](../definitions/grh_space_omega.md) satisfies

```math
\omega_V((1,g))f=f,
```

where $`1`$ is the identity in the archimedean unitary group.

## Proof

Set $`P=P^S_V`$ and $`a=(1,g)`$. By the placewise test for membership in $`K_0`$, membership of $`g`$ in $`K_0(E,n)`$ gives $`g_w\in K_w=\mathrm{GL}_n(\mathcal O_w)`$ at every finite place $`w`$, hence in particular at each $`w\in S`$. This is the local hypothesis of the [commutation of the Weil action with the projection at integral places](grh_omega_proj_on.md) for $`a`$, whose finite component is $`g`$. Applying that commutation identity and using $`Pf=f`$ yields

```math
\omega_V(a)f=\omega_V(a)(Pf)=P\bigl(\omega_V(a)f\bigr).
```

The support condition gives $`g\in G_{f,S}`$, the [subgroup of elements supported](../definitions/grh_supported_on.md) on $`S\cup\overline S`$, by the membership criterion for this subgroup. Together with $`Pf=f`$, this allows us to apply the [formula for the projected Weil action of a supported element](grh_proj_on_omega.md). Writing $`\Delta_f`$ for the [finite multiplier](../definitions/grh_fin_multiplier.md), we obtain

```math
P\bigl(\omega_V(a)f\bigr)=\Delta_f(g^{-1})^{-1}\,f.
```

Since $`K_0(E,n)`$ is a subgroup and contains $`g`$, it contains $`g^{-1}`$. The [triviality of the finite multiplier](grh_fin_multiplier_eq_one_of_mem.md) on $`K_0`$ applied to $`g^{-1}`$ gives $`\Delta_f(g^{-1})=1`$. Its inverse in $`\mathbb C`$ is $`1`$, which acts as the identity on $`\mathcal S(V)`$. Substituting into the two identities gives $`\omega_V((1,g))f=f`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L205-L206)

```lean
/-- If the finite unitary g is supported on S ∪ S̄ and stabilises the standard lattice, and P^S
f = f, then ω(g)f = f. -/
lemma ω_of_mem_Kf (hk : g ∈ Kf ..) : V.ω g f = f :=
  h ▸ by simp_all [↓ω_projOn, finMultiplier_eq_one_of_mem, mem_Kf_iff]
```
