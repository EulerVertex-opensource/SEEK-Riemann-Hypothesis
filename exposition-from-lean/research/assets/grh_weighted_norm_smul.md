---
type: lemma
title: "Absolute homogeneity of the weighted Fock norm"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_norm, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_smul"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "28-29"
  statement_hash: "91aa9f12a498"
  proof_hash: "a6feb1033b26"
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon\colon I\to\mathbb Z^\times=\{\pm1\}`$ be a choice of signs. Write $`W=\mathbb C^I`$ and let $`\mu`$ be Lebesgue measure on $`W`$ scaled by $`\pi^{-|I|}`$. For $`x,y\in W`$, put

```math
\beta_\varepsilon(x,y)=\exp\!\left(\frac12\sum_{i\in I}\varepsilon_i\bigl(\overline{y_i}x_i-\overline{x_i}y_i\bigr)\right),\qquad e(x)=\exp\!\left(-\frac12\sum_{i\in I}|x_i|^2\right).
```

Let $`\mathcal F_\varepsilon`$, the [Fock space](../definitions/grh_fock_space.md), be the complex subspace of functions $`v\colon W\to\mathbb C`$ that are integrable with respect to $`\mu`$ and satisfy, for every $`x\in W`$,

```math
v(x)=\int_W v(y)\beta_\varepsilon(y,x)e(x-y)\,d\mu(y).
```

For $`N\in\mathbb N`$ and $`v\in\mathcal F_\varepsilon`$, the [weighted norm](../definitions/grh_weighted_norm.md) is

```math
\|v\|_{(N)}=\int_W (1+\|y\|_\infty)^N |v(y)|\,d\mu(y)\in[0,\infty],\qquad \|y\|_\infty=\max\bigl(\{0\}\cup\{|y_i|:i\in I\}\bigr),
```

where the integral is the nonnegative Lebesgue integral. For every $`N\in\mathbb N`$, every $`c\in\mathbb C`$, and every $`v\in\mathcal F_\varepsilon`$,

```math
\|c\cdot v\|_{(N)}=|c|\,\|v\|_{(N)}.
```

The product is in $`[0,\infty]`$, with $`0\cdot\infty=0`$.

## Proof

Scalar multiplication on $`\mathcal F_\varepsilon`$ is pointwise, so the integrand of $`\|c\cdot v\|_{(N)}`$ is $`|c|`$ times that of $`\|v\|_{(N)}`$, and a nonnegative constant can be taken out of a nonnegative integral (with $`0\cdot\infty=0`$ when $`c=0`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L28-L29)

```lean
lemma weightedNorm_smul :
  weightedNorm N (c • v') = ‖c‖ₑ * weightedNorm N v' := by simp [weightedNorm, mul_comm]
```
