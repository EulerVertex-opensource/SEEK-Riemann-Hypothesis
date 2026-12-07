---
type: definition
title: "Hecke action on good forms"
status: draft
depends_on: [grh_data_hecke_algebra, grh_good_forms, grh_row_index, grh_space_2, grh_principal_forms, grh_principal_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.heckeOnGood"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "177-179"
  statement_hash: "a8f98d5216e9"
  proof_hash: "458b00dda093"
uses_definitions: []
---

## Statement

Let $`P`$ be parameters, $`D`$ admissible data for $`P`$ with CM field $`E`$, $`s:I_Y\to\mathbb Z^\times`$ a sign function on the [row index set](grh_row_index.md) $`I_Y`$, and $`V`$ a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,I_Y,s)`$. This definition restricts each Hecke operator to [the subspace of good forms](./grh_good_forms.md); we write $`T\mapsto T|_{\mathcal F^{\mathrm{good}}_D(V)}`$ for it.

Set $`M=\mathcal F_D(V)`$, the space of [forms fixed by the principal level at the chosen places](grh_principal_forms.md), and
```math
A=\rho_{D,V}(e_0),\qquad W=\mathcal F^{\mathrm{good}}_D(V)=\mathrm{im}(A)\subseteq M,
```
where $`\rho_{D,V}`$ is the [residue-group representation on principal-level forms](grh_principal_rep.md), extended linearly to the group algebra, $`e_0`$ is the sum of the good tuple idempotents, and $`\mathcal F^{\mathrm{good}}_D(V)`$ is the [subspace of good forms](grh_good_forms.md).
Then the defined monoid homomorphism, on the [Hecke algebra away from the chosen places](grh_data_hecke_algebra.md) $`\mathcal H_D`$, is
```math
\mathcal H_D\longrightarrow\mathrm{End}_{\mathbb C}(W),\qquad p\longmapsto p_V|_W,
```
where $`p_V\in\mathrm{End}_{\mathbb C}(M)`$ is the component at $`V`$ of the operator family $`p`$. Explicitly, on the underlying vectors,
```math
\bigl(p_V|_W\bigr)(z)=p_V(z)\qquad(z\in W).
```
The restriction is well-defined because [Hecke operators away from the chosen places commute with the principal-level representation](../assets/grh_commute_hecke_algebra_principal_rep.md): $`p_VA=Ap_V`$, so $`p_V(Ay)=A(p_Vy)\in W`$ for every $`y\in M`$. Here $`\mathrm{End}_{\mathbb C}(W)`$ consists of complex-linear endomorphisms, with multiplication given by composition and unit the identity; the source is the multiplicative monoid of the Hecke subalgebra. The homomorphism properties are
```math
1_V|_W=\mathrm{id}_W,\qquad
(pq)_V|_W=p_V|_W\circ q_V|_W
\quad(p,q\in \mathcal H_D).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L177-L179)

```lean
noncomputable def Data.heckeOnGood : D.heckeAlgebra →* End ℂ (D.goodForms V) :=
  ⟨⟨fun p ↦ (p.1 V).restrict fun
  | _, ⟨y, rfl⟩ => ⟨_, congr($(commute_heckeAlgebra_principalRep ..) y).symm⟩, rfl⟩, fun _ _ ↦ rfl⟩
```
