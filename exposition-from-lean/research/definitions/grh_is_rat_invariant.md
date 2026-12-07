---
type: definition
title: "Invariance of a bounded functional under rational Heisenberg operators"
status: draft
depends_on: [grh_space_rat_vectors, grh_is_vacuum_heis_op, grh_weil_data, grh_space_2, grh_adelic_heis, grh_vacuum_measure, grh_vacuum_fn, grh_std_add_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsRatInvariant"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "194-194"
  statement_hash: "2fe031f37057"
  proof_hash: "77a40ddacccb"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place, and equip $`E`$ with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ be a finite index set and let $`s:I\to\mathbb Z^\times=\{-1,1\}`$. Set $`W=\mathbb A_E^I`$, and write $`\iota:E\to\mathbb A_E`$ for the diagonal embedding, also applied coordinatewise to vectors and matrices.

Let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,I,s)`$. Thus $`J`$ is an $`I\times I`$ matrix over $`E`$, $`x\in\mathrm{GL}_I(\mathbb A_E)`$, and $`x^*\iota(J)x=J_{s,\mathbb A}`$, where $`J_{s,\mathbb A}`$ is the diagonal adelic matrix equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at the finite places. Here $`*`$ denotes conjugate transpose. The [rational vectors](grh_space_rat_vectors.md) of $`V`$ form the additive subgroup

```math
R_V=\{x^{-1}\iota(y):y\in E^I\}\subseteq W.
```

Let $`M`$ be the reproducing model of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$. Its elements are actual complex-valued functions $`v`$ on $`W`$ that are integrable for the fixed [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$ and satisfy, for every $`z\in W`$,

```math
v(z)=\int_W v(y)\,\beta(y,z)\,\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y),
```

where $`\varphi^\circ_{\mathbb A}`$ is the [adelic vacuum function](grh_vacuum_fn.md) and $`\beta(a,b)=\psi_E(\iota(j/2)\,b^*J_{s,\mathbb A}a)`$ is the adelic Heisenberg bicharacter, with $`\psi_E`$ the [standard additive character](grh_std_add_char.md) and $`j`$ from the Weil datum. The norm on $`M`$ is the $`L^1(\mu_{\mathbb A})`$ norm.

For a continuous complex-linear functional $`\ell:M\to\mathbb C`$, we say that $`\ell`$ is invariant under the rational vectors of $`V`$ if

```math
\forall\gamma\in R_V,\quad \forall v\in M,\qquad \ell(\varrho(\gamma)v)=\ell(v),
```

where the [Heisenberg operator](grh_is_vacuum_heis_op.md) $`\varrho(\gamma)`$ acts by $`(\varrho(\gamma)v)(z)=\beta(\gamma,z)v(z-\gamma)`$ for every $`z\in W`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L194-L194)

```lean
/-- A bounded functional ℓ on 𝒮(V) is invariant under the rational Heisenberg operators:
ℓ(ϱ(γ)v) = ℓ(v) for all v and all γ in `Space.ratVectors`. -/
def IsRatInvariant := ∀ᵉ (γ ∈ V.ratVectors) (v), ℓ (heisOp γ v) = ℓ v
```
