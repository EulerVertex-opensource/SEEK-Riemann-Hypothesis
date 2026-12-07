---
type: lemma
title: "Lower bound for the discrete-series coefficient near the identity"
status: draft
source:
  kind: note
depends_on: [grh_gap_norm_ds_coeff_sub_le, grh_ds_coeff_one]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_u_sign, grh_ds_coeff]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "half_le_norm_dsCoeff"
  module: "Lib.DiscreteSeries.FlenstedJensen.TailBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean"
  lines: "44-47"
---

## Statement

Let $`n`$ be a nonempty finite index type, $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment, and $`B \in \mathbb{N}`$. Let $`l : n \to \mathbb{Z}`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ with a [large gap relative](../definitions/grh_has_large_gap.md) to $`B`$, with threshold $`500|n|^3 + B`$. Write $`\lambda = l/2`$ and assume $`|l_a| \le L`$ for all $`a \in n`$, where $`L \in \mathbb{N}`$. Let $`\beta \in \mathbb{R}`$ satisfy $`|n| + L + 1 \le \beta`$. Then for every $`g`$ in the [unitary group](../definitions/grh_u_sign.md) $`U(\mathrm{diag}(\varepsilon))`$ with $`\|g - 1\|_{\mathrm{op}} \le (200\beta^5)^{-1}`$, the [discrete-series coefficient](../definitions/grh_ds_coeff.md) $`\psi_\lambda = l.\mathrm{dsCoeff}`$ satisfies
```math
\frac{1}{2} \le |\psi_\lambda(g)|.
```

## Proof

Applying the [Lipschitz bound](../assets/grh_gap_norm_ds_coeff_sub_le.md) for $`\psi_\lambda`$ at $`x = 1`$ gives
```math
|\psi_\lambda(g) - \psi_\lambda(1)| \le 100(|n| + L + 1)^5 \|g - 1\|_{\mathrm{op}}.
```
By the reverse triangle inequality, $`|\psi_\lambda(1)| - |\psi_\lambda(g)| \le |\psi_\lambda(g) - \psi_\lambda(1)|`$. Since $`\psi_\lambda(1) = 1`$ [↗](../assets/grh_ds_coeff_one.md), $`|n| + L + 1 \le \beta`$, and $`\|g - 1\|_{\mathrm{op}} \le (200\beta^5)^{-1}`$, the right-hand side is at most $`100\beta^5 / (200\beta^5) = 1/2`$, whence $`|\psi_\lambda(g)| \ge 1 - 1/2 = 1/2`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/TailBounds.lean#L44-L47)

```lean
lemma half_le_norm_dsCoeff {β : ℝ} (b : card n + L + 1 ≤ β) {g : USign ε} (h : ‖g.1.1 - 1‖ ≤
  (200 * β ^ 5)⁻¹) : 2⁻¹ ≤ ‖l.dsCoeff g‖ := have t := norm_dsCoeff_sub_le hL 1 g
  by grw [← abs_norm_sub_norm_le, h, ← b] at t
     simp [field] at t; grind
```
