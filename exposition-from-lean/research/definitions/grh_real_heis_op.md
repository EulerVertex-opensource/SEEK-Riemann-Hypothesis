---
type: definition
title: "Heisenberg translation operator on Fock space"
status: draft
depends_on: [grh_fock_space, lib_fock_space_heisenberg_weyl_operators]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realHeisOp"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "26-26"
  statement_hash: "ea57c9d31736"
  proof_hash: "247d05896ef2"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a choice of signs, and set $`W=\mathbb C^\iota`$. Regard each $`\varepsilon_j\in\{1,-1\}`$ as a complex scalar. The Heisenberg bicharacter is

```math
\beta_\varepsilon(u,v)=\exp\!\left(\frac12\sum_{j\in\iota}\varepsilon_j\bigl(\overline{v_j}u_j-\overline{u_j}v_j\bigr)\right),\qquad u,v\in W.
```

Put $`d\mu_\iota=\pi^{-|\iota|}\,d\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure on $`W`$, and let $`\varphi^\circ_\infty(w)=\exp(-\tfrac12\sum_{j\in\iota}|w_j|^2)`$ be the Gaussian vacuum. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable functions $`c\colon W\to\mathbb C`$ satisfying

```math
c(z)=\int_W c(y)\,\beta_\varepsilon(y,z)\,\varphi^\circ_\infty(z-y)\,d\mu_\iota(y)\qquad\text{for every }z\in W.
```

It has pointwise vector space operations and the norm $`\|c\|_1=\int_W|c(z)|\,d\mu_\iota(z)`$. For each $`x\in W`$, we write $`\varrho_\varepsilon(x)`$ for the operator at $`x`$ in the Heisenberg representation on this space. It is a continuous complex-linear map from $`\mathcal F_\varepsilon`$ to itself, preserving the $`L^1`$ norm, with pointwise action

```math
\bigl(\varrho_\varepsilon(x)c\bigr)(z)=\beta_\varepsilon(x,z)\,c(z-x)\qquad(c\in\mathcal F_\varepsilon,\ z\in W).
```

## Relation to the standard definition

The reproducing identity and the operators $`\varrho_\varepsilon(x)`$ are those of the Gaussian-weighted Fock model in [Fock space, its inner product, and the Heisenberg (Weyl) operators](../library/bargmann_hilbert_space_analytic/definitions/lib_fock_space_heisenberg_weyl_operators.md), in its variant where the coordinates $`j`$ with $`\varepsilon_j=1`$ are conjugated: for $`\varepsilon_j=-1`$ the $`j`$-th factor of $`\beta_\varepsilon`$ is the factor $`e^{(\bar x_jz_j-x_j\bar z_j)/2}`$ of the holomorphic model, and for $`\varepsilon_j=1`$ it is its complex conjugate. In this model $`\varrho_\varepsilon(x)`$ is the Weyl operator $`\mathcal W(x)`$. The space differs: $`\mathcal F_\varepsilon`$ consists of $`\mu_\iota`$-integrable solutions of the reproducing identity with the $`L^1`$ norm, instead of the square-integrable ones with the Hilbert space inner product.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L26-L26)

```lean
/-- For x in ℂ^ι, the bounded operator on 𝓕 sending c to z ↦ β(x,z)c(z−x). -/
abbrev realHeisOp (x : ι → ℂ) : fockSpace ε →L[ℂ] fockSpace ε := heisOp x
```
