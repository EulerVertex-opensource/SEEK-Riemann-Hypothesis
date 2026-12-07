---
type: definition
title: "Gaussian vacuum vector in the Fock space"
status: draft
depends_on: [grh_fock_space, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "vacVector"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "29-29"
  statement_hash: "98467bcacc35"
  proof_hash: "7ef22cc16d20"
uses_definitions: []
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ assign a sign to each coordinate. On $`W=\mathbb C^\iota`$, let $`\mu_\iota=\pi^{-\#\iota}\mathrm{vol}`$, where $`\mathrm{vol}`$ is Lebesgue measure. Write $`\varepsilon_i`$ for the sign viewed as a complex number, and set

```math
\varphi^\circ_\infty(x)=\exp\!\left(-\frac12\sum_{i\in\iota}|x_i|^2\right),\qquad
\beta_\varepsilon(u,v)=\exp\!\left(\frac12\sum_{i\in\iota}\varepsilon_i(\overline{v_i}u_i-\overline{u_i}v_i)\right).
```

Here $`\varphi^\circ_\infty`$ is the Gaussian vacuum. The [Fock space](grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of functions $`f\colon W\to\mathbb C`$ that are integrable with respect to $`\mu_\iota`$ and satisfy the pointwise reproducing identity

```math
\forall x\in W,\qquad \int_W f(y)\,\beta_\varepsilon(y,x)\,\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)=f(x).
```

We write $`\varphi^\circ_\varepsilon`$ for the element of $`\mathcal F_\varepsilon`$ with underlying function $`\varphi^\circ_\infty`$. It lies in $`\mathcal F_\varepsilon`$ because $`\varphi^\circ_\infty`$ is a [vacuum](grh_heisenberg_is_vacuum.md) for $`\beta_\varepsilon`$ and $`\mu_\iota`$: its integrability is part of the vacuum property, and the reproducing identity is the vacuum identity with the first argument set to $`0`$, using $`\varphi^\circ_\infty(0)=1`$ and $`\beta_\varepsilon(y,0)=1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/FockTensor.lean#L29-L29)

```lean
/-- The Gaussian exp(−|x|²/2) regarded as an element of the space 𝓕. -/
abbrev vacVector : fockSpace ε := vacElem
```
