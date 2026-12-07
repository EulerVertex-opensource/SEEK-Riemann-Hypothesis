---
type: definition
title: "The diagonal finite adelic unitary element at level N"
status: draft
depends_on: [grh_is_split_level_diag_n, grh_init_index, grh_pi_places, grh_is_split_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.diagPointN"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "67-67"
  statement_hash: "735308d02162"
  proof_hash: "76118e3ad1e7"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$. Write $`E`$ for its CM field and $`N`$ for its chosen level prime. Fix a unital ring homomorphism $`\iota_N\colon\mathbb C\to\mathbb C_N`$, where $`\mathbb C_N`$ is the completed algebraic closure of $`\mathbb Q_N`$. For each embedding $`\tau\colon E\to\mathbb C`$ in the chosen CM type, let $`w_\tau`$ be the finite place induced by $`\iota_N\circ\tau`$. Set $`S=\{\overline{w_\tau}:\tau\text{ in the CM type}\}`$, with the bar denoting CM conjugation of places.

Assume that $`(S,N)`$ is a [split level](grh_is_split_level.md). Thus $`S`$ is disjoint from its conjugate $`\bar S`$, every $`w\in S`$ has residue field of cardinality $`N`$, the image of $`N`$ is a uniformizer in $`E_w`$, and the finite places dividing $`N`$ are exactly $`S\cup\bar S`$. Let $`\pi\in\mathcal O_E`$ be the chosen algebraic integer of $`D`$ with $`\pi\bar\pi=N`$, and put $`T=\{w\in S:w\mid(\pi)\}`$ and $`\bar T=\{\bar w:w\in T\}`$.

For every $`j\in\mathbb N`$, let $`n_j=k+j(t+1)`$, where $`k=\max(r+1-m,0)`$ and $`t=5r`$, with $`r`$ and $`m`$ the corresponding entries of $`D`$. Use the matrix index set $`I_j=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$, where $`\mathrm{Fin}(n_j-1)=\{0,\dots,n_j-2\}`$ is the set of [initial basis indices](grh_init_index.md), with truncated subtraction, and $`*`$ is the distinguished last index. We write $`d_{N,j}`$ for the following element of the finite adelic unitary group

```math
G_f(E,I_j)=\{g\in\mathrm{GL}_{I_j}(\mathbb A_{E,f}):g^*g=I\},
```

where $`g^*`$ is the transpose followed by CM conjugation on the finite adeles. At each finite place $`u`$, its component is diagonal over the completion $`E_u`$, with every diagonal entry indexed by $`\mathrm{Fin}(n_j-1)`$ equal to $`1`$. The entry at $`*`$ is

```math
\begin{cases}
N & u\in T,\\
N^{-1} & u\in\bar T,\\
1 & \text{otherwise}.
\end{cases}
```

Equivalently, the [diagonal matrix](grh_is_split_level_diag_n.md) $`\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})`$ over $`\prod_{w\in S}E_w`$ uses the set $`\mathcal P_\pi`$ of [finite places dividing](grh_pi_places.md) $`\pi`$ to select the places with last entry $`N`$. The split-level homomorphism $`\iota_S`$ places those components at $`S`$, puts the identity off $`S\cup\bar S`$, and supplies the inverse conjugate transposes at $`\bar S`$ as required by $`g^*g=I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L67-L67)

```lean
/-- The finite adelic unitary point on X_j supported on S ∪ S̄, with component diag(1, …, 1, N)
at the w in S dividing π and 1 at the other w in S; S = `Data.nonInducedPlaces` above N. -/
noncomputable abbrev Data.diagPointN j := l.embedGL (diagN (D.InitIndex j) D.piPlaces)
```
