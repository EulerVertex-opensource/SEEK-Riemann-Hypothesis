---
type: definition
title: "A chosen rational embedding into the cyclotomic field of order $N_1d$"
status: draft
depends_on: [grh_parameters_n1, grh_parameters_2, grh_cyclo_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.toCycloField"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "104-108"
  statement_hash: "ebda449f4fe6"
  proof_hash: "833af07ce506"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, put $`c=\lfloor\log_3 s\rfloor+5`$ and $`N_1=N_0\,3^c2^s`$. Here $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge 1`$ and is $`0`$ for $`s=0`$ by item 10 of the [total-function conventions](../definitions/grh_formalization_conventions.md). Set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`E=E(P,s)`$ be the chosen splitting field over $`K`$ of the cyclotomic polynomial $`\Phi_{N_1}`$. In the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$, write $`L=\mathbb Q(\zeta_{N_1d})`$ for the fixed field of the subgroup of $`\mathrm{Gal}(\Omega/\mathbb Q)`$ that fixes every $`(N_1d)`$-th root of unity.

The definition gives a specific $`\mathbb Q`$-algebra embedding $`E\hookrightarrow\mathbb Q(\zeta_{N_1d})`$. Let $`\xi`$ be the distinguished primitive $`(N_1d)`$-th root of unity of the cyclotomic extension $`L/\mathbb Q`$. Equip $`L`$ with the $`K`$-algebra structure induced by the quadratic Gauss sum embedding applied to the primitive $`d`$-th root $`\xi^{N_1}`$. This embedding of $`K`$ sends $`i\sqrt d`$ to the quadratic Gauss sum formed from the quadratic character modulo $`d`$ and the additive character $`a\mapsto (\xi^{N_1})^a`$ on $`\mathbb Z/d\mathbb Z`$. With this $`K`$-algebra structure, $`\Phi_{N_1}`$ splits in $`L`$ because $`\xi^d`$ is a primitive $`N_1`$-th root and the roots of $`\Phi_{N_1}`$ are the primitive $`N_1`$-th roots. Since $`E`$ is the splitting field of $`\Phi_{N_1}`$ over $`K`$, this splitting ensures that a $`K`$-algebra embedding $`E\hookrightarrow L`$ exists. For each $`(P,s)`$, fix one such embedding $`j_{P,s}`$. The defining map is $`j_{P,s}`$ viewed over $`\mathbb Q`$ by restriction of scalars.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L104-L108)

```lean
/-- A chosen ℚ-algebra embedding of E = K(ζ), ζ of order N₁, into the cyclotomic field
ℚ(ζ_{N₁d}). -/
def toCycloField {P s} : E P s →ₐ[ℚ] cycloField (P.N₁ s * P.d) :=
  have hζ := zeta_spec (P.N₁ s * _) ℚ (cycloField (P.N₁ s * P.d))
  let := (QuadField.nonempty_algHom_of_isPrimitiveRoot P.d (hζ.pow one_le rfl)).toAlgebra
  (SplittingField.lift _ (by simp [cyclotomic_eq_prod_X_sub_primitiveRoots (hζ.pow one_le
    (mul_comm ..))])).toRatAlgHom
```
