---
type: lemma
title: "Weighted norm bound for Heisenberg translations on Fock space"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weighted_norm, grh_real_heis_op, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_realHeisOp_le"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "34-37"
  statement_hash: "6b389188f1db"
  proof_hash: "8b98fe21ddfc"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon:\iota\to\mathbb Z^\times=\{-1,1\}`$ be a sign assignment. On $`W=\mathbb C^\iota`$, let $`\mu=\pi^{-|\iota|}\lambda`$, where $`\lambda`$ is Lebesgue measure, and use the supremum norm $`\|z\|_\infty=\max(\{0\}\cup\{|z_i|:i\in\iota\})`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and set $`\beta(a,b)=\exp((b^*J_\varepsilon a-a^*J_\varepsilon b)/2)`$ and $`e(z)=\exp(-\sum_{i\in\iota}|z_i|^2/2)`$. The [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu`$-integrable functions $`v:W\to\mathbb C`$ satisfying $`v(z)=\int_W v(x)\beta(x,z)e(z-x)\,d\mu(x)`$ for every $`z\in W`$.

For each $`N\in\mathbb N`$, each $`v\in\mathcal F_\varepsilon`$, and each $`y\in W`$, let $`\varrho_\varepsilon(y)`$ be the [Heisenberg translation operator](../definitions/grh_real_heis_op.md), $`(\varrho_\varepsilon(y)v)(z)=\beta(y,z)v(z-y)`$, and let $`\|w\|_{(N)}=\int_W(1+\|z\|_\infty)^N|w(z)|\,d\mu(z)`$ be the [weighted norm](../definitions/grh_weighted_norm.md), a nonnegative integral with values in $`[0,\infty]`$. Then

```math
\|\varrho_\varepsilon(y)v\|_{(N)}\le (1+\|y\|_\infty)^N \|v\|_{(N)}.
```

## Proof

Substituting $`z=x+y`$, which preserves the translation-invariant measure $`\mu`$, and using $`|\beta|=1`$ gives $`\|\varrho_\varepsilon(y)v\|_{(N)}=\int_W(1+\|x+y\|_\infty)^N|v(x)|\,d\mu(x)`$. The Peetre-type inequality $`1+\|x+y\|_\infty\le(1+\|x\|_\infty)(1+\|y\|_\infty)`$, which follows from the triangle inequality, then gives the bound.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L34-L37)

```lean
lemma weightedNorm_realHeisOp_le y : weightedNorm N (realHeisOp y v) ≤
  (1 + ‖y‖ₑ) ^ N * weightedNorm N v := by
  grw [weightedNorm, weightedNorm, ← lintegral_add_right_eq_self _ y, enorm_add_le]
  simp; gcongr; ring; simp
```
