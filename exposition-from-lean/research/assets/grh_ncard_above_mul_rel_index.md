---
type: lemma
title: "The number of places above a finite place times the relative decomposition-group index"
status: draft
source:
  kind: note
depends_on: [lib_hilbert_ramification_galois, grh_ramification_in_tower]
uses_definitions: [grh_is_pro_galois, grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.ncard_above_mul_relIndex"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "91-93"
  statement_hash: "98d43fda20af"
  proof_hash: "42caf0f1f991"
---

## Statement

Fix an algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`\Gamma`$ be a group equipped with a topology, let $`K`$ be a number field with a chosen embedding into $`\Omega`$, let $`A`$ be a valuation subring of $`\Omega`$, and let $`v`$ be a finite place of $`K`$. Let $`L`$ be a number field with a chosen embedding into $`\Omega`$ and a $`K`$-algebra structure. Assume that $`A`$ lies over $`v`$, meaning that its maximal ideal pulls back to $`v`$ in $`\mathcal O_K`$.

Suppose $`\Gamma`$ acts on $`\Omega`$ by field automorphisms and is a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$ for this action. Let $`U`$ be a subgroup of $`\Gamma`$. Assume that $`L/K`$ is Galois, that the maps $`K\to L\to\Omega`$ compose to the chosen embedding of $`K`$, that $`U`$ is open in $`\Gamma`$, and that $`U`$ with its induced topology and restricted action is a profinite Galois group of $`\Omega/L`$. Here being a profinite Galois group comprises faithfulness of the specified action with the indicated fixed field, the Galois property of the extension, the compact and totally disconnected topological group axioms, and openness of the stabilizer of each element of $`\Omega`$.

Write $`D_A=\{\gamma\in\Gamma\mid\gamma A=A\}`$ for the decomposition group. For a finite place $`u`$ of $`L`$, write $`u|_K`$ for the place below $`u`$, the contraction of its nonzero prime ideal to $`\mathcal O_K`$. Then

```math
\#\{u\text{ a finite place of }L\mid u|_K=v\}\,[D_A:D_A\cap U]=[L:K].
```

The place count is the cardinality of the set, and the relative index counts the left cosets of $`D_A\cap U`$ in $`D_A`$. Both counts are taken in $`\mathbb N`$ with the convention that an infinite set has count zero.

## Proof

This is the formula $`n=efr`$ of [Hilbert's ramification theory](../library/neukirch_algebraic_number_theory/assets/lib_hilbert_ramification_galois.md), with the decomposition group taken in $`\Gamma`$ rather than in $`\mathrm{Gal}(L/K)`$; the identification of $`[D_A:D_A\cap U]`$ with $`ef`$ is [ramification in the tower](grh_ramification_in_tower.md).

Valuation rings are integrally closed, so $`A\supseteq\mathcal O_L`$, and $`\mathfrak m_A\cap\mathcal O_L`$ is a prime ideal of $`\mathcal O_L`$ whose contraction to $`\mathcal O_K`$ is $`\mathfrak p_v\ne0`$. It is therefore a finite place $`u_0`$ of $`L`$, $`A`$ lies over $`u_0`$, and $`u_0|_K=v`$. Ramification in the tower, applied to $`A`$, $`U`$ and $`u_0`$, gives $`[D_A:D_A\cap U]=ef`$, where $`e`$ and $`f`$ are the ramification index and residue degree of $`u_0`$ over $`v`$. Since $`L/K`$ is Galois, [the place count](../library/neukirch_algebraic_number_theory/assets/lib_hilbert_ramification_galois.md) for $`u_0`$ gives $`\#\{u:u|_K=v\}\cdot ef=[L:K]`$. Substituting the first equality into the second proves the statement.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L91-L93)

```lean
lemma IsPlaceOver.ncard_above_mul_relIndex : {u : FinPlace L | u.below K =
  v}.ncard * U.relIndex (decompGroup Γ A) = finrank K L := h.exists_above.elim fun u H ↦
  .trans (by grind [h.ramification_in_tower U H.1]) u.ncard_above_mul_ef_eq_finrank
```
