---
type: definition
title: "Residue determinant function for an auxiliary pair"
status: draft
depends_on: [grh_aux_pair_2, grh_place_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.resDetDatum"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "80-81"
  statement_hash: "ec4ae2e13692"
  proof_hash: "c1485342c84c"
uses_definitions: [grh_incl_matrix]
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`R`$ and $`N`$ be finite index sets, and fix an [auxiliary pair](grh_aux_pair_2.md) $`O`$ for $`E`$, $`R`$, $`N`$. Write $`C`$ and $`T`$ for its finite chosen and twist index sets. For $`s\in C\sqcup T`$, let $`w_s`$ be the [combined family of level places](grh_place_at.md), given by the chosen-place map on $`C`$ and the twist-place map on $`T`$. For a finite place $`w`$, let $`k_w`$ be the residue field of the ring of integers of the completion $`E_w`$, and let $`\psi_w\colon k_w\to\mathbb C`$ be the multiplicative character of $`k_w`$ supplied by $`O`$ at $`w`$.

Write $`u_O\colon R\hookrightarrow N`$ for the injection of $`O`$. Over $`k_w`$, let $`P_{u_O}`$ be the $`N\times R`$ matrix of $`u_O`$, whose column indexed by $`j\in R`$ is the standard basis vector at $`u_O(j)`$. For any family $`X=(X_s)_{s\in C\sqcup T}`$ with $`X_s\in\mathrm{Mat}_{N\times R}(k_{w_s})`$, we write $`\Psi_O(X)`$ for the residue determinant function

```math
\Psi_O(X)=
\begin{cases}
\displaystyle\prod_{b\in T}\psi_{w_b}\!\left(\det\bigl[(X_b)_{u_O(i),j}\bigr]_{i,j\in R}\right),
&\text{if }X_a=P_{u_O}\text{ over }k_{w_a}\text{ for every }a\in C,\\
0,&\text{otherwise}.
\end{cases}
```

Here $`C`$ and $`T`$ are viewed as subsets of $`C\sqcup T`$. Each determinant uses the rows selected by $`u_O`$ and all columns indexed by $`R`$. The character is evaluated on that determinant even when it is zero. The chosen-index condition is vacuous if $`C`$ is empty, the product is $`1`$ if $`T`$ is empty, and the determinant of the empty square matrix is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L80-L81)

```lean
/-- The function on families X of n×r residue matrices: ∏_{w∈Q} ψ_w(det of the `O.incl`-rows of X_w)
if X_w is the inclusion matrix of `O.incl` at every w in M, else 0. -/
def resDetDatum (X : ∀ i, Matrix n r (ResField (O.placeAt i))) := if ∀ i, X (inl i) =
  inclMatrix _ O.incl then ∏ i, O.ψ _ ((X (inr i)).submatrix O.incl id).det else 0
```
