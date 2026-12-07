---
type: definition
title: "Standard integral data at a prime for the adelic Weil model"
status: draft
depends_on: [grh_fin_heis_op, grh_int_vacuum, grh_integral_after, grh_space_2, grh_vacuum_fn, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_scale, grh_fin_vec_2, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.standardData"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "59-60"
  statement_hash: "a94b1d52d7d3"
  proof_hash: "a2efe609495e"
uses_definitions: [grh_parameters_e, grh_parameters_n1, grh_formalization_conventions]
---

## Statement

Let $`P`$ consist of natural numbers $`N_0,d`$ with $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, let $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=E(P,s)`$ be the [cyclotomic field](grh_parameters_e.md) obtained by adjoining to $`K`$ a primitive root of unity of [order](grh_parameters_n1.md) $`N_1(P,s)`$, where $`N_1(P,s)=N_0\,3^{\ell_3(s)+5}2^s`$ and $`\ell_3(s)`$ is the natural-number logarithm to base $`3`$. At $`s=0`$, item 10 of the [total-function conventions](grh_formalization_conventions.md) gives $`\ell_3(0)=0`$, so $`N_1(P,0)=243N_0`$. Throughout, the vacuum, its Haar measure, and the finite Heisenberg operators use the CM type consisting of the embeddings $`E\hookrightarrow\mathbb C`$ extending $`K\subseteq\mathbb C`$ and the [prescribed Weil datum](../assets/grh_gap_inst_weil_data_e.md) on $`E(P,s)`$. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$ be a sign function, and let $`V=(J,g)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,\varepsilon)`$. Thus $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`g\in\mathrm{GL}_n(\mathbb A_E)`$ satisfy $`g^*J_{\mathbb A}g=D_\varepsilon`$, where $`J_{\mathbb A}`$ is the entrywise adelic image of $`J`$ and $`D_\varepsilon`$ is diagonal with entries $`\varepsilon_i`$ at each infinite place and is the identity at the finite places.

Let $`p\in\mathbb N`$ be prime and choose a $`p`$-adic place, a ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$. Let $`\mathcal O_{\iota_p}=\{a\in\mathbb C:|\iota_p(a)|_p\le 1\}`$ be its valuation subring. For $`\delta\in\mathcal O_K`$, let $`S_p`$ be the set of finite places $`w`$ of $`E`$ with $`p\in\mathfrak p_w`$, and let $`\mathcal X_{\delta,S_p}`$ be the [subgroup of finite adelic vectors integral after scaling](grh_integral_after.md):

```math
\mathcal X_{\delta,S_p}=\{x\in\mathbb A_{E,f}^{\,n}:\ \forall i\in n,\ \forall w\in\Sigma_f,\ p\in\mathfrak p_w\ \Longrightarrow\ v_w((\delta x_i)_w)\le 1\}.
```

Here $`\Sigma_f`$ is the set of finite places of $`E`$, $`\mathfrak p_w`$ is the nonzero prime ideal of $`\mathcal O_E`$ corresponding to $`w`$, $`v_w`$ is the multiplicative valuation on the completion $`E_w`$, and $`\delta`$ acts through $`K\to E`$ and the diagonal map to the finite adeles. When $`\delta=0`$, every finite adelic vector satisfies the condition.

Write $`\varphi^\circ_V`$ for the element of $`\mathcal S(V)`$ represented by the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$. The model $`\mathcal S(V)`$ is the complex Banach space of integrable functions $`c`$ on $`\mathbb A_E^n`$ satisfying $`c(z)=\int c(u)\beta(u,z)\varphi^\circ_V(z-u)\,d\mu_{\mathbb A}(u)`$, with the $`L^1`$ norm, where $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\varepsilon}`$ for $`\varepsilon`$ and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md). Let $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$ be the [scaled vacuum](grh_int_vacuum.md), where $`c_{\mathrm{vac}}`$ is the [rank-one vacuum scaling factor](grh_vacuum_scale.md) at $`s`$, the complex scalar chosen for $`s`$ and the standard rank-one space.

For a finite adelic vector $`x`$, let $`y_x=\lambda_f(x)`$ be its [finite-place vector](grh_fin_vec_2.md), with zero infinite part and finite part $`\alpha x`$, where $`\alpha`$ is the finite idele of $`E`$ in the Weil data. Let $`\varrho_V(y)`$ act by $`(\varrho_V(y)c)(z)=\beta(y,z)c(z-y)`$. The scalar $`\mathrm{sc}(x)`$ is the [semicharacter](grh_semichar.md) of the standard lattice, given by $`\psi_f((c_0j/2)\alpha\bar\alpha\sum_{i\in n}\overline{x_i}x_i)`$ with the finite additive character $`\psi_f`$ and the Weil constants $`j=-1/\sqrt{-d}`$ and $`c_0=(1-j^{-1})/2`$. Thus $`\mathrm{sc}(x)\varrho_V(y_x)`$ is the [finite Heisenberg operator](grh_fin_heis_op.md) $`\varrho_f(x)`$. We write $`\mathcal S^{\mathrm{std}}_\delta(V)`$ for the standard data, the $`\mathcal O_{\iota_p}`$-submodule of $`\mathcal S(V)`$ defined by

```math
\mathcal S^{\mathrm{std}}_\delta(V)=\mathrm{span}_{\mathcal O_{\iota_p}}\bigl\{\mathrm{sc}(x)\,\varrho_V(y_x)\theta^{\mathrm{vac}}_V:x\in \mathcal X_{\delta,S_p}\bigr\}.
```

The span consists of finite $`\mathcal O_{\iota_p}`$-linear combinations, including the empty sum.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L59-L60)

```lean
/-- The standard data at p: the least ι⁻¹𝔬-submodule of 𝒮(V) containing θ° and stable under the
translations ϱ(αx), x finite with δx integral above p. -/
noncomputable def Parameters.standardData {p} [Fact p.Prime] [PadicPlace p] δ :=
  Submodule.span embValRing {V.finHeisOp x (intVacuum V) | x ∈ integralAfter δ (↑p ∈ ·.1)}
```
