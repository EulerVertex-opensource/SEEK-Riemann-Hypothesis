---
type: lemma
title: "Adelic extension of the split-level diagonal matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_split_level_diag_n, grh_init_index, grh_data_n_2, grh_non_induced_places, grh_parameters_2, grh_data_2, grh_data_e, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.adeleExtension_map_diagN"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "78-82"
  statement_hash: "59bfff993a2f"
  proof_hash: "a355cab8877e"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) over $`P`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$, $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md), and $`\Phi_\tau:E\to\mathbb C`$ for the chosen complex embedding at an infinite place $`\tau`$ of $`E`$. Choose a ring homomorphism $`\iota_N:\mathbb C\to\mathbb C_N`$, where $`\mathbb C_N`$ is the field of $`N`$-adic complex numbers. For each infinite place $`\tau`$ let $`u_\tau=w_{\iota_N\circ\Phi_\tau}`$ be the finite place induced by the embedding $`\iota_N\circ\Phi_\tau`$, and let $`S_N=\{\overline{u_\tau}:\tau\text{ an infinite place of }E\}`$ be the set of [complex conjugates of the induced places](../definitions/grh_non_induced_places.md), with the bar denoting CM conjugation on finite places. Assume that $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$: $`S_N`$ is disjoint from its conjugate, each $`w\in S_N`$ has residue-field order $`N`$ and $`N`$ as a uniformizer, and the finite places dividing $`N`$ are exactly those in $`S_N\cup\overline{S_N}`$.

For every $`j\in\mathbb N`$, every finite subset $`Q`$ of the finite places of $`E`$, and every infinite place $`\tau`$ of $`E`$, put $`I_j=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$, where $`\mathrm{Fin}(n_j-1)=\{0,\dots,\max\{n_j-1,0\}-1\}`$ is the set of [initial basis indices](../definitions/grh_init_index.md) and $`n_j=k+j(t+1)`$ is the rank of $`D`$ at stage $`j`$. Write $`A_{j,Q}=\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_Q)`$ for the [diagonal matrix at the selected split-level places](../definitions/grh_is_split_level_diag_n.md) in $`\mathrm{GL}_{I_j}(\prod_{w\in S_N}E_w)`$, with entries $`1`$ on the first summand and with last entry having component $`N`$ at $`w\in S_N\cap Q`$ and $`1`$ at $`w\in S_N\setminus Q`$. Let $`g_{j,Q}`$ be the underlying general linear matrix of the image of $`A_{j,Q}`$ under the split-level homomorphism $`\iota_{S_N}`$ into the finite adelic unitary group. This homomorphism is the product of the [local split-place homomorphisms](../definitions/grh_at_split.md) applied to the corresponding components at $`w\in S_N`$. Let $`c`$ be CM conjugation on $`E`$ and let $`\sigma_\tau=\iota_N\circ\Phi_\tau\circ c`$ be the weight embedding $`\iota_N\circ\overline{\Phi}_\tau`$. Then applying the [adelic extension](../definitions/grh_adele_extension.md) $`\hat\sigma_\tau:\mathbb A_{E,f}\to\mathbb C_N`$ of $`\sigma_\tau`$ entrywise to $`g_{j,Q}`$ gives the diagonal matrix in $`\mathrm{GL}_{I_j}(\mathbb C_N)`$ with entries $`1`$ on the first summand and with entry at $`*`$ equal to $`N`$ if $`\overline{u_\tau}\in Q`$, and $`1`$ otherwise. Here $`N`$ in a matrix entry denotes its natural-number image in the coefficient field.

## Proof

Fix $`j`$, $`Q`$, and $`\tau`$, and set $`w=\overline{u_\tau}`$. By the complex conjugation of the finite place induced by an embedding, the finite place induced by $`\sigma_\tau=(\iota_N\circ\Phi_\tau)\circ c`$ is $`w`$. By the definition of $`S_N`$, we have $`w\in S_N`$. The split-level hypothesis gives $`\overline v\notin S_N`$ for every $`v\in S_N`$, as required to apply the recovery of a prescribed local component at a split place to $`S_N`$.

By the definition of $`\iota_{S_N}`$, the finite adelic unitary element is obtained by applying the homomorphism attached to the split places of $`S_N`$ to the family of matrices formed by evaluating $`A_{j,Q}`$ in each factor $`E_v`$ for $`v\in S_N`$. The recovery of local components says that its component at $`w`$ is precisely the member of that family indexed by $`w`$. Thus evaluating the underlying matrix $`g_{j,Q}`$ at $`w`$ gives the diagonal matrix over $`E_w`$ whose entries on the first summand are $`1`$ and whose entry at $`*`$ is $`N`$ for $`w\in Q`$ and $`1`$ for $`w\notin Q`$.

By definition, $`\hat\sigma_\tau`$ is evaluation at its induced place $`w`$ followed by the chosen continuous extension $`E_w\to\mathbb C_N`$ from the extension of a number field embedding to the completion at its induced finite place. Applying this composite to a general linear matrix therefore applies the extension entrywise to the component just computed. A unital ring homomorphism preserves $`0`$, $`1`$, and natural-number images, so every off-diagonal entry remains zero and each diagonal entry has the asserted value. Since $`N`$ is prime and $`\mathbb C_N`$ has characteristic zero, its image is nonzero, so the stated diagonal entries are units. Equality of the underlying matrices gives equality in the general linear group.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L78-L82)

```lean
lemma Data.adeleExtension_map_diagN j S τ : .map (adeleExtension (weightEmbedding ιₚ τ))
  (l.embedGL (diagN (D.InitIndex j) S)).1 = diagGL (ite ·.isLeft 1
  (ite (star (inducedPlace τ) ∈ S) (.mk0 ↑D.N out) 1)) := congr($(atPlace_atSplits star_notMem _
  ⟨_, by simp [nonInducedPlaces, inducedPlace, placeOfEmb_comp_star]⟩).map _).trans
  (by simp [diagN, inducedPlace, placeOfEmb_comp_star, Units.ext_iff]; aesop)
```
