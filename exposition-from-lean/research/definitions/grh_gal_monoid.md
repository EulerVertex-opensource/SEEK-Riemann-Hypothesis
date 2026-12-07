---
type: definition
title: "The Galois Submonoid of a Kummer Chart"
status: draft
depends_on: [grh_kummer_chart, grh_frob_group]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.galMonoid"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "102-102"
  statement_hash: "a6e732c2481f"
  proof_hash: "548ae9363ed5"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for this group over $`G_p`$. Write $`\Gamma'`$ for the subgroup of $`\Gamma`$ specified by $`k`$. We write $`\Gamma'`$ also for the submonoid of the [Frobenius group](grh_frob_group.md) $`\varphi^{\mathbb Z}\times\Gamma`$ given by the image of $`\Gamma'\hookrightarrow\Gamma\to\varphi^{\mathbb Z}\times\Gamma`$, where the second map sends $`g`$ to $`(\varphi^0,g)`$. Its underlying set is

```math
\{(\varphi^0,g)\mid g\in\Gamma'\}.
```

The factor $`\varphi^{\mathbb Z}`$ is $`\mathbb Z`$ written multiplicatively, so its identity $`\varphi^0`$ represents the integer $`0`$. The submonoid contains the ambient identity $`(\varphi^0,1_\Gamma)`$, and its multiplication is inherited from the direct product, with $`(\varphi^0,g)(\varphi^0,h)=(\varphi^0,gh)`$ for $`g,h\in\Gamma'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L102-L102)

```lean
/-- The submonoid of ℤ × Γ consisting of the elements (0, g) with g in the subgroup Γ' of the
Kummer chart. -/
def galMonoid := MonoidHom.mrange (inr.comp k.Γ'.subtype)
```
