---
type: definition
title: "Kummer chart for a group over the absolute Galois group of ℚₚ"
status: draft
depends_on: [grh_lift_chart, grh_eps_tilt, grh_fixes_theta_z, grh_is_chart_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.KummerChart"
  module: "Lib.PadicHodge.WachKisin.KummerChartExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/KummerChartExists.lean"
  lines: "149-154"
  statement_hash: "a9c40f571321"
  proof_hash: "c9bcb8bb0c50"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number and let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$, $`\mathcal O^\flat`$ for the inverse limit of $`\mathcal O_C/p`$ under Frobenius, and $`A_{\inf}=W(\mathcal O^\flat)`$ for the ring of $`p`$-typical Witt vectors. Write $`[x]`$ for the Teichmüller lift of $`x\in\mathcal O^\flat`$. Let $`\varepsilon^{1/p}`$ be the chosen tilt element from the cyclotomic system, let $`\varepsilon=(\varepsilon^{1/p})^p`$ be the [distinguished element of the tilt](grh_eps_tilt.md), and set

```math
\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i.
```

A Kummer chart $`k`$ for $`\Gamma`$ first contains a [chart](grh_lift_chart.md) $`c`$. Its data are a positive integer $`f`$, a $`W(\mathbb F_{p^f})`$-algebra homomorphism $`\alpha\colon W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, a unit $`A(X)\in W(\mathbb F_{p^f})[[X]]^\times`$, an element $`\varpi^\flat\in\mathcal O^\flat`$, and a natural number $`e`$. Here $`W(\mathbb F_{p^f})`$ is the ring of Witt vectors of $`\mathbb F_{p^f}=\{x\in\mathcal O^\flat:x^{p^f}=x\}`$, and the algebra structure on $`A_{\inf}`$ is the specified one from $`W(\mathbb F_{p^f})`$. The chart requires that $`\alpha(X)`$ be a nonunit, that $`\alpha(X)=[\varpi^\flat]`$, and that $`\alpha(X^eA(X)+p)`$ be associated to $`\xi`$ in $`A_{\inf}`$, with $`A(X)`$ viewed as a series and $`p`$ regarded as a constant series. The chart coordinate $`z`$ is $`\alpha(X)`$ viewed in the image subalgebra of $`\alpha`$. In formulas in $`A_{\inf}`$, $`z`$ denotes its underlying element.

The additional data and conditions are

- A subgroup $`\Gamma'\le\Gamma`$ such that $`\gcd([\Gamma:\Gamma'],p)=1`$. The index $`[\Gamma:\Gamma']`$ is the number of cosets, with value $`0`$ for an infinite coset space.
- For every $`g\in\Gamma'`$, the element $`j(g)`$ [fixes the image](grh_fixes_theta_z.md) of $`W(\mathbb F_{p^f})`$ in $`A_{\inf}`$ pointwise and fixes $`\theta(z)`$ in $`\mathcal O_C`$, where $`\theta\colon A_{\inf}\to\mathcal O_C`$ is Fontaine's map.
- The chart $`c`$ is a [chart](grh_is_chart_of.md) for $`j|_{\Gamma'}`$: for every $`h\in G_p`$, if $`h`$ fixes the image of $`W(\mathbb F_{p^f})`$ pointwise and fixes $`\theta(z)`$, then $`h`$ lies in the image of $`j|_{\Gamma'}`$.
- The pullback along $`j`$ of the neighborhood filter of $`1`$ in $`G_p`$ is finer than the principal filter of the underlying set of $`\Gamma'`$. Equivalently, there exists a neighborhood $`V`$ of $`1`$ in $`G_p`$ such that $`j^{-1}(V)\subseteq\Gamma'`$.
- For every $`\ell\in\mathbb N`$, there exists $`g\in\Gamma'`$ such that the Galois action on $`A_{\inf}`$ satisfies

```math
j(g)\cdot z=[\varepsilon]^\ell z.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/KummerChartExists.lean#L149-L154)

```lean
/-- A Kummer chart: a chart and a subgroup Γ' of index prime to p, containing the elements near
1, with j(Γ') the fixer of Λ and θ(z), containing for each l ≥ 0 a g with gz = [ε]^l z. -/
class Lift.KummerChart extends chart : Chart where
  (Γ' : Subgroup Γ) (index_coprime : Γ'.index.Coprime p) fixes (g : Γ') :
    chart.FixesThetaZ (toGp g.1)
  isChartOf : chart.IsChartOf (toGp.comp Γ'.subtype)
  nearOne_le : nearOne Γ ≤ .map Γ'.subtype ⊤
  exists_smul_z l : ∃ g : Γ', toGp g.1 • chart.z.1 = teichmuller p epsTilt ^ l * chart.z
```
