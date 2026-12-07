---
type: definition
title: "Splitting character of a CM number field"
status: draft
depends_on: [grh_hecke_char]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SplittingChar"
  module: "Lib.General.NumberTheory.UpsilonValues"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/UpsilonValues.lean"
  lines: "22-25"
  statement_hash: "5dd2c60f807a"
  proof_hash: "47f3ba35e68f"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding $`\Phi_w\colon E\hookrightarrow\mathbb C`$ inducing each infinite place $`w`$ of $`E`$. Write an idele $`x\in\mathbb A_E^\times`$ as $`((x_w)_{w\mid\infty},x_f)`$, with one complex coordinate for each infinite place and finite component $`x_f`$. Let $`\widehat{\mathcal O}_E`$ be the subring of the finite adeles whose component at every finite place $`v`$ belongs to the ring of integers of the completion $`E_v`$. Write $`\bar x`$ for conjugation on ideles.

A splitting character $`\upsilon`$ of $`E`$ consists of a continuous group homomorphism $`\upsilon\colon\mathbb A_E^\times\to S^1`$, where $`S^1=\{z\in\mathbb C:|z|=1\}`$, that takes the value $`1`$ on every principal idele from $`E^\times`$ (so $`\upsilon`$ is a [unitary Hecke character](grh_hecke_char.md) in $`\widehat{C}_E`$), and it is required that the following two properties hold.

1. For every idele $`x`$, if $`x_f`$ lies in the image of $`\widehat{\mathcal O}_E^{\times}`$ in the finite idele group, then, viewing $`\upsilon(x)`$ as a complex number,

   $`\displaystyle \upsilon(x)=\prod_{w\mid\infty}\frac{x_w}{|x_w|}.`$

   The product runs over the infinite places of $`E`$. Each $`x_w`$ is nonzero because $`x`$ is an idele.

2. For every idele $`x`$,

```math
\upsilon(\bar x)=\upsilon(x)^{-1}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/UpsilonValues.lean#L22-L25)

```lean
/-- A splitting character: a continuous unitary character υ of the ideles of E, trivial on E^×,
with υ(x̄) = υ(x)⁻¹, and equal to ∏ x_τ/|x_τ| when x_f is a unit of Ô. -/
class SplittingChar where
  υ : HeckeChar E
  υ_unit x : x.map (.snd ..) ∈ (Ô E).units → υ.1 x = ∏ w, x.1.1 w / ‖x.1.1 w‖
  υ_star x : υ.1 (star x) = (υ.1 x)⁻¹
```
