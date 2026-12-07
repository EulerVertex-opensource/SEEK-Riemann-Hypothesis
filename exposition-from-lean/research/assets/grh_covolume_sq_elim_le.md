---
type: lemma
title: "Squared covolume bound after adjoining forms with bounded squared norms"
status: draft
source:
  kind: note
depends_on: [lib_fischer_inequality, grh_pos_semidef_pairing_matrix, grh_covolume_sq_le]
uses_definitions: [grh_covolume_sq, grh_cm_type_2, grh_level_places, grh_place_at, grh_level_form, grh_pairing_matrix, grh_level_of_2, grh_gram_form, grh_norm_sq_at, grh_weyl_norm_sq]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.covolumeSq_elim_le"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "237-239"
  statement_hash: "2d8f3bfb398f"
  proof_hash: "ba5615ad6f76"
---

## Statement

Let $`E`$ be a [CM number field equipped with a choice of complex embedding for each infinite place](../definitions/grh_cm_type_2.md), let $`n`$ and $`J`$ be finite types, and let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) on $`E`$, with [combined family of places](../definitions/grh_place_at.md) $`w_i`$. Write $`k_{w_i}`$ for the residue field at $`w_i`$. Fix a subgroup
```math
H\leq\prod_i\mathrm{GL}_n(k_{w_i}),
```
a multiplicative monoid homomorphism $`\chi:H\to\mathbb C`$, and functions $`\kappa:V_E^\infty\to\mathbb N\to\mathbb N`$ and $`e:V_E^\infty\to\mathbb Z`$. Write $`\mathcal L=\mathcal A_{\kappa,e}`$ for the space of [level forms](../definitions/grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$.

For every field automorphism $`\sigma:\mathbb C\simeq\mathbb C`$, family $`y:J\to\mathcal L`$, real numbers $`V,\beta`$, natural number $`m`$, and family $`z:\{0,\ldots,m-1\}\to\mathcal L`$, suppose that
```math
\forall a\in\{0,\ldots,m-1\},\qquad \|z_a\|_\sigma^2\leq \exp(\beta).
```
If $`\mathrm{covol}_\sigma(y)\leq\exp(V)`$, then
```math
\mathrm{covol}_\sigma(y\oplus z)\leq\exp(V+m\beta).
```
Here $`y\oplus z`$ is the family on the disjoint union $`J\sqcup\{0,\ldots,m-1\}`$ restricting to $`y`$ and $`z`$ on its two summands. For a finite family $`u`$, set
```math
P_\sigma(u)=\mathsf M_\sigma(u),\qquad
\mathrm{covol}_\sigma(u)=|\det P_\sigma(u)|,
```
where $`\mathsf M_\sigma(u)`$ is the [pairing matrix](../definitions/grh_pairing_matrix.md) of $`u`$ for the constant family of automorphisms $`\sigma`$, and $`\mathrm{covol}_\sigma`$ is the [squared covolume](../definitions/grh_covolume_sq.md). Its $`(i,j)`$ entry is the standard class sum at the [level](../definitions/grh_level_of_2.md) $`K`$ attached to $`(w_i)`$ and $`H`$ of the [Gram form](../definitions/grh_gram_form.md) $`\langle\sigma\circ u_i(g),\sigma\circ u_j(g)\rangle_{G_{n,\kappa}}`$. The quantity $`\|f\|_\sigma^2`$ is the [squared Gram norm](../definitions/grh_norm_sq_at.md): the class sum over the rational points $`\Gamma_{I_n,f}`$ at this same level of the [Weyl squared norm](../definitions/grh_weyl_norm_sq.md) $`\|\sigma\circ f(g)\|_{G_{n,\kappa}}^2`$. The product $`m\beta`$ uses $`m`$ viewed as a real number. Empty families are allowed, with determinant of the empty matrix equal to $`1`$.

## Proof

Each entry of the pairing matrix depends only on the two forms it pairs. So, with respect to the decomposition $`J\sqcup\{0,\ldots,m-1\}`$, the matrix $`A=P_\sigma(y\oplus z)`$ has diagonal blocks $`B=P_\sigma(y)`$ and $`D=P_\sigma(z)`$. By [positive semidefiniteness of the pairing matrix](grh_pos_semidef_pairing_matrix.md), $`A`$ is Hermitian positive semidefinite, and so are its principal blocks $`B`$ and $`D`$. This satisfies the hypothesis of [Fischer's inequality](../library/horn_matrix_analysis/assets/lib_fischer_inequality.md). All three determinants are nonnegative reals, so Fischer's inequality gives
```math
\mathrm{covol}_\sigma(y\oplus z)=\det A\le\det B\,\det D=\mathrm{covol}_\sigma(y)\mathrm{covol}_\sigma(z).
```
By hypothesis $`\mathrm{covol}_\sigma(y)\le\exp(V)`$, and by [Hadamard's bound for the squared covolume](grh_covolume_sq_le.md) $`\mathrm{covol}_\sigma(z)\le\exp(m\beta)`$. Both factors are nonnegative, so $`\mathrm{covol}_\sigma(y\oplus z)\le\exp(V)\exp(m\beta)=\exp(V+m\beta)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L237-L239)

```lean
lemma covolumeSq_elim_le (h : covolumeSq y σ ≤ exp V) : covolumeSq (y ⊕ᵥ z) σ ≤
  exp (V + k * β) := by grw [exp_add, ← h, ← covolumeSq_le hz]; exacts
  [fischer_det_inequality posSemidef_pairingMatrix, norm_nonneg _]
```
