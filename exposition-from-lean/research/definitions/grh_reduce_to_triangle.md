---
type: definition
title: "Reduction from the grid residue ring to the triangle residue ring"
status: draft
depends_on: [grh_grid_modulus, grh_triangle_modulus, grh_data_2, grh_m_fold_twist, grh_data_b1]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.reduceToTriangle"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "137-140"
  statement_hash: "e77fd876e49e"
  proof_hash: "850063492d0f"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be [admissible data](grh_data_2.md) for $`P`$, let $`\vartheta\in\mathrm{Twist}^{(m)}`$ be an $`m`$-fold [twist](grh_m_fold_twist.md) of $`D`$, and let $`z\in\{\mathrm{false},\mathrm{true}\}`$. Let $`E`$ be the CM field of $`D`$ and $`R=\mathcal O_E`$. Let $`M`$ be the product of the chosen prime ideals above the level primes $`g`$ of $`D`$, let $`Q(\vartheta)`$ be the product of the prime ideals at the places of the twist, and write $`b_1`$ for the [exponent](grh_data_b1.md) $`b_1`$ of $`D`$ and $`\mathfrak b=M^{b_1}`$. The ideal of the [grid modulus](grh_grid_modulus.md) is $`\mathfrak m_\vartheta=\mathfrak b Q(\vartheta)`$. The ideal of the [triangle modulus](grh_triangle_modulus.md) is

```math
\mathfrak m^{\triangle}_{z,\vartheta}=\begin{cases}
M Q(\vartheta),&z=\mathrm{false},\\
\mathfrak b,&z=\mathrm{true}.
\end{cases}
```

The false branch uses the original twist with exponent $`1`$. The true branch uses the trivial twist, whose place product is the unit ideal, with exponent $`b_1`$. We write $`a\mapsto a\bmod\mathfrak m^{\triangle}_{z,\vartheta}`$ for the ring homomorphism

```math
R/\mathfrak m_\vartheta\longrightarrow R/\mathfrak m^{\triangle}_{z,\vartheta},\qquad a+\mathfrak m_\vartheta\longmapsto a+\mathfrak m^{\triangle}_{z,\vartheta}\quad(a\in R).
```

This is the map of quotient rings induced by the inclusion $`\mathfrak m_\vartheta\subseteq\mathfrak m^{\triangle}_{z,\vartheta}`$. In the false branch, $`b_1\ge 1`$ gives $`M^{b_1}\subseteq M`$, and multiplication by $`Q(\vartheta)`$ preserves the inclusion. In the true branch, $`Q(\vartheta)\subseteq R`$, so $`\mathfrak b Q(\vartheta)\subseteq\mathfrak b`$. These inclusions make the residue-class formula well-defined.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L137-L140)

```lean
/-- Reduction from the residue ring of `Data.gridModulus` = 𝔟Q to that of `Data.triangleModulus`,
which is MQ for z false and 𝔟 = M^{b₁} for z true, M the product of the chosen places. -/
noncomputable abbrev reduceToTriangle z := Ideal.Quotient.factor
    (z.rec (Ideal.mul_mono_left (Ideal.pow_le_pow_right NeZero.one_le)) (Ideal.mul_mono_right
    (by with_unfolding_all use Ideal.le_of_dvd (one_dvd _))) : (gridModulus ϑ).ideal ≤
  (triangleModulus z ϑ).ideal)
```
