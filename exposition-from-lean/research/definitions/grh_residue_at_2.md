---
type: definition
title: "Reduction at a selected finite place of a product of local integer rings"
status: draft
depends_on: [grh_fin_place, grh_loc_prod_2]
uses_definitions: [grh_fin_place, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "residueAt"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "75-77"
  statement_hash: "b8778b19ee39"
  proof_hash: "7807e306f255"
---

## Statement

Let $`E`$ be a number field, let $`P`$ be a finite set of finite places of $`E`$, and let $`i\in P`$. The finite places are the nonzero prime ideals of the ring of integers of $`E`$. For each $`w\in P`$, write $`E_w`$ for the completion of $`E`$ at $`w`$ and $`\mathcal O_w`$ for its valuation ring. The distinguished integer subring of $`\prod_{w\in P} E_w`$ is $`\prod_{w\in P}\mathcal O_w`$, consisting of the tuples whose every coordinate is integral in its local field. Write $`\mathfrak m_i`$ for the maximal ideal of $`\mathcal O_i`$ and $`k_i=\mathcal O_i/\mathfrak m_i`$ for its [residue field](grh_res_field.md).

The reduction construction assigns to $`i`$ the unital ring homomorphism

```math
\mathrm{res}_i\colon \prod_{w\in P}\mathcal O_w\longrightarrow k_i,
\qquad (x_w)_{w\in P}\longmapsto x_i+\mathfrak m_i.
```

Its underlying function is coordinate evaluation at $`i`$, restricted to the integer subring so that it takes values in $`\mathcal O_i`$, followed by the quotient map to $`k_i`$. Both maps preserve zero, one, addition, and multiplication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L75-L77)

```lean
/-- The ring map from the integers of ∏_{w∈P} E_w to the residue field at the place i of P. -/
def residueAt {E : Type} [Field E] [NumberField E] {P : Finset (FinPlace E)} (i : P) :
    O (F := LocProd P) →+* ResField i.1 :=
  (residue _).comp ((evalRingHom ..).restrict _ _ (by aesop))
```
