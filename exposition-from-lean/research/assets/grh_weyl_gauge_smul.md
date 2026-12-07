---
type: lemma
title: "Homogeneity of the p-adic Weyl gauge in the vector argument"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_weyl_gauge, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "weylGauge_smul"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "41-42"
  statement_hash: "71fb98d7e4fe"
  proof_hash: "3dab75d67365"
---

## Statement

Fix the ambient data: a CM field $`E`$, a finite index set $`n`$, a prime $`p`$, $`\kappa`$ and $`e`$ as in the weight data, and a $`p`$-adic place of $`\mathbb C`$, given by a ring homomorphism $`\iota_p:\mathbb{C}\to\mathbb{C}_p`$. Fix $`g\in G_f(E,n)`$. Let $`\xi:N\to\mathbb{C}`$ be a vector, where $`N`$ is the finite index set of the matrices $`\rho_{\kappa,e}(\cdot)`$ of the [Weyl representation](../definitions/grh_weyl_rep.md). Here $`\iota_p\circ\xi`$ is a vector in $`\mathbb{C}_p^N`$. The [Weyl gauge](../definitions/grh_weyl_gauge.md) is

```math
\lVert\xi\rVert_{\iota_p,g}=\bigl\|\,M_g\cdot(\iota_p\circ\xi)\,\bigr\|,\qquad M_g=\rho_{\kappa,e}\Bigl(\bigl(\hat\sigma_\tau(g^{-1})\bigr)_\tau\Bigr),
```

where $`\sigma_\tau=\iota_p\circ\overline\Phi_\tau`$ is the weight embedding at $`\tau`$, its extension to the finite adeles $`\hat\sigma_\tau`$ is applied entrywise, and $`\|\cdot\|`$ is the sup norm on $`\mathbb{C}_p^N`$ induced by the $`p`$-adic absolute value. The matrix $`M_g`$ depends only on $`\kappa,e,g,\iota_p`$ and not on $`\xi`$.

Then for every $`c\in\mathbb{C}`$ and every such $`\xi`$,

```math
\lVert c\cdot\xi\rVert_{\iota_p,g}=\|\iota_p(c)\|\cdot \lVert\xi\rVert_{\iota_p,g}.
```

Here $`c\cdot\xi`$ is the pointwise scalar multiple $`i\mapsto c\,\xi_i`$.

## Proof

Since $`\iota_p`$ is multiplicative, $`\iota_p\circ(c\cdot\xi)=\iota_p(c)\,(\iota_p\circ\xi)`$; the matrix $`M_g`$ is linear, and the supremum norm on $`\mathbb C_p^N`$ is homogeneous because the $`p`$-adic absolute value is multiplicative (both sides vanish if $`N`$ is empty).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L41-L42)

```lean
lemma weylGauge_smul : weylGauge κ e g (c • ξ) = ‖ιₚ c‖ * weylGauge κ e g ξ := by
  simp [weylGauge, ← norm_smul, ← mulVec_smul, comp_def]; rfl
```
