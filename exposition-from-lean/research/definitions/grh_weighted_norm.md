---
type: definition
title: "Weighted norm on the Fock space"
status: draft
depends_on: [grh_real_measure, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "23-23"
  statement_hash: "fc5dfa7c2f96"
  proof_hash: "9433eca263a5"
uses_definitions: []
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$ be a choice of signs. Write $`\mu_\iota=\pi^{-|\iota|}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure on $`\mathbb C^\iota`$. Let $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and, for $`u,w,z\in\mathbb C^\iota`$, set

```math
\beta_\varepsilon(u,w)=\exp\!\left(\frac{w^*J_\varepsilon u-u^*J_\varepsilon w}{2}\right),\qquad \varphi^\circ_\infty(z)=\exp\!\left(-\frac12\sum_{i\in\iota}|z_i|^2\right),
```

where $`*`$ denotes conjugate transpose. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the functions $`v\colon\mathbb C^\iota\to\mathbb C`$ integrable with respect to $`\mu_\iota`$ that satisfy, for every $`x\in\mathbb C^\iota`$,

```math
v(x)=\int_{\mathbb C^\iota} v(y)\,\beta_\varepsilon(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y).
```

For $`N\in\mathbb N`$ and $`v\in\mathcal F_\varepsilon`$, we write $`\|v\|_{(N)}`$ for the weighted norm

```math
\|v\|_{(N)}=\int_{\mathbb C^\iota}^{-}(1+\|y\|_\infty)^N\,|v(y)|\,d\mu_\iota(y)\in[0,\infty].
```

Here $`\|y\|_\infty`$ is the maximum of the coordinate moduli, with value $`0`$ when $`\iota`$ is empty. The norms in the integrand are viewed as extended nonnegative reals, and $`\int^-`$ denotes the nonnegative Lebesgue integral, which may take the value $`+\infty`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L23-L23)

```lean
/-- The weighted norm mom_N(v) = ∫ (1 + ‖y‖)^N |v(y)| dy in [0, ∞], with ‖y‖ the sup norm and dy
Lebesgue measure divided by π^|ι|. -/
noncomputable def weightedNorm := ∫⁻ y, (1 + ‖y‖ₑ) ^ N * ‖v y‖ₑ ∂realMeasure ι
```
