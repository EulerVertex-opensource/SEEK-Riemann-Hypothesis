---
type: definition
title: "Raw theta functional of a pointed Hermitian space"
status: draft
depends_on: [grh_u1d4ae, grh_space_rat_vectors, grh_g_mat, grh_signed_space, grh_space_omega, grh_weil_data, grh_space_2, grh_std_form_2, grh_norm_neg_one_idele, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_vac_elem, grh_space_u3f1, grh_line_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.rawTheta"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "111-113"
  statement_hash: "a2b093bd18e3"
  proof_hash: "c9418e662b2f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type (a chosen complex embedding inducing each infinite place) and a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`s\colon n\to\mathbb Z^\times=\{1,-1\}`$ a sign function, and $`V`$ a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Write $`\mathbb A_E`$ for the adeles of $`E`$ and $`\mathbb A_{E,f}`$ for its finite adeles. Such a space $`W`$ consists of a matrix $`J_W`$ over $`E`$ and an adelic frame $`x_W\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x_W^*\iota(J_W)x_W=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal adelic embedding applied entrywise. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. The [rational-vector subgroup](grh_space_rat_vectors.md) of $`W`$ is $`R_W=\{x_W^{-1}\iota(y):y\in E^n\}\subseteq\mathbb A_E^n`$.

Let $`I_s`$ be the [signed diagonal space](grh_signed_space.md). It has matrix $`\mathrm{diag}(s)`$ and diagonal frame with entry $`1`$ where $`s_i=1`$ and the [chosen idele](grh_norm_neg_one_idele.md) $`\varepsilon_{\mathbb A}=((1)_w,\varepsilon)`$ where $`s_i=-1`$. Its component at each infinite place $`w`$ is $`1`$, and its finite component $`\varepsilon`$ is an integral adelic unit satisfying $`\bar\varepsilon\varepsilon=-1`$ in $`\mathbb A_{E,f}`$. Let $`G(E,s)`$ be the adelic unitary group of the standard form, with a factor $`U(\mathrm{diag}(s))`$ at each infinite place and finite adelic factor $`U(1_n,\mathbb A_{E,f})`$, where $`1_n`$ is the identity matrix. An element $`g\in G(E,s)`$ is identified with its [adelic matrix](grh_g_mat.md), and $`\omega_V(g)`$ denotes its [Weil operator](grh_space_omega.md) on $`\mathcal S(V)`$. Here $`\mathcal S(W)`$ is the [complex Banach space](grh_u1d4ae.md) of integrable functions $`f\colon\mathbb A_E^n\to\mathbb C`$ satisfying the pointwise vacuum reproducing identity $`f(a)=\int f(b)\beta(b,a)\varphi^\circ_{\mathbb A}(a-b)\,d\mu_{\mathbb A}(b)`$, with the $`L^1(\mu_{\mathbb A})`$ norm. The bicharacter $`\beta`$ is that of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the vacuum $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md), and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md). Thus $`\mathcal S(V)`$ and $`\mathcal S(I_s)`$ are the same model.

A theta functional of $`W`$ is a continuous complex-linear functional $`\theta`$ on $`\mathcal S(W)`$ satisfying $`\theta(\varrho_W(\gamma)f)=\theta(f)`$ for every $`\gamma\in R_W`$ and $`f\in\mathcal S(W)`$, and whose squared vacuum coefficient $`a\mapsto |\theta(\varrho_W(a)\varphi^\circ_W)|^2`$, where $`\varphi^\circ_W\in\mathcal S(W)`$ is the [vacuum vector](grh_vac_elem.md) given by $`\varphi^\circ_{\mathbb A}`$, has quotient mean $`1`$ on $`\mathbb A_E^n/R_W`$. Here $`\varrho_W(a)`$ is the [Heisenberg operator](grh_space_u3f1.md) and the quotient mean integrates at chosen coset representatives against Haar probability measure. Let $`\theta_s`$ be a theta functional of $`I_s`$, fixed once and for all, given by the [factorization of theta functionals on the signed space](../assets/grh_exists_is_theta_functional_signed_space.md), with

```math
\theta_s(\varrho_{I_s}(a)\varphi^\circ_{I_s})=\prod_{i\in n}\theta^{\mathrm{line}}_{s_i}(a_i)\qquad(a\in\mathbb A_E^n),
```

where $`\theta^{\mathrm{line}}_c(b)`$ is the [value on the vacuum translated](grh_line_theta.md) by $`b`$ of the chosen theta functional of the standard Hermitian line of sign $`c`$.

If there exists $`g\in G(E,s)`$ such that $`g\gamma\in R_{I_s}`$ for every $`\gamma\in R_V`$, let $`g_0`$ be a chosen such element. We write $`\theta^{\mathrm{raw}}_V`$ for the raw theta functional, the continuous complex-linear map $`\theta^{\mathrm{raw}}_V\colon\mathcal S(V)\to\mathbb C`$ defined, for each $`f\in\mathcal S(V)`$, by

```math
\theta^{\mathrm{raw}}_V(f)=
\begin{cases}
\theta_s\bigl(\omega_V(g_0)f\bigr), & \text{if such a }g_0\text{ exists},\\
\theta_V(f), & \text{otherwise},
\end{cases}
```

where $`\theta_V`$ in the second branch is a theta functional of $`V`$, chosen once and for all, which exists by the [existence of normalized adelic theta functionals](../assets/grh_exists_is_theta_functional.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L111-L113)

```lean
/-- The functional θ_s∘ω(g) on 𝒮(V), g a chosen element carrying rational vectors of V to those
of the standard space of signs s; any chosen theta functional if none exists. -/
def rawTheta : 𝒮 V →L[ℂ] ℂ := if h : ∃ g, ∀ γ ∈ V.ratVectors,
  G.mat g *ᵥ γ ∈ (signedSpace E s).ratVectors then exists_isThetaFunctional_signedSpace.choose ∘L
  V.ω h.choose else V.exists_isThetaFunctional.choose
```
