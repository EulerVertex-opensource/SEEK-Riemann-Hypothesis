---
type: definition
title: "Rank-one vacuum scaling factor"
status: draft
depends_on: [grh_std_space_2, grh_vac_elem, grh_fin_vec_2, grh_raw_theta]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.vacuumScale"
  module: "New.Curve.IntegralVacuum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/IntegralVacuum.lean"
  lines: "43-44"
  statement_hash: "19d058817151"
  proof_hash: "e871d831f892"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, including $`s=0`$, we write $`c_{\mathrm{vac}}=c_{\mathrm{vac}}(P,s)`$ for the vacuum scaling factor, a complex number.

Use the existential witnesses from [the existence theorem for jet-conjugate generators](../assets/grh_exists_is_jet_conjugate_generator.md) in order. First take its chosen witness $`C`$ for $`P`$. Evaluate the accompanying specification at $`s`$ and take its chosen witness $`B`$. Then specialize the specification for $`B`$ to $`V=I_{\{\ast\}}`$, the [standard space](grh_std_space_2.md) over the [cyclotomic field](grh_parameters_e.md) $`E=E(P,s)`$, indexed by the one-point set $`\{\ast\}`$, with sign $`+1`$, Gram matrix $`[1]`$, and adelic point $`[1]`$. Take the first conjunct of this specialized assertion, the existential assertion for the vacuum scalar $`c`$. Define $`c_{\mathrm{vac}}(P,s)`$ to be the chosen witness of that existential assertion.

Explicitly, that conjunct asserts the existence of $`c\in\mathbb C`$ with $`c\ne 0`$ satisfying both bounds below. Write $`K=\mathbb Q(i\sqrt d)`$, $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, and $`u_x=\varphi^\circ_V(\lambda_f(x))`$ for $`x\colon\{\ast\}\to\mathbb A_{E,f}`$, where $`\varphi^\circ_V`$ is the [vacuum vector](grh_vac_elem.md) of $`V`$. The [finite-place vector embedding](grh_fin_vec_2.md) $`\lambda_f`$ sends $`x`$ to the adelic vector with zero archimedean component and finite component $`\alpha x`$, where $`\alpha`$ is the finite idele from the Weil data for $`E`$. The value $`u_x`$ uses the model's function evaluation, given by applying the [raw theta functional](grh_raw_theta.md) $`\theta^{\mathrm{raw}}_V`$ to the Heisenberg translate of $`\varphi^\circ_V`$ by $`\lambda_f(x)`$.

For every prime $`p\in\mathbb N`$, every $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$ supplied as a ring homomorphism, and every $`x\colon\{\ast\}\to\mathbb A_{E,f}`$,
```math
\|\iota_p(cu_x)\|\le 1.
```
For every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ and every $`x\colon\{\ast\}\to\mathbb A_{E,f}`$,
```math
|\sigma(cu_x)|\le \exp\!\bigl(C\,N_1(s)^2\bigr),
```
where $`C`$ is viewed as a real number and so is the [cyclotomic order](grh_parameters_n1.md) $`N_1(s)`$ in the exponent. The theorem's outer power is $`|\{\ast\}|=1`$. The definition uses the witness selected by this sequence of choices.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/IntegralVacuum.lean#L43-L44)

```lean
/-- The scaling factor κ₀ of the vacuum: the number c chosen from
`Parameters.exists_isJetConjugate_generator` for s and the standard space of rank one. -/
noncomputable def Parameters.vacuumScale P s :=
  (((exists_isJetConjugate_generator P).choose_spec s).choose_spec (stdSpace _ Unit)).1.choose
```
