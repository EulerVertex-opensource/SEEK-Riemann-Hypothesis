---
type: lemma
title: "Theta evaluation of the integrated archimedean Heisenberg action"
status: draft
source:
  kind: note
depends_on: [grh_map_integrated_eq_integral]
uses_definitions: [grh_space_theta, grh_integrated, grh_real_vec_2, grh_real_measure, grh_weil_data, grh_space_2, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.theta_integrated"
  module: "Lib.Weil.Fock.RealData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/RealData.lean"
  lines: "20-21"
  statement_hash: "b8c60f213f5d"
  proof_hash: "877974d921e2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$.

Put $`I=V_E^\infty\times n`$ and $`W=\mathbb C^I`$. Let $`\mu=\pi^{-|I|}\mathrm{vol}_W`$, where $`\mathrm{vol}_W`$ is Lebesgue measure in the complex coordinates. Let the [archimedean scaling map](../definitions/grh_real_vec_2.md) $`\lambda_\infty\colon W\to\mathbb A_E^n`$ have zero finite part and archimedean coordinates $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}y_{w,i}`$ for $`y\in W`$, where $`j`$ is the element of the Weil data. For every $`v`$ in the Fock vacuum model on $`W`$ for the signs $`(w,i)\mapsto s(i)`$, with Gaussian vacuum $`y\mapsto e^{-\sum_{(w,i)\in I}|y_{w,i}|^2/2}`$ and measure $`\mu`$, and every $`f\in\mathcal S(V)`$, the [theta functional](../definitions/grh_space_theta.md) $`\theta_V`$ and the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md) $`I_V`$ satisfy

```math
\theta_V\bigl(I_V(v)f\bigr)
 = \int_W v(y)\,f\bigl(\lambda_\infty(y)\bigr)\,d\mu(y).
```

Here $`\mathcal S(V)`$ is the adelic Heisenberg vacuum model. In the integrand, $`f(a)`$ denotes its adelic function realization, given by $`\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md).

## Proof

The integrated action is a Bochner integral, $`I_V(v)f=\int_Wv(y)\varrho_V(\lambda_\infty(y))f\,d\mu(y)`$, and the continuous linear functional $`\theta_V`$ commutes with it. Since $`\varrho_V(0)`$ is the identity, $`\theta_V=\theta^{\mathrm{raw}}_V`$, so $`\theta_V(\varrho_V(\lambda_\infty(y))f)=f(\lambda_\infty(y))`$ by the definition of the function realization.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/RealData.lean#L20-L21)

```lean
/-- For v in the Fock space and f in 𝒮(V), θ(v ⊗ f) = ∫ v(y) f̃(y) dy, with f̃(x) = θ(ϱ(x)f), y
over real vectors in Fock coordinates with the measure `realMeasure`. -/
lemma theta_integrated : V.θ (V.integrated v f) = ∫ y, v y * f (realVec y) ∂realMeasure
  _ := by simp [integrated, Heisenberg.Rep.map_integrated_eq_integral]
```
