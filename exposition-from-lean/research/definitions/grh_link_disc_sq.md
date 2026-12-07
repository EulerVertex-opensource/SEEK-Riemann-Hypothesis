---
type: definition
title: "Squared link discriminant"
status: draft
depends_on: [grh_link_metric, grh_gen_index_2]
uses_definitions: [grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.linkDiscSq"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "64-65"
  statement_hash: "76b04aa96932"
  proof_hash: "ed2e0b8022a8"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak s`$ be a shape with finite index set $`\kappa`$, put $`M=\kappa\sqcup\{z\}`$, and let $`S`$ be a filling datum for $`(E,\mathfrak s)`$, with prime parameter $`N`$. Let $`J`$ be a finite index set and let $`v\in\mathrm{Mat}_{M\sqcup M,\,J}(E)`$ be arbitrary. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$. For every $`e\in\mathrm{GL}_{J}(\mathbb A_{E,f})`$, the squared link discriminant is the real number, denoted $`\mathrm{disc}_{Q_1}(ve)^2`$,

```math
\mathrm{disc}_{Q_1}(ve)^2=\left|\mathrm N_{E/\mathbb Q}\!\left(\det(v^{*}Q_1v)\right)\right|\,\bigl(\mathrm{ind}(\det e)\bigr)^2.
```

Here $`\mathrm N_{E/\mathbb Q}`$ is the field norm, whose rational value is viewed in $`\mathbb R`$ before taking the absolute value. The symbol $`*`$ denotes conjugate transpose with respect to CM conjugation. To specify the [link metric](grh_link_metric.md) $`Q_1`$, let $`T`$ be the diagonal matrix on $`M`$ with entries $`1`$ on $`\kappa`$ and $`-N`$ at $`z`$, and let $`L`$ be the two-row block diagonal matrix with one copy of the $`z`$-row of $`T`$ in each diagonal block. Then

```math
Q_1=\tfrac12\mathrm{diag}(T,T)+N^{-1}L^{*}L,
```

where the scalars are taken in $`E`$. The real-valued multiplicative character $`\mathrm{ind}=\mathrm{ind}_{\mathbb A_{E,f}}`$, the [generalised index](grh_gen_index_2.md), takes a unit to the reciprocal of its additive Haar modulus and takes a nonunit to zero. Here $`\det e`$ is the determinant of the underlying adelic matrix and is a unit.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L64-L65)

```lean
/-- The number |N det(v*Q₁v)|·[det e]², N the norm to ℚ and Q₁ = `Filling.linkMetric`: the squared
discriminant of the lattice with adelic basis v e. -/
def linkDiscSq (e : GL τ' (𝔸f E)) :=
  |↑(Algebra.norm ℚ (vᴴ * S.linkMetric * v).det)| * genIndex e.1.det ^ 2
```
