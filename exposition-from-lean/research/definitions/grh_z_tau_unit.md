---
type: definition
title: "The Kummer chart unit associated with $z\\tau$"
status: draft
depends_on: [grh_kummer_chart, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart.zTauUnit"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "118-119"
  statement_hash: "a40e0cda88c3"
  proof_hash: "88ca8cee3bf6"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime, let $`\Gamma`$ be a group equipped with a homomorphism to $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image, and let $`k`$ be a [Kummer chart](grh_kummer_chart.md) for $`\Gamma`$. Write $`W`$ for the ring of $`p`$-typical Witt vectors, $`\mathcal O^\flat`$ for the tilt of the ring of integers of $`\mathbb C_p`$, and $`C^\flat=\mathrm{Frac}(\mathcal O^\flat)`$. Let $`\iota\colon A_{\inf}=W(\mathcal O^\flat)\to W(C^\flat)`$ be the Witt vector map induced by the inclusion into the fraction field. Let $`z\in A_{\inf}`$ be the image of $`X`$ under the underlying chart’s power series map, and set $`\tau=[\varepsilon^{1/p}]-1`$, where brackets denote the Teichmüller lift and $`\varepsilon^{1/p}`$ is the [chosen element](grh_eps_root.md) of $`\mathcal O^\flat`$.

We write $`\tau z\in W(C^\flat)^\times`$ also for the unit with value $`\iota(\tau z)=\iota(z\tau)`$ and inverse $`\iota(\tau z)^{-1}`$. The two multiply to $`1`$ in both orders. That $`\iota(\tau z)`$ is a unit is seen as follows. By the indivisibility of $`\tau`$ by $`p`$ and the indivisibility of $`z`$ by $`p`$, and since $`p`$ is a prime element of $`A_{\inf}`$, we have $`p\nmid\tau z`$ in $`A_{\inf}`$. The invertibility of images of Witt vectors indivisible by $`p`$ then shows that $`\iota(\tau z)`$ is a unit.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChart.lean#L118-L119)

```lean
/-- The image in W(C^♭) of δ = zτ, as a unit; it is invertible because p divides neither z nor τ
in A_inf. -/
def zTauUnit :=
  (isUnit_WittCFlat_of_not_p_dvd (Ainf.prime_p.not_dvd_mul not_p_dvd_tau k.not_p_dvd_z)).unit
```
