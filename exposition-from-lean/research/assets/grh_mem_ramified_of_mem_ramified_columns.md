---
type: lemma
title: "Ramified columns give ramified vectors in the stage-zero non-induced representation"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_pi_places, grh_nat_cast_mem, grh_exists_embed_gl_scalar_eq_scalar_fin, grh_exists_central_gen, grh_exists_eq_sub_central_gen]
uses_definitions: [grh_ramified_columns, grh_ramified, grh_non_induced_rep, grh_data_x, grh_conj_embed_gl, grh_central_gen, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_non_induced_places, grh_is_split_level, grh_data_stage, grh_diag_point_n, grh_column, grh_pi_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.mem_ramified_of_mem_ramifiedColumns"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "103-108"
  statement_hash: "f67926b065ca"
  proof_hash: "92e39ea00900"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Let $`E`$ be the [CM field](../definitions/grh_data_e.md) of $`D`$ and $`N`$ the [prime level](../definitions/grh_data_n_2.md) of $`D`$. Fix an $`N`$-adic place of $`\mathbb C`$, given by a ring homomorphism $`\mathbb C\to\mathbb C_N`$. Let $`S_N`$ be the set of [conjugates of the finite places induced](../definitions/grh_non_induced_places.md) by composing this homomorphism with the embeddings in the CM type of $`E`$. Assume that $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, with split-level structure $`\Lambda`$. Thus $`S_N`$ is disjoint from its conjugate, every place in $`S_N`$ has residue field of order $`N`$ and uniformizer $`N`$, and the places dividing $`N`$ are exactly those in $`S_N\cup\overline{S_N}`$.

Let $`\mathcal A^{\mathrm{sm}}_0`$ be the [space of smooth algebraic forms](../definitions/grh_data_stage.md) on the stage-zero [basis index set](../definitions/grh_data_x.md) $`I_{X_0}`$ of weight $`(\kappa,0)`$, where $`\kappa`$ is the column count of $`D`$. Write $`F=\prod_{w\in S_N}E_w`$ and $`\mathcal O=\prod_{w\in S_N}\mathcal O_{E_w}`$. Let $`\rho=\pi^{\mathrm{nonind}}_0`$ be the [right-translation representation at the non-induced places](../definitions/grh_non_induced_rep.md), the representation of $`\mathrm{GL}_{I_{X_0}}(F)`$ on $`\mathcal A^{\mathrm{sm}}_0`$ by right translation through the split embedding followed by conjugation by the [diagonal element](../definitions/grh_diag_point_n.md) $`d_{N,0}`$.

If a column $`\phi`$ in the [space of level-invariant columns](../definitions/grh_column.md) $`\mathcal C_D`$ belongs to the [ramified column subspace](../definitions/grh_ramified_columns.md) $`\mathcal C_{\mathrm{ram}}`$, its underlying form $`\phi_V\in\mathcal A^{\mathrm{sm}}_0`$ is a [ramified vector](../definitions/grh_ramified.md) for $`\rho`$. Explicitly, for every $`w\in S_N`$ there exists $`x\in\mathcal O^\times`$ whose reduction by $`\Lambda`$ is $`1`$ in $`\mathbb Z/N\mathbb Z`$ at every $`v\in S_N`$ with $`v\ne w`$, and such that
```math
\phi_V\in\mathrm{im}\bigl(I-\rho(xI)\bigr),
```
where $`xI`$ is the scalar matrix viewed in $`\mathrm{GL}_{I_{X_0}}(F)`$ via the inclusion of integral matrices.

## Proof

Fix $`w\in S_N`$. Since [the level belongs to every prime ideal in the split set](grh_nat_cast_mem.md), the prime ideal corresponding to $`w`$ contains $`N`$. Let $`\mathcal P_\pi`$ be the set of [places dividing](../definitions/grh_pi_places.md) the chosen integer $`\pi`$. Since $`\mathcal P_\pi`$ [is a split level](grh_is_split_level_pi_places.md) at $`N`$, its last condition gives $`w\in\mathcal P_\pi`$ or $`\overline w\in\mathcal P_\pi`$. In the first case take $`a=w`$, and in the second take $`a=\overline w`$, in each case as an element of $`\mathcal P_\pi`$.

Set $`\nu=z_a^{\mathrm{ad}}`$, the [chosen integral norm-one finite adele](../definitions/grh_central_gen.md) at $`a`$. By its definition and [the existence of an integral norm-one finite adele generating the residue units](grh_exists_central_gen.md), this is a norm-one finite adele integral at every finite place, with component $`1`$ away from $`a`$ and $`\overline a`$. Since conjugation on places is involutive, $`\{a,\overline a\}=\{w,\overline w\}`$ in either case. Apply [the integral scalar lift at split level](grh_exists_embed_gl_scalar_eq_scalar_fin.md) at $`w`$ to $`\nu`$. It gives a unit $`x\in\mathcal O^\times`$ with reduction $`1`$ at every $`v\in S_N`$ distinct from $`w`$, and the split embedding sends the included scalar matrix $`xI`$ to the scalar matrix $`z=\nu\,1_{I_{X_0}}`$ in the finite adelic unitary group on $`I_{X_0}`$.

Since norm-one finite adelic scalar matrices commute with every finite adelic unitary matrix, $`z`$ commutes with every element of this group. In particular, if $`d=d_{N,0}`$, then $`dzd^{-1}=z`$. Hence the [conjugated split-place homomorphism](../definitions/grh_conj_embed_gl.md) $`\iota^{\mathrm{conj}}_0`$ also sends $`xI`$ to $`z`$. Writing $`R`$ for the finite adelic right-translation representation on $`\mathcal A^{\mathrm{sm}}_0`$, the definition of $`\pi^{\mathrm{nonind}}_0`$ now gives $`\rho(xI)=R(z)`$.

Apply [the description of ramified columns as differences under central translation](grh_exists_eq_sub_central_gen.md) at $`a`$ to the hypothesis $`\phi\in\mathcal C_{\mathrm{ram}}`$. This gives a column $`\psi`$ whose underlying form $`\psi_V`$ satisfies
```math
\phi_V=\psi_V-R(z)\psi_V=(I-\rho(xI))\psi_V.
```
Thus $`\psi_V`$ witnesses the required image membership, and $`x`$ satisfies the required reductions. The construction works for every $`w\in S_N`$, as required by the definition of ramified vectors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L103-L108)

```lean
lemma Data.mem_ramified_of_mem_ramifiedColumns {φ} (r : φ ∈ D.ramifiedColumns) :
  φ.1 ∈ l.ramified (D.nonInducedRep 0) := fun w ↦ by
  obtain a | a := (D.isSplitLevel_piPlaces.4 _).1 (IsSplitLevel.natCast_mem _ w.2) <;> peel
    exists_embedGL_scalar_eq_scalarFin (n := D.X 0) w ((D.exists_centralGen ⟨_,
    a⟩).choose_spec.1.imp_right (by aesop)) <;> exact (D.exists_eq_sub_centralGen ⟨_, a⟩ r).imp' (↑)
    (by simp_all [conjEmbedGL, ← (commute_scalarFin _).eq, centralGen])
```
