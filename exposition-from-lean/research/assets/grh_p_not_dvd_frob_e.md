---
type: lemma
title: "Frobenius iterates of a Kummer chart’s element E are not divisible by p"
status: draft
source:
  kind: note
depends_on: [lib_ker_theta_generated_by_xi, lib_ker_theta_generator_criterion, grh_frob_e_eq]
uses_definitions: [grh_kummer_chart, grh_lift_chart, grh_frob_e]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Lift.KummerChart.p_not_dvd_frobE"
  module: "Lib.PadicHodge.WachKisin.KummerChart"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChart.lean"
  lines: "109-110"
---

## Statement

Let $`p`$ be a prime number, let $`\Gamma`$ be a group with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`k`$ be a [Kummer chart](../definitions/grh_kummer_chart.md) for $`\Gamma`$, with underlying [chart](../definitions/grh_lift_chart.md) $`c`$ and chart map $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$ with image $`S`$. For $`a\in\mathbb N`$ let $`\varphi^a(E)\in S`$ be the $`a`$-th [Frobenius iterate of the chart element](../definitions/grh_frob_e.md) $`E`$. Then for every $`a\in\mathbb N`$, including $`a=0`$, the image of $`p`$ in $`A_{\inf}`$ does not divide $`\varphi^a(E)`$ in $`A_{\inf}`$.

## Proof

The Frobenius of $`S`$ is the restriction of the Witt vector Frobenius $`\varphi`$ of $`A_{\inf}`$, which is a ring automorphism fixing $`p`$; so $`\varphi^a(E)`$, viewed in $`A_{\inf}`$, is $`\varphi^a`$ applied to $`E`$, and $`p\mid\varphi^a(E)`$ would give $`p\mid E`$. Since the chart map is a $`W(\mathbb F_{p^f})`$-algebra homomorphism, $`E=\alpha(X^eA(X)+p)`$, which is associated to $`\xi`$ by the definition of a [chart](../definitions/grh_lift_chart.md); so it would give $`p\mid\xi`$. But $`\xi`$ generates $`\ker\theta`$ by [the theorem](../library/bhatt_integral_padic_hodge/assets/lib_ker_theta_generated_by_xi.md) that $`\xi`$ generates $`\ker\theta`$, so by [the criterion for generators](../library/fontaine_corps_periodes_padiques/assets/lib_ker_theta_generator_criterion.md) of $`\ker\theta`$ its image in $`\mathcal O^\flat=A_{\inf}/pA_{\inf}`$ has valuation $`1`$; in particular this image is nonzero, and $`p\nmid\xi`$.

## Formalization

```lean
lemma p_not_dvd_frobE : ¬↑p ∣ (k.frobE a).1
```
