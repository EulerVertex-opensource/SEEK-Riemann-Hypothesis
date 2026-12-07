---
type: definition
title: "Finite adelic Heisenberg operator"
status: draft
depends_on: [grh_semichar, grh_space_u3f1, grh_fin_vec_2, lib_standard_additive_character_adeles, grh_weil_data, grh_space_2, grh_std_form_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_trace_one, grh_std_add_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.finHeisOp"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "140-140"
  statement_hash: "ff71592fa704"
  proof_hash: "cac2a016378d"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set, let $`s\colon I\to\mathbb Z^\times`$ be a sign function, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`E`$, $`I`$ and $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic point $`g\in\mathrm{GL}_I(\mathbb A_E)`$ satisfying $`g^*\iota(J)g=J_{s,\mathbb A}`$. Here $`\iota`$ is the diagonal adelic embedding applied entrywise, $`g^*`$ is the conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Write $`\mathcal S(V)`$ for the complex $`L^1`$ vacuum model of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$ with the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$.

For any $`x=(x_i)_{i\in I}\in\mathbb A_{E,f}^I`$, let $`\alpha\in\mathbb A_{E,f}^\times`$ and $`j\in E`$ come from the Weil data, and let $`c_0=\tau_{\mathcal W}\in E`$ be the [trace-one element](grh_trace_one.md) of the Weil data. The [vector](grh_fin_vec_2.md) $`\lambda_f(x)\in\mathbb A_E^I`$ has coordinates $`(0,\alpha x_i)`$, with zero archimedean component. The standard-lattice [semicharacter](grh_semichar.md) is the complex scalar

```math
\mathrm{sc}(x)=\psi_f\!\left(\frac{c_0j}{2}\,\alpha\bar\alpha\sum_{i\in I}\overline{x_i}x_i\right).
```

Here $`\psi_f`$ is the [standard additive character of the finite adeles](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md), with its value viewed in $`\mathbb C`$. Conjugation is the CM involution extended to $`\mathbb A_{E,f}`$, and $`c_0`$, $`j`$, and $`1/2`$ are viewed in the finite adeles via the canonical map from $`E`$. The sum is zero if $`I`$ is empty.

We write $`\varrho_f(x)`$ for the finite Heisenberg operator at $`x`$, the continuous $`\mathbb C`$-linear endomorphism

```math
\varrho_f(x)=\mathrm{sc}(x)\,\varrho_V\bigl(\lambda_f(x)\bigr)\colon\mathcal S(V)\longrightarrow\mathcal S(V).
```

The [Heisenberg operator](grh_space_u3f1.md) $`\varrho_V(y)`$ sends a model function $`c`$ to $`z\mapsto\beta(y,z)c(z-y)`$, where $`\beta(y,z)=\psi_E\bigl(\iota(j/2)\,z^*J_{s,\mathbb A} y\bigr)`$ and $`\psi_E`$ is the [standard additive character](grh_std_add_char.md) of $`\mathbb A_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L140-L140)

```lean
/-- For a finite adelic vector x, the operator ψ(½c₀ȷαᾱ x*x) ϱ(αx) on 𝒮(V). -/
def finHeisOp x := stdLattice.semichar x • V.ϱ (finVec x)
```
