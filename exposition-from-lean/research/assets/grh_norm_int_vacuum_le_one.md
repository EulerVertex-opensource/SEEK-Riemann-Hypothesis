---
type: lemma
title: "The scaled vacuum has p-adic norm at most one on finite adelic vectors"
status: draft
source:
  kind: note
depends_on: [grh_int_vacuum_fin_vec_eq_prod, grh_exists_is_jet_conjugate_generator]
uses_definitions: [grh_int_vacuum, grh_fin_vec_2, grh_vacuum_scale, grh_parameters_2, grh_parameters_e, grh_space_2, grh_space_is_std, grh_vac_elem, grh_raw_theta, grh_std_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.norm_intVacuum_le_one"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "84-86"
  statement_hash: "e63ec7282b59"
  proof_hash: "d000e85ca633"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), so $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Let $`s\in\mathbb N`$ and write $`E=E(P,s)`$ for the [cyclotomic extension](../definitions/grh_parameters_e.md), with its prescribed CM type and Weil data. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`\varepsilon`$. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that $`\varepsilon(i)=1`$ for every $`i\in n`$ and the adelic point of $`V`$ is the identity matrix.

For every $`x:n\to\mathbb A_{E,f}`$, every prime $`p\in\mathbb N`$, and every unital ring homomorphism $`\iota_p:\mathbb C\to\mathbb C_p`$, one has

```math
\left|\iota_p\!\left(\theta^{\mathrm{vac}}_V(\lambda_f(x))\right)\right|_p\le 1.
```

Here $`\lambda_f(x)_i=(0,\alpha x_i)`$ is the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), where $`\alpha`$ is the finite idele in the prescribed Weil data. The [scaled vacuum](../definitions/grh_int_vacuum.md) is $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$, where $`\varphi^\circ_V`$ is the [vacuum vector](../definitions/grh_vac_elem.md) and $`c_{\mathrm{vac}}=c_{\mathrm{vac}}(P,s)`$ is the [vacuum scaling factor](../definitions/grh_vacuum_scale.md). Evaluation of a model vector $`f`$ at an adelic vector $`y`$ means $`\theta^{\mathrm{raw}}_V(\varrho_V(y)f)`$, with $`\theta^{\mathrm{raw}}_V`$ the [raw theta functional](../definitions/grh_raw_theta.md) and $`\varrho_V(y)`$ the Heisenberg operator.

## Proof

Let $`U=I_{\{*\}}`$ be the [standard space](../definitions/grh_std_space_2.md) indexed by the singleton $`\{*\}`$, with sign $`1`$ and adelic point the identity. These two identities show that $`U`$ is standard.

In the [existence theorem for jet-conjugate generators](grh_exists_is_jet_conjugate_generator.md), take the chosen outer witness $`C`$, then the chosen witness $`B`$ at $`s`$, and specialize the resulting assertion to $`U`$. The first part of that assertion gives an existentially quantified scalar $`c`$ whose properties include the bound

```math
\left|\iota_p\!\left(c\,\varphi^\circ_U(\lambda_f(y))\right)\right|_p\le 1
```

for every prime $`p`$, every choice of $`\iota_p`$, and every $`y:\{*\}\to\mathbb A_{E,f}`$. The definition of $`c_{\mathrm{vac}}`$ chooses $`c`$ from this very existential, so the bound holds for $`c=c_{\mathrm{vac}}`$.

For each $`i\in n`$, let $`y_i:\{*\}\to\mathbb A_{E,f}`$ take the value $`x_i`$. Since $`V`$ is standard, [the coordinate factorization of the scaled vacuum on a standard adelic space](grh_int_vacuum_fin_vec_eq_prod.md) gives

```math
\theta^{\mathrm{vac}}_V(\lambda_f(x))
=\prod_{i\in n}\left(c_{\mathrm{vac}}\,\varphi^\circ_U(\lambda_f(y_i))\right).
```

The ring homomorphism preserves the finite product, and the $`p`$-adic norm is multiplicative. Thus the norm in the conclusion is the product of the norms of the images of these factors. Each norm is nonnegative and at most one by the bound for $`U`$ applied to $`y_i`$. Their product is therefore at most one. If $`n`$ is empty, the product is $`1`$ and the inequality is an equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L84-L86)

```lean
/-- For a standard space V of rank |n|, a finite adelic vector x and any ι: ℂ → ℂ_p, the number
ι(κ₀^{|n|}·vac(x)), x read in V_𝔸 by `finVec`, has absolute value at most 1. -/
lemma Parameters.norm_intVacuum_le_one {x p} [Fact p.Prime] [PadicPlace p] : ‖ιₚ
  (intVacuum V (finVec x))‖ ≤ 1 := by
    grw [intVacuum_finVec_eq_prod, map_prod, norm_prod, Finset.prod_le_one₀] <;> grind [vacuumScale]
```
