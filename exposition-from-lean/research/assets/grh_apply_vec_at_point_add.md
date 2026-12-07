---
type: lemma
title: "Quasi-periodicity of theta functions under rational translations"
status: draft
source:
  kind: note
depends_on: [grh_is_theta_functional_raw_theta, grh_u3f1_apply]
uses_definitions: [grh_adelic_heis, grh_vec_at_point, grh_weil_data, grh_space_2, grh_std_form_2, grh_heis_rep, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.apply_vecAtPoint_add"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "175-176"
  statement_hash: "7755b21f2a99"
  proof_hash: "c57e364af02c"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type (a chosen complex embedding inducing each infinite place) and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ has a matrix $`J`$ over $`E`$ and an adelic frame $`P\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`P^*\iota(J)P=J_{s,\mathbb A}`$, where $`\iota:E\to\mathbb A_E`$ is the diagonal adelic embedding, applied entrywise to $`J`$, and the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`\beta`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ and $`\varrho_V`$ for the associated [Heisenberg representation](../definitions/grh_heis_rep.md) on the vacuum model $`\mathcal S(V)`$. For $`f\in\mathcal S(V)`$, write $`\widetilde f(z)=\theta^{\mathrm{raw}}_V(\varrho_V(z)f)`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md).

For every $`f\in\mathcal S(V)`$, every $`\gamma\in E^n`$, and every $`x\in\mathbb A_E^n`$, set $`a=P^{-1}\iota(\gamma)`$, with $`\iota`$ applied coordinatewise. Then
```math
\beta(a,x)\,\widetilde f(a+x)=\widetilde f(x).
```

## Proof

The vector $`a`$ is a rational vector of $`V`$, and the raw theta functional is invariant under Heisenberg operators at rational vectors, so $`\widetilde f(x)=\theta^{\mathrm{raw}}_V(\varrho_V(a)\varrho_V(x)f)`$. The composition law $`\varrho_V(a)\varrho_V(x)=\beta(a,x)\,\varrho_V(a+x)`$ and linearity of $`\theta^{\mathrm{raw}}_V`$ turn the right side into $`\beta(a,x)\,\widetilde f(a+x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L175-L176)

```lean
/-- Quasi-periodicity under rational vectors: for γ in E^n, with image γ′ in standard adelic
coordinates of V, and any adelic x, β(γ′, x) f̃(γ′ + x) = f̃(x), where f̃(x) = θ(ϱ(x)f). -/
lemma apply_vecAtPoint_add γ x : (adelicHeis E s).β (V.vecAtPoint γ) x * f (V.vecAtPoint γ + x) =
  f x := V.ϱ_apply .. ▸ V.isThetaFunctional_rawTheta.1 _ ⟨γ, rfl⟩ _
```
