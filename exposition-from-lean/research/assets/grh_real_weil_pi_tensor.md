---
type: lemma
title: "Block-diagonal equivariance of finite Fock tensors under the real Weil representation"
status: draft
source:
  kind: note
depends_on: [grh_real_multiplier_block_u]
uses_definitions: [grh_fock_space, grh_real_weil, grh_pi_tensor_2, grh_real_measure, grh_real_multiplier, grh_real_action, grh_real_heis]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "realWeil_piTensor"
  module: "Lib.Weil.Fock.FockTensor"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/FockTensor.lean"
  lines: "192-193"
---

## Statement

Let $`\iota`$ and $`T`$ be finite index sets, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a sign function, and put $`\widetilde\varepsilon(\tau,i)=\varepsilon(i)`$ on $`T\times\iota`$. Let $`U(J_\varepsilon)`$ be the indefinite unitary group, $`\mathcal F_\varepsilon`$ the [Fock space](../definitions/grh_fock_space.md), and $`\omega^\infty_\varepsilon`$ its [Weil representation](../definitions/grh_real_weil.md), and similarly for $`\widetilde\varepsilon`$. Write $`u\mapsto\bigoplus_{\tau\in T}u_\tau`$ for the block-diagonal homomorphism $`(T\to U(J_\varepsilon))\to U(J_{\widetilde\varepsilon})`$ and $`v\mapsto\bigotimes_\tau v_\tau`$ for the [multilinear product map](../definitions/grh_pi_tensor_2.md) $`\prod_{\tau\in T}\mathcal F_\varepsilon\to\mathcal F_{\widetilde\varepsilon}`$, $`\bigl(\bigotimes_\tau v_\tau\bigr)(x)=\prod_\tau v_\tau(x_\tau)`$. Then for every family $`u\colon T\to U(J_\varepsilon)`$ and every family $`v\colon T\to\mathcal F_\varepsilon`$, the following equality holds in $`\mathcal F_{\widetilde\varepsilon}`$:

```math
\omega^\infty_{\widetilde\varepsilon}\Bigl(\bigoplus_{\tau\in T}u_\tau\Bigr)\bigotimes_\tau v_\tau=\bigotimes_\tau\omega^\infty_\varepsilon(u_\tau)v_\tau.
```

## Proof

Write $`\beta_\eta`$ and $`e_\eta`$ for the bicharacter and the Gaussian of the Fock space with signs $`\eta`$, and $`\mu_\eta`$ for its [normalized measure](../definitions/grh_real_measure.md). Evaluation at a point is a bounded functional on the Fock space and commutes with the Bochner integral, so by the definition of the [Weil representation](../definitions/grh_real_weil.md), for $`g\in U(J_\eta)`$, $`c\in\mathcal F_\eta`$ and every point $`x`$,

```math
\bigl(\omega^\infty_\eta(g)c\bigr)(x)=\Delta_\infty(g)\int c(y)\,\beta_\eta(gy,x)\,e_\eta(x-gy)\,d\mu_\eta(y),
```

with $`\Delta_\infty`$ the [real multiplier](../definitions/grh_real_multiplier.md). Put $`G=\bigoplus_\tau u_\tau`$, so $`(Gy)_\tau=u_\tau y_\tau`$ for $`y\in\mathbb C^{T\times\iota}`$. Since $`J_{\widetilde\varepsilon}`$ is block diagonal with blocks $`J_\varepsilon`$, both the exponent of $`\beta_{\widetilde\varepsilon}(Gy,x)`$ and $`\|x-Gy\|^2`$ split as sums over $`\tau`$, so

```math
\Bigl(\bigotimes_\tau v_\tau\Bigr)(y)\,\beta_{\widetilde\varepsilon}(Gy,x)\,e_{\widetilde\varepsilon}(x-Gy)=\prod_{\tau\in T}\phi_\tau(y_\tau),\qquad \phi_\tau(z)=v_\tau(z)\,\beta_\varepsilon(u_\tau z,x_\tau)\,e_\varepsilon(x_\tau-u_\tau z).
```

Each $`\phi_\tau`$ is integrable, since $`|\phi_\tau|\le|v_\tau|`$. The measure $`\mu_{\widetilde\varepsilon}`$ is the product of the measures $`\mu_\varepsilon`$ on the factors $`\mathbb C^\iota`$, so by Fubini's theorem the integral of the product is $`\prod_\tau\int\phi_\tau\,d\mu_\varepsilon`$. By [multiplicativity of the real multiplier on block-diagonal matrices](grh_real_multiplier_block_u.md), $`\Delta_\infty(G)=\prod_\tau\Delta_\infty(u_\tau)`$. Multiplying,

```math
\Bigl(\omega^\infty_{\widetilde\varepsilon}(G)\bigotimes_\tau v_\tau\Bigr)(x)=\prod_{\tau\in T}\bigl(\omega^\infty_\varepsilon(u_\tau)v_\tau\bigr)(x_\tau),
```

which is the value at $`x`$ of the right-hand side (for empty $`T`$ both sides are the constant $`1`$). Elements of the Fock space that agree at every point are equal.

## Formalization

```lean
lemma realWeil_piTensor : realWeil (blockU u) (piTensor v) = piTensor fun τ ↦ realWeil (u τ)
  (v τ)
```
