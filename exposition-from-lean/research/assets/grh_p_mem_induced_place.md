---
type: lemma
title: "The induced prime ideal contains p"
status: draft
source:
  kind: note
depends_on: [grh_norm_p_eq_inv]
uses_definitions: [grh_padic_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.p_mem_inducedPlace"
  module: "New.Columns.JetExponentBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/JetExponentBound.lean"
  lines: "40-40"
  statement_hash: "882121242ea7"
  proof_hash: "62b0a2dc5a06"
---

## Statement

Let $`P`$ be a parameter record and let $`D' \in \mathrm{Data}(P)`$ be admissible data. Let $`E`$ be the CM field of $`D'`$, the field attached to $`P`$ at the exponent $`s`$ of $`D'`$, and let $`\mathcal O_E`$ be its ring of integers. Let $`p\in\mathbb N`$ be prime, and fix a $`p`$-adic place of $`\mathbb C`$, given by a ring homomorphism $`\iota_p\colon\mathbb C\to\mathbb C_p`$. For every infinite place $`\sigma\in V_E^\infty`$, let $`\Phi(\sigma)\colon E\to\mathbb C`$ be the complex embedding selected by the CM type of $`E`$. Then the image of $`p`$ in $`\mathcal O_E`$ belongs to the prime ideal underlying the finite place $`\mathfrak P_\sigma`$ defined by $`\iota_p\circ\Phi(\sigma)`$.

## Proof

Fix an infinite place $`\sigma`$ and set $`\tau=\iota_p\circ\Phi(\sigma)`$. This is a ring homomorphism $`E\to\mathbb C_p`$. The field $`E`$ is a number field, and $`\mathbb C_p`$ is an ultrametric [normed field with a normed algebra structure](../definitions/grh_padic_field.md) over $`\mathbb Q_p`$. An element $`a\in\mathcal O_E`$ belongs to the ideal underlying the finite place $`w_\tau`$ induced by $`\tau`$ exactly when $`|\tau(a)|_p<1`$. Since $`\tau`$ is unital, $`\tau(p)=p`$ in $`\mathbb C_p`$. Applying the [norm formula for the prime](grh_norm_p_eq_inv.md) in $`\mathbb C_p`$ gives $`|\tau(p)|_p=p^{-1}<1`$, since $`p`$ is prime and hence greater than one. Thus the image of $`p`$ in $`\mathcal O_E`$ belongs to the ideal underlying $`w_\tau`$. By definition, this finite place is exactly $`\mathfrak P_\sigma`$, giving the asserted membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/JetExponentBound.lean#L40-L40)

```lean
lemma Data.p_mem_inducedPlace σ : ↑p ∈ (D'.inducedPlace σ).1 := natCast_mem_placeOfEmb _
```
