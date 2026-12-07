---
type: lemma
title: "Gaussian integral formula for the entire theta function"
status: draft
source:
  kind: note
depends_on: [grh_space_theta_u3f1, grh_integrated_real_heis_op, grh_theta_integrated, grh_hol_coord_eq]
uses_definitions: [grh_proj_real, grh_entire_theta, grh_real_vec_2, grh_real_measure, grh_weil_data, grh_space_2, grh_real_heis, grh_vac_vector, grh_integrated, grh_real_heis_op, grh_hol_coord]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.entireTheta_eq_integral"
  module: "Lib.Weil.Fock.EntireTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/EntireTheta.lean"
  lines: "28-32"
  statement_hash: "3ff03327a7e8"
  proof_hash: "b9010716c8bc"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_\tau`$ inducing each infinite place $`\tau`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, $`s:n\to\mathbb Z^\times`$ a sign function, $`V`$ a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$, and $`f\in\mathcal S(V)`$ an element of its adelic vacuum model. Write $`I=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$, and let $`\varphi^\circ_\infty(w)=\exp(-\tfrac12\sum_{p\in I}|w_p|^2)`$ for $`w\in\mathbb C^I`$ be the Gaussian vacuum. Let $`\mu_I=\pi^{-|I|}\,d\lambda`$ be the [scaled Lebesgue measure](../definitions/grh_real_measure.md) on $`\mathbb C^I`$, where $`\lambda`$ is Lebesgue measure. For $`w\in\mathbb C^I`$, the adelic vector $`\lambda_\infty(w)`$ given by the [archimedean scaling map](../definitions/grh_real_vec_2.md) has coordinate $`(2\pi\mathrm{Im}\Phi_\tau(j))^{-1/2}w_{(\tau,i)}`$ at $`(\tau,i)`$ and zero finite part, where $`j`$ is the distinguished element of $`\mathcal W_E`$. The notation $`f(a)`$ denotes the theta evaluation of $`f`$ at an adelic vector $`a`$, and $`\theta^{\mathrm{ent}}_f(y)=f(\lambda_\infty(y))/\varphi^\circ_\infty(y)`$ is the [Gaussian-normalized theta function](../definitions/grh_entire_theta.md).

Assume $`s(i)=1`$ for every $`i\in n`$ and $`P^\infty_V f=f`$, where $`P^\infty_V`$ is the [real vacuum projection](../definitions/grh_proj_real.md). Then for every $`y\in\mathbb C^I`$,

```math
\theta^{\mathrm{ent}}_f(y)=\int_{\mathbb C^I}\exp\!\left(\sum_{p\in I}y_p\overline{w_p}\right)\varphi^\circ_\infty(w)\,f(\lambda_\infty(w))\,d\mu_I(w).
```

The integral is the Bochner integral, with value zero for a nonintegrable integrand.

## Proof

Fix $`y\in\mathbb C^I`$. Put $`\varepsilon_{(\tau,i)}=s(i)`$, let $`\beta_\varepsilon`$ be the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_\varepsilon`$ for these signs, and let $`\varphi^\circ_\varepsilon`$ be the Fock [vacuum vector](../definitions/grh_vac_vector.md) with underlying function $`\varphi^\circ_\infty`$. Let $`I_V`$ be the [integrated archimedean Heisenberg action](../definitions/grh_integrated.md), and set $`v_y=\varrho_\varepsilon(y)\varphi^\circ_\varepsilon`$, where $`\varrho_\varepsilon`$ is the [Heisenberg translation operator on Fock space](../definitions/grh_real_heis_op.md). This is an element of the Fock model and its underlying function is $`v_y(w)=\beta_\varepsilon(y,w)\varphi^\circ_\infty(w-y)`$ by the formula for $`\varrho_\varepsilon`$.

By definition, $`I_V(\varphi^\circ_\varepsilon)(f)=P^\infty_V f=f`$. Thus the [equivariance of the integrated Fock action under archimedean Heisenberg operators](grh_integrated_real_heis_op.md) gives $`I_V(v_y)(f)=\varrho_V(\lambda_\infty(y))f`$. Applying the theta functional $`\theta_V`$ and using the [adelic evaluation by the theta functional](grh_space_theta_u3f1.md) identifies $`\theta_V(I_V(v_y)(f))`$ with $`f(\lambda_\infty(y))`$. Now the [theta evaluation of the integrated archimedean Heisenberg action](grh_theta_integrated.md) gives

```math
f(\lambda_\infty(y))=\int_{\mathbb C^I}\beta_\varepsilon(y,w)\varphi^\circ_\infty(w-y)\,f(\lambda_\infty(w))\,d\mu_I(w).
```

For each $`w\in\mathbb C^I`$, we simplify the kernel $`\beta_\varepsilon(y,w)\varphi^\circ_\infty(w-y)`$. By the defining formulas for $`\beta_\varepsilon`$ and $`\varphi^\circ_\infty`$,

```math
\beta_\varepsilon(y,w)=\exp\!\left(\frac12\sum_{p\in I}\varepsilon_p\bigl(\overline{w_p}y_p-\overline{y_p}w_p\bigr)\right)
```

and, expanding $`|w_p-y_p|^2=(\overline{w_p}-\overline{y_p})(w_p-y_p)=|w_p|^2+|y_p|^2-\overline{w_p}y_p-\overline{y_p}w_p`$,

```math
\varphi^\circ_\infty(w-y)=\varphi^\circ_\infty(w)\varphi^\circ_\infty(y)\exp\!\left(\frac12\sum_{p\in I}\bigl(\overline{w_p}y_p+\overline{y_p}w_p\bigr)\right).
```

Multiplying these two identities adds the exponents, combining the $`p`$-th summand into $`\tfrac12(1+\varepsilon_p)y_p\overline{w_p}+\tfrac12(1-\varepsilon_p)\overline{y_p}w_p`$. Let $`\zeta_\varepsilon`$ be the [holomorphic coordinate map](../definitions/grh_hol_coord.md). For each $`\varepsilon_p\in\{1,-1\}`$, the [coordinate formula for the holomorphic coordinate map](grh_hol_coord_eq.md) identifies this $`p`$-th summand with $`\overline{\zeta_\varepsilon(y)_p}\,\zeta_\varepsilon(w)_p`$ (using $`\overline{\overline{y_p}}=y_p`$ when $`\varepsilon_p=1`$), giving $`\beta_\varepsilon(y,w)\varphi^\circ_\infty(w-y)=\varphi^\circ_\infty(w)\varphi^\circ_\infty(y)\exp\bigl(\sum_{p\in I}\overline{\zeta_\varepsilon(y)_p}\,\zeta_\varepsilon(w)_p\bigr)`$. Since $`s(i)=1`$ for every $`i\in n`$, every $`\varepsilon_p`$ is $`1`$, so the same coordinate formula gives $`\zeta_\varepsilon(z)_p=\overline{z_p}`$ and therefore $`\overline{\zeta_\varepsilon(y)_p}\,\zeta_\varepsilon(w)_p=y_p\overline{w_p}`$. Hence

```math
\beta_\varepsilon(y,w)\varphi^\circ_\infty(w-y)=\varphi^\circ_\infty(w)\varphi^\circ_\infty(y)\exp\!\left(\sum_{p\in I}y_p\overline{w_p}\right).
```

Since $`\varphi^\circ_\infty(y)\ne 0`$, being a value of the exponential, divide the integral identity by $`\varphi^\circ_\infty(y)`$. This division moves inside the integral, where the displayed kernel identity cancels $`\varphi^\circ_\infty(y)`$. Rearranging the remaining scalar factors gives the asserted formula.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/EntireTheta.lean#L28-L32)

```lean
lemma Space.entireTheta_eq_integral (hs : s = 1) (h : V.projReal f = f) y : entireTheta f y = ∫ w,
  (∑ p, y p * conj (w p)).exp * (realVac w * f (realVec w)) ∂realMeasure _ := by
  rw [entireTheta, ← θ_ϱ, ← h, ← integrated_realHeisOp, theta_integrated,
    ← MeasureTheory.integral_div]
  simp_all [beta_mul_realVac, holCoord_eq, dotProduct]; grind [realVac, exp_ne_zero]
```
