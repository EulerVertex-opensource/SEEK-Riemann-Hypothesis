---
type: lemma
title: "Pointwise evaluation is bounded by the model norm"
status: draft
source:
  kind: note
depends_on: [grh_integrable_mul_kernel]
uses_definitions: [grh_heisenberg_2, grh_heisenberg_is_vacuum, grh_is_vacuum_model]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Heisenberg.IsVacuum.norm_apply_le"
  module: "Lib.Weil.Construction.Model"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Model.lean"
  lines: "70-71"
---

## Statement

Let $`W`$ be a second-countable topological abelian group, written additively, with its Borel $`\sigma`$-algebra. Let $`H`$ be a [Heisenberg structure](../definitions/grh_heisenberg_2.md) on $`W`$, let $`\mu`$ be a measure on $`W`$, and let $`e\colon W\to\mathbb C`$ be a [vacuum](../definitions/grh_heisenberg_is_vacuum.md) for $`(H,\mu)`$. Let $`\mathcal S(H)`$ be the [vacuum model](../definitions/grh_is_vacuum_model.md), with norm $`\|v\|=\int_W|v(y)|\,d\mu(y)`$. Then for every $`v\in\mathcal S(H)`$ and every $`x\in W`$,

```math
|v(x)|\le\|v\|.
```

## Proof

Fix $`x\in W`$ and $`v\in\mathcal S(H)`$. By the reproducing identity, $`v(x)=\int_W v(y)\beta(y,x)e(x-y)\,d\mu(y)`$, and the integrand is integrable by [integrability of the reproducing integrand](grh_integrable_mul_kernel.md). We verify $`|e(z)|\le 1`$ for every $`z\in W`$ directly from the vacuum axioms. In the twisted convolution identity $`\int_W e(t)\,\beta(t,y)\,\beta(t+y,w)\,e(w-(t+y))\,d\mu(t)=e(y)e(w)`$, setting $`y=w=0`$ and using $`\beta(t,0)=1`$ (by multiplicativity of $`\beta`$), $`e(-t)=e(t)`$, $`\overline{e(t)}=e(t)`$, and $`e(0)=1`$ yields $`\int_W |e(t)|^2\,d\mu(t)=\int_W e(t)^2\,d\mu(t)=1`$. Since the integral is nonzero, $`t\mapsto |e(t)|^2`$ is $`\mu`$-integrable under the Bochner-integral convention. Now setting $`y=w=z`$ gives $`e(z)^2=\int_W e(t)\,\beta(t,z)\,\beta(t+z,z)\,e(-t)\,d\mu(t)`$, whose integrand has modulus $`|e(t)|^2`$ because $`|\beta|=1`$ and $`e(-t)=e(t)`$. By the integral triangle inequality, $`|e(z)|^2=|e(z)^2|\le\int_W |e(t)|^2\,d\mu(t)=1`$, so $`|e(z)|\le 1`$. Since $`|\beta|=1`$ and $`|e|\le 1`$, the reproducing integrand is bounded in modulus by $`|v(y)|`$, so

```math
|v(x)|\le\int_W|v(y)|\,|e(x-y)|\,d\mu(y)\le\int_W|v(y)|\,d\mu(y)=\|v\|.
```

## Formalization

```lean
@[local simp] lemma norm_apply_le : ‖v x‖ ≤ ‖v‖
```
