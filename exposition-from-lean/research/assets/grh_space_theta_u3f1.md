---
type: lemma
title: "Adelic evaluation by the theta functional"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_theta, grh_space_u3f1, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.θ_ϱ"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "218-218"
  statement_hash: "74dd4c7f3bef"
  proof_hash: "118c6a1161fa"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$ be a sign assignment, and let $`V`$ be a Hermitian space with a chosen adelic point for $`E`$, $`I`$ and $`s`$. Its data are a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`a`$ for which $`a^*J_{\mathbb A}a`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is the entrywise image of $`J`$ under the diagonal embedding into $`\mathbb A_E`$. For every $`y\in(\mathbb A_E)^I`$ and every $`f\in\mathcal S(V)`$ in the adelic vacuum model, the theta functional $`\theta_V`$ and the Heisenberg operator $`\varrho_V(y)`$ satisfy
```math
\theta_V\bigl(\varrho_V(y)f\bigr)=\widetilde f(y),
```
where $`\widetilde f\colon(\mathbb A_E)^I\to\mathbb C`$ is the function attached to $`f`$ by the evaluation realization of $`\mathcal S(V)`$.

## Proof

Since $`\theta_V=\theta^{\mathrm{raw}}_V\circ\varrho_V(0)`$ and $`\varrho_V(0)`$ is the identity, $`\theta_V(\varrho_V(y)f)=\theta^{\mathrm{raw}}_V(\varrho_V(y)f)`$. This is $`\widetilde f(y)`$ by the definition of the evaluation realization.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L218-L218)

```lean
/-- For f in 𝒮(V) and an adelic vector y, θ(ϱ(y)f) is the value f̃(y) of the function on 𝔸^n
attached to f. -/
lemma θ_ϱ : V.θ (V.ϱ y f) = f y := by simp
```
