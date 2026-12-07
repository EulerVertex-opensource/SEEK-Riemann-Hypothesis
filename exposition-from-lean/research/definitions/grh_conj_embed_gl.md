---
type: definition
title: "Conjugated split-place homomorphism into the finite adelic unitary group"
status: draft
depends_on: [grh_diag_point_n, grh_parameters_2, grh_data_2, grh_non_induced_places, grh_is_split_level, grh_init_index, grh_is_split_level_diag_n, grh_pi_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.conjEmbedGL"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "71-71"
  statement_hash: "6dd22dde4d0c"
  proof_hash: "e8e2e6d7ede8"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ an [admissible datum](grh_data_2.md) for $`P`$. Write $`E`$ for its CM field and $`N`$ for its chosen prime level. Fix the $`N`$-adic place, given by a ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$. Let $`S=S_N`$ be the finite set of [conjugates of the places induced](grh_non_induced_places.md) by $`\iota_N\circ\Phi_\tau`$, where $`\Phi_\tau\colon E\to\mathbb C`$ is the chosen CM-type embedding at the infinite place $`\tau`$ of $`E`$. Assume that $`(S,N)`$ is a [split level](grh_is_split_level.md). Thus $`\bar w\notin S`$ for every $`w\in S`$, the residue field at each $`w\in S`$ has cardinality $`N`$, and the image of $`N`$ in $`E_w`$ has multiplicative valuation $`\exp(-1)`$ in the valuation value group. For every finite place $`w`$, the image of $`N`$ in $`\mathcal O_E`$ lies in the prime ideal of $`w`$ exactly when $`w\in S`$ or $`\bar w\in S`$.

For each $`j\in\mathbb N`$, set $`k=\max(r+1-m,0)`$, $`t=5r`$, and $`n_j=k+j(t+1)`$, using $`r`$ and $`m`$ from $`D`$. Set $`I_j=\mathrm{Fin}(n_j-1)\sqcup\{\ast\}`$, where $`\mathrm{Fin}(n_j-1)=\{0,\dots,n_j-2\}`$ is the set of [initial basis indices](grh_init_index.md) (with truncated subtraction, so it is empty when $`n_j=0`$) and $`\ast`$ is the distinguished last index coming from the singleton summand. Write $`R_S=\prod_{w\in S}E_w`$, where $`E_w`$ is the completion of $`E`$ at $`w`$. The target group is

```math
G_f(E,I_j)=\{u\in\mathrm{GL}_{I_j}(\mathbb A_{E,f})\mid u^{\mathrm H}u=1\},
```

where $`\mathbb A_{E,f}`$ is the finite adele ring and $`u^{\mathrm H}`$ is the transpose with the CM involution applied to its entries. Let $`\iota_S`$ be the split-level homomorphism from $`\mathrm{GL}_{I_j}(R_S)`$ to $`G_f(E,I_j)`$ for the given split level. It places the evaluation of a matrix at $`w`$ in the component at $`w`$ for every $`w\in S`$ and the identity outside $`S\cup\bar S`$. The unitary equation determines the component at $`\bar w`$ as the inverse transpose of the component at $`w`$ transported by CM conjugation.

Let $`A_j=\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})`$ be the [diagonal matrix at the selected places](grh_is_split_level_diag_n.md). This is the diagonal matrix over $`R_S`$ with entries $`1`$ on all initial indices. At the last index its $`w`$-component is the image of $`N`$ in $`E_w`$ if $`w\in\mathcal P_\pi`$, the finite set of [primes dividing](grh_pi_places.md) $`\pi`$ for the chosen algebraic integer $`\pi`$ of $`D`$, and is $`1`$ otherwise. Put $`d_{N,j}=\iota_S(A_j)`$, the [diagonal finite adelic unitary element](grh_diag_point_n.md) at level $`N`$. We write $`\iota^{\mathrm{conj}}_j`$ for the conjugated split-place homomorphism, the group homomorphism

```math
\iota^{\mathrm{conj}}_j\colon\mathrm{GL}_{I_j}(R_S)\longrightarrow G_f(E,I_j),\qquad \iota^{\mathrm{conj}}_j(g)=d_{N,j}\,\iota_S(g)\,d_{N,j}^{-1}.
```

It is a homomorphism because it is the composite of $`\iota_S`$ with the inner automorphism given by conjugation by $`d_{N,j}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L71-L71)

```lean
/-- The homomorphism from GL(∏_{w∈S} E_w) to the finite adelic unitary group of X_j given by
`IsSplitLevel.embedGL` followed by conjugation g ↦ dgd⁻¹, d = `Data.diagPointN` j. -/
noncomputable def Data.conjEmbedGL j := (MulAut.conj (D.diagPointN j)).toMonoidHom.comp l.embedGL
```
