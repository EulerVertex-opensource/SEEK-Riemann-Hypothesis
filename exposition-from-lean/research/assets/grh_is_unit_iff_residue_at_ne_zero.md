---
type: lemma
title: "Unit criterion by reduction at each finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_residue_at_2, grh_fin_place, grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "isUnit_iff_residueAt_ne_zero"
  module: "Lib.ClassField.HeckeCharacter.LineParabolic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LineParabolic.lean"
  lines: "94-95"
  statement_hash: "41525bedb5d6"
  proof_hash: "df58e0f384ea"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`P`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$. For $`w\in P`$, write $`E_w`$ for the completion of $`E`$ at $`w`$, $`\mathcal O_w`$ for its ring of integers, and $`k_w=\mathcal O_w/\mathfrak m_w`$ for its [residue field](../definitions/grh_res_field.md), where $`\mathfrak m_w`$ is the maximal ideal of $`\mathcal O_w`$. Let $`R`$ be the ring of integers of $`\prod_{w\in P}E_w`$, namely the subring $`\prod_{w\in P}\mathcal O_w`$. For every $`u=(u_w)_{w\in P}\in R`$,
```math
u\in R^\times \quad\Longleftrightarrow\quad \forall w\in P,\ \overline{u_w}\ne 0\text{ in }k_w,
```
where $`\overline{u_w}`$ is the reduction of $`u_w`$ modulo $`\mathfrak m_w`$.

## Proof

The integer subring of the [product of the completions at the places](../definitions/grh_loc_prod_2.md) in $`P`$ is the intersection of the inverse images of the local integer subrings under the coordinate evaluations. Thus membership in $`R`$ means exactly that each coordinate lies in $`\mathcal O_w`$. The [reduction map](../definitions/grh_residue_at_2.md) at $`w`$ is evaluation at $`w`$ restricted to this subring, followed by the quotient map $`\mathcal O_w\to k_w`$.

If $`u`$ is a unit in $`R`$, take $`v\in R`$ with $`uv=1`$. At every $`w\in P`$ we have $`u_wv_w=1`$ in $`\mathcal O_w`$, so reduction gives $`\overline{u_w}\,\overline{v_w}=1`$ in $`k_w`$. Hence $`\overline{u_w}\ne 0`$.

Conversely, suppose $`\overline{u_w}\ne 0`$ for every $`w\in P`$. Then $`u_w\notin\mathfrak m_w`$. The ring $`\mathcal O_w`$ is local, so $`u_w`$ is a unit: if the principal ideal $`(u_w)`$ were proper, it would be contained in a maximal ideal, which by locality would have to be $`\mathfrak m_w`$. Taking the inverse of $`u_w`$ in $`\mathcal O_w`$ at each place gives a tuple $`v\in R`$ with $`u_wv_w=1`$ for every $`w\in P`$. Coordinatewise equality gives $`uv=1`$ in $`R`$, so $`u`$ is a unit. If $`P`$ is empty, the reduction condition is vacuous and the unique empty tuple is the multiplicative identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LineParabolic.lean#L94-L95)

```lean
@[simp] lemma isUnit_iff_residueAt_ne_zero {u} : IsUnit u ↔ ∀ i : P, residueAt i u ≠ 0 := by
  simp [residueAt, ResField, Subtype.ext_iff, isUnit_iff_exists_inv, skolem]; rfl
```
