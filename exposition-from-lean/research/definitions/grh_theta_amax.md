---
type: definition
title: "Fontaine’s map on Colmez’s period ring"
status: draft
depends_on: [lib_fontaine_theta, lib_ainf, lib_amax_bmax, grh_eps_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "thetaAmax"
  module: "Lib.PadicHodge.PeriodRings.AmaxStructure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/AmaxStructure.lean"
  lines: "261-261"
  statement_hash: "b5d0750ee38c"
  proof_hash: "d8d9d53ad962"
uses_definitions: []
---

## Statement

Let $`p\in\mathbb N`$ be prime. Write $`\mathcal O_C`$ for the ring of integers of $`\mathbb C_p`$, $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, and $`A_{\inf}=W(\mathcal O^\flat)`$ for the [ring](../library/fontaine_corps_periodes_padiques/definitions/lib_ainf.md) of $`p`$-typical Witt vectors. Write $`\theta\colon A_{\inf}\to\mathcal O_C`$ for [Fontaine’s ring homomorphism](../library/fontaine_corps_periodes_padiques/definitions/lib_fontaine_theta.md). Let $`\xi=\sum_{i=0}^{p-1}[\varepsilon^{1/p}]^i\in A_{\inf}`$, where $`[\cdot]`$ denotes the Teichmüller lift and $`\varepsilon^{1/p}`$ is the [chosen element](grh_eps_root.md) of $`\mathcal O^\flat`$. Let $`A_{\max}`$ be the $`p`$-adic [completion](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) of $`A_{\inf}[T]/(pT-\xi)`$, let $`\iota\colon A_{\inf}\to A_{\max}`$ be the canonical algebra map, and let $`X\in A_{\max}`$ be the image of $`T`$.

We write $`\theta_{\max}\colon A_{\max}\to\mathcal O_C`$ for the ring homomorphism chosen by lifting ring homomorphisms from $`A_{\inf}`$ to $`A_{\max}`$, applied to $`f=\theta`$ and $`x=0`$. This application uses the $`p`$-adic completeness of $`\mathcal O_C`$ and the equality $`\theta(\xi)=p\cdot 0=0`$. The chosen map preserves $`0`$, $`1`$, addition, and multiplication, and satisfies

```math
\theta_{\max}(\iota(a))=\theta(a)\quad\text{for every }a\in A_{\inf},\qquad \theta_{\max}(X)=0.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/AmaxStructure.lean#L261-L261)

```lean
/-- The ring homomorphism from the period ring A to the integers of C_p that extends Fontaine's
θ on A_inf and sends X = ξ/p to 0. -/
def thetaAmax := (exists_lift theta 0 (by simp)).choose
```
