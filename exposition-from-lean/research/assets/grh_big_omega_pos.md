---
type: lemma
title: "Positivity of the period factor Ω"
status: draft
source:
  kind: note
depends_on: [grh_root_discr_pos]
uses_definitions: [grh_big_omega, grh_parameters_2, grh_chowla_selberg_const, grh_tower_deg]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.bigOmega_pos"
  module: "New.Curve.ConjugateGenerator"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugateGenerator.lean"
  lines: "15-15"
  statement_hash: "8a79b894cec1"
  proof_hash: "699b47d7da46"
---

## Statement

For every [parameter record](../definitions/grh_parameters_2.md) $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and for every $`s\in\mathbb N`$, the [real number](../definitions/grh_big_omega.md)
```math
\Omega_{\mathrm{arch}}(P,s)=\exp(C_{\mathrm{CS}}(d))\frac{2\pi}{\mathrm{rd}(E(P,s))}
```
is strictly positive. Here $`C_{\mathrm{CS}}(d)`$ is the real [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md) of $`d`$, $`\mathrm{rd}`$ denotes the root discriminant, and $`E(P,s)`$ is the cyclotomic field obtained by adjoining a primitive $`N_1`$-st root of unity to $`\mathbb Q(i\sqrt d)`$. Its order parameter is $`N_1=N_0\cdot 3^{\lfloor\log_3s\rfloor+5}2^s`$, the product of $`N_0`$ and the [tower degree](../definitions/grh_tower_deg.md).

## Proof

Fix $`P`$ and $`s`$ as in the statement. By construction $`E(P,s)`$ is a number field, so the root discriminant is strictly positive: $`\mathrm{rd}(E(P,s))>0`$. Since $`2>0`$ and $`\pi>0`$, the numerator $`2\pi`$ is positive. Dividing by the positive root discriminant gives a positive quotient. The real exponential is strictly positive at every real input, so $`\exp(C_{\mathrm{CS}}(d))>0`$. The defining expression for $`\Omega_{\mathrm{arch}}(P,s)`$ is therefore a product of two strictly positive real numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugateGenerator.lean#L15-L15)

```lean
/-- The real number Ω = `Parameters.bigOmega` attached to the parameters P and the exponent s is
positive. -/
lemma bigOmega_pos {P s} : 0 < bigOmega P s := by simp [bigOmega, rootDiscr_pos, pi_pos, exp_pos]
```
