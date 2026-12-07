---
type: lemma
title: "The normalized theta function of a real vacuum vector is entire"
status: draft
source:
  kind: note
depends_on: [grh_entire_theta_eq_integral, grh_space_norm_apply_le]
uses_definitions: [grh_proj_real, grh_entire_theta, grh_weil_data, grh_space_2, grh_adelic_heis, grh_raw_theta, grh_real_vec_2, grh_space_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.differentiable_entireTheta"
  module: "Lib.Weil.Fock.EntireTheta"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/EntireTheta.lean"
  lines: "36-41"
  statement_hash: "c0021478511e"
  proof_hash: "dada73f2e87f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ inducing each infinite place $`w`$, and equip $`E`$ with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`x`$ such that $`x^*J_{\mathbb A}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places, where $`J_{\mathbb A}`$ is obtained by applying the diagonal adelic embedding entrywise. Let $`f\in\mathcal S(V)`$, the adelic vacuum model for the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. Write $`f(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$ for its theta evaluation at $`a\in\mathbb A_E^n`$, where $`\theta^{\mathrm{raw}}_V`$ is the [raw theta functional](../definitions/grh_raw_theta.md) of $`V`$.

Set $`I=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. For $`y\in\mathbb C^I`$, let $`\lambda_\infty(y)\in\mathbb A_E^n`$ be its image under the [archimedean scaling map](../definitions/grh_real_vec_2.md): it has finite part zero and component $`(2\pi\mathrm{Im}\Phi_w(j))^{-1/2}y_{(w,i)}`$ at place $`w`$ and coordinate $`i`$, where $`j`$ is the distinguished element of $`\mathcal W_E`$. Put $`\varphi^\circ_\infty(y)=\exp(-\tfrac12\sum_{p\in I}|y_p|^2)`$, the Gaussian vacuum. The [real vacuum projection](../definitions/grh_proj_real.md) is

```math
P^\infty_V f=\int_{\mathbb C^I}\varphi^\circ_\infty(u)\,\varrho_V(\lambda_\infty(u))f\,d\mu(u),
```

where $`\mu`$ is Lebesgue measure on $`\mathbb C^I`$ divided by $`\pi^{|I|}`$. Assume that $`s(i)=1`$ for every $`i\in n`$ and that $`P^\infty_V f=f`$. Then the [Gaussian-normalized theta function](../definitions/grh_entire_theta.md)

```math
\theta^{\mathrm{ent}}_f:\mathbb C^I\to\mathbb C,\qquad \theta^{\mathrm{ent}}_f(y)=\frac{f(\lambda_\infty(y))}{\varphi^\circ_\infty(y)},
```

is complex Fréchet differentiable at every point.

## Proof

The two hypotheses allow us to apply the [Gaussian integral formula for the entire theta function](grh_entire_theta_eq_integral.md) at every $`y\in\mathbb C^I`$. With the measure $`\mu`$ from the statement, it gives

```math
\theta^{\mathrm{ent}}_f(y)=\int_{\mathbb C^I}K(y,u)\,d\mu(u),\qquad K(y,u)=\exp\!\left(\sum_{p\in I}y_p\overline{u_p}\right)\varphi^\circ_\infty(u)f(\lambda_\infty(u)).
```

For each $`u`$, the map $`L_u(y)=\sum_{p\in I}y_p\overline{u_p}`$ is continuous and complex linear. The chain rule for the complex exponential gives the Fréchet derivative of $`K(\cdot,u)`$ at $`y`$ as $`h\mapsto K(y,u)L_u(h)`$. For each $`y`$, the map $`u\mapsto K(y,u)`$ is continuous. The exponential factor and the Gaussian are continuous, and continuity of the evaluation factor follows from the continuity of $`\lambda_\infty`$ and of the evaluation $`a\mapsto f(a)`$ on $`\mathbb A_E^n`$ with $`f`$ fixed. Hence every section $`K(y,\cdot)`$ is almost everywhere strongly measurable for $`\mu`$.

Fix $`z\in\mathbb C^I`$ and use the supremum norm $`\|\cdot\|_\infty`$, which is zero on the zero-dimensional space when $`I`$ is empty. Set $`R=\|z\|_\infty+1`$, $`C=|I|R`$, and $`M=\|\theta_V\|\,\|f\|`$, where $`\theta_V`$ is the bounded [theta functional](../definitions/grh_space_theta.md) of $`V`$. On the open neighborhood $`\|y\|_\infty< R`$ of $`z`$, the triangle inequality gives, for every $`u`$,

```math
\mathrm{Re}L_u(y)\le |L_u(y)|\le \sum_{p\in I}|y_p|\,|u_p|\le C\|u\|_\infty.
```

Using $`|\exp a|=\exp(\mathrm{Re}a)`$ and the [uniform evaluation bound by the norm of the theta functional](grh_space_norm_apply_le.md), we obtain

```math
|K(y,u)|\le M\exp(C\|u\|_\infty)|\varphi^\circ_\infty(u)|.
```

The right-hand side is integrable for $`\mu`$ by the integrability of the Gaussian vacuum with an exponential weight with parameter $`C`$, followed by multiplication by the constant $`M`$. Thus the sections are measurable, the parameter dependence is complex differentiable, and a single integrable function dominates the kernel for every parameter in a neighborhood of $`z`$. Since $`\mathbb C^I`$ is finite-dimensional, complex differentiability under a locally dominated integral gives complex differentiability of the integral for all parameters sufficiently near $`z`$, and in particular at $`z`$. The integral identity transfers this conclusion to $`\theta^{\mathrm{ent}}_f`$. Since $`z`$ was arbitrary, $`\theta^{\mathrm{ent}}_f`$ is entire.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/EntireTheta.lean#L36-L41)

```lean
/-- For V with all signs positive and f a real vacuum, that is, fixed by inserting the Gaussian
as real datum, the theta function Θ_f(y) = f(y)·exp(|y|²/2) on real vectors is entire. -/
@[fun_prop] lemma Space.differentiable_entireTheta (hs : s = 1) (h : V.projReal f = f) :
  Differentiable ℂ (entireTheta f) := funext (entireTheta_eq_integral hs h) ▸ fun _ ↦
  (eventually_differentiableAt_integral ((integrable_exp_mul_realVac _).mul_const _)
  (by fun_prop [realVac]) ((tendsto_norm.eventually_lt_const (lt_add_one _)).mono (⟨by fun_prop, by
    grw [norm_mul, norm_exp_le_exp_norm, norm_sum_le, Finset.sum_mul]
    simp [mul_assoc]; grw [norm_apply_le, norm_le_pi_norm ·, ·, norm_le_pi_norm ·]⟩))).self_of_nhds
```
