---
type: lemma
title: "Heisenberg equivariance of the mixed-model name map"
status: draft
source:
  kind: note
depends_on: [grh_exists_schrodinger_comb_eq, grh_name_schrodinger_act_box_indicator, grh_schrodinger_act_schrodinger_act]
uses_definitions: [grh_space_u3f1, grh_fin_vec_2, grh_name, grh_schrodinger_act, grh_weil_data, grh_proj_on, grh_schrodinger_comb, grh_adelic_heis, grh_fin_heis, grh_adelic_sum, grh_heisenberg_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ϱ_name"
  module: "Lib.Weil.MixedModel.Names"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/Names.lean"
  lines: "98-99"
  statement_hash: "d72024d0ebc7"
  proof_hash: "76138cb80bec"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times`$ a sign function. Let $`S`$ be a set of finite places of $`E`$ with $`S\cap\overline S=\varnothing`$, where $`\overline S`$ is the set of conjugates of the places in $`S`$. Let $`V`$ be a Hermitian space with a chosen adelic point for $`(E,n,s)`$, so $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic change of basis $`g\in\mathrm{GL}_n(\mathbb A_E)`$ for which $`g^*Jg`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Write $`F=(\mathbb A_{E,f})^n`$. For any set $`T`$ of finite places, let $`e_T`$ be the finite adelic idempotent with components $`1`$ on $`T`$ and $`0`$ elsewhere. Let $`\Psi:F\to\mathbb C`$ be locally constant, satisfy $`\Psi(e_S x)=\Psi(x)`$ for every $`x\in F`$, and have the property that $`\{e_S x:\Psi(x)\ne0\}`$ is contained in a compact subset of $`F`$.

Let $`\mathcal N_S(\Phi)`$ be the continuous linear operator on $`\mathcal S(V)`$ assigned to $`\Phi`$ by the [naming map](../definitions/grh_name.md). Write $`\sigma_S(y)`$ for the [Schrödinger translation operator](../definitions/grh_schrodinger_act.md), so that

```math
(\sigma_S(y)\Phi)(x)=\chi\!\left(\tfrac12\overline y\mathbin{\cdot}e_S(2x+y)\right)\Phi(x+y),
\qquad \chi(u)=\psi_f(j\alpha\overline\alpha\,u),
```

where the dot denotes the coordinate dot product, $`\psi_f`$ is the standard finite adelic additive character, and $`j,\alpha`$ come from the Weil datum. For every $`y\in F`$ and every $`f\in\mathcal S(V)`$, set $`y_+=e_{S\cup\overline S}y`$, with $`S\cup\overline S`$ the conjugation closure, and let $`a(y)=\lambda_f(y_+)`$ be the adelic vector with zero archimedean part and finite part $`\alpha y_+`$, given by the [finite-place vector embedding](../definitions/grh_fin_vec_2.md). Then the [adelic Heisenberg action](../definitions/grh_space_u3f1.md) satisfies

```math
\varrho_V(a(y))\bigl(\mathcal N_S(\Psi)f\bigr)=\mathcal N_S\bigl(\sigma_S(y)\Psi\bigr)f.
```

## Proof

Let $`\mathbf 1_{\Lambda_S}`$ be the indicator of the finite adelic vectors integral at every place of $`S`$, and let $`P^S_V`$ be the [finite-place averaging operator](../definitions/grh_proj_on.md). By the [finite Schrödinger expansion of Schwartz–Bruhat functions](grh_exists_schrodinger_comb_eq.md) and the definition of the [Schrödinger combination map](../definitions/grh_schrodinger_comb.md) $`C^{\mathrm{Sch}}_S`$, there is a finitely supported coefficient family $`(c_z)_{z\in F}`$ with

```math
\Psi=\sum_{z\in F}c_z \sigma_S(z)\mathbf 1_{\Lambda_S}.
```

By [the formula for the operator named by a Schrödinger translate of the box indicator](grh_name_schrodinger_act_box_indicator.md), for every $`z\in F`$ and $`h\in\mathcal S(V)`$,

```math
\mathcal N_S(\sigma_S(z)\mathbf 1_{\Lambda_S})h=\varrho_V(a(z))(P^S_Vh).
```

By definition, $`\mathcal N_S`$ is complex-linear on all functions $`F\to\mathbb C`$. Thus this identity evaluates the name of each term in the finite sum, including after applying the linear map $`\sigma_S(y)`$.

Write $`\beta_s`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ and $`\beta_f`$ for that of the [finite Heisenberg datum](../definitions/grh_fin_heis.md) $`\mathsf H_f`$. In the [orthogonal sum decomposition](../definitions/grh_adelic_sum.md) $`\Sigma_s`$, the orthogonal-sum isomorphism sends $`(0,u)`$ to the adelic vector with zero archimedean part and finite part $`\alpha u`$. Hence the compatibility of the bicharacters required of $`\Sigma_s`$ gives

```math
\beta_s(a(y),a(z))=\beta_f(y_+,z_+),
```

since the archimedean factor at $`(0,0)`$ is $`1`$. Multiplication by the idempotent and the map $`\lambda_f`$ are additive, so $`a(y)+a(z)=a(y+z)`$. The multiplication law of the [Heisenberg representation](../definitions/grh_heisenberg_rep.md) therefore yields

```math
\varrho_V(a(y))\bigl(\varrho_V(a(z))(P^S_Vf)\bigr)=\beta_f(y_+,z_+)\,\varrho_V(a(y+z))(P^S_Vf).
```

On the Schrödinger side, the disjointness hypothesis on $`S`$ gives the [composition law for the finite adelic Schrödinger operators](grh_schrodinger_act_schrodinger_act.md), namely

```math
\sigma_S(y)\sigma_S(z)\mathbf 1_{\Lambda_S}=\beta_f(y_+,z_+)\,\sigma_S(y+z)\mathbf 1_{\Lambda_S}.
```

Applying $`\mathcal N_S`$ to this identity and evaluating at $`f`$ gives the same vector as the Heisenberg multiplication law, by the name identity for $`\sigma_S(y+z)\mathbf 1_{\Lambda_S}`$. Thus the claimed equality holds with $`\sigma_S(z)\mathbf 1_{\Lambda_S}`$ in place of $`\Psi`$ for each $`z`$. Both sides are complex-linear in the input function, so summing these identities with the coefficients $`c_z`$ proves the equality for $`\Psi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/Names.lean#L98-L99)

```lean
/-- For S disjoint from its conjugate and Ψ Schwartz–Bruhat above S, ϱ(αy₊)(Ψ ⊗ f) = Ψ′ ⊗ f,
where y₊ is the part of y above S ∪ S̄ and Ψ′ = `schrodingerAct` S y Ψ. -/
lemma ϱ_name y f : V.ϱ (finVec (idem S.conjClosure • y)) (V.name S Ψ f) =
  V.name S (schrodingerAct S y Ψ) f := by cases exists_schrodingerComb_eq hS ‹_›; aesop
```
