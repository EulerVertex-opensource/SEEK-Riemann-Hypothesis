---
type: definition
title: "Diagonal matrix at the selected split-level places"
status: draft
depends_on: [grh_is_split_level]
uses_definitions: [grh_loc_prod_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsSplitLevel.diagN"
  module: "New.Seesaw.NamesAtSplitLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/NamesAtSplitLevel.lean"
  lines: "48-49"
  statement_hash: "833497ad0f5f"
  proof_hash: "4d844359bd67"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`P`$ and $`S`$ be finite sets of finite places of $`E`$, and let $`N\in\mathbb N`$ be prime. Assume that $`P`$ is a [split level](grh_is_split_level.md) of norm $`N`$. Thus $`P\cap\overline P=\varnothing`$, where $`\overline P`$ is the set of conjugates of the places in $`P`$. Every $`w\in P`$ has residue field of cardinality $`N`$, and the image of $`N`$ in the completion $`E_w`$ is a uniformizer with multiplicative valuation $`v_w(N)=\exp(-1)`$. For every finite place $`w`$, its prime ideal in $`\mathcal O_E`$ contains $`N`$ if and only if $`w\in P`$ or $`\overline w\in P`$.

Put $`E_P=\prod_{w\in P}E_w`$ and $`I=n\sqcup\{\ast\}`$, where $`\ast`$ is the index from the singleton summand. We write $`D=\mathrm{diag}(1_n,N_S)\in\mathrm{GL}_I(E_P)`$ for the diagonal matrix with $`N`$ at the selected places, defined by the following formula for all $`i,j\in I`$ and $`w\in P`$.

```math
(D_{ij})_w=\begin{cases}
0 & i\ne j,\\
N\text{ viewed in }E_w & i=j=\ast\text{ and }w\in S,\\
1 & \text{otherwise}.
\end{cases}
```

The inverse has the same formula with $`N`$ replaced by its reciprocal in the indicated components, which exists since $`N`$ is nonzero in each $`E_w`$. If $`P`$ is empty, the product ring has one element and $`D`$ is the unique element of its general linear group.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/NamesAtSplitLevel.lean#L48-L49)

```lean
/-- The element of GL_{n+1}(∏_{w∈P} E_w) equal to diag(1, …, 1, N) at the places of P lying in S
and to the identity at the others. -/
def diagN [Λ : IsSplitLevel P N] : GL (n ⊕ Unit) (LocProd P) :=
  diagGL (ite ·.isLeft 1 (MulEquiv.piUnits.symm fun w ↦ ite (↑w ∈ S) (.mk0 N NeZero.out) 1))
```
