---
type: definition
title: "The self-dual additive character of the finite adeles"
status: draft
depends_on: [lib_standard_additive_character_adeles, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.selfDualChar"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "142-142"
  statement_hash: "21b16f4005c2"
  proof_hash: "4ec6b89d5825"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding inducing that place. Let $`\mathfrak s`$ be a [shape](grh_shape_2.md) and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`\varpi\in\mathcal O_E`$ for the generator of the different of $`E/\mathbb Q`$ supplied by $`S`$, and let $`\iota:E\to\mathbb A_{E,f}`$ be the diagonal embedding into the ring of finite adeles.

We write $`\psi_S`$ for the complex-valued additive character given for every $`x\in\mathbb A_{E,f}`$ by

```math
\psi_S(x)=\psi_f\bigl(-\iota(\varpi^{-1})x\bigr),
```

where the inverse is taken in $`E`$ and the value of the [standard circle-valued character](../library/tate_fourier_analysis/definitions/lib_standard_additive_character_adeles.md) $`\psi_f`$ of $`\mathbb A_{E,f}`$ is included into $`\mathbb C`$. Explicitly, for any $`a\in E`$ such that $`-\iota(\varpi^{-1})x-\iota(a)`$ is integral at every finite place,

```math
\psi_S(x)=\exp\bigl(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a)\bigr).
```

Such a representative exists for every $`x`$, and the value is independent of its choice. The character consists of this function together with the identities $`\psi_S(0)=1`$ and $`\psi_S(x+y)=\psi_S(x)\psi_S(y)`$ for all $`x,y\in\mathbb A_{E,f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L142-L142)

```lean
/-- The additive character x ↦ ψ_f(−x/ϖ) of the finite adeles of E, with values in ℂ. -/
def selfDualChar := (Circle.coeHom.compAddChar (ψf E)).mulShift ↑(-S.ϖ.val⁻¹)
```
