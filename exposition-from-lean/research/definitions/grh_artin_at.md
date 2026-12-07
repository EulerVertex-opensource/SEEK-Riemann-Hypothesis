---
type: definition
title: "Local Artin homomorphism into the topological abelianization"
status: draft
depends_on: [grh_local_artin, grh_place_over, lib_local_global_artin_maps, grh_is_pro_galois, grh_is_local_artin_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "artinAt"
  module: "Lib.General.Groups.ArtinDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Groups/ArtinDefs.lean"
  lines: "100-103"
  statement_hash: "be6a37dbaf97"
  proof_hash: "22a4aa01a07c"
uses_definitions: [grh_fin_place]
---

## Statement

Let $`K`$ be a number field, let $`\Omega`$ be the fixed algebraic closure of $`\mathbb Q`$ equipped with a $`K`$-algebra structure, and let $`\Gamma`$ be a group with a topology and an action on $`\Omega`$ by semiring automorphisms. Assume that $`\Gamma`$ is a [profinite Galois group](grh_is_pro_galois.md) of $`\Omega/K`$. This requires that $`\Omega/K`$ be Galois, that $`\Gamma`$ act faithfully on $`\Omega`$ with fixed field $`K`$, that $`\Gamma`$ be a compact, totally disconnected topological group, and that the stabilizer of every $`x\in\Omega`$ be open.

For a finite place $`v\in\Sigma_f`$ of $`K`$, viewed as a nonzero prime ideal of $`\mathcal O_K`$, let $`K_v`$ be the completion at $`v`$. Let $`A_v`$ be the [valuation subring](grh_place_over.md) of $`\Omega`$ chosen over $`v`$ by Hilbert's $`\varepsilon`$-operator using the condition that, for every $`x\in\mathcal O_K`$, the valuation of the image of $`x`$ in $`\Omega`$ is less than $`1`$ exactly when $`x\in v`$. Let $`D_{A_v}=\{g\in\Gamma:g(A_v)=A_v\}`$ be its decomposition group, with the subspace topology, and for a topological group $`H`$ write $`H^{\mathrm{ab}}=H/\overline{[H,H]}`$ for its topological abelianization, where the closure is taken in $`H`$.

Let $`\mathrm{Art}_{K_v}=\mathrm{Art}_{K_v,A_v}`$ be the [local Artin map](grh_local_artin.md), the homomorphism $`K_v^\times\to D_{A_v}^{\mathrm{ab}}`$ chosen by Hilbert's $`\varepsilon`$-operator among those satisfying the [defining identity for a local Artin homomorphism](grh_is_local_artin_2.md) for the group $`D_{A_v}`$, its fixed field $`\Omega^{D_{A_v}}`$, and the valuation subring $`A_v`$, applied to the composite $`K^\times\to K_v^\times\xrightarrow{\mathrm{Art}_{K_v}}D_{A_v}^{\mathrm{ab}}`$. Each $`\varepsilon`$-choice returns a witness when its condition has one and an unspecified element of the relevant set otherwise. The defining identity uses the negative sign in the character formula for local reciprocity.

The inclusion $`D_{A_v}\hookrightarrow\Gamma`$ induces $`\bar\iota_v:D_{A_v}^{\mathrm{ab}}\to\Gamma^{\mathrm{ab}}`$ by sending the class of $`d\in D_{A_v}`$ to its class in $`\Gamma`$. It sends commutators into commutators and, by continuity, sends their closure into the closure of the commutator subgroup of $`\Gamma`$. We write $`\mathrm{Art}_v`$ for the composite:

```math
\mathrm{Art}_v=\bar\iota_v\circ\mathrm{Art}_{K_v}\colon K_v^\times\longrightarrow \Gamma^{\mathrm{ab}}=\Gamma/\overline{[\Gamma,\Gamma]}.
```

## Relation to the standard definition

Identify $`\Gamma`$ with $`G_K`$ and take the place of $`\Omega`$ above $`v`$ to be the chosen $`A_v`$. Then $`\mathrm{Art}_v`$ is the local Artin map $`\mathrm{Art}_v`$ of [Local and global Artin maps of a number field](../library/neukirch_algebraic_number_theory/definitions/lib_local_global_artin_maps.md) composed with the inversion $`\sigma\mapsto\sigma^{-1}`$ of $`\Gamma^{\mathrm{ab}}`$. This is the geometric normalization mentioned at the end of that definition, and the inversion comes from the negative sign in the defining identity of the [local Artin map](grh_local_artin.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Groups/ArtinDefs.lean#L100-L103)

```lean
/-- The local Artin map K_v^× → Γ^ab: the Artin map to the abelianised decomposition group of
the chosen place above v, followed by the map induced by inclusion. -/
noncomputable def artinAt (v : FinPlace K) :=
  (QuotientGroup.map _ (_root_.commutator Γ).topologicalClosure
  (decompGroup ..).subtype (Set.MapsTo.closure (map_derivedSeries_le_derivedSeries _ 1 ⟨·, ·, rfl⟩)
  (by fun_prop))).comp (localArtin Γ (placeOver v) v)
```
