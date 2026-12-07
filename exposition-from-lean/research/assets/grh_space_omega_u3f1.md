---
type: lemma
title: "The adelic Weil representation intertwines the Heisenberg operators"
status: draft
source:
  kind: note
depends_on: [grh_weil_model_complete_schwartz_bruhat]
uses_definitions: [grh_space_omega, grh_space_u3f1, grh_g_mat, grh_weil_data, grh_std_form_2, grh_space_2, grh_adelic_heis, grh_adelic_action, grh_heis_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ω_ϱ"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "184-184"
  statement_hash: "0f00a7591870"
  proof_hash: "5296ad2b3e59"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s\colon n\to\mathbb Z^\times`$ a sign function. Write $`\mathbb A_E`$ for the adele ring and $`J_{s,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the adelic matrix that is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, so $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`P`$ satisfying $`P^*J_{\mathbb A}P=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Let $`G(E,s)`$ be the adelic unitary group for $`J_{s,\mathbb A}`$, and write $`g`$ also for the [adelic matrix](../definitions/grh_g_mat.md) of $`g\in G(E,s)`$. On the adelic vacuum model $`\mathcal S(V)`$, denote the [Weil operator](../definitions/grh_space_omega.md) by $`\omega_V(g)`$ and the [Heisenberg operator](../definitions/grh_space_u3f1.md) attached to an adelic vector $`x`$ by $`\varrho_V(x)`$. For every $`g\in G(E,s)`$, every $`x\in\mathbb A_E^n`$, and every $`f\in\mathcal S(V)`$,
```math
\omega_V(g)\bigl(\varrho_V(x)f\bigr)
=\varrho_V(gx)\bigl(\omega_V(g)f\bigr).
```

## Proof

By definition of the [Weil operator](../definitions/grh_space_omega.md) and the [Heisenberg operator](../definitions/grh_space_u3f1.md), writing $`\Delta(g)`$ for the multiplier, $`\varphi^\circ_V\in\mathcal S(V)`$ for the vacuum vector, $`\beta`$ for the bicharacter of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md), and $`\mu_{\mathbb A}`$ for the vacuum additive Haar measure on $`\mathbb A_E^n`$, we have
```math
\omega_V(g)\bigl(\varrho_V(x)f\bigr)
=\Delta(g)\int_{\mathbb A_E^n}\beta(x,y)\,f(y-x)\,\varrho_V(gy)\varphi^\circ_V\,d\mu_{\mathbb A}(y).
```
Substituting $`y=x+z`$ by left-translation invariance of $`\mu_{\mathbb A}`$ transforms the integral to
```math
\int_{\mathbb A_E^n}\beta(x,x+z)\,f(z)\,\varrho_V\bigl(g(x+z)\bigr)\varphi^\circ_V\,d\mu_{\mathbb A}(z).
```
Since $`\beta`$ is multiplicative in its second variable and satisfies $`\beta(x,x)=1`$, we have $`\beta(x,x+z)=\beta(x,z)`$. Under the [adelic multiplier action](../definitions/grh_adelic_action.md), $`g`$ preserves $`\beta`$ and acts linearly on $`\mathbb A_E^n`$, so $`\beta(x,z)=\beta(gx,gz)`$ and $`g(x+z)=gx+gz`$. By the multiplication law of the [adelic Heisenberg representation](../definitions/grh_heis_rep.md),
```math
\beta(gx,gz)\,\varrho_V(gx+gz)\varphi^\circ_V
=\varrho_V(gx)\bigl(\varrho_V(gz)\varphi^\circ_V\bigr),
```
and complex linearity of $`\varrho_V(gx)`$ gives
```math
\beta(x,x+z)\,f(z)\,\varrho_V\bigl(g(x+z)\bigr)\varphi^\circ_V
=\varrho_V(gx)\bigl(f(z)\,\varrho_V(gz)\varphi^\circ_V\bigr).
```
Because $`f\in\mathcal S(V)`$ is $`\mu_{\mathbb A}`$-integrable, $`z\mapsto\varrho_V(gz)\varphi^\circ_V`$ is continuous by joint continuity of $`\varrho_V`$ and continuity of matrix multiplication, and each $`\varrho_V(gz)`$ is an isometry, the integrand $`z\mapsto f(z)\,\varrho_V(gz)\varphi^\circ_V`$ is strongly measurable with integrable norm $`|f(z)|\,\|\varphi^\circ_V\|_1`$, hence Bochner integrable in $`\mathcal S(V)`$. Since $`\mathcal S(V)`$ is complete by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md) and $`\varrho_V(gx)`$ is a bounded complex-linear operator on $`\mathcal S(V)`$, it commutes with the Bochner integral:
```math
\omega_V(g)\bigl(\varrho_V(x)f\bigr)
=\Delta(g)\,\varrho_V(gx)\!\left(\int_{\mathbb A_E^n}f(z)\,\varrho_V(gz)\varphi^\circ_V\,d\mu_{\mathbb A}(z)\right)
=\varrho_V(gx)\bigl(\omega_V(g)f\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L184-L184)

```lean
/-- The Weil operators intertwine the Heisenberg operators: ω(g)ϱ(x)f = ϱ(gx)ω(g)f for g in G, x
an adelic vector and f in 𝒮(V). -/
lemma ω_ϱ : V.ω g (V.ϱ x f) = V.ϱ (g.mat *ᵥ x) (V.ω g f) := weilRep_heisOp ..
```
