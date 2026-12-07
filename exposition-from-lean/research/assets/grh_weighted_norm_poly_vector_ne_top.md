---
type: lemma
title: "Polynomial Fock vectors have finite weighted norms"
status: draft
source:
  kind: note
depends_on: [grh_weighted_norm_eq]
uses_definitions: [grh_weighted_norm, grh_poly_vector]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weightedNorm_polyVector_ne_top"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "49-53"
  statement_hash: "706387dcc423"
  proof_hash: "d93618534cdc"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be a sign assignment. On $`\mathbb C^\iota`$, let $`\|y\|_\infty`$ be the supremum norm, with value $`0`$ when $`\iota`$ is empty, and let $`\mu`$ be Lebesgue measure divided by $`\pi^{|\iota|}`$. For $`N\in\mathbb N`$ and any complex polynomial $`P`$ in the variables indexed by $`\iota`$, the [polynomial Fock vector](../definitions/grh_poly_vector.md) $`v_P`$ is given by

```math
v_P(y)=P(\zeta_\varepsilon(y))\exp\!\left(-\frac12\sum_{i\in\iota}|y_i|^2\right),
```

where $`\zeta_\varepsilon(y)_i=\overline{y_i}`$ if $`\varepsilon_i=1`$ and $`\zeta_\varepsilon(y)_i=y_i`$ if $`\varepsilon_i=-1`$. Its [weighted norm](../definitions/grh_weighted_norm.md) is finite:

```math
\|v_P\|_{(N)}=\int_{\mathbb C^\iota}(1+\|y\|_\infty)^N|v_P(y)|\,d\mu(y)<\infty,
```

where the integral is the nonnegative Lebesgue integral with values in $`[0,\infty]`$.

## Proof

For some constants $`C>0`$ and $`a>0`$ depending on $`P`$, we have $`|P(z)|\le C e^{a\|z\|_\infty}`$ for all $`z\in\mathbb C^\iota`$. Also, $`\|\zeta_\varepsilon(y)\|_\infty=\|y\|_\infty`$, while $`(1+r)^N\le e^{Nr}`$. Hence the integrand is bounded by $`Ce^{(N+a)\|y\|_\infty}\exp(-\tfrac12\sum_i|y_i|^2)`$, which is integrable because an exponential of the norm times a Gaussian is integrable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L49-L53)

```lean
lemma weightedNorm_polyVector_ne_top P : weightedNorm N (polyVector ε P) ≠ ⊤ :=
  (exists_norm_eval_le_exp P).elim fun k ⟨C, h⟩ ↦
  (((integrable_exp_mul_realVac (N + k)).const_mul |C|).lintegral_lt_top.trans_le' (by
    simp [weightedNorm_eq]; gcongr 2; grw [h, add_comm, add_one_le_exp,
      mul_left_comm]; simp [add_mul])).ne
```
