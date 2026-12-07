---
type: definition
title: "The chosen cyclotomic element ε to the power 1/p in the tilt"
status: draft
depends_on: [grh_eps_pow]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "epsRoot"
  module: "Lib.PadicHodge.PeriodRings.Ainf"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/PeriodRings/Ainf.lean"
  lines: "73-73"
  statement_hash: "7012d4e6a16c"
  proof_hash: "cf1a43c39441"
---

## Statement

Let $`p`$ be a prime natural number, and let $`\mathcal O_C`$ be the ring of integers of $`\mathbb C_p`$. Set

```math
\mathcal O^\flat=\varprojlim_{x\mapsto x^p}\mathcal O_C/p\mathcal O_C,
```

and write $`x^\sharp\in\mathcal O_C`$ for the multiplicative untilt of $`x\in\mathcal O^\flat`$. Let $`s\mapsto\varepsilon^s`$ be the [chosen monoid homomorphism](grh_eps_pow.md) $`(\mathbb Q,+)\to(\mathcal O^\flat,\cdot)`$ lifting the character $`s\mapsto\exp(2\pi i s)`$ after transport through the chosen field isomorphism from $`\mathbb C`$ to the algebraic closure of $`\mathbb Q_p`$ and inclusion into $`\mathbb C_p`$. Thus $`\varepsilon^0=1`$, $`\varepsilon^{s+t}=\varepsilon^s\varepsilon^t`$, and $`(\varepsilon^s)^\sharp`$ is the transported character value, which has order equal to the positive denominator of $`s`$ in lowest terms.

We write $`\varepsilon^{1/p}`$ for the value of this homomorphism at $`s=1/p`$,

```math
 \varepsilon^{1/p}\in\mathcal O^\flat,
```

where $`1/p`$ is taken in $`\mathbb Q`$. Writing $`\varepsilon=\varepsilon^{1}`$ for its value at $`s=1`$, one has $`(\varepsilon^{1/p})^p=\varepsilon`$, $`\bigl((\varepsilon^{1/p})^p\bigr)^\sharp=1`$, and $`(\varepsilon^{1/p})^\sharp`$ is a primitive $`p`$th root of unity, so $`(\varepsilon^{1/p})^\sharp\ne1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/PeriodRings/Ainf.lean#L73-L73)

```lean
/-- A chosen element e of O^♭ with (e^p)^♯ = 1 and e^♯ ≠ 1; it is ε^{1/p} for a compatible
system ε = (1, ζ_p, ζ_{p²}, …). -/
def epsRoot := epsPow (.ofAdd p⁻¹)
```
