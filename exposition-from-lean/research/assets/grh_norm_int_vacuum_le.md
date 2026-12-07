---
type: lemma
title: "Archimedean bound for Galois conjugates of the scaled vacuum"
status: draft
source:
  kind: note
depends_on: [grh_int_vacuum_fin_vec_eq_prod, grh_exists_is_jet_conjugate_generator]
uses_definitions: [grh_int_vacuum, grh_fin_vec_2, grh_vacuum_scale, grh_parameters_2, grh_parameters_e, grh_space_is_std, grh_vac_elem, grh_parameters_alpha, grh_std_space_2, grh_raw_theta, grh_space_u3f1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_intVacuum_le"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "77-80"
  statement_hash: "627b8019f397"
  proof_hash: "b079324a247e"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Write $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$. Let $`s\in\mathbb N`$, write $`N_1=N_1(P,s)`$ and $`E=E(P,s)`$ for the associated [cyclotomic extension](../definitions/grh_parameters_e.md) of $`K`$, and let $`n`$ be a finite index set. Given $`\varepsilon:n\to\mathbb Z^\times`$, let $`V`$ be a space over $`E`$ indexed by $`n`$ with signs $`\varepsilon`$. Assume that $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that every sign is $`1`$ and the distinguished adelic point of $`V`$ is the identity matrix.

Let $`C`$ be the real value of the constant chosen for $`P`$ by the [existence theorem for jet-conjugate generators](grh_exists_is_jet_conjugate_generator.md), and let $`c_{\mathrm{vac}}=c_{\mathrm{vac}}(P,s)`$ be the [vacuum scaling factor](../definitions/grh_vacuum_scale.md), the complex scaling witness chosen from the same theorem at $`s`$ for the standard space indexed by a singleton. The [scaled vacuum](../definitions/grh_int_vacuum.md) is $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$, where $`\varphi^\circ_V`$ is the [vacuum vector](../definitions/grh_vac_elem.md). For a model vector $`f`$ on a space $`W`$ and an adelic vector $`a`$ on $`W`$, write $`T_W(f;a)=\theta_W^{\mathrm{raw}}(\varrho_W(a)f)`$ for the [raw theta functional](../definitions/grh_raw_theta.md) applied to the [Heisenberg translate](../definitions/grh_space_u3f1.md) of $`f`$ by $`a`$. For every $`x:n\to\mathbb A_{E,f}`$ and every field automorphism $`\sigma`$ of $`\mathbb C`$ fixing $`K`$ pointwise,

```math
\left|\sigma\!\left(T_V(\theta^{\mathrm{vac}}_V;\lambda_f(x))\right)\right|
\le \left(\exp\!\left(C N_1^2\right)\right)^{|n|}.
```

Here $`\lambda_f(x)_i=(0,\alpha x_i)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), where $`\alpha=\alpha(P,s)`$ is the [finite idele](../definitions/grh_parameters_alpha.md) in the associated Weil data and $`0`$ denotes the zero archimedean component. The exponential is real and $`N_1`$ is viewed as a real number in its argument.

## Proof

Put $`M=\exp(CN_1^2)`$ and let $`U=I_{\{*\}}`$ be the [standard space](../definitions/grh_std_space_2.md) over $`E`$ indexed by the singleton $`\{*\}`$. In the existence theorem for jet-conjugate generators, first take the chosen outer constant for $`P`$, then the chosen witness at $`s`$, and then specialize the resulting assertion to $`U`$, which is standard. The first conjunct gives a scaling witness whose specification includes a complex absolute-value bound for every automorphism fixing $`K`$ and every finite adelic vector on $`U`$. By the definition of $`c_{\mathrm{vac}}`$, the witness chosen from this conjunct is precisely $`c_{\mathrm{vac}}`$. Thus for every $`y:\{*\}\to\mathbb A_{E,f}`$,

```math
\left|\sigma\!\left(c_{\mathrm{vac}}T_U(\varphi^\circ_U;\lambda_f(y))\right)\right|
\le M^{|\{*\}|}=M.
```

For each $`i\in n`$, let $`y_i`$ be the singleton vector given by $`y_i(*)=x_i`$ and put $`z_i=c_{\mathrm{vac}}T_U(\varphi^\circ_U;\lambda_f(y_i))`$. The [coordinate factorization of the scaled vacuum on a standard adelic space](grh_int_vacuum_fin_vec_eq_prod.md) applies because $`V`$ is standard and gives $`T_V(\theta^{\mathrm{vac}}_V;\lambda_f(x))=\prod_{i\in n} z_i`$. The automorphism preserves finite products, and the complex absolute value is multiplicative. Each factor $`|\sigma(z_i)|`$ is nonnegative and at most $`M`$, and $`M>0`$ by positivity of the real exponential. Multiplying the factorwise inequalities therefore gives

```math
\left|\sigma\!\left(T_V(\theta^{\mathrm{vac}}_V;\lambda_f(x))\right)\right|
=\prod_{i\in n}|\sigma(z_i)|
\le \prod_{i\in n}M
=M^{|n|}.
```

When $`n`$ is empty, both products are $`1`$ and the inequality is an equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L77-L80)

```lean
/-- For a standard space V of rank |n|, a finite adelic vector x and σ ∈ Aut(ℂ/K):
|σ(κ₀^{|n|}·vac(x))| (x read in V_𝔸 by `finVec`) ≤ exp(C·N₁²)^{|n|}, with C the constant chosen from
`Parameters.exists_isJetConjugate_generator`. -/
lemma Parameters.norm_intVacuum_le {x} (σ : Gal(ℂ/K P)) : ‖σ (intVacuum V (finVec x))‖ ≤ .exp
    (P.exists_isJetConjugate_generator.choose * P.N₁ s ^ 2) ^ card
  n := by grw [intVacuum_finVec_eq_prod, map_prod, norm_prod, vacuumScale,
  ((P.exists_isJetConjugate_generator.choose_spec s).choose_spec _).1.choose_spec.2.2]; simp
```
