---
type: lemma
title: "Ramified columns are differences under central translation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_ramified_columns, grh_column, grh_central_gen, grh_ramifying_op, grh_parameters_2, grh_data_2, grh_pi_places, grh_last_entry, grh_column_level, grh_central_rep, grh_alg_form_central_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.exists_eq_sub_centralGen"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "207-209"
  statement_hash: "e670622dc446"
  proof_hash: "ada92f0f9923"
---

## Statement

Let $`P`$ be an [admissible parameter pair](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) over $`P`$. Write $`E`$ for the CM field of $`D`$ and let $`S=\mathcal P_\pi`$ be the [finite set of primes](../definitions/grh_pi_places.md) of $`E`$ dividing the chosen algebraic integer $`\pi`$ of $`D`$. Let $`A`$ be the complex space of algebraic forms for the standard definite unitary space indexed by the stage-zero index set $`X_0`$, of weight $`(\kappa,e_0)=(\kappa,0)`$, where $`\kappa`$ is the column multiplicity function of $`D`$ and $`e_0`$ is the [determinant exponent](../definitions/grh_last_entry.md) at stage $`0`$. Let $`\mathcal C_D`$ be the [space of level-invariant columns](../definitions/grh_column.md), the subspace of $`A`$ fixed by the stage-zero [column level](../definitions/grh_column_level.md) $`K^{\mathrm{col}}_0`$. For $`v\in S`$, let $`T_v`$ be right translation by the scalar matrix $`z_v^{\mathrm{ad}}I_{X_0}`$, where $`z_v^{\mathrm{ad}}`$ is the [chosen norm-one finite adele](../definitions/grh_central_gen.md) at $`v`$. The [ramified column subspace](../definitions/grh_ramified_columns.md) $`\mathcal C_{\mathrm{ram}}`$ is the image in $`\mathcal C_D`$ of the product $`\prod_{v\in S}(1-T_v)`$ acting on $`\mathcal C_D`$.

For every $`w\in S`$ and every $`\phi\in\mathcal C_D`$, if $`\phi`$ belongs to $`\mathcal C_{\mathrm{ram}}`$, there exists $`\psi\in\mathcal C_D`$ such that, in $`A`$,
```math
\phi=\psi-T_w\psi.
```

## Proof

Each $`T_v`$ preserves $`\mathcal C_D`$. Indeed, its scalar matrix commutes with every element of the level subgroup. If $`f\in\mathcal C_D`$ and $`R(k)`$ is right translation by a level element $`k`$, then $`R(k)T_vf=T_vR(k)f=T_vf`$. The restriction of $`T_v`$ to $`\mathcal C_D`$ is the action of $`z_v^{\mathrm{ad}}`$ under the [central action on columns](../definitions/grh_central_rep.md) $`\rho^{\mathrm{cen}}`$, by the definition of the [central action of norm-one finite adeles on algebraic forms](../definitions/grh_alg_form_central_rep.md).

Let $`U`$ be the abelian group of norm-one finite adeles of $`E`$ and write $`[a]`$ for the basis element of $`\mathbb C[U]`$ attached to $`a\in U`$. The algebra homomorphism $`\mathbb C[U]\to\mathrm{End}_{\mathbb C}(\mathcal C_D)`$ extending $`\rho^{\mathrm{cen}}`$ linearly sends $`[a]`$ to the action of $`a`$ on $`\mathcal C_D`$. Thus the [ramifying operator](../definitions/grh_ramifying_op.md) $`R_B`$ on any subset $`B\subseteq S`$ is the endomorphism $`\prod_{v\in B}(1-T_v|_{\mathcal C_D})`$, since the algebra homomorphism sends the identity to the identity and preserves subtraction and multiplication. These products are order independent because $`\mathbb C[U]`$ is commutative. Splitting off the factor indexed by $`w`$ gives
```math
R_S=(1-T_w|_{\mathcal C_D})\circ R_{S\setminus\{w\}}.
```
Here the operator for the empty set is the identity on $`\mathcal C_D`$.

By the definition of $`\mathcal C_{\mathrm{ram}}`$ as the range of $`R_S`$, choose $`\eta\in\mathcal C_D`$ with $`R_S\eta=\phi`$. Set $`\psi=R_{S\setminus\{w\}}\eta\in\mathcal C_D`$. The factorization gives $`\phi=(1-T_w|_{\mathcal C_D})\psi`$. Under the inclusion $`\mathcal C_D\hookrightarrow A`$, the restricted action agrees with right translation on $`A`$, so this is the required equality.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L207-L209)

```lean
/-- For each prime w dividing π, every ramified column φ has the form ψ − z_wψ for some column
ψ, where z_w acts by right translation by the scalar matrix of the central unit
`Data.centralGen` at w. -/
lemma exists_eq_sub_centralGen {φ} : φ ∈ D.ramifiedColumns → ∃ ψ : D.Column, φ.1 =
  ψ.1 - algFormRep _ _ (scalarFin _ (D.centralGen w)) ψ := fun ⟨_, h⟩ ↦
  ⟨_, by simp [← h, ramifyingOp, ↓prod_eq_mul_prod_compl w]; rfl⟩
```
