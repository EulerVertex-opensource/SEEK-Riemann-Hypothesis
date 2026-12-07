---
type: definition
title: "Product measure for the constant term along an isotropic line"
status: draft
depends_on: [grh_subgroup_qms, grh_line_radical]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "radicalMeasure"
  module: "Lib.SiegelWeil.Tower.ConstantTerm"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/SiegelWeil/Tower/ConstantTerm.lean"
  lines: "20-20"
  statement_hash: "a6cb6371d80c"
  proof_hash: "fbef41828be8"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for its adele ring. Identify the $`n\times1`$ and $`1\times1`$ adelic matrix spaces with $`\mathbb A_E^n`$ and $`\mathbb A_E`$, respectively. Let $`H_n\subseteq\mathbb A_E^n`$ and $`H_1\subseteq\mathbb A_E`$ be the additive subgroups obtained by embedding $`E^n`$ and $`E`$ diagonally, the rational adelic matrices $`\mathrm{Mat}_{n\times1}(E)`$ and $`\mathrm{Mat}_{1\times1}(E)`$. At each infinite place the embedding uses the chosen complex embedding, and at the finite adeles it uses the canonical map from $`E`$.

We write $`\nu^{\mathrm{rad}}_n`$ for the following measure on $`\mathbb A_E^n\times\mathbb A_E`$:

```math
\nu^{\mathrm{rad}}_n
=(\beta_{H_n}\mu_n)\otimes(\beta_{H_1}\mu_1).
```

Here $`\beta_{H}\mu`$ denotes the [cutoff-weighted measure](grh_subgroup_qms.md) of a subgroup $`H`$, with $`\mu_n`$ and $`\mu_1`$ the default Haar measures on the two adelic matrix spaces. The two factors represent integration against the invariant probability measures on $`\mathbb A_E^n/H_n`$ and $`\mathbb A_E/H_1`$ in ambient coordinates. The product is used with the [radical element](grh_line_radical.md) $`\mathsf n_D(c,b)`$ to integrate the constant term along an isotropic line.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/SiegelWeil/Tower/ConstantTerm.lean#L20-L20)

```lean
/-- The product of the invariant probability measures on 𝔸ⁿ/Eⁿ and 𝔸/E; integrating along
`lineRadical` against it gives the constant term along an isotropic line. -/
abbrev radicalMeasure := (ratMatrices E n Unit).qms.prod (ratMatrices E Unit Unit).qms
```
