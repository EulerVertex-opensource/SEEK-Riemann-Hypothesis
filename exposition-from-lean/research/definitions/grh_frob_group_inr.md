---
type: definition
title: "Inclusion into the Frobenius group"
status: draft
depends_on: [grh_frob_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.FrobGroup.inr"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "81-81"
  statement_hash: "09ae726ff1d3"
  proof_hash: "ae922b102ca3"
---

## Statement

Let $`p\in\mathbb N`$ be prime and let $`\Gamma`$ be a group equipped with a group homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open. Let $`\varphi^{\mathbb Z}\times\Gamma`$ be the [Frobenius group](grh_frob_group.md), with product $`(\varphi^m,g)(\varphi^n,h)=(\varphi^{m+n},gh)`$. The first factor is $`\mathbb Z`$ written multiplicatively, so its identity $`\varphi^0`$ is the integer $`0`$. We write $`\iota_\Gamma\colon\Gamma\to\varphi^{\mathbb Z}\times\Gamma`$ for the inclusion homomorphism, with underlying function

```math
\iota_\Gamma(g)=(\varphi^0,g)\qquad(g\in\Gamma).
```

It preserves the identity, $`\iota_\Gamma(1_\Gamma)=(\varphi^0,1_\Gamma)=1_{\varphi^{\mathbb Z}\times\Gamma}`$, and multiplication, $`\iota_\Gamma(gh)=(\varphi^0,gh)=(\varphi^0,g)(\varphi^0,h)`$ for all $`g,h\in\Gamma`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L81-L81)

```lean
/-- The inclusion homomorphism Γ → ℤ × Γ sending g to (0, g). -/
def FrobGroup.inr : Γ →* FrobGroup Γ := .inr ..
```
