---
type: definition
title: "A power series chart in the Witt vector ring of the tilt"
status: draft
depends_on: [lib_ainf, lib_ainf_cyclotomic_elements, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.Chart"
  module: "Lib.PadicHodge.WachKisin.HodgeFrame"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/WachKisin/HodgeFrame.lean"
  lines: "111-115"
  statement_hash: "891226456797"
  proof_hash: "cd83c2dfb7eb"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number. Let $`\mathcal O^\flat`$ be the inverse limit of $`\mathcal O_{\mathbf C_p}/p`$ along Frobenius, where $`\mathcal O_{\mathbf C_p}`$ is the ring of integers of $`\mathbf C_p`$. Write $`A_{\inf}=W(\mathcal O^\flat)`$ for the [period ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) $`A_{\inf}`$, where $`W`$ denotes $`p`$-typical Witt vectors, and write $`[u]`$ for the Teichmüller lift of $`u\in\mathcal O^\flat`$. For the [chosen element](grh_eps_root.md) $`\varepsilon^{1/p}\in\mathcal O^\flat`$ of the compatible cyclotomic system, set

```math
\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i,
```

the [element](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`\xi`$ of $`A_{\inf}`$.

A chart $`c=(f,\alpha,A(X),\varpi^\flat,e)`$ consists of the following data, subject to the following conditions.

1. A positive natural number $`f`$. Set $`\mathbb F_{p^f}=\{u\in\mathcal O^\flat:u^{p^f}=u\}`$ and let $`W(\mathbb F_{p^f})`$ be its ring of $`p`$-typical Witt vectors.
2. A $`W(\mathbb F_{p^f})`$-algebra homomorphism $`\alpha:W(\mathbb F_{p^f})[[X]]\to A_{\inf}`$, with the formal power series ring carrying its algebra structure by constant series and $`A_{\inf}`$ carrying the $`W(\mathbb F_{p^f})`$-algebra structure induced by the inclusion $`\mathbb F_{p^f}\subseteq\mathcal O^\flat`$.
3. A unit $`A(X)\in(W(\mathbb F_{p^f})[[X]])^\times`$.
4. The condition that $`z=\alpha(X)`$ is a nonunit in $`A_{\inf}`$.
5. An element $`\varpi^\flat\in\mathcal O^\flat`$.
6. A natural number $`e`$, with zero allowed.
7. The condition that $`\alpha(X^e A(X)+p)`$ is associated to $`\xi`$ in $`A_{\inf}`$. Here $`A(X)`$ in the formula denotes the underlying power series of the unit, and $`p`$ is regarded as a constant series in $`W(\mathbb F_{p^f})[[X]]`$. The association means there exists a unit $`v\in A_{\inf}^\times`$ such that

   $`\displaystyle \alpha(X^e A(X)+p)\,v=\xi.`$

8. The equality $`\alpha(X)=[\varpi^\flat]`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/WachKisin/HodgeFrame.lean#L111-L115)

```lean
/-- A chart: a Λ-algebra map Λ[[X]] → A_inf, Λ = W(F_{p^f}), sending X to a non-unit Teichmüller
lift z = [u] and a series X^e A + p, A a unit, to ξ times a unit. -/
structure Chart where
  (f) (seriesMap : (WittFq f)⟦X⟧ →ₐ[WittFq f] Ainf) (unitSeries) not_isUnit_z :
    ¬IsUnit (seriesMap X)
  (varpiFlat e) associated_xi : Associated (seriesMap (X ^ e * Units.val unitSeries + p.cast)) xi
  seriesMap_X : seriesMap X = teichmuller p varpiFlat
```
