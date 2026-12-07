---
type: definition
title: "The distinguished element ε in the tilt of the ring of integers of ℂₚ"
status: draft
depends_on: [grh_eps_root, lib_ainf_cyclotomic_elements, grh_eps_pow]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "epsTilt"
  module: "Lib.PadicHodge.PeriodRings.Ainf"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/Ainf.lean"
  lines: "77-77"
  statement_hash: "a48635b75be8"
  proof_hash: "6817394bcd9a"
uses_definitions: []
---

## Statement

Let $`p`$ be a prime natural number, and let $`\mathcal O_C`$ be the ring of integers of $`\mathbb C_p`$. Write $`\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C`$, the inverse limit along Frobenius. Let $`s\mapsto\varepsilon^s`$ be the [chosen monoid homomorphism](grh_eps_pow.md) from the additive group $`\mathbb Q`$, written multiplicatively, to the multiplicative monoid of $`\mathcal O^\flat`$. The [element](grh_eps_root.md) $`\varepsilon^{1/p}`$ is its value at the rational number $`1/p`$. We write $`\varepsilon\in\mathcal O^\flat`$ for the element

```math
\varepsilon=\bigl(\varepsilon^{1/p}\bigr)^p.
```

Here the outer power is the ordinary natural-number power in $`\mathcal O^\flat`$.


## Relation to the standard definition

This is the element $`\varepsilon`$ of [The cyclotomic elements](../library/bhatt_integral_padic_hodge/definitions/lib_ainf_cyclotomic_elements.md) $`\varepsilon`$, $`\mu`$, $`\varphi^{-1}(\mu)`$ and $`\xi`$ of $`A_{\inf}`$ for the compatible system $`\zeta_{p^n}=j_p\bigl(\iota_p(\exp(2\pi i/p^n))\bigr)=(\varepsilon^{1/p^n})^\sharp`$ of primitive $`p^n`$th roots of unity. Indeed $`\varepsilon=\varepsilon^1`$ by multiplicativity of $`s\mapsto\varepsilon^s`$, and the $`n`$th coordinate of an element $`x\in\mathcal O^\flat`$ is the image of $`(x^{1/p^n})^\sharp`$ in $`\mathcal O_C/p\mathcal O_C`$, so the $`n`$th coordinate of $`\varepsilon`$ is the image of $`\zeta_{p^n}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L77-L77)

```lean
/-- The element ε = (1, ζ_p, ζ_{p²}, …) of O^♭, defined as the p-th power of the chosen element
ε^{1/p}. -/
def epsTilt := epsRoot ^ p
```
