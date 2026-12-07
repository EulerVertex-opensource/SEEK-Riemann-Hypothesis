---
type: definition
title: "Finite product of local completions over a finite set of finite places"
status: draft
depends_on: [grh_fin_place]
uses_definitions: [grh_fin_place]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, restored-from-nodes]
formal:
  system: lean4
  decl: "LocProd"
  module: "Lib.General.NumberTheory.LocalProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/LocalProduct.lean"
  lines: "13-13"
  statement_hash: "0b98955e0f37"
  proof_hash: "64161afbda24"
---

## Statement

**Description.** For a finite set $`P`$ of [finite places of a number field](./grh_fin_place.md) $`E`$, $`R^{\mathrm{loc}}(P)`$ is the dependent product of the completions of $`E`$ at the places in $`P`$.

**Scope and conventions.** Let $`E`$ be a number field and $`\mathcal{O}_E`$ its ring of integers. A finite place is a point of the height-one spectrum, that is, a nonzero prime ideal of $`\mathcal{O}_E`$. Write

```math
\Sigma_f(E) := \mathrm{Spec}^{(1)}(\mathcal{O}_E).
```

For $`w \in \Sigma_f(E)`$, write $`E_w`$ for the $`w`$-adic completion of $`E`$.

**Definition.** Let $`P \subseteq \Sigma_f(E)`$ be a finite set. Define

```math
R^{\mathrm{loc}}(P) := \prod_{w \in P} E_w,
```

the set of families $`x`$ assigning to each place $`w \in P`$ an element $`x_w \in E_w`$. This definition specifies the underlying set. The product's algebraic and topological structures come from the corresponding structures on the factors.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/LocalProduct.lean#L13-L13)

```lean
abbrev LocProd (P : Finset (FinPlace E)) := ∀ w : P, LocField w.1
```
