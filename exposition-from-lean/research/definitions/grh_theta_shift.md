---
type: definition
title: "Twisted translation by a vector"
status: draft
depends_on: [lib_theta_translation_operators, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealComplexForm.thetaShift"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "86-87"
  statement_hash: "abf5e2094484"
  proof_hash: "6a84da51b76a"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), and let $`B`$ be a continuous real-linear map from $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$. Write $`B(u,z)=B(u)(z)`$. For each $`a\in V`$, we write $`\mathrm{sh}^B_a`$ for the twisted translation by $`a`$: the complex-linear endomorphism of the vector space of all functions $`V\to\mathbb C`$, with pointwise vector space operations, given by

```math
\bigl(\mathrm{sh}^B_a f\bigr)(z)
=\exp\!\left(-B(a,z)-\frac{B(a,a)}{2}\right)f(z+a)
\qquad (f\colon V\to\mathbb C,\ z\in V).
```

Here $`\exp`$ is the complex exponential. The map composes $`f`$ with the translation $`z\mapsto z+a`$ and multiplies the result pointwise by the displayed exponential factor.

## Relation to the standard definition

When $`B(a,z)=\pi H(z,a)`$ for a Hermitian form $`H`$ complex linear in the first variable, $`\mathrm{sh}^B_a`$ is the operator $`U_a`$ of [Translation operators on functions attached to a Hermitian form](../library/birkenhake_complex_abelian_varieties/definitions/lib_theta_translation_operators.md):
```math
(\mathrm{sh}^B_af)(z)=\exp\Bigl(-\pi H(z,a)-\frac{\pi}{2}H(a,a)\Bigr)f(z+a)=(U_af)(z).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L86-L87)

```lean
/-- Twisted translation by a: the complex-linear map sending a function f on V to z ↦ exp(−B(a,
z) − B(a, a)/2)·f(z + a). -/
@[simps! -isSimp apply] def RealComplexForm.thetaShift a := (fun z ↦
  (-(B a z + B a a / 2)).exp) • funLeft ℂ ℂ (· + a)
```
