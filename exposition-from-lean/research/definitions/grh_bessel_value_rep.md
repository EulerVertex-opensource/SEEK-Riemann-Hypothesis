---
type: definition
title: "Unitary operator realization of the Bessel value representation"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselValueRep"
  module: "Lib.DiscreteSeries.CuspKernel.BesselSchurBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean"
  lines: "28-29"
  statement_hash: "f0b7832d1472"
  proof_hash: "56d9d35b446e"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Let $`I`$ be a finite index set, possibly empty, write $`U(I)`$ for the group of unitary complex matrices with rows and columns indexed by $`I`$, and let $`\pi\colon U(1_\kappa)\to U(I)`$ be a monoid homomorphism. Here $`1_\kappa`$ is the identity matrix and $`U(1_\kappa)`$ consists of the matrices $`g\in\mathrm{GL}_\kappa(\mathbb C)`$ satisfying $`g^{\mathrm H}1_\kappa g=1_\kappa`$, where $`g^{\mathrm H}`$ is the conjugate transpose.

Let $`\mathbb C^I`$ carry the standard inner product, let $`A`$ be the algebra of continuous complex-linear endomorphisms of $`\mathbb C^I`$, with multiplication given by composition, and let $`\mathcal U(A)=\{a\in A: a^*a=aa^*=1\}`$ be its group of unitary elements for the adjoint. We write $`\widehat\pi`$ for the monoid homomorphism $`\widehat\pi\colon U(1_\kappa)\to\mathcal U(A)`$ such that, for each $`g\in U(1_\kappa)`$, the underlying operator of $`\widehat\pi(g)`$ is

```math
v\longmapsto\pi(g)\,v\qquad(v\in\mathbb C^I),
```

with $`\pi(g)`$ viewed as its underlying matrix. This operator is unitary because the map sending a matrix to its operator on $`\mathbb C^I`$ is a homomorphism of algebras with involution, and so sends unitary matrices to unitary operators. Thus $`\widehat\pi`$ is the composite of $`\pi`$ with this map on unitary elements. Its monoid homomorphism laws are $`\widehat\pi(1)=1`$ and $`\widehat\pi(gh)=\widehat\pi(g)\widehat\pi(h)`$, so the underlying operator at $`gh`$ applies $`\widehat\pi(h)`$ first and then $`\widehat\pi(g)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/BesselSchurBound.lean#L28-L29)

```lean
/-- The unitary matrix representation rep of U(κ), read as a homomorphism to the continuous
linear operators on the Euclidean space ℂ^I. -/
noncomputable def besselValueRep :=
  (Unitary.map (.ofClass (toEuclideanCLM (𝕜 := ℂ)))).toMonoidHom.comp rep
```
