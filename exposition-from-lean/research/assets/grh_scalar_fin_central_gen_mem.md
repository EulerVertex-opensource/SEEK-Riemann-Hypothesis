---
type: lemma
title: "The chosen central scalar lies in the integral subgroup supported at a place and its conjugate"
status: draft
source:
  kind: note
depends_on: [grh_exists_central_gen, grh_mem_kf]
uses_definitions: [grh_central_gen, grh_parameters_2, grh_data_2, grh_pi_places, grh_supported_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.scalarFin_centralGen_mem"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "187-189"
  statement_hash: "2c45fcd5ac6a"
  proof_hash: "1536f5ed3b39"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`E`$ be its CM field. Let $`w\in \mathcal P_\pi`$, the [finite set of primes](../definitions/grh_pi_places.md) of $`E`$ dividing the chosen algebraic integer $`\pi`$. For every finite index set $`n`$, let $`\nu=z_w^{\mathrm{ad}}`$ be the [chosen norm-one finite adele](../definitions/grh_central_gen.md), selected by the [existence of an integral norm-one finite adele generating the residue units](grh_exists_central_gen.md) at $`w`$. Then the scalar matrix $`\nu\,1_n`$ belongs to
```math
K_w=K_0(E,n)\cap G_{f,\{w\}}.
```
Here $`G_f(E,n)`$ is the finite adelic unitary group for the identity matrix, $`K_0(E,n)`$ is its subgroup stabilizing the standard integral lattice, and $`G_{f,\{w\}}`$ is the [subgroup of elements supported](../definitions/grh_supported_on.md) on $`\{w\}\cup\overline{\{w\}}`$, consisting of the elements whose local components are the identity at every finite place outside $`\{w,\bar w\}`$. The group $`K_w`$ is the integral subgroup supported at $`w`$ and its conjugate. The index set $`n`$ may be empty.

## Proof

Set $`g=\nu\,1_n`$. Since $`\nu`$ has norm one, $`\nu^*\nu=1`$, so $`\nu I_n`$ is invertible and $`(\nu I_n)^*(\nu I_n)=I_n`$. Thus $`g`$ is the element of $`G_f(E,n)`$ represented by this scalar matrix. By the specification of the chosen witness, $`\nu`$ is in the subring $`\widehat{\mathcal O}_E`$ of finite adeles integral at every finite place, and $`\nu_u=1`$ whenever $`u\ne w`$ and $`\bar u\ne w`$.

The entries of $`g`$ are $`\nu`$ on the diagonal and $`0`$ off the diagonal. Both belong to $`\widehat{\mathcal O}_E`$, so, since membership in $`K_0`$ is checked on entries, $`g\in K_0(E,n)`$.

Now let $`u`$ be a finite place outside $`\{w,\bar w\}`$. Conjugation is involutive, so $`\bar u\ne w`$, and the witness specification gives $`\nu_u=1`$. The matrix underlying the local component of $`g`$ at $`u`$ is diagonal with every diagonal entry equal to $`\nu_u`$. This is the identity matrix, hence the local component is the identity in $`\mathrm{GL}_n(E_u)`$, where $`E_u`$ is the completion of $`E`$ at $`u`$. Since this holds at each such $`u`$, the criterion for membership in the subgroup supported on a set of places gives $`g\in G_{f,\{w\}}`$. The two memberships give $`g\in K_w`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L187-L189)

```lean
lemma scalarFin_centralGen_mem n [Fintype n] : scalarFin n (D.centralGen w) ∈ maxCompactAt n w := by
  have := (D.exists_centralGen w).choose_spec.1
  simp_all [mem_Kf, Units.ext_iff, centralGen]; simp_all [scalarFin, diagonal_apply, ite_mem]
```
