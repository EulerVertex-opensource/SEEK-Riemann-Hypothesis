---
type: lemma
title: "Absolute Value of the Filling Parameter at an Infinite Place"
status: draft
source:
  kind: note
depends_on: [grh_coe_kappa]
uses_definitions: [grh_filling_kappa, grh_filling_g, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.abs_kappa_eq"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "372-373"
  statement_hash: "10fdc76fd8ab"
  proof_hash: "7a82c36e4609"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_v\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`v`$. Let $`\mathfrak s`$ be a shape and let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak s)`$. Let $`v`$ be any infinite place of $`E`$. Write $`\varpi\in\mathcal O_E`$ for the different generator of $`S`$ and $`g=g_0g_1\in\mathbb N`$ for the [product of its level primes](../definitions/grh_filling_g.md). Put $`\kappa_v=\mathrm{Re}\bigl(g\Phi_v(\varpi)/(2\pi i)\bigr)`$, where $`i`$ is the imaginary unit (the [real number](../definitions/grh_filling_kappa.md) $`\kappa_v`$ of $`S`$). With $`\varpi`$ viewed in $`E`$ and $`g`$ cast into $`\mathbb C`$ or $`\mathbb R`$ as appropriate, one has

```math
|\kappa_v|=\frac{g\,|\Phi_v(\varpi)|}{2\pi},
```

where the absolute value on the right is the complex modulus.

## Proof

By the [complex expression](grh_coe_kappa.md) for $`\kappa_v`$, the image of the real number $`\kappa_v`$ in $`\mathbb C`$ equals $`g\Phi_v(\varpi)/(2\pi i)`$. The complex modulus of a real number embedded in $`\mathbb C`$ is its real absolute value. Taking complex moduli and using multiplicativity and the quotient rule gives

```math
|\kappa_v|=\frac{|g|\,|\Phi_v(\varpi)|}{|2\pi i|}.
```

The cast of $`g\in\mathbb N`$ is a nonnegative real number, so its complex modulus is $`g`$. Also, $`\pi>0`$ and $`|i|=1`$, so $`|2\pi i|=|2\pi|\,|i|=2\pi`$. Substitution yields the stated identity.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L372-L373)

```lean
lemma abs_kappa_eq : |S.kappa v| = S.g * ‖Φ v S.ϖ‖ / (2 * π) :=
  by simpa [abs_of_pos pi_pos] using congr(‖$(S.coe_kappa v)‖)
```
