---
type: definition
title: "The theta functional of a framed Hermitian space"
status: draft
depends_on: [grh_raw_theta, grh_space_u3f1, grh_weil_data, grh_space_2, grh_std_form_2, grh_u1d4ae, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_signed_space, grh_g_mat, grh_is_theta_functional, grh_vac_elem, grh_line_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.θ"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "117-117"
  statement_hash: "04af8e607e90"
  proof_hash: "78b76ae8f8bf"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an adelic frame $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is obtained by embedding the entries of $`J`$ into the adeles. The [standard form](grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

Write $`W=(\mathbb A_E)^n`$. The domain $`\mathcal S(V)`$ is the [complex Banach space](grh_u1d4ae.md) of integrable functions $`c\colon W\to\mathbb C`$ satisfying

```math
c(z)=\int_W c(y)\,\beta(y,z)\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y)\qquad(z\in W),
```

with the $`L^1(\mu_{\mathbb A})`$ norm. Here $`\beta`$ is the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md), and $`\mu_{\mathbb A}`$ is the [vacuum Haar measure](grh_vacuum_measure.md). The [Heisenberg operator](grh_space_u3f1.md) $`\varrho_V(y)`$ acts by $`(\varrho_V(y)c)(z)=\beta(y,z)c(z-y)`$.

Let $`\theta^{\mathrm{raw}}_V\colon\mathcal S(V)\to\mathbb C`$ be the [raw theta functional](grh_raw_theta.md) already fixed for $`V`$, carrying over its chosen witness $`g\in G(E,s)`$ and signed-space functional $`\Theta_s`$ in the first branch and its chosen normalized [theta functional](grh_is_theta_functional.md) in the fallback branch.

We write $`\theta_V\colon\mathcal S(V)\to\mathbb C`$ for the theta functional of $`V`$, the continuous complex-linear map defined by

```math
\theta_V(c)=\theta^{\mathrm{raw}}_V\bigl(\varrho_V(0)c\bigr)\qquad(c\in\mathcal S(V)).
```

Here $`0`$ is the zero vector of $`W`$. Since $`\beta(0,z)=1`$, $`\varrho_V(0)`$ is the identity. Equivalently, defining the theta coefficient of $`c\in\mathcal S(V)`$ by $`F_c(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)c)`$ for $`a\in W`$ (distinct from point evaluation of the underlying function $`c`$ in the vacuum model), one has $`\theta_V(c)=F_c(0)`$ (see [evaluation of the theta functional at zero](../assets/grh_space_theta_apply.md)).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L117-L117)

```lean
/-- The theta functional of V: the bounded functional `Space.rawTheta` composed with the
Heisenberg operator ϱ(0), which is the identity. -/
def θ := V.rawTheta ∘L V.ϱ 0
```
