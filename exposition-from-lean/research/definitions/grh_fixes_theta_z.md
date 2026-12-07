---
type: definition
title: "Galois Elements Fixing the Coefficient Ring and the Fontaine Image of a Chart Coordinate"
status: draft
depends_on: [grh_fixes_lambda, lib_fontaine_theta, grh_chart_z, grh_lift_chart]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart.FixesThetaZ"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "164-164"
  statement_hash: "9be5e2334217"
  proof_hash: "936c0f8af3f6"
---

## Statement

Let $`p`$ be a prime natural number, let $`c`$ be a chart, and let $`g\in G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Write $`\mathcal O_C`$ for the ring of integers of $`C_p`$, $`\mathcal O^\flat`$ for the inverse limit of $`\mathcal O_C/p\mathcal O_C`$ along Frobenius, and $`A_{\inf}=W(\mathcal O^\flat)`$, where $`W`$ denotes the $`p`$-typical Witt vectors. Let $`\theta\colon A_{\inf}\to\mathcal O_C`$ be [Fontaine’s ring homomorphism](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md).

The [lift chart](grh_lift_chart.md) $`c`$ at $`p`$ has residue degree $`f\ge 1`$ and a $`W(\mathbb F_{p^f})`$-algebra map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, where $`W(\mathbb F_{p^f})`$ is the ring of $`p`$-typical Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$. Put $`S=\mathrm{im}(\alpha)`$ and let $`z=\alpha(X)`$ as an element of $`S`$ (the [image of the variable](grh_chart_z.md)). In $`\theta(z)`$, view $`z`$ in $`A_{\inf}`$ via the inclusion of $`S`$.

Write $`\iota\colon W(\mathbb F_{p^f})\to A_{\inf}`$ for the coefficient algebra map. We say that $`g`$ fixes $`W(\mathbb F_{p^f})`$ and $`\theta(z)`$ if

```math
\bigl(\forall a\in W(\mathbb F_{p^f}),\ g\cdot\iota(a)=\iota(a)\bigr)
\quad\land\quad
 g\cdot\theta(z)=\theta(z).
```

The first condition says that $`g`$ [fixes](grh_fixes_lambda.md) $`W(\mathbb F_{p^f})\subseteq A_{\inf}`$ pointwise; its equality is in $`A_{\inf}`$, with the action induced on Witt vectors by the Galois action on $`\mathcal O^\flat`$. The second equality is in $`\mathcal O_C`$, with the action obtained by extending the Galois action to $`C_p`$ and restricting it to its ring of integers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L164-L164)

```lean
/-- The element g of G_p fixes the image of Λ in A_inf pointwise and fixes θ(z), z the
coordinate of the chart c. -/
abbrev FixesThetaZ g := FixesLambda c.f g ∧ g • theta c.z = theta c.z
```
