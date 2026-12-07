---
type: lemma
title: "Finite order of the product of tame character values on determinants"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_aux_pair_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.isOfFinOrder_prod_psi_det"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "59-61"
  statement_hash: "9054cb5c11a3"
  proof_hash: "ee6c63ebe6c1"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`r`$ and $`n`$ be finite index sets, and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`I_{\mathrm{ch}}`$ for its finite set of chosen indices, $`w^{\mathrm{ch}}_i`$ for the associated chosen finite places, and $`k_{w^{\mathrm{ch}}_i}`$ for the residue field of the completion of $`E`$ at $`w^{\mathrm{ch}}_i`$. For each finite place $`w`$, write $`\psi_w\colon k_w\to\mathbb C`$ for the multiplicative character supplied by $`O`$. For every family $`g=(g_i)_{i\in I_{\mathrm{ch}}}`$ with $`g_i\in\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$, where the matrices have rows and columns indexed by $`r`$, the complex number
```math
\prod_{i\in I_{\mathrm{ch}}}\psi_{w^{\mathrm{ch}}_i}(\det g_i)
```
has finite multiplicative order.

## Proof

For each $`i\in I_{\mathrm{ch}}`$, the determinant of the underlying matrix of $`g_i`$ is a unit in $`k_{w^{\mathrm{ch}}_i}`$. Indeed, multiplicativity of the determinant gives $`\det(g_i)\det(g_i^{-1})=\det(1)=1`$. The residue field $`k_{w^{\mathrm{ch}}_i}`$ is finite. Set $`m_i=|k_{w^{\mathrm{ch}}_i}^{\times}|`$. By Lagrange’s theorem in the finite group $`k_{w^{\mathrm{ch}}_i}^{\times}`$, we have $`(\det g_i)^{m_i}=1`$. Since $`\psi_{w^{\mathrm{ch}}_i}`$ preserves multiplication and the identity, it follows that
```math
\psi_{w^{\mathrm{ch}}_i}(\det g_i)^{m_i}=\psi_{w^{\mathrm{ch}}_i}((\det g_i)^{m_i})=1.
```
Set $`M=\prod_{i\in I_{\mathrm{ch}}}m_i`$. Each $`m_i`$ is positive, so $`M`$ is positive and is divisible by every $`m_i`$. Each character value therefore has $`M`$-th power $`1`$. By commutativity of multiplication in $`\mathbb C`$,
```math
\left(\prod_{i\in I_{\mathrm{ch}}}\psi_{w^{\mathrm{ch}}_i}(\det g_i)\right)^M
=\prod_{i\in I_{\mathrm{ch}}}\psi_{w^{\mathrm{ch}}_i}(\det g_i)^M=1.
```
If $`I_{\mathrm{ch}}`$ is empty, both the original product and $`M`$ are $`1`$ by the empty-product convention. In all cases a positive power of the product is $`1`$, as required.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L59-L61)

```lean
lemma AuxPair.isOfFinOrder_prod_psi_det (g : O.ChosenGL r) :
  IsOfFinOrder (∏ i, O.ψ _ (g i).1.det) :=
  (CommMonoid.torsion _).prod_mem fun _ _ ↦ isOfFinOrder _ (by simp [IsUnit.isOfFinOrder])
```
