---
type: definition
title: "The scaled vacuum in the adelic Weil model"
status: draft
depends_on: [grh_vac_elem, grh_std_form_2, grh_vacuum_scale, grh_adelic_heis, grh_vacuum_measure, grh_raw_theta, grh_parameters_n1, grh_parameters_e, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.intVacuum"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "49-49"
  statement_hash: "9d39671964f7"
  proof_hash: "1426b285e48c"
uses_definitions: []
---

## Statement

Let $`P`$ consist of natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For $`s\in\mathbb N`$, write $`N_1(s)`$ for the [order parameter](grh_parameters_n1.md)
```math
N_1(P,s)=N_0\,3^{\ell_3(s)+5}2^s.
```
Here $`\ell_3(s)=\lfloor\log_3 s\rfloor`$ for $`s\ge1`$. At $`s=0`$, item 10 of the [total-function conventions](grh_formalization_conventions.md) gives $`\ell_3(0)=0`$, so $`N_1(P,0)=243N_0`$. Put $`K=\mathbb Q(i\sqrt d)`$ and take the [cyclotomic field](grh_parameters_e.md) $`E=E(P,s)=K(\zeta)`$, where $`\zeta`$ is the chosen primitive $`N_1(s)`$-th root of unity. Use the prescribed CM type and Weil data on $`E`$.

Let $`n`$ be any finite index set and let $`\varepsilon:n\to\mathbb Z^\times`$ be a sign function. An input $`V=(J,x)`$ consists of a matrix $`J`$ over $`E`$ and an invertible matrix $`x`$ over the adele ring $`\mathbb A_E`$, with the Gram identity $`x^*J_{\mathbb A_E}x=J_{\varepsilon,\mathbb A}`$. Here $`J_{\mathbb A_E}`$ is obtained by the diagonal embedding of $`E`$, $`*`$ denotes conjugate transpose, and the [standard form](grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite adeles.

Let $`c_{\mathrm{vac}}\in\mathbb C`$ be the [rank-one vacuum scaling factor](grh_vacuum_scale.md) at $`s`$. To specify the choice, use the selected outer witness of [the existence theorem for jet-conjugate generators](../assets/grh_exists_is_jet_conjugate_generator.md) at $`P`$, then the selected witness of the resulting existential at $`s`$. Specialize the resulting assertion to the standard space on the one-point index set, with sign $`+1`$ and $`J=x=1`$. The scalar $`c_{\mathrm{vac}}`$ is the selected witness $`c`$ from the first conjunct at that space. This witness is nonzero and satisfies the two bounds below for the standard line. The same scalar is used for every $`V`$ at fixed $`P,s`$.

Write $`\varphi^\circ_V\in\mathcal S(V)`$ for the [vacuum vector](grh_vac_elem.md). In the reproducing model, its underlying function on $`\mathbb A_E^n`$ is the Gaussian times the twisted lattice indicator. For $`a\in\mathbb A_E^n`$, write $`a_{i,w}`$ for its complex component at the infinite place $`w`$ and $`a_{i,f}`$ for its finite adelic component. With the chosen embeddings $`\Phi_w`$, Weil data $`j,\alpha`$, $`c_0=(1-j^{-1})/2`$, and finite additive character $`\psi_f`$, the formula is

```math
\varphi^\circ_V(a)=\exp\!\left(-\sum_{i\in n}\sum_{w\mid\infty}\pi\,\mathrm{Im}(\Phi_w(j))\,|a_{i,w}|^2\right)
\begin{cases}
\displaystyle\psi_f\!\left(\frac{c_0j}{2}\sum_{i\in n}\overline{a_{i,f}}a_{i,f}\right), & \alpha^{-1}a_{i,f}\in\widehat{\mathcal O}_E\ \text{for every }i\in n,\\
0, & \text{otherwise}.
\end{cases}
```

The character value is viewed in $`\mathbb C`$, and the coefficient $`c_0j/2`$ is embedded in the finite adeles. The space $`\mathcal S(V)`$ is the complex Banach space of integrable functions $`f`$ on $`\mathbb A_E^n`$ satisfying $`f(a)=\int f(b)\beta(b,a)\varphi^\circ_V(a-b)\,d\mu_{\mathbb A}(b)`$ for every $`a`$, with the $`L^1`$ norm, the bicharacter $`\beta`$ of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,\varepsilon}`$ for the signs $`\varepsilon`$, and the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. Here $`f(a)`$ denotes the value of the underlying function in the reproducing model. Write $`T_V(f;a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$ for the [raw theta functional](grh_raw_theta.md) applied to the Heisenberg translate of $`f`$ by $`a`$.

Let $`L`$ denote the standard line used to select $`c_{\mathrm{vac}}`$, and let $`C\in\mathbb N`$ be the selected outer witness. For each finite adele $`x\in\mathbb A_{E,f}`$, put $`\lambda_f(x)=(0,\alpha x)`$ in the single coordinate of $`L`$ and set $`u_x=T_L(\varphi^\circ_L;\lambda_f(x))`$. The two bounds on the selected scalar are
```math
\bigl\|\iota_p(c_{\mathrm{vac}}u_x)\bigr\|\le 1,
\qquad
\bigl|\sigma(c_{\mathrm{vac}}u_x)\bigr|\le \exp\!\bigl(CN_1(s)^2\bigr)
```
for every $`x`$, with the first bound holding for every prime $`p`$ and every $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$, and the second for every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$.

We write $`\theta^{\mathrm{vac}}_V`$ for the scaled vacuum, the model vector

```math
\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\,\varphi^\circ_V\in\mathcal S(V),
```

where multiplication is complex scalar multiplication and $`|n|`$ is the cardinality of the index set. If $`n`$ is empty, the scalar power is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L49-L49)

```lean
/-- The scaled vacuum θ° = κ₀^n·vac of V, with n the rank of V. -/
noncomputable def Parameters.intVacuum := P.vacuumScale s ^ card n • V.vacElem
```
