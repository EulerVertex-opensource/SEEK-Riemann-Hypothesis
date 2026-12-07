---
type: definition
title: "Gaussian-normalized theta function in Fock coordinates"
status: draft
depends_on: [grh_u1d4ae, grh_real_vec_2, grh_weil_data, grh_space_2, grh_std_form_2, grh_raw_theta, grh_space_u3f1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.entireTheta"
  module: "Lib.Weil.Fock.EntireTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/EntireTheta.lean"
  lines: "18-18"
  statement_hash: "12a53d129400"
  proof_hash: "2e9d83b4c7ce"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that each infinite place $`w\in V_E^\infty`$ has a chosen complex embedding $`\Phi_w`$ inducing $`w`$. Equip $`E`$ with [Weil data](grh_weil_data.md) $`\mathcal W_E`$, and write $`j\in E`$ for its distinguished element, with $`\mathrm{Im}\Phi_w(j)>0`$ for every $`w`$. Write $`\mathbb A_E=\mathbb C^{V_E^\infty}\times\mathbb A_{E,f}`$, where $`\mathbb A_{E,f}`$ is the finite adele ring. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) over $`E`$ with signs $`s`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a matrix $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$ and $`J_{s,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md). The standard form is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite places.

For $`f\in\mathcal S(V)`$, the [adelic Banach space](grh_u1d4ae.md) given by the vacuum model of the standard adelic Heisenberg datum of signs $`s`$, we write $`\theta^{\mathrm{ent}}_f:\mathbb C^{V_E^\infty\times n}\to\mathbb C`$ for the function defined as follows. For each $`y:V_E^\infty\times n\to\mathbb C`$, let $`a(y)=\lambda_\infty(y)\in(\mathbb A_E)^n`$ be its image under the [archimedean scaling map](grh_real_vec_2.md) $`\lambda_\infty`$, with coordinates

```math
a(y)_{i,w}=\frac{y(w,i)}{\sqrt{2\pi\mathrm{Im}\Phi_w(j)}},\qquad a(y)_{i,f}=0.
```

Let $`\theta^{\mathrm{raw}}_V`$ be the [raw theta functional](grh_raw_theta.md) of $`V`$, a continuous complex-linear functional, and for $`a\in(\mathbb A_E)^n`$, let $`\varrho_V(a):\mathcal S(V)\to\mathcal S(V)`$ be the [adelic Heisenberg operator on the vacuum model](grh_space_u3f1.md) of $`V`$ at $`a`$. An element $`f\in\mathcal S(V)`$ is regarded as a function on $`(\mathbb A_E)^n`$ by $`f(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$. The defining formula is

```math
\theta^{\mathrm{ent}}_f(y)=\frac{\theta^{\mathrm{raw}}_V\bigl(\varrho_V(a(y))f\bigr)}{\varphi^\circ_\infty(y)}
=\theta^{\mathrm{raw}}_V\bigl(\varrho_V(a(y))f\bigr)\exp\!\left(\frac12\sum_{w\in V_E^\infty}\sum_{i\in n}|y(w,i)|^2\right).
```

Here $`\varphi^\circ_\infty(y)=\exp\!\left(-\tfrac12\sum_{w\in V_E^\infty}\sum_{i\in n}|y(w,i)|^2\right)`$ is the Gaussian vacuum. Its value is nonzero for every $`y`$, and the sum is zero when the coordinate index set is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/EntireTheta.lean#L18-L18)

```lean
/-- For f in 𝒮(V), the function Θ_f(y) = θ(ϱ(y)f)·exp(|y|²/2) of a real vector y in Fock
coordinates, placed in the adelic vectors with finite part zero. -/
noncomputable def Space.entireTheta (f : 𝒮 V) y := f (realVec y) / realVac y
```
