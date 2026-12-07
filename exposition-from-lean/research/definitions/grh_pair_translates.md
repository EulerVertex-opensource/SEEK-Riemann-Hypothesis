---
type: definition
title: "Sum of paired last-column and last-row Heisenberg translates"
status: draft
depends_on: [grh_hom_x, grh_translate_sum, grh_pi_places, grh_data_n_2, grh_residue_over_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.pairTranslates"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "264-265"
  statement_hash: "b171056addee"
  proof_hash: "7962662b9449"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$. Let $`E`$ be the CM field of $`D`$, let $`N`$ be the [chosen level prime](grh_data_n_2.md), and let $`\mathcal P_\pi`$ be the [finite set of places dividing the chosen integer](grh_pi_places.md) $`\pi`$ of $`E`$, where $`\pi\bar\pi=N`$.

For each $`j\in\mathbb N`$, put $`n_j=\max(r+1-m,0)+j(5r+1)`$, where $`r`$ and $`m`$ are the row rank and the number of theta lifts of $`D`$. Let $`X_j`$ be the disjoint union of $`\mathrm{Fin}(\max(n_j-1,0))`$ and a singleton, whose element $`e_j`$ is the last basis index. Here $`\mathrm{Fin}(q)=\{0,\ldots,q-1\}`$. Let $`V_j=\mathrm{Hom}(X_j,X_{j+1})`$ be the [Hermitian Hom space](grh_hom_x.md) from the standard definite space on $`X_j`$ to the standard definite space on $`X_{j+1}`$. Its matrix coordinates are indexed by $`X_{j+1}\times X_j`$. Write $`F_j`$ for the complex span in $`\mathcal S(V_j)`$ of the finite Heisenberg translates of its vacuum vector. For a finite adelic matrix $`x`$ of the shape of $`V_j`$, let $`H_j(x)`$ be the finite Heisenberg operator for $`x`$ restricted to $`F_j`$.

Given a family $`v=(v_j)_{j\in\mathbb N}`$ with $`v_j\in F_j`$ for every $`j`$, and then an index $`i\in\mathbb N`$, we write $`\mathrm{Pair}_D(v,i)`$ for the pair translate sum in $`F_{2i}\otimes_{\mathbb C}F_{2i+1}`$, defined by

```math
\mathrm{Pair}_D(v,i)=
\sum_{y:X_{2i+1}\to(\mathbb Z/N\mathbb Z)^{\mathcal P_\pi}}
H_{2i}(C_y)v_{2i}\otimes H_{2i+1}(R_y)v_{2i+1}.
```

For each summand and each $`b\in X_{2i+1}`$, let $`a_y(b)\in\mathbb A_{E,f}`$ be the [finite adele](grh_residue_over_n.md) with component $`\widetilde{y(b)(w)}/N`$ in $`E_w`$ for $`w\in\mathcal P_\pi`$ and component zero elsewhere. The tilde denotes the least nonnegative representative of the residue class modulo $`N`$. The matrix $`C_y`$ has entry $`-a_y(b)`$ in row $`b`$ of the last column $`e_{2i}`$ and zero entries in all other columns. The matrix $`R_y`$ has entry $`-\overline{a_y(b)}`$ in column $`b`$ of the last row $`e_{2i+2}`$ and zero entries in all other rows. The bar on $`a_y(b)`$ denotes CM conjugation on the whole finite adele, applied after extension by zero. Each residue family contributes one summand with coefficient $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L264-L265)

```lean
/-- The sum over y mod N at the places dividing π of v_{2i} translated by last column −y/N, tensored
with v_{2i+1} translated by last row −conj(y/N) (`translateSum`). -/
noncomputable def pairTranslates (v : ∀ j, (homX j).finitePart) i :=
  translateSum _ _ D.piPlaces D.N _ (v (2 * i) ⊗ₜ v _)
```
