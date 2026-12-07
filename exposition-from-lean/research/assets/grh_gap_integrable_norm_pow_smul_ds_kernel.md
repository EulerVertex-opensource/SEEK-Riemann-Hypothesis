---
type: lemma
title: "Integrability of the discrete-series kernel against powers of the norm"
status: draft
source:
  kind: note
depends_on: [grh_ds_coeff_neg, grh_has_gap_neg, grh_gap_integrable_norm_pow_smul]
uses_definitions: [grh_hc_param_2, grh_has_large_gap, grh_ds_kernel]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "HCParam.HasLargeGap.integrable_norm_pow_smul_dsKernel"
  module: "Lib.DiscreteSeries.CuspKernel.SchurOrthogonality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/SchurOrthogonality.lean"
  lines: "110-112"
---

## Statement

Let $`n`$ be a nonempty finite index set, $`\varepsilon\colon n\to\mathbb Z^\times`$ signs, $`A\in\mathbb N`$, and let $`l=2\lambda`$ be a [Harish-Chandra parameter](../definitions/grh_hc_param_2.md) for $`\varepsilon`$ that has a [large gap relative](../definitions/grh_has_large_gap.md) to $`A`$, that is, gap $`500|n|^3+A`$. Then for every $`C\in\mathbb N`$ with $`C\le A+1`$ (by default $`C=A`$), the function

```math
g\longmapsto e_\lambda(g)\,\lVert g\rVert^{C}
```

is integrable on the indefinite unitary group $`U(J_\varepsilon)`$ for its Haar measure, where $`e_\lambda`$ is the [discrete-series kernel](../definitions/grh_ds_kernel.md) and $`\lVert g\rVert`$ is the operator norm of the matrix $`g`$.

## Proof

A large gap is in particular a gap, so [the coefficient of the negated parameter](grh_ds_coeff_neg.md) gives $`\overline{\psi_\lambda(g)}=\psi_{-\lambda}(g)`$ on $`U(J_\varepsilon)`$, and hence $`e_\lambda(g)=\deg_\lambda\,\psi_{-\lambda}(g)`$. By [negation preserves gaps](grh_has_gap_neg.md), $`-l`$ again has a large gap relative to $`A`$, and $`\psi_{-\lambda}`$ is the generator of the [module](../definitions/grh_ds_module.md) $`\mathcal U(\mathfrak g)\psi_{-\lambda}`$. By [integrability against powers of the norm](grh_gap_integrable_norm_pow_smul.md), applied to $`-l`$ and this generator, $`g\mapsto\psi_{-\lambda}(g)\lVert g\rVert^C`$ is integrable for $`C\le A+1`$. Multiplying by the constant $`\deg_\lambda`$ gives the claim.

## Formalization

```lean
lemma integrable_norm_pow_smul_dsKernel (C := A) (h : (C : ℝ) ≤ A + 1 := by grind) :
  Integrable fun g ↦ l.dsKernel g * ‖g.1.1‖ ^ C :=
```
