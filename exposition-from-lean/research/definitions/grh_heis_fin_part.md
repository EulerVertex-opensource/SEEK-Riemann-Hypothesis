---
type: definition
title: "Restriction of the finite Heisenberg operator to the finite part"
status: draft
depends_on: [grh_space_finite_part, grh_weil_data, grh_space_2, grh_std_form_2, grh_vacuum_fn, grh_vacuum_measure, grh_fin_vec_2, grh_trace_one, grh_fin_heis_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.heisFinPart"
  module: "Lib.Weil.CompactLift.BranchingPeriod"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/BranchingPeriod.lean"
  lines: "34-35"
  statement_hash: "5b6270d9fc57"
  proof_hash: "d2cd8c42f038"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with fixed [Weil data](grh_weil_data.md) $`\mathcal W_E`$. Write $`\mathbb A_E`$ and $`\mathbb A_{E,f}`$ for its adele ring and finite adele ring, respectively. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times=\{1,-1\}`$, and let $`V`$ be a [space of adelic Gram points](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and a point $`g\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`g^*J_{\mathbb A_E}g=J_{s,\mathbb A}`$, where $`J_{\mathbb A_E}`$ is obtained by applying the diagonal adele embedding entrywise and the [standard adelic sign form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places.

Let $`\varphi^\circ_{\mathbb A}`$ be the [adelic vacuum function](grh_vacuum_fn.md), let $`\varphi^\circ_V`$ be its element in $`\mathcal S(V)`$, and let $`\mu_{\mathbb A}`$ be the [vacuum Haar measure](grh_vacuum_measure.md). The space $`\mathcal S(V)`$ is the $`L^1`$-normed model of integrable complex-valued functions $`c`$ on $`\mathbb A_E^n`$ satisfying $`c(u)=\int c(v)\beta(v,u)\varphi^\circ_{\mathbb A}(u-v)\,d\mu_{\mathbb A}(v)`$ at every $`u`$. Here $`\beta(t,u)=\psi((j/2)u^*J_{s,\mathbb A}t)`$, with $`\psi`$ the standard adelic additive character and $`j`$ from the Weil data.

For $`x:n\to\mathbb A_{E,f}`$, let $`t_x=\lambda_f(x)`$ be the [adelic vector](grh_fin_vec_2.md) with zero archimedean component and finite component $`(\alpha x_i)_{i\in n}`$, where $`\alpha`$ is the finite idele in the Weil data. Let $`\sigma(x)`$ be the semicharacter of the standard lattice at $`x`$, the scalar $`\psi_f\bigl((\tau_{\mathcal W}j/2)\alpha\overline\alpha\sum_{i\in n}\overline{x_i}x_i\bigr)`$, where $`\tau_{\mathcal W}`$ is the [trace-one element](grh_trace_one.md) of the Weil data and $`\psi_f`$ is the finite additive character. The ambient [finite Heisenberg operator](grh_fin_heis_op.md) $`\varrho_f(x)`$ acts by

```math
(\varrho_f(x)c)(u)=\sigma(x)\,\beta(t_x,u)c(u-t_x),\qquad u\in\mathbb A_E^n.
```

The [finite part](grh_space_finite_part.md) is the algebraic complex span $`\mathcal W_f(V)=\mathrm{span}_{\mathbb C}\{\varrho_f(y)\varphi^\circ_V:y:n\to\mathbb A_{E,f}\}`$. For every $`x:n\to\mathbb A_{E,f}`$, we write $`\varrho_f(x)|_{\mathcal W_f(V)}`$ for the restriction of $`\varrho_f(x)`$ to the finite part, the complex-linear endomorphism

```math
\varrho_f(x)|_{\mathcal W_f(V)}:\mathcal W_f(V)\longrightarrow\mathcal W_f(V),\qquad c\longmapsto \varrho_f(x)c.
```

The output lies in the finite-part submodule because [finite Heisenberg operators preserve the finite part](../assets/grh_fin_heis_op_mem_finite_part.md): $`\varrho_f(x)c\in\mathcal W_f(V)`$ for each $`c\in\mathcal W_f(V)`$. Additivity and complex homogeneity are inherited from $`\varrho_f(x)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/BranchingPeriod.lean#L34-L35)

```lean
/-- The finite Heisenberg operator `Space.finHeisOp` of x, restricted to the finite part 𝒲_f of
𝒮(V). -/
@[simps! apply_coe] def Space.heisFinPart : Module.End ℂ V.finitePart := .restrict _ fun _ ↦
  finHeisOp_mem_finitePart x
```
