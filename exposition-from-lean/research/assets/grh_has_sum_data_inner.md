---
type: lemma
title: "Sum of rational Heisenberg matrix coefficients"
status: draft
source:
  kind: note
depends_on: [grh_is_theta_functional_raw_theta, grh_gap_has_sum_model_inner]
uses_definitions: [grh_data_inner, grh_space_u3f1, grh_vec_at_point, grh_space_theta, grh_weil_data, grh_space_2, grh_vacuum_measure, grh_raw_theta, grh_is_theta_functional, grh_quot_mean]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.hasSum_dataInner"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "224-225"
  statement_hash: "4a0bade4ab70"
  proof_hash: "afdff07c7bd6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set and $`s\colon I\to\mathbb Z^\times`$ a sign function. Let $`V=(J,a)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`I`$ and $`s`$, so $`J`$ is an $`I\times I`$ matrix over $`E`$ and $`a\in\mathrm{GL}_I(\mathbb A_E)`$ carries the adelic Gram matrix of $`J`$ to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Write $`\iota\colon E\to\mathbb A_E`$ for the diagonal embedding, applied coordinatewise to vectors.

Let $`\mathcal S(V)`$ be the adelic vacuum model, $`\varrho_V`$ its [Heisenberg operators](../definitions/grh_space_u3f1.md), and $`\langle\cdot,\cdot\rangle_V`$ its [integral pairing](../definitions/grh_data_inner.md) with respect to the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, conjugate-linear in the first variable. Write $`\theta_V`$ for the [theta functional](../definitions/grh_space_theta.md) of $`V`$. For every $`f,f'\in\mathcal S(V)`$, the net of finite partial sums of the following family, directed by inclusion of finite subsets of $`E^I`$, converges in $`\mathbb C`$ with the indicated sum.

```math
\sum_{\gamma\in E^I}\big\langle f',\varrho_V\big(a^{-1}\iota(\gamma)\big)f\big\rangle_V
=\theta_V(f)\,\overline{\theta_V(f')}.
```

## Proof

Put $`W=\mathbb A_E^I`$ and let $`R_V=\{a^{-1}\iota(\gamma):\gamma\in E^I\}`$ be the rational vectors of $`V`$. Let $`\varphi^\circ_V`$ be the vacuum element of the model and let $`\ell=\theta^{\mathrm{raw}}_V`$ be the [raw theta functional](../definitions/grh_raw_theta.md). By the fact that [the raw theta functional is invariant and normalized](grh_is_theta_functional_raw_theta.md), and the two clauses in the definition of a [theta functional](../definitions/grh_is_theta_functional.md), $`\ell(\varrho_V(r)u)=\ell(u)`$ for every $`r\in R_V`$ and $`u\in\mathcal S(V)`$, and

```math
\int_{W/R_V}\ell(\varrho_V(\tilde q)\varphi^\circ_V)\,\overline{\ell(\varrho_V(\tilde q)\varphi^\circ_V)}\,dq=1.
```

Here the [quotient mean](../definitions/grh_quot_mean.md) integrates the values at the chosen coset representatives $`\tilde q`$ against Haar probability measure on the compact quotient $`W/R_V`$.

Apply [the summation formula for the model pairing of rationally invariant functionals](grh_gap_has_sum_model_inner.md) with both functionals equal to $`\ell`$. The invariance just established supplies both invariance hypotheses, and the quotient-mean identity supplies the scalar $`c=1`$ in that formula. Apply it to the ordered pair $`(f',f)`$. By the definitions of $`\mathcal S(V)`$, $`\langle\cdot,\cdot\rangle_V`$ and $`\varrho_V`$, the model pairing and model Heisenberg operators in the formula are exactly $`\langle\cdot,\cdot\rangle_V`$ and $`\varrho_V`$. Its indexing map, the [adelic coordinates at the chosen point](../definitions/grh_vec_at_point.md), is $`\gamma\mapsto a^{-1}\iota(\gamma)`$. Since the scalar multiplying each summand is $`1`$, the formula gives convergence of the stated family with sum $`\ell(f)\overline{\ell(f')}`$.

By definition $`\theta_V=\ell\circ\varrho_V(0)`$. Since a Heisenberg representation acts as the identity at zero, $`\varrho_V(0)u=u`$ for every $`u`$ in the model, so $`\ell(f)=\theta_V(f)`$ and $`\ell(f')=\theta_V(f')`$. Substituting these values gives the claimed sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L224-L225)

```lean
/-- For f, f' in 𝒮(V), the family ⟨f', ϱ(γ)f⟩, γ running over the rational vectors of V, is
summable with sum θ(f) times the complex conjugate of θ(f'). -/
lemma hasSum_dataInner : HasSum (fun γ ↦ V.dataInner f' (V.ϱ (V.vecAtPoint γ) f)) (V.θ f * conj
  (V.θ f')) := by simpa [θ] using! V.isThetaFunctional_rawTheta.elim (·.hasSum_modelInner ‹_›) _ f
```
