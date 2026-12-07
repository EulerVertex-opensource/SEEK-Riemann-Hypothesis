---
type: definition
title: "Tame residue-field characters of the $`(j+1)`$st lift"
status: draft
depends_on: [grh_lift_tame_part, grh_data_tame_char, grh_g_prod, grh_is_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.liftTame"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "47-47"
  statement_hash: "a7a24352c168"
  proof_hash: "b1704cac51cd"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ admissible data for $`P`$, with associated CM field $`E`$. Take a [tame character](grh_data_tame_char.md) $`\vartheta`$ of $`D`$ and then $`j\in\mathbb N`$. For each finite place $`w`$ of $`E`$, write $`k_w`$ for the residue field of the ring of integers of the completion $`E_w`$.

The input $`\vartheta`$ consists of a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on the diagonally embedded norm-one elements of $`E`$, a finite set $`Q`$ of finite places, and a family of multiplicative characters $`\psi_w`$ of $`k_w`$ with values in $`\mathbb C`$. The adelic character has weight zero with tame part $`\psi`$. This means that only finitely many $`\psi_w`$ are nontrivial and that on a norm-one adele with integral finite part the character equals the finite product of the $`\psi_w`$ evaluated on the local reductions. The remaining conditions are $`\psi_w=1`$ for every $`w\notin Q`$, $`\overline w\notin Q`$ for every $`w\in Q`$, and $`\gcd(gN,\prod_{w\in Q}|k_w|)=1`$, where $`g=g_0g_1`$ is the [product of the two primes](grh_g_prod.md) and $`N`$ is the level prime.

We write $`\psi^Y_{\vartheta,j}`$ for the family indexed by all finite places $`w`$ of $`E`$ whose component is the multiplicative character of $`k_w`$ given by

```math
\psi^Y_{\vartheta,j,w}
=\omega_w^{\,j+1}\,\psi_w^{\,j+1}.
```

Here $`\omega_w=1`$ if $`w`$ is not [chosen](grh_is_chosen.md). If $`w`$ is chosen, $`\omega_w`$ is the $`M`$th power of the fixed residue-field character of order $`M^2`$ at $`w`$ supplied by the existence of such characters at chosen places, where $`M=(N_0d)^{s+6}`$ with $`N_0,d`$ from $`P`$ and $`s`$ from $`D`$. The identity, multiplication, and powers in the formula are those of the residue-field character group. The factor $`\psi_w^{j+1}`$ comes from the $`(j+1)`$st power of the tame character, which raises the adelic character and its tame family to the $`(j+1)`$st power and keeps $`Q`$ fixed. The factor $`\omega_w^{j+1}`$ comes from the [lifted tame residue-character family](grh_lift_tame_part.md), taken at the lift index $`j+1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L47-L47)

```lean
/-- The tame part of the character μ⁰_{j+1}ϑ^{j+1} of lift j + 1, a family of characters of the
residue fields. -/
abbrev Data.liftTame := D.liftTamePart (.pow ϑ (j + 1)) (j + 1)
```
