---
type: lemma
title: "Triviality of a character on the local Artin image"
status: draft
source:
  kind: note
depends_on: [lib_local_reciprocity_law, grh_range_abelian_lift_artin_at]
uses_definitions: [grh_artin_at, grh_is_pro_galois, grh_place_over, grh_to_hom]
tags: [lean, lean-source-deps, grh-lean, native, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "IsPlaceOver.artinAt_trivial_iff_decompGroup_le"
  module: "Lib.ClassField.Global.AlbertBrauerHasseNoether"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/AlbertBrauerHasseNoether.lean"
  lines: "116-118"
  statement_hash: "51a2d912c508"
  proof_hash: "e0a219ff0a3b"
---

## Statement

Let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$, let $`K`$ be a number field with a chosen embedding into $`\Omega`$, and let $`\Gamma`$ be a group equipped with a topology. Let $`A`$ be a valuation subring of $`\Omega`$, let $`v`$ be a nonzero prime ideal of $`\mathcal O_K`$, and let $`\chi\colon\Gamma\to\mathbb Q/\mathbb Z`$ be a continuous character with discrete target. Assume that $`A`$ lies over $`v`$, meaning that the maximal ideal of $`A`$ contracts to $`v`$ in $`\mathcal O_K`$.

Equip $`\Omega`$ with an action of $`\Gamma`$ by field automorphisms making $`\Gamma`$ a [profinite Galois group](../definitions/grh_is_pro_galois.md) of $`\Omega/K`$. Thus $`\Omega/K`$ is Galois, $`\Gamma`$ acts faithfully on $`\Omega`$ with fixed field $`K`$, $`\Gamma`$ is a compact, totally disconnected topological group, and the stabilizer of every element of $`\Omega`$ is open. Write $`D_A=\{g\in\Gamma\mid g(A)=A\}`$ for the decomposition group and $`\Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}`$. Let $`\chi^{\mathrm{ab}}\colon\Gamma^{\mathrm{ab}}\to\mathbb Q/\mathbb Z`$ be the induced character and $`\mathrm{Art}_v\colon K_v^\times\to\Gamma^{\mathrm{ab}}`$ the [local Artin homomorphism](../definitions/grh_artin_at.md), where $`K_v`$ is the completion of $`K`$ at $`v`$. This map uses the [chosen place](../definitions/grh_place_over.md) $`A_v`$ over $`v`$ and the map on topological abelianizations induced by inclusion of its decomposition group in $`\Gamma`$. Then

```math
\bigl(\forall x\in K_v^\times,\ \chi^{\mathrm{ab}}(\mathrm{Art}_v(x))=0\bigr)
\quad\Longleftrightarrow\quad D_A\subseteq\ker\chi.
```

Here $`\mathbb Q/\mathbb Z`$ is written additively, so its $`0`$ is the identity element $`1`$ of $`\mathbb Q/\mathbb Z`$ written multiplicatively, and $`\ker\chi`$ is the kernel of $`\chi`$.

## Proof

The classical input is the [local reciprocity law](../library/neukirch_algebraic_number_theory/assets/lib_local_reciprocity_law.md), through [the image of the local Artin homomorphism](grh_range_abelian_lift_artin_at.md) under $`\chi`$, which already handles the change from the chosen place $`A_v`$ to the given $`A`$. The condition on the left says that the subgroup $`\mathrm{im}(\chi^{\mathrm{ab}}\circ\mathrm{Art}_v)`$ of $`\mathbb Q/\mathbb Z`$ is trivial. By the cited image formula, this subgroup equals $`\chi(D_A)`$. Hence the condition holds if and only if $`\chi(D_A)=0`$, that is, $`D_A\subseteq\ker\chi`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean#L116-L118)

```lean
lemma IsPlaceOver.artinAt_trivial_iff_decompGroup_le : (∀ x, abelianLift χ (artinAt Γ v x) = 1) ↔
  decompGroup Γ A ≤ ker χ := by
  simp [← Subgroup.map_eq_bot_iff, ← h.range_abelianLift_artinAt, SetLike.ext'_iff]
```
