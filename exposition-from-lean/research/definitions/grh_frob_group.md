---
type: definition
title: "The Frobenius group"
status: draft
depends_on: [grh_group_over_gp]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FrobGroup"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "71-71"
  statement_hash: "d66ac6c4d0e6"
  proof_hash: "005fac9a300f"
---

## Statement

Let $`p\in\mathbb N`$ be prime, and let $`\Gamma`$ be a [group with a homomorphism](grh_group_over_gp.md) $`j\colon\Gamma\to G_p`$ of open image, where $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. We write $`\varphi^{\mathbb Z}\times\Gamma`$ for the Frobenius group: the direct product of $`\mathbb Z`$ written multiplicatively, with $`n\in\mathbb Z`$ written $`\varphi^n`$, and the underlying group of $`\Gamma`$. Its elements are pairs $`(\varphi^n,g)`$ with $`n\in\mathbb Z`$ and $`g\in\Gamma`$. The multiplication, identity, and inverse are

```math
(\varphi^n,g)(\varphi^m,h)=(\varphi^{n+m},gh),\qquad 1_{\varphi^{\mathbb Z}\times\Gamma}=(\varphi^0,1_\Gamma),\qquad (\varphi^n,g)^{-1}=(\varphi^{-n},g^{-1}).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L71-L71)

```lean
/-- The group ℤ × Γ (ℤ written multiplicatively); on rings with bijective Frobenius φ, such as
A_inf, the pair (n, g) acts as φ^n j(g). -/
def FrobGroup (Γ : GroupOverGp p) := Multiplicative ℤ × Γ deriving Group
```
