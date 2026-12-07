---
type: lemma
title: "The data inner product as an adelic quotient mean"
status: draft
source:
  kind: note
depends_on: [grh_is_theta_functional_raw_theta, grh_gap_quot_mean_eq]
uses_definitions: [grh_data_inner, grh_quot_mean, grh_space_rat_vectors, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_raw_theta, grh_is_vacuum_heis_op, grh_vac_elem, grh_is_theta_functional, grh_model_inner]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.dataInner_eq_quotMean"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "188-189"
  statement_hash: "3c9e3b43ed73"
  proof_hash: "f665c03de947"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and $`s:n\to\mathbb Z^\times=\{\pm1\}`$. Put $`W=\mathbb A_E^n`$. Let $`V=(J,a)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$, with $`J`$ an $`n\times n`$ matrix over $`E`$ and $`a\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`a^*J_{\mathbb A_E}a`$ is diagonal with entries $`s(i)`$ at each infinite place and is the identity at the finite places. Write $`R_V=a^{-1}\iota(E^n)`$ for the subgroup of [rational vectors](../definitions/grh_space_rat_vectors.md), where $`\iota`$ is the coordinatewise diagonal embedding into $`W`$.

Let $`\mathcal S(V)`$ be the vacuum reproducing model of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ for the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. For $`f\in\mathcal S(V)`$, write $`F_f(x)=\theta^{\mathrm{raw}}_V(\varrho(x)f)`$ for $`x\in W`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md) and $`\varrho(x)`$ is the model [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md). Then for every $`f,f'\in\mathcal S(V)`$,
```math
\langle f,f'\rangle_V=\int_{W/R_V}F_{f'}(\tilde q)\,\overline{F_f(\tilde q)}\,dq.
```
Here $`\langle\cdot,\cdot\rangle_V`$ is the [model sesquilinear form](../definitions/grh_data_inner.md), conjugate-linear in its first argument. The [quotient mean](../definitions/grh_quot_mean.md) integrates the indicated function at the chosen representative $`\tilde q`$ of each coset $`q`$ against Haar probability measure on the compact quotient $`W/R_V`$.

## Proof

Let $`\varphi^\circ_V`$ be the [vacuum element](../definitions/grh_vac_elem.md) of the model. Since [the raw theta functional is invariant and normalized](grh_is_theta_functional_raw_theta.md), $`\theta^{\mathrm{raw}}_V`$ is a [theta functional](../definitions/grh_is_theta_functional.md). By definition, this gives rational invariance, meaning $`\theta^{\mathrm{raw}}_V(\varrho(\gamma)v)=\theta^{\mathrm{raw}}_V(v)`$ for every $`\gamma\in R_V`$ and every $`v\in\mathcal S(V)`$, together with the normalization
```math
\int_{W/R_V}\theta^{\mathrm{raw}}_V(\varrho(\tilde q)\varphi^\circ_V)\,\overline{\theta^{\mathrm{raw}}_V(\varrho(\tilde q)\varphi^\circ_V)}\,dq=1.
```
Apply [the quotient-mean formula for pairs of rationally invariant functionals](grh_gap_quot_mean_eq.md) with both functionals equal to $`\theta^{\mathrm{raw}}_V`$ and with scalar $`1`$. Rational invariance supplies both invariance hypotheses, and the displayed normalization supplies the required vacuum mean. In that formula, take $`f`$ as the vector in the conjugated factor and $`f'`$ as the vector in the unconjugated factor. Since $`\varrho`$ is the model Heisenberg operator, the formula yields
```math
\int_{W/R_V}\theta^{\mathrm{raw}}_V(\varrho(\tilde q)f')\,\overline{\theta^{\mathrm{raw}}_V(\varrho(\tilde q)f)}\,dq=1\cdot\langle f,f'\rangle_H,
```
where $`\langle\cdot,\cdot\rangle_H`$ is the [model form](../definitions/grh_model_inner.md) of this vacuum model. The two evaluations on the left are $`F_{f'}(\tilde q)`$ and $`F_f(\tilde q)`$ by definition. On the right, multiplication by $`1`$ leaves the form unchanged, and $`\langle\cdot,\cdot\rangle_V`$ is defined to be $`\langle\cdot,\cdot\rangle_H`$. Reversing the equality gives the result.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L188-L189)

```lean
/-- The form ⟨f, f'⟩ on 𝒮(V) equals the mean of conj(f(x)) f'(x) over adelic vectors x modulo
the rational vectors of V, data being read as functions by f(x) = θ(ϱ(x)f). -/
lemma dataInner_eq_quotMean : V.dataInner f f' = quotMean V.ratVectors fun x ↦ f' x * conj (f x) :=
  V.isThetaFunctional_rawTheta.elim (·.quotMean_eq ‹_›) _ _ ▸ (one_mul _).symm
```
