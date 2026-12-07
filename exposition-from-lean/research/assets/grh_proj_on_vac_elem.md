---
type: lemma
title: "The projection P^S fixes the vacuum vector"
status: draft
source:
  kind: note
depends_on: [grh_map_proj_on_eq_const]
uses_definitions: [grh_proj_on, grh_vac_elem, grh_weil_data, grh_space_2, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projOn_vacElem"
  module: "Lib.Weil.Construction.Projections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/Projections.lean"
  lines: "136-137"
  statement_hash: "98742dec3e19"
  proof_hash: "0988c249b93c"
---

## Statement

Let $`E`$ be a CM number field with a CM type and [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index type and $`s\colon n\to\{\pm1\}`$. Let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`E`$, $`n`$ and $`s`$, meaning a matrix $`J`$ over $`E`$ together with $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^{\mathrm H}\,\iota(J)\,x=J_{s,\mathbb A}`$, where $`\iota`$ is the [diagonal embedding](../definitions/grh_to_adele_2.md) applied entrywise. Here the [standard form](../definitions/grh_std_form_2.md) $`J_{s,\mathbb A}`$ is $`\mathrm{diag}(s)`$ at the infinite places and $`1`$ at the finite places. Let $`\mathcal S(V)`$ be the associated Banach space and $`\varphi^\circ_V`$ its [vacuum vector](../definitions/grh_vac_elem.md). Let $`S`$ be any set of finite places of $`E`$, possibly empty. Then the [finite-place averaging operator](../definitions/grh_proj_on.md) satisfies $`P^S_V\varphi^\circ_V=\varphi^\circ_V`$ in $`\mathcal S(V)`$.

## Proof

For $`y`$ in the standard lattice, $`e_{S\cup\overline S}\,y`$ lies in it as well, since $`e_{S\cup\overline S}`$ is integral, and the standard lattice fixes the vacuum under the finite Heisenberg operators. Every operator averaged in $`P^S_V`$ therefore fixes $`\varphi^\circ_V`$, and so does their average over a lattice of mass one.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/Projections.lean#L136-L137)

```lean
@[simp] lemma projOn_vacElem : V.projOn S V.vacElem = V.vacElem :=
  V.map_projOn_eq_const 1 (by aesop)
```
