---
type: definition
title: "Lattice stabilizer in the finite adelic unitary group"
status: draft
depends_on: [grh_int_gl_2, grh_af, grh_bessel_index, grh_cm_type_2, grh_lat_middle, grh_middle_index, grh_filling_2, grh_filling_g_fin]
uses_definitions: [grh_filling_g_fin, grh_int_gl_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "Filling.latStabilizer"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "111-111"
  statement_hash: "52fdbb5555d0"
  proof_hash: "bef4dbde87e5"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Fix a shape $`\mathfrak s=(\rho,\kappa,k_0)`$, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set and $`k_0\in\kappa`$, and let $`S`$ be any [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write $`A=\mathbb A_{E,f}`$ for the finite adele ring and $`\widehat{\mathcal O}_E=\{a\in A\mid a_w\in\mathcal O_{E_w}\text{ for every finite place }w\}`$ for its subring of everywhere integral finite adeles. Here $`E_w`$ is the completion at $`w`$ and $`\mathcal O_{E_w}`$ is its ring of integers.

The matrix index set is $`I=J_\rho\sqcup((\kappa\sqcup\{*\})\sqcup J_\rho)`$, where $`J_\rho=\{j\in\mathbb N\mid j<\rho\}`$. Let $`G_{S,f}\leq\mathrm{GL}_I(A)`$ be the [unitary group in the lattice basis](grh_filling_g_fin.md) for the form with $`\rho`$ hyperbolic pairs and [middle Gram matrix](grh_lat_middle.md) $`T^{\mathrm{lat}}_{S,A}`$ over $`A`$. The inclusion $`\iota\colon\widehat{\mathcal O}_E\hookrightarrow A`$ induces the entrywise map $`\mathrm{GL}_I(\iota)`$. The lattice stabilizer is the subgroup of $`G_{S,f}`$ defined by

```math
K_S=\{g\in G_{S,f}\mid g\in\mathrm{im}(\mathrm{GL}_I(\iota))\}.
```

Equivalently, $`g\in G_{S,f}`$ belongs to $`K_S`$ exactly when every entry of both $`g`$ and $`g^{-1}`$ lies in $`\widehat{\mathcal O}_E`$. The identity, multiplication and inversion are inherited from $`G_{S,f}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L111-L111)

```lean
/-- The subgroup K of the finite adelic unitary group (lattice basis) of elements that are
integral invertible matrices over the profinite completion of the ring of integers. -/
def latStabilizer := (intGL _ (Ô E)).subgroupOf S.GFin
```
