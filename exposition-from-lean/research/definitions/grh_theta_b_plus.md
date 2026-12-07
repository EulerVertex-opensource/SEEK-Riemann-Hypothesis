---
type: definition
title: "Fontaine’s theta map on the period ring $B^+$"
status: draft
depends_on: [lib_amax_bmax, grh_theta_amax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaBPlus"
  module: "Lib.PadicHodge.PeriodRings.AmaxStructure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/AmaxStructure.lean"
  lines: "264-265"
  statement_hash: "e1aa2c1a9a6f"
  proof_hash: "97db7bf3236d"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime. Let $`A=A_{\max}`$ be the $`p`$-adic [completion](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\inf}[X]/(pX-\xi)`$, and let $`B^+=A[1/p]`$ be the [localization](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) at the powers of the image of $`p`$ in $`A`$. Equip $`B^+`$ with the $`\mathbb Q_p`$-algebra structure obtained by extending its $`\mathbb Z_p`$-algebra structure along $`\mathbb Z_p\to\mathbb Q_p`$. Let $`\iota\colon\mathcal O_C\hookrightarrow\mathbb C_p`$ be the inclusion of the ring of integers, and let $`\theta_{\max}\colon A\to\mathcal O_C`$ be [Fontaine’s map](grh_theta_amax.md) on $`A_{\max}`$, which extends Fontaine’s theta map on $`A_{\inf}`$ and sends the image of $`X`$ to $`0`$.

We write $`\theta_{B^+}\colon B^+\to\mathbb C_p`$ for the map

```math
\theta_{B^+}\!\left(\frac{a}{p^n}\right)=\iota\bigl(\theta_{\max}(a)\bigr)(p^n)^{-1}\qquad(a\in A,\ n\in\mathbb N),
```

where the inverse on the right is taken in $`\mathbb C_p`$. The composite $`\iota\circ\theta_{\max}`$ is the $`\mathbb Z_p`$-algebra homomorphism attached to $`\theta_{\max}`$. Since it sends $`p`$ to a unit, the universal property of the localization $`A[1/p]`$ gives the $`\mathbb Z_p`$-algebra homomorphism with the displayed formula. Since $`\mathbb Q_p`$ is the localization of $`\mathbb Z_p`$ at its nonzero elements, this same map is a $`\mathbb Q_p`$-algebra homomorphism. Thus it preserves $`0`$, $`1`$, addition, and multiplication, and sends the image of each $`q\in\mathbb Q_p`$ in $`B^+`$ to its image in $`\mathbb C_p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/AmaxStructure.lean#L264-L265)

```lean
/-- The ring homomorphism θ: B^+ = A[1/p] → C_p extending `thetaAmax`. -/
def thetaBPlus : BPlus →ₐ[ℚ_[p]] ℂ_[p] :=
  (liftAlgHom ↑p (f := OC.toPadicIntAlgHom thetaAmax) (by simp)).extendScalarsOfIsLocalization _ _⁰
```
