---
type: definition
title: "Auxiliary pair for a CM field"
status: draft
depends_on: [grh_level_places, grh_space_2, grh_aut_char, grh_to_adele_2, grh_std_form_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "58-66"
  statement_hash: "b7d59b4f024b"
  proof_hash: "8b7dd978a366"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`R`$ and $`N`$ be finite index sets. Write $`V_E^\infty`$ and $`\Sigma_f`$ for the infinite and finite places of $`E`$, respectively. An auxiliary pair $`O`$ consists of the following data, and it is required that the stated conditions hold.

- A [level-places datum](grh_level_places.md) $`\mathsf P`$: two finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$, chosen places $`w^{\mathrm{ch}}:I_{\mathrm{ch}}\to\Sigma_f`$ and twist places $`w^{\mathrm{tw}}:I_{\mathrm{tw}}\to\Sigma_f`$. The combined family $`(w_i)_{i\in I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}}`$ is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j`$ in the disjoint union, where the bar denotes CM conjugation of finite places. Let $`\Sigma_O=\{w_i\}`$ be its image.
- A sign function $`\varepsilon_O:R\to\mathbb Z^\times=\{-1,1\}`$ and a [space](grh_space_2.md) $`W`$ given by a matrix $`J\in\mathrm{Mat}_{R\times R}(E)`$ and an invertible $`R\times R`$ matrix $`x`$ over the adele ring $`\mathbb A_E`$, satisfying

  $`\displaystyle x^*\iota(J)x=J_{\varepsilon_O,\mathbb A}.`$

  Here $`x^*`$ is the conjugate transpose, $`\iota`$ is the entrywise [diagonal embedding](grh_to_adele_2.md) into the adeles using the chosen embeddings at infinity, and $`J_{\varepsilon_O,\mathbb A}`$ is the [standard adelic sign form](grh_std_form_2.md), diagonal with entries $`\varepsilon_O(i)`$ at each infinite place and the identity at every finite place.
- An injection $`u_O:R\hookrightarrow N`$ and a function $`\mathrm{ord}:R\to\mathbb N`$. The cardinalities satisfy $`|R|<|N|`$.
- Two column-count functions $`k^+_O,k^-_O:V_E^\infty\to(\mathbb N\to\mathbb N)`$, each assigning a natural number to an infinite place and a column height.
- A character $`\mu\in\widehat{[U(1)]}`$, that is, a [continuous circle-valued character of the norm-one adelic group](grh_aut_char.md) of $`E`$, trivial on its elements in the diagonal image of $`E`$. The pair also stores an integer weight $`e:V_E^\infty\to\mathbb Z`$ and, for every finite place $`w`$, a multiplicative character $`\psi_w:k_w\to\mathbb C`$, where $`k_w`$ is the residue field of the completion of $`E`$ at $`w`$. The character on $`k_w^\times`$ is extended by zero at $`0`$, including for the trivial character $`1`$.
- The weight and tame characters satisfy the following conditions. The set $`\{w\in\Sigma_f:\psi_w\ne 1\}`$ is finite. For every norm-one adele $`u`$ whose finite part is integral,

  $`\displaystyle \mu(u)=\left(\prod_{v\in V_E^\infty}u_v^{e(v)}\right)\left(\prod_{w\in\Sigma_f}^{\mathrm f}\psi_w(\mathrm{red}_w(u_f))\right).`$

  The equality uses the complex value of $`\mu(u)`$. Here $`u_v`$ is the infinite component at $`v`$, $`u_f`$ is the finite part, and $`\mathrm{red}_w`$ is reduction of the integral finite adele at $`w`$. The superscript $`\mathrm f`$ denotes the finite product, taken over the factors different from $`1`$ when that set is finite and defined as $`1`$ otherwise. Finally, $`\psi_w=1`$ for every finite place $`w\notin\Sigma_O`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L58-L66)

```lean
/-- An auxiliary pair: places M and Q, a space W of rank r with numbered basis vectors, an
embedding of indices into n > r, weights k⁺, k⁻ given by the numbers `colsPlus`, `colsMinus` of
columns of each height, and a character μ whose tame part is
trivial off these places. -/
structure AuxPair extends LevelPlaces E where
  signs : r → _
  W : Space E r signs
  incl : r ↪ n
  ord : r → ℕ
  (colsPlus colsMinus : InfinitePlace E → ℕ → ℕ) μ : AutChar E
  (weight ψ) hasWeight : μ.HasWeight weight ψ
  tame_eq_one : ∀ w ∉ toLevelPlaces.places, ψ w = 1
  rank_lt : card r < card n
```
