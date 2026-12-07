---
type: lemma
title: "Weighted norm bound for a Fock-space functional"
status: draft
source:
  kind: note
depends_on: [grh_map_eq_integral, grh_weighted_norm_eq]
uses_definitions: [grh_real_heis_op, grh_vac_vector, grh_weighted_norm, grh_fock_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "norm_le_weightedNorm"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "44-47"
  statement_hash: "89e1ab49641f"
  proof_hash: "5d51d987bc79"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{-1,1\}`$. On $`W=\mathbb C^\iota`$, use the sup norm $`\|z\|_\infty`$, with value zero for the empty index set, and let $`\mu_\iota`$ be Lebesgue measure divided by $`\pi^{|\iota|}`$. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon_i)`$ and set

```math
\beta(x,y)=\exp\!\left(\frac{y^*J_\varepsilon x-x^*J_\varepsilon y}{2}\right),
\qquad \varphi^\circ_\infty(x)=\exp\!\left(-\frac12\sum_{i\in\iota}|x_i|^2\right).
```

The [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$ consists of the $`\mu_\iota`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying $`v(x)=\int_W v(y)\beta(y,x)\varphi^\circ_\infty(x-y)\,d\mu_\iota(y)`$ for every $`x\in W`$, equipped with the $`L^1(\mu_\iota)`$ norm. Let $`\varrho_\varepsilon(z)v(x)=\beta(z,x)v(x-z)`$ be the [Heisenberg translation operators](../definitions/grh_real_heis_op.md) and let $`\varphi^\circ_\varepsilon\in\mathcal F_\varepsilon`$ be the [vacuum vector](../definitions/grh_vac_vector.md), the function $`\varphi^\circ_\infty`$ regarded as an element of $`\mathcal F_\varepsilon`$.

For $`N\in\mathbb N`$ and $`v\in\mathcal F_\varepsilon`$, let

```math
\|v\|_{(N)}=\int_W (1+\|z\|_\infty)^N|v(z)|\,d\mu_\iota(z)\in[0,\infty]
```

be the [weighted norm](../definitions/grh_weighted_norm.md). For any $`N\in\mathbb N`$, $`v\in\mathcal F_\varepsilon`$, $`S\in\mathbb R`$, and continuous complex-linear functional $`\ell\colon\mathcal F_\varepsilon\to\mathbb C`$, suppose that

```math
\frac{|\ell(\varrho_\varepsilon(z)\varphi^\circ_\varepsilon)|}{(1+\|z\|_\infty)^N}\le S\qquad\text{for every }z\in W.
```

Then, in $`[0,\infty]`$,

```math
|\ell(v)|\le \max(S,0)\,\|v\|_{(N)},
```

where $`\max(S,0)`$ is viewed in $`[0,\infty]`$, and $`0\cdot\infty=0`$.

## Proof

The hypothesis at $`z=0`$ gives $`S\ge0`$. By the reproducing identity, $`\ell(v)=\int_Wv(z)\,\ell(\varrho_\varepsilon(z)\varphi^\circ_\varepsilon)\,d\mu_\iota(z)`$, a Bochner integral of an integrable function since the orbit of the vacuum is continuous and each $`\varrho_\varepsilon(z)`$ is an isometry. Bounding the modulus of the integral by the integral of the modulus and using $`|\ell(\varrho_\varepsilon(z)\varphi^\circ_\varepsilon)|\le S(1+\|z\|_\infty)^N`$ gives $`|\ell(v)|\le S\|v\|_{(N)}`$ in $`[0,\infty]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L44-L47)

```lean
lemma norm_le_weightedNorm {S} {ℓ : _ →L[ℂ] ℂ} (h : ∀ z, ‖ℓ (realHeisOp z vacVector)‖ / (1 + ‖z‖) ^
  N ≤ S) : ‖ℓ v‖ₑ ≤ .ofReal S * weightedNorm N v := by
  grw [map_eq_integral, enorm_integral_le_lintegral_enorm]
  simp_all [field, weightedNorm_eq]; grw [h]; simp (disch := bound) [ofReal_mul', mul_comm]
```
